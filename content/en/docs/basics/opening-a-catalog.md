+++
title = "Opening a Catalog"
weight = 20
reviewed_commit = "d899e03620a101804e97788cdf5141a64b5f1d4d"
reviewed_version = "3.5.5"
reviewed_build = 495
reviewed_on = "2026-12-23"
+++

**You will learn** what happens between choosing a folder and seeing its photos, and why switching
folders quickly is safe.

**Read these files in order:**
[CatalogController+Loading.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Model/ViewModels/CatalogController+Loading.swift),
[CatalogLifecycleCoordinator.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Model/ViewModels/CatalogLifecycleCoordinator.swift),
[ScanFiles.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Actors/ScanFiles.swift).

```mermaid
sequenceDiagram
    participant V as RawCullMainView
    participant C as CatalogController
    participant L as Lifecycle
    participant S as ScanFiles
    V->>C: startCatalogLoad(for:)
    C->>L: startTransition
    L->>C: flush ratings, then onReady
    C->>C: cancel old work, reset state, get folder access
    C->>L: startLoad
    C->>S: scanFiles(url:)
    S-->>C: FileItem list and focus points
    C->>C: sort, hydrate similarity, publish
    C->>C: restore ratings and scores
    C->>C: preload thumbnails
```

## 1. The trigger

`RawCullMainView` runs `.task(id: viewModel.catalog.selectedSource)`, so a new selection calls
`startCatalogLoad(for:)`. The function returns at once if that folder is already loaded or already
queued.

## 2. Save before leaving

`startTransition` first calls `flushPersistence()`. If the ratings of the old folder cannot be saved,
the selection goes back to the old folder and nothing is torn down. A newer selection cancels this
transition by advancing `transitionGeneration`.

## 3. Tear down, then set up

`beginCatalogLoad` does this in order:

1. Clear the selection.
2. `cancelCurrentCatalogLoad()`: stop progress, the preload, hydration, burst analysis and any Review
   lease, and release the old folder grant.
3. Empty the working set, so no count describes the wrong folder.
4. Get security-scoped access. Failure sets `catalogLoadFailure = .folderAccess`.
5. `catalogLifecycle.startLoad` runs `handleSourceChange(url:)` in a background-priority task that
   holds its own reference to the grant.

## 4. Scan

`handleSourceChange` resets sharpness, similarity and rating filter, then calls `ScanFiles`.

`scanFiles(url:onProgress:)`:

- lists one directory level and skips hidden files;
- keeps files that `RawFormatRegistry` recognizes;
- reads size, date and `fileMetadata(for:)` in a task group with at most
  `maximumConcurrentReads` files in progress;
- sorts the results by filename, so index-based photo IDs are the same on every scan;
- uses the AF points from the camera metadata, or `focuspoints.json` in the folder when none were found.

A cancelled scan returns an empty list. A failed directory read sets `directoryReadFailed`, which
later tells "no access" apart from "no photos".

`DiscoverFiles` is a separate helper that only lists RAW URLs, optionally with subfolders. It is used
by work that does not need metadata, such as the thumbnail preload.

## 5. Publish

The files are sorted and `similarityFeature.hydrateCatalog` loads any saved similarity artifacts.
Then `catalog.files` and `catalog.filteredFiles` are set and the first file by name is selected.
`scanning` becomes false, and the photos are on screen.

## 6. Restore saved work

After `ensureLoaded()`, `rebuildRatingCache()` and `loadPersistedScoringandSaliency()` match saved
records to the files. `onCatalogRatingsReady` starts the XMP import check.

## 7. Preload thumbnails

`prepareCatalogThumbnails` creates a `ScanAndCreateThumbnails` actor for the preview size in
Settings. A folder in `processedURLs` is not preloaded again. See
[Thumbnails]({{< relref "/docs/basics/thumbnail.md" >}}).

## The `FileItem`

Every later feature works on this value. It carries the URL, name, size, modification date, capture
date and time-zone offset, EXIF values and the normalized AF point. It does not carry the rating or
the sharpness score; those are looked up, because they change.

## Rules to keep

- After each `await`, check `isActiveCatalogLoad(url)` and `Task.isCancelled`.
- Do not publish files before the old folder's state is cleared.
- Keep the scan order deterministic.

**Tests:** `RawCullViewModelCatalogTests` and `ScanFilesDecodeTests` in
[RawCullTests](https://github.com/rsyncOSX/RawCull/tree/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCullTests).

---

← Previous: [App Launch and State Owners]({{< relref "/docs/basics/app-launch.md" >}}) · Next: [Thumbnails and Scan Pipeline]({{< relref "/docs/basics/thumbnail.md" >}}) →
