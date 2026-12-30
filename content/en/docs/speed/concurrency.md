+++
aliases = ["/docs/concurrency/", "/docs/concurrency-revised/"]
weight = 10
author = "Thomas Evensen"
title = "Concurrency"
date = "2026-08-21"
lastmod = "2026-12-30"
tags = ["concurrency", "actors", "swift"]
categories = ["technical details"]
mermaid = true
reviewed_commit = "de69823f0732a976e574f6198c9cd54f6dad11fb"
reviewed_version = "3.5.6"
reviewed_build = 499
reviewed_on = "2026-12-30"
review_scope = "Read in full against the source at 3.5.6 build 499 and rewritten as a learning chapter. Earlier reviews are in the review record."
+++

**You will learn** which concurrency tool RawCull uses for which job, how it limits parallel work, and how it stops late results from reaching the screen.

[Swift and SwiftUI patterns]({{< relref "/docs/start/swift-patterns.md" >}}) introduces the building blocks. This chapter puts them together.

## Three ideas to start with

**A task is not a thread.** A task is a piece of work. It can start on one thread, pause at an `await`, and continue on another. Never ask "which thread is this?" Ask "which actor protects this data?"

**`await` does not mean "in the background".** It means "I may pause here". Calling an `async` function from the main actor runs wherever *that function* says it runs.

**No data race does not mean correct.** Swift 6 stops two pieces of code from changing a value at the same moment. It can't know that a result belongs to yesterday's folder.

RawCull uses Swift 6 with main-actor isolation as the default. Code must *say so* when it wants to leave the main actor. For an app with much UI state, that is the safer starting point.

## Who does what

```mermaid
flowchart TB
    subgraph Main["Main actor: what the user sees"]
        V["SwiftUI views"] --> C["Controllers"]
        C --> M["Observable models"]
    end
    subgraph Actors["Actors: shared state in the background"]
        T["ThumbnailLoader"]
        S["ScanFiles"]
        D["DiskCacheManager"]
        A["AI stores and models"]
    end
    subgraph Free["@concurrent functions and child tasks: pure work"]
        W["Sorting, ranking, decoding"]
    end
    C -->|"values"| Actors
    Actors -->|"values"| C
    Actors --> Free
```

Only *values* cross the lines: `URL`, `Data`, structs of numbers. A mutable object that crossed would have two owners.

### Main-actor owners

| Owner | Keeps in order |
| --- | --- |
| `CatalogLifecycleCoordinator` | Folder changes and folder access |
| `CullingModel` | Ratings and the delayed save |
| `SharpnessScoringModel` | The current scoring request and its result |
| `SimilarityScoringModel`, `SimilarityBurstGroupingModel`, `RawCullSemanticSearchModel` | Indexing, grouping and search, each with its own generation |
| `BurstAnalysisCoordinator` | One burst analysis at a time |
| `SoftFrameCheck`, `CombinedReviewFeature` | Long AI runs |
| `RawCullIntelligenceRuntime` | Which AI models are in use |

### Actors

| Actor | Protects |
| --- | --- |
| `ThumbnailLoader` | Six slots and the queue behind them |
| `ThumbnailPreloadGate` | Which files the preload has finished |
| `RequestThumbnail` | One decode for each cache key |
| `ScanFiles`, `ScanAndCreateThumbnails`, `ExtractAndSaveJPGs` | One batch: progress, cancellation and result |
| `DiskCacheManager`, `BurstAnalysisCache`, `WriteSavedFilesJSON` | Files that must not be written by two at once |

**An actor does not make work parallel.** It does the opposite: one at a time. Parallel work comes from task groups. The actor only collects the results.

## How much at once?

| Work | Limit | Reason |
| --- | --- | --- |
| Metadata scan | `min(8, cores)` | Mostly waiting for the disk |
| Thumbnail preload | `min(4, cores / 2)` | Must leave room for what you are looking at |
| Visible thumbnails | 6 | Fast reaction without a wave of decodes |
| JPG export | `2 × cores` | You asked for it and wait for it |
| Sharpness: Fast, Balanced, High Precision | 6, 4, 3 | Better quality uses larger images |
| Sharpness from developed RAW | 2 | Each uses very much memory |
| Apple Vision requests | 1 | See below |

**Example.** A 10-core Mac opens a folder of 2,000 files. The scan reads 8 files at a time. Then the preload uses 4 workers. You scroll quickly and 60 cells appear; 6 load and 54 wait in line. When you scroll on, the waiting cells cancel and leave the line without having done any work.

The common tool is a sliding window: start *n* tasks, and start one more each time one finishes. [The patterns page]({{< relref "/docs/start/swift-patterns.md" >}}#bounded-task-groups) shows the code. Structured child tasks have two advantages. When the parent is cancelled the children are too, and the group can't return before all have stopped.

## Sharing one job between many

`RequestThumbnail` starts one decode per key, even when three views ask. The interesting part is giving up:

```swift
continuation.resume(returning: nil)
if request.waiters.isEmpty {
    inFlightRequests.removeValue(forKey: cacheKey)
    request.task.cancel()
} else {
    inFlightRequests[cacheKey] = request
}
```

The one who cancels gets `nil` at once. The work itself stops only when nobody is left.

Then there is a trap:

| Time | Event |
| --- | --- |
| 1 | View A asks for photo X. Decode **1** starts. |
| 2 | A cancels. Nobody waits, so the entry is removed and decode 1 is asked to stop. |
| 3 | View B asks for X. Decode **2** starts under the *same key*. |
| 4 | Decode 1, which could not stop in time, reports that it has finished. |

If step 4 looked only at the key, it would remove B's entry and answer B with the result of a cancelled job. Each entry therefore has a `generation`, and `finishRequest` ignores a report from another generation.

## Continuations: exactly one answer

A continuation is a paused caller waiting to be resumed. Resume it twice and the app crashes. Never resume it, and the caller hangs forever. Whoever *stores* the continuation is responsible for both rules, on all paths:

| Owner | Normal answer | When the caller cancels |
| --- | --- | --- |
| `ThumbnailLoader` | A slot is handed over | Removed from the queue, answered "cancelled" |
| `ThumbnailPreloadGate` | The file is done | Removed, answered `false` |
| `RequestThumbnail` | The decode has finished | Removed, answered `nil` |
| `VisionRequestGate` | The body has run | Skipped if it hasn't started |

Removing the continuation from the collection *before* resuming it is what guarantees "exactly one": the second path no longer finds it. Never keep a lock during an `await`, and never resume a caller while you hold one.

## Only the latest result counts

Each slow job has a way to ask "am I still the current one?" before it publishes:

| Work | What must still match |
| --- | --- |
| Folder load | The active folder |
| Sorting and search | `sortGeneration` |
| Sharpness scoring | The request and a `UUID` |
| Burst analysis | The burst generation and the folder |
| Thumbnail in a cell | The `UUID` of the load |
| Close-up | Generation, crop, and the file's revision |
| AI models | The configuration's revision |

Progress reports need the same check. Otherwise a cancelled job can move the new job's progress bar backwards.

At every `await`, ask two questions:

1. What could have changed while I was paused?
2. Does my check cover *exactly* that?

[The comparison view]({{< relref "/docs/basics/viewer-architecture.md" >}}#when-everything-is-on-the-main-actor-and-still-wrong) is the best example of a check that was too broad.

## Leaving the main actor

| Tool | Cancelled with its caller? | Use it for |
| --- | --- | --- |
| Child task in a group | Yes | Most parallel work |
| `@concurrent` function | Yes, it is the same task | Sorting, ranking, one heavy calculation |
| `detachedCancellable` | Yes | A decode that a view waits for |
| `Task.detached` | **No** | A write that should finish once started |

The name `detachedCancellable` is historical. It is a task group with one child:

```swift
await withTaskGroup(of: Success.self) { group in
    group.addTask(priority: priority, operation: operation)
    return await group.next()!
}
```

Why so much trouble? With `Task.detached { ... }.value` a cancelled caller *keeps waiting*, and the decode continues for a photo that nobody wants. A child of a cancelled task starts already cancelled. The forced unwrap is safe because exactly one child was added.

Cache *writes* stay detached on purpose. Half a write is worth nothing, so one that has started should finish.

## An actor that must take one at a time

Many are surprised by this: an actor method that contains `await` can be *entered again* while it is paused. This is called reentrancy. `BurstCloseUpRenderer` decodes full-size images and wants only one at a time, so being an actor is not enough. It builds a chain:

```swift
let previous = tail
let task = Task {
    _ = await previous?.result
    try Task.checkCancellation()
    return try await Self.makeRender(request)
}
tail = task
```

Each new job waits for the one before it. `.result` is used and not `.value`, because a failed predecessor must not stop the next. After the wait it checks cancellation, since the card may be gone.

## One Vision request at a time

Apple's Vision framework blocks its thread, and needs *another* free thread to finish. Swift's pool has about one thread per core. If all of them are blocked in Vision, none is left to help, and the app stops forever.

`VisionRequestGate` in PhotoAnalysisKit solves it in two ways:

- waiting callers are *suspended* and hold no thread;
- the Vision call runs on the gate's own serial queue, outside Swift's pool.

All Vision work goes through `VisionRequestGate.shared`: subject detection, faces and similarity. RawCull passes the same gate to PhotoAIKit through `RawCullVisionWorkSerializer`. Two gates would bring the problem back.

A cancelled caller in the queue is skipped. One that has started runs to the end. Never call the gate from inside its own work: it would wait for itself.

## Rules to keep

1. Know which actor owns each value.
2. Give every fan-out a limit.
3. Prefer child tasks. When you can't use them, somebody must hold and cancel the task.
4. Check that a result is still wanted, with a check exactly as wide as what it publishes.
5. Answer each continuation exactly once, also when cancelled.
6. Send values across, not mutable objects.
7. Hold folder access until the work has *stopped*, not until it was cancelled.

"`await` moves it to the background" is not an explanation. Name the actor, the limit, who cancels, and the check.

## Try it

Read `finishRequest` in [RequestThumbnail.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Actors/RequestThumbnail.swift) and remove the generation check in your head. Write down the four steps that would give view B the wrong answer. Then find the test that would fail.

**Tests**

| Test file | What it protects |
| --- | --- |
| [ThumbnailProviderTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/ThumbnailProviderTests.swift) | Shared decodes, cancelling one of several |
| [ThumbnailLoaderConcurrencyTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/ThumbnailLoaderConcurrencyTests.swift) | Six slots and the queue |
| [DetachedCancellableTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/DetachedCancellableTests.swift) | Work that follows its caller |
| [SharpnessScoringTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/SharpnessScoringTests.swift) | An old scoring run can't finish a new one |
| [RawCullVisionWorkSerializerTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/RawCullVisionWorkSerializerTests.swift) | One Vision request at a time |
| [CatalogConcurrencyTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/CatalogConcurrencyTests.swift) | Changing folders during work |

---

← Previous: [Security-Scoped URLs]({{< relref "/docs/basics/security.md" >}}) · Next: [Memory Cache]({{< relref "/docs/speed/cache.md" >}}) →
