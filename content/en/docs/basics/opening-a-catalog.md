+++
title = "Opening a Catalog"
weight = 20
reviewed_commit = "de69823f0732a976e574f6198c9cd54f6dad11fb"
reviewed_version = "3.5.6"
reviewed_build = 499
reviewed_on = "2026-12-30"
review_scope = "Read in full against the source at 3.5.6 build 499 and rewritten as a learning chapter. Earlier reviews are in the review record."
+++

**You will learn** what happens between choosing a folder and seeing its photos, and why switching folders quickly is safe.

**Read these files in order:** [CatalogController+Loading.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Model/ViewModels/CatalogController+Loading.swift), [CatalogLifecycleCoordinator.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Model/ViewModels/CatalogLifecycleCoordinator.swift), [ScanFiles.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Actors/ScanFiles.swift).

## The problem

Opening a folder sounds like one step: list the files. In RawCull it is a *transition* between two folders, and the old one may still have a rating that is not saved, a scan that is not finished and a decoder that is reading a file. The code must save, stop, clean up and start, in that order, while the user is free to change their mind at every point.

```mermaid
sequenceDiagram
    participant V as RawCullMainView
    participant C as CatalogController
    participant L as CatalogLifecycleCoordinator
    participant S as ScanFiles
    V->>C: startCatalogLoad(for:)
    C->>L: startTransition
    L->>L: save ratings of the old folder
    L->>C: onReady: beginCatalogLoad
    C->>C: cancel old work, reset state, get folder access
    C->>L: startLoad
    L->>C: handleSourceChange(url:)
    C->>S: scanFiles(url:)
    S-->>C: FileItem values
    C->>C: sort, restore similarity data, show
    C->>C: restore ratings and scores
    C->>C: preload thumbnails
```

## 1. The trigger

`RawCullMainView` has a `.task(id: viewModel.catalog.selectedSource)`. SwiftUI restarts it when the selection changes, and it calls `startCatalogLoad(for:)`. The function returns at once if the folder is already open, or already waiting to be opened.

## 2. Save before leaving

`startTransition` first awaits `flushPersistence()`. Then it decides:

```swift
guard !Task.isCancelled, transitionGeneration == generation,
      isStillSelected() else { return }
if didFlush {
    onReady()
} else {
    onFailure()
}
```

- **Saved:** `onReady` begins the new load.
- **Not saved:** `onFailure` puts the selection back on the old folder. Nothing has been torn down yet, so the user is exactly where they were, with an alert.
- **The user has already chosen a third folder:** neither runs. The newer transition owns the screen.

The order is the point. If the old folder were cleaned up first, a failed save would leave no ratings to try again with.

## 3. Tear down, then set up

`beginCatalogLoad` runs without a single `await`, so nothing can happen in the middle of it:

1. Clear the selection.
2. `cancelCurrentCatalogLoad()` stops progress reports, the thumbnail preload, burst analysis and a Review in progress, and gives up the old folder's access.
3. Empty the working set, so no number on screen describes the wrong folder.
4. Get access to the new folder. If macOS refuses, `catalogLoadFailure` becomes `.folderAccess` and loading ends here.
5. `catalogLifecycle.startLoad` starts `handleSourceChange(url:)` in a background-priority task, which holds its own reference to the access.

## 4. Scan

`scanFiles(url:onProgress:)` turns file names into `FileItem` values:

- It lists one directory level and skips hidden files. That also skips the `._DSC0419.ARW` companions macOS writes on memory cards, which look like RAW files but hold no photo.
- It keeps the files that `RawFormatRegistry` knows.
- It reads size, date and metadata for several files at a time, at most `min(8, number of cores)`.
- It sorts by filename before it assigns anything that depends on order. Files finish reading in any order, and the result must not depend on which was fastest.
- It uses the focus points from the cameras' own metadata. Only when no file has one does it try `focuspoints.json` in the folder.

A cancelled scan returns an empty list. A folder that cannot be read also gives an empty list, but sets `directoryReadFailed`. That flag is how the screen can say "no access" instead of "no photos".

> `DiscoverFiles` is a separate, simpler helper that only lists RAW URLs. The thumbnail preload uses it, because it needs no metadata.

## 5. Show the photos

After the scan the files are sorted for display, and then two things are published at different times:

```swift
catalog.files = scannedFiles
...
guard await similarityFeature.hydrateCatalog(hydrationRequest),
      isActiveCatalogLoad(url), !Task.isCancelled
else { return }
catalog.catalogDisplayCandidates = sortedFiles
catalog.filteredFiles = applyFilters(to: catalog.catalogDisplayCandidates)
preselectFirstVisibleFileByName()
```

`catalog.files` is *everything in the folder*. It is set first because `hydrateCatalog`, which loads saved similarity data, needs to know which catalog it works for. `catalog.filteredFiles` is *what the user sees*: sorted, searched and filtered. Views read the second, so nothing appears until both are ready.

## 6. Restore saved work

The code now waits for the ratings file with `ensureLoaded()`. Then:

- `rebuildRatingCache()` builds the lookup from filename to rating.
- `loadPersistedScoringandSaliency()` restores a sharpness score only if the scoring settings, the file size and the modification date still match.
- `onCatalogRatingsReady` starts a background check for XMP sidecars.

The photos are already visible at this point. Ratings can appear a moment later, but the pictures don't wait for them.

## 7. Preload thumbnails

`prepareCatalogThumbnails` starts a `ScanAndCreateThumbnails` actor. A folder that was fully preloaded in this session is in `processedURLs` and is skipped. See [Thumbnails]({{< relref "/docs/basics/thumbnail.md" >}}).

## Worked example: changing your mind

You open *Saturday Shoot* with 2,000 files, and after one second click *Sunday Shoot*.

| Time | What happens | What protects us |
| --- | --- | --- |
| 0.0 s | Saturday's scan starts | |
| 1.0 s | You select Sunday. The transition saves ratings; there are none, so it is instant. | |
| 1.0 s | `cancelLoad()` cancels Saturday's task and clears `activeLoadURL` | |
| 1.0 s | Sunday's scan starts; `activeLoadURL` is Sunday | |
| 1.1 s | A Saturday file that was being read finishes. Its access is still valid, because the task holds a reference. | The grant |
| 1.1 s | Saturday's scan returns, and `handleSourceChange` continues after its `await` | |
| 1.1 s | `isActiveCatalogLoad(Saturday)` is false, so it returns | The check after `await` |
| 1.6 s | Sunday's photos appear | |

Without the check at 1.1 s, Saturday's (empty, because cancelled) list would replace Sunday's.

## What a `FileItem` is

Every later feature receives this value: URL, name, size, modification date, capture date with time-zone offset, camera settings, and the focus point in the upright image. It has no rating and no sharpness score. Those are looked up, because they change while the file stays the same.

## Rules to keep

- After every `await`, check `isActiveCatalogLoad(url)` and `Task.isCancelled`.
- Save the old folder before you touch its state.
- Never publish new files before the old folder's state is cleared.
- Keep the scan result independent of which file was read first.

## Try it

Find the two different reasons why `catalog.filteredFiles` can be empty after a load, and follow each to the message the user sees.

**Tests:** [CatalogLifecycleCoordinatorTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/CatalogLifecycleCoordinatorTests.swift), [CatalogConcurrencyTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/CatalogConcurrencyTests.swift), [ScanAdmissionTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/ScanAdmissionTests.swift) and [ScanFilesSortAndFormatTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/ScanFilesSortAndFormatTests.swift).

---

← Previous: [App Launch and State Owners]({{< relref "/docs/basics/app-launch.md" >}}) · Next: [Thumbnails and Scan Pipeline]({{< relref "/docs/basics/thumbnail.md" >}}) →
