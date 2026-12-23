+++
title = "Rating, Filtering and Saving"
weight = 50
reviewed_commit = "d899e03620a101804e97788cdf5141a64b5f1d4d"
reviewed_version = "3.5.5"
reviewed_build = 495
reviewed_on = "2026-12-23"
+++

**You will learn** how a key press becomes a rating, how the filter follows it, and how the rating
reaches disk without being lost.

**Read these files in order:**
[ThumbnailKeyNavigationModifier.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Views/ThumbnailComponents/ThumbnailKeyNavigationModifier.swift),
[CullingController+Ratings.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Model/ViewModels/CullingController+Ratings.swift),
[CullingModel.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Model/ViewModels/CullingModel.swift),
[RatingsModel.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Model/ViewModels/RatingsModel.swift),
[WriteSavedFilesJSON.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Model/JSON/WriteSavedFilesJSON.swift).

## What a rating is

One optional integer per filename:

| Value | Meaning |
| --- | --- |
| none | Not decided |
| `-1` | Rejected |
| `0` | Picked (keeper, no stars) |
| `2` to `5` | Stars. Two or more also counts as *tagged*. |

Rating 1 is not used.

## Keys in the grid and file list

| Key | Rating |
| --- | --- |
| `X` | `-1` |
| `P` or `0` | `0` |
| `1` or `2` | `2` |
| `3`, `4`, `5` | the same number |
| `T` | `3` |
| `Z` | Not a rating: opens the zoom at 100 % on the AF point |

With one photo selected, the selection advances to the next. With several selected, all get the
rating and the multi-selection is cleared. When burst groups are shown, `Return`, `Escape`, `B`, `K`
and `U` belong to the burst list and are handled before the rating keys. The other screens have their
own key handlers; see [Viewers]({{< relref "/docs/basics/viewer-architecture.md" >}}).

## From key to screen

```mermaid
flowchart LR
    K["Key monitor"] --> CC["CullingController<br/>updateRatingAndAdvance"]
    CC --> CM["CullingModel.updateRatings"]
    CM --> SAVE["scheduleSave"]
    CC --> R["rebuildRatingCache"]
    R --> F["applyFilters"]
    F --> UI["filteredFiles"]
```

1. `updateRatingAndAdvance` finds the next file **before** changing the rating, because a filter may
   remove the current one.
2. `CullingModel.updateRatings` updates or appends a `FileRecord` under the folder's `SavedFiles`.
3. `refreshCullingDerivedState()` rebuilds `ratingCache`, and re-applies the filter when one is active.
4. In the burst screen, the burst is marked reviewed if it was still open. Single Images is not one
   burst, so rating there marks nothing.

`RatingsModel.ratingCache` is a dictionary from filename to rating, so a view does not search the
record list. Its `revision` advances on each change, and cached grid and zoom projections use that
number in their keys.

## Filtering

`RatingFilter` is `all`, `rejected`, `keepers` or `stars(n)`. `applyFilters(to:)` applies it to the
sorted files, then semantic-search results or similarity order. The filter is reset when another
folder opens.

Two name lists look similar and differ:

- `keeperFileNames`: rated `0` or higher.
- `taggedFileNames`: rated `2` or higher.

## Saving

The store is `~/Library/Application Support/RawCull/savedfiles.json`, inside the app's sandbox
container. It holds one `SavedFiles` per folder: file records, burst winner overrides, burst review
states and next-step choices.

- Each change calls `scheduleSave()`, which cancels the previous timer and waits 350 ms. A burst of
  key presses becomes one write.
- `WriteSavedFilesJSON` copies the current file to a backup, then writes atomically.
- When nothing is left to store, both files are removed.
- `persistenceRevision` prevents an older write from clearing `hasUnsavedChanges`.
- `flushPersistence()` writes at once. It runs before a folder switch and before quit.

## When the file is damaged

A read failure sets `loadState = .failed` and **blocks all changes**, so the damaged file is not
overwritten. The alert offers **Retry**, **Restore Backup** when a readable backup exists, and
**Archive Damaged File and Reset**.

## Rules to keep

- Change ratings through `CullingController`, so caches and projections follow.
- Ratings are keyed by filename. Code that acts on a saved result must refuse duplicate names, as
  [ReviewDecisionActions](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Model/ReviewDecisionActions.swift) does.
- Never write the store when loading failed.

**Tests:** `CullingModelTests`, `SavedFilesPersistenceRecoveryTests` and
`ThumbnailKeyboardRoutingTests` in
[RawCullTests](https://github.com/rsyncOSX/RawCull/tree/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCullTests).

---

← Previous: [Viewer Architecture and Keyboard Ownership]({{< relref "/docs/basics/viewer-architecture.md" >}}) · Next: [Copy, JPG Export and XMP]({{< relref "/docs/basics/copy-and-export.md" >}}) →
