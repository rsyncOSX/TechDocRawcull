+++
title = "Swift and SwiftUI Patterns in RawCull"
linkTitle = "Swift Patterns"
weight = 20
reviewed_commit = "de69823f0732a976e574f6198c9cd54f6dad11fb"
reviewed_version = "3.5.6"
reviewed_build = 499
reviewed_on = "2026-12-30"
review_scope = "Read in full against the source at 3.5.6 build 499 and rewritten as a learning chapter. Earlier reviews are in the review record."
+++

RawCull repeats a small number of patterns. Learn them here and most files become easier to read. Each section shows the problem first, then the pattern.

## Observable state and the environment

**Problem.** Forty views need some part of the app's state. If they all observe one large object, every change can redraw all of them.

**Pattern.** State a view shows lives in small `@Observable @MainActor` classes. The app puts each one in the environment, and a view takes only the ones it reads:

```swift
@Environment(CatalogWorkspace.self) private var catalog
@Environment(RatingsModel.self) private var ratings
```

SwiftUI tracks which properties a view's `body` reads. A view that reads `ratings.ratingFilter` is not redrawn when `catalog.scanDiscoveredCount` changes.

`workspaceEnvironment(_:)` in [RawCullApp.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Main/RawCullApp.swift) lists what is injected. Controllers mark their collaborators `@ObservationIgnored`, because a reference that never changes has nothing to observe.

## Who may touch what: actors, `@MainActor`, `@concurrent`

| Tool | Use it for | Example |
| --- | --- | --- |
| `@MainActor` | Everything that drives the screen | `CatalogController` |
| `actor` | Mutable state that background tasks share | `ThumbnailLoader`, `DiskCacheManager` |
| `@concurrent` | Heavy work without shared state, moved off the caller's actor | `ScanFiles.sortFiles` |
| `nonisolated` value types | Plain data and pure rules, usable anywhere | `ThumbnailCacheKey` |

```swift
@concurrent
nonisolated static func sortFiles(
    _ files: [FileItem],
    by sortOrder: FileItemSortDescriptor,
    searchText: String,
) async -> [FileItem]
```

`sortFiles` gets values and returns values. It has no state to protect, so an actor would only make callers wait in line. `@concurrent` says "run this away from whoever called me", which keeps a sort of 5,000 names off the main thread.

## Check again after every `await`

**Problem.** An `await` is a pause during which anything can happen, including a change of folder.

**Pattern.** Check before publishing the result:

```swift
let scannedFiles = await scan.scanFiles(url: url, onProgress: ...)
guard isActiveCatalogLoad(url), !Task.isCancelled else { return }
```

The two checks catch different things. `Task.isCancelled` is true when somebody cancelled this task. `isActiveCatalogLoad(url)` asks whether this folder is still the one on screen. Cancellation is only a request, so a task may be past its last cancellation check when the folder changes.

`@MainActor` does not help here. It makes sure two pieces of code don't run at the same time. It does not make sure they run in the order you expect.

## Generation counters

**Problem.** The user clicks *Name*, then *Size*. Both sorts are for the same folder, so comparing URLs cannot tell them apart.

**Pattern.** Give every request a number, and let only the latest publish:

```swift
catalog.sortGeneration &+= 1
let generation = catalog.sortGeneration
let sorted = await ...
guard catalog.sortGeneration == generation else { return }
```

| Time | Event | `sortGeneration` | Result |
| --- | --- | --- | --- |
| 0 ms | Sort by name starts, remembers 7 | 7 | |
| 40 ms | Sort by size starts, remembers 8 | 8 | |
| 90 ms | Size finishes: 8 == 8 | 8 | Published |
| 120 ms | Name finishes: 7 ≠ 8 | 8 | Dropped |

`&+=` wraps around on overflow instead of crashing. The same idea appears as `transitionGeneration`, `similarityCatalogGeneration`, `preloadGeneration` and `imageMutationRevision`, and as a `UUID` in `ThumbnailPresentationModel`.

## Revisions as cache keys

A counter can also say "this changed". `RatingsModel.revision` advances whenever the rating lookup changes, and `CatalogWorkspace.gridRevision` whenever the visible files change. A list that is expensive to build stores the revisions it was built from and is rebuilt only when one differs. That is cheaper and safer than comparing thousands of files, or remembering to clear a cache in every place that edits ratings.

## Bounded task groups

**Problem.** A folder has 3,000 files. Starting 3,000 tasks opens 3,000 files and fills memory.

**Pattern.** Start a fixed number and add one each time one finishes:

```swift
if pending >= maximumConcurrentReads {
    if let result = await group.next(), let pair = result {
        collected.append(pair)
    }
    pending -= 1
    ...
}
pending += 1
group.addTask { ... }
```

This sliding window keeps all workers busy without a pile of waiting work. The limits are in [RawImageLoadingConcurrency.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Model/RawImageLoadingConcurrency.swift), and [Concurrency]({{< relref "/docs/speed/concurrency.md" >}}) explains how they were chosen.

## Injected closures and protocols

**Problem.** How do you test what happens when saving fails, without filling a disk?

**Pattern.** A type takes its outside work as a parameter with a live default. `CullingModel` takes `saveHandler` and `loadHandler`, and `ScanFiles` takes a `RawImageLoading`:

```swift
let model = CullingModel(
    saveDelayNanoseconds: 0,
    saveHandler: { _ in throw CocoaError(.fileWriteOutOfSpace) },
)
```

Now a test can rate a photo, wait, and check that `hasUnsavedChanges` is still true. When you wonder how something is tested, look at its `init`.

## One object, one resource

**Problem.** Folder access must be stopped exactly once, on every path: success, error, cancel, quit.

**Pattern.** Tie the resource to an object's lifetime. `RawCullCatalogGrant` holds the access, and its `deinit` gives it back. A worker that still reads the folder keeps a reference, so access ends when the last user lets go. `CopyScopedAccess` does the same for a copy. [Security-Scoped URLs]({{< relref "/docs/basics/security.md" >}}) shows both.

## Coalesced progress

A scan reports thousands of steps, and the eye can use about ten a second. [CatalogProgressCoalescer.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Model/Handlers/CatalogProgressCoalescer.swift) stores every update but publishes at most one per 100 ms. The first and the last value are published at once, so the count never ends at 2,968 of 3,000.

## Why files are split with extensions

A large type is spread over files named `Type+Topic.swift`, for example `CatalogController+Loading.swift` and `CatalogController+Sharpness.swift`. Search for the type name, not the file name, to see all of it.

## Try it

1. Open [CatalogController+Loading.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Model/ViewModels/CatalogController+Loading.swift) and count the `isActiveCatalogLoad` checks in `handleSourceChange`. For each, name the `await` just before it.
2. Remove one in your head. Which wrong thing could the user see?

---

← Previous: [One Photograph's Journey]({{< relref "/docs/start/photo-journey.md" >}}) · Next: [App Launch and State Owners]({{< relref "/docs/basics/app-launch.md" >}}) →
