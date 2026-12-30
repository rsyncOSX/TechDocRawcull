+++
aliases = ["/docs/heavy/"]
weight = 50
author = "Thomas Evensen"
title = "Synchronous Code"
date = "2026-05-19"
lastmod = "2026-12-30"
tags = ["concurrency", "imageio", "blocking"]
categories = ["technical details"]
mermaid = true
reviewed_commit = "de69823f0732a976e574f6198c9cd54f6dad11fb"
reviewed_version = "3.5.6"
reviewed_build = 499
reviewed_on = "2026-12-30"
review_scope = "Read in full against the source at 3.5.6 build 499 and rewritten as a learning chapter. Earlier reviews are in the review record."
+++

**You will learn** why some calls can't be made asynchronous by writing `async`, what goes wrong when they run in the wrong place, and which of four solutions fits.

**Read these files in order:** [CancellableImageIOWork.swift](https://github.com/rsyncOSX/RawParserKit/blob/26df4abc2178d5c07d08f3883d84d0648f5141d3/Sources/RawParserKit/CancellableImageIOWork.swift), [DecodeConcurrencyLimiter.swift](https://github.com/rsyncOSX/RawParserKit/blob/26df4abc2178d5c07d08f3883d84d0648f5141d3/Sources/RawParserKit/DecodeConcurrencyLimiter.swift), [extension+Task+Detached.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Extensions/extension+Task+Detached.swift), [VisionRequestGate.swift](https://github.com/rsyncOSX/PhotoAnalysisKit/blob/88c7fa67348607063d47d588b922b056195dc542/Sources/PhotoAnalysisKit/VisionRequestGate.swift).

## The problem

Swift runs all tasks on a small pool of threads, about one per core. That works because tasks are polite: at an `await` they leave the thread to somebody else.

Many system functions are not polite. ImageIO, Core Image, file reading and JPEG encoding take a thread and keep it until they are done. On a 10-core Mac, ten such calls can occupy the whole pool. The main thread is free, so the window still moves. But nothing *new* happens: no thumbnail arrives, no cancel is noticed.

```swift
// Looks harmless. Blocks a pool thread for as long as the decode takes.
func load() async -> CGImage? {
    CGImageSourceCreateThumbnailAtIndex(source, 0, options)
}
```

`async` in a signature is a promise that the function *may* pause. Nothing in this one does. An actor doesn't help either. It protects data, but does not give you an extra thread.

## Four solutions

| Solution | The work runs on | Use it when |
| --- | --- | --- |
| **GCD bridge** (`CancellableImageIOWork`) | A thread outside Swift's pool | A decode can take long and happens often |
| **`detachedCancellable`** | Swift's pool, off the caller's actor | One limited piece of work that should stop with its caller |
| **`Task.detached`** | Swift's pool, independent | A write that should finish |
| **`@concurrent`** | Swift's pool, off the caller's actor | Pure calculation: sort, rank, histogram |

Only the first takes the work *out* of the pool. The others move it away from the main actor or another actor, which is a different goal.

## The bridge, step by step

```mermaid
flowchart LR
    A["Task waits, holds no thread"] --> B["GCD queue"]
    B --> C["ImageIO decodes"]
    C --> D["Resume the task once"]
    X["Cancel"] --> D
```

`CancellableImageIOWork.run` pauses the task with a continuation and sends the work to a GCD queue. When the decode is done, the task continues.

Cancelling is the difficult part. The task should continue *immediately*, but ImageIO can't be interrupted. So the caller is released at once with a `CancellationError`, while the decode runs to its end in the background and its result is dropped.

Now two things want to resume the same continuation: the finished decode and the cancellation. `WorkState` decides with a lock:

```swift
let continuationToResume = state.withLock { state in
    if state.didResume {
        return CheckedContinuation<Success, any Error>?.none
    }
    if let continuation = state.continuation {
        state.didResume = true
        state.continuation = nil
        return continuation
    }
    state.pendingResult = result
    return nil
}
continuationToResume?.resume(with: result)
```

Three things to notice:

1. The first one wins. The second finds `didResume` and does nothing.
2. If cancellation arrives *before* the continuation has been stored, the result waits in `pendingResult`.
3. `resume` is called *after* the lock is released. Otherwise foreign code could run while we hold it.

The work gets a token and can check for cancellation between its own steps: before reading, after reading, before scaling.

## Moving is not limiting

The bridge solves *where*. It does not solve *how many*. GCD starts new threads when old ones are blocked, so 2,000 requests could become very many threads and very much memory.

`DecodeConcurrencyLimiter` solves that. It hands out a fixed number of slots, in the same way as [ThumbnailLoader]({{< relref "/docs/basics/thumbnail.md" >}}#six-slots-handed-over). RawParserKit allows six thumbnails and two full-size decodes at once.

Always ask both questions: *where does it run?* and *how many can run?*

## Where the heavy work is

| Work | Runs | Limited by |
| --- | --- | --- |
| Thumbnails and embedded JPGs | GCD bridge or `@concurrent` helper in RawParserKit | 6 thumbnails, 2 full-size |
| Developing a full RAW | GCD bridge | 2 |
| RAW preview in zoom | On the `RAWPreviewRenderer` actor | One at a time |
| Close-ups | `@concurrent`, in a chain | One at a time |
| Vision | The gate's own queue | One at a time |
| Reading cached images | `detachedCancellable` | The caller's limit |
| Writing caches and exports | `Task.detached` | The worker that awaits it |
| Reading MakerNotes | In the scan's workers | 8 |
| Listing a folder | At the start of the scan | Once |
| Starting rsync | Main actor | Once; it returns immediately |

The last row is an exception that can be defended: starting a process takes a moment, and *waiting* for it is asynchronous. The list of files is also written there, and existing sidecars are looked up. On a very slow network disk with thousands of files, that would be the first place to improve.

### An actor as a queue

`RAWPreviewRenderer` renders directly on its own actor. That blocks one pool thread, but only *one*, since an actor runs one thing at a time. For rare work that would have to be done in sequence anyway, that is a simple and acceptable choice.

### Reuse what is expensive to set up

Creating a `CIContext`, Core Image's render engine, takes time and memory. Scoring, Review and the outline each keep one and use it again. They have separate ones because they need different settings.

## Awaiting a write

Saving a thumbnail happens in a detached task. The preload still *waits* for it before the worker takes the next file. Without that wait, the decoder could be faster than the disk, and hundreds of finished images would lie in memory waiting to be written.

**Detached doesn't mean forgotten.** Decide separately: should it stop with the caller, and should somebody wait for it?

## Is this call acceptable on an actor?

A short synchronous call is fine if *all* of this is true:

- it takes a small, fixed amount of time;
- it doesn't read a file whose size you don't know, or a network disk;
- it can't grow with the number of photos;
- multiplied by the number of parallel tasks, threads are still free.

Building a cache key: yes. Reading 4 KB of a file header in a scan worker: yes. Reading a whole RAW file because a tag was not found in the header: that is the same line of code, and can be 60 MB.

## Rules to keep

- No blocking call in a view body or in a `@MainActor` function.
- Repeated decoding belongs in RawParserKit, behind the bridge.
- Every fan-out has a limit, wherever it runs.
- Check for cancellation before and after each expensive call. Nothing can be done *during* it.
- Turn images into `Data` before they cross to another actor.
- Wait for a write if folder access or a worker's slot depends on it.

## Try it

Search RawCull for `Data(contentsOf:`. For each place, find out where it runs, how large the file can be, and how many can run at the same time. Would you move any of them?

**Tests:** [CancellableImageIOWorkTests](https://github.com/rsyncOSX/RawParserKit/blob/26df4abc2178d5c07d08f3883d84d0648f5141d3/Tests/RawParserKitTests/CancellableImageIOWorkTests.swift) covers the race between finishing and cancelling, and [DetachedCancellableTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/DetachedCancellableTests.swift) covers work that follows its caller.

---

← Previous: [Memory Pressure]({{< relref "/docs/speed/memorypressure.md" >}}) · Next: [Performance Measurement]({{< relref "/docs/speed/performance.md" >}}) →
