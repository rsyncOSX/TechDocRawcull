+++
title = "Swift and SwiftUI Patterns in RawCull"
linkTitle = "Swift Patterns"
weight = 20
reviewed_commit = "d899e03620a101804e97788cdf5141a64b5f1d4d"
reviewed_version = "3.5.5"
reviewed_build = 495
reviewed_on = "2026-12-23"
+++

RawCull repeats a small number of patterns. Learn them here and most files become easier to read.

## Observable state and the environment

State that a view shows lives in an `@Observable @MainActor` class. The app injects each one into the
environment, and a view reads only the ones it needs:

```swift
@Environment(CatalogWorkspace.self) private var catalog
@Environment(RatingsModel.self) private var ratings
```

`workspaceEnvironment(_:)` in [RawCullApp](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Main/RawCullApp.swift)
lists everything that is injected. Controllers mark their collaborators `@ObservationIgnored`,
because a reference that never changes does not need to redraw a view.

## Actors and `@concurrent`

- An **actor** owns mutable state that background tasks share, such as a cache or a list of
  requests in flight.
- `@MainActor` owns everything that drives the screen.
- `@concurrent` on a `nonisolated` function moves heavy, stateless work off the calling actor.

```swift
@concurrent
nonisolated static func sortFiles(_ files: [FileItem], by sortOrder: FileItemSortDescriptor,
                                  searchText: String) async -> [FileItem]
```

## Check again after every `await`

While a function waits, the user can change the folder. RawCull therefore checks before it writes:

```swift
let scannedFiles = await scan.scanFiles(url: url, onProgress: ...)
guard isActiveCatalogLoad(url), !Task.isCancelled else { return }
```

`Task.isCancelled` catches a cancelled task. `isActiveCatalogLoad(url)` catches a task that is still
running for a folder that is no longer selected. Both are needed.

## Generation counters

When a URL is not enough to tell two requests apart, a counter is advanced for each new request:

```swift
catalog.sortGeneration &+= 1
let generation = catalog.sortGeneration
let sorted = await ...
guard catalog.sortGeneration == generation else { return }
```

`&+=` wraps on overflow instead of trapping. The same idea appears as `transitionGeneration`,
`similarityCatalogGeneration` and `imageMutationRevision`.

## Injected closures and protocols

Types that touch disk or models take that work as a parameter with a live default. `CullingModel`
takes `saveHandler` and `loadHandler`, and `ScanFiles` takes a `RawImageLoading`. Tests pass fakes.
When you wonder how something is tested, look at its `init`.

## Coalesced progress

A scan reports thousands of steps.
[CatalogProgressCoalescer](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Model/Handlers/CatalogProgressCoalescer.swift)
limits how often the screen is told about them, and publishes the last value at once.

## Why source files are split with extensions

A large type is spread over files named `Type+Topic.swift`, for example
`CatalogController+Loading.swift` and `CatalogController+Sharpness.swift`. Search for the type name,
not the file name, to see all of it.

---

← Previous: [One Photograph's Journey]({{< relref "/docs/start/photo-journey.md" >}}) · Next: [App Launch and State Owners]({{< relref "/docs/basics/app-launch.md" >}}) →
