+++
title = "Rating, Filtering and Saving"
weight = 50
reviewed_commit = "de69823f0732a976e574f6198c9cd54f6dad11fb"
reviewed_version = "3.5.6"
reviewed_build = 499
reviewed_on = "2026-12-30"
review_scope = "Read in full against the source at 3.5.6 build 499 and rewritten as a learning chapter. Earlier reviews are in the review record."
+++

**You will learn** how a key press becomes a rating, how the visible list follows it, and how the rating reaches the disk without being lost.

**Read these files in order:** [ThumbnailKeyNavigationModifier.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Views/ThumbnailComponents/ThumbnailKeyNavigationModifier.swift), [CullingController+Ratings.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Model/ViewModels/CullingController+Ratings.swift), [CullingModel.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Model/ViewModels/CullingModel.swift), [RatingsModel.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Model/ViewModels/RatingsModel.swift), [WriteSavedFilesJSON.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Model/JSON/WriteSavedFilesJSON.swift).

## What a rating is

One optional whole number per filename:

| Value | Meaning | Key |
| --- | --- | --- |
| none | Not decided | |
| `-1` | Rejected | `X` |
| `0` | Picked: a keeper without stars | `P` or `0` |
| `2` | Two stars | `1` or `2` |
| `3` | Three stars | `3` or `T` |
| `4`, `5` | Four or five stars | `4`, `5` |

`none` and `0` are different, and that is easy to get wrong. "I haven't looked at it" must never be copied as "I want to keep it". Rating 1 is no longer used, so the key `1` gives two stars.

These are the keys in the grid and the file list. Other screens differ; [Viewers]({{< relref "/docs/basics/viewer-architecture.md" >}}#the-same-letter-in-different-screens) has the full table.

## From key to screen

```mermaid
flowchart LR
    K["Key monitor"] --> CC["CullingController<br/>updateRatingAndAdvance"]
    CC --> CM["CullingModel<br/>updateRatings"]
    CM --> SAVE["scheduleSave"]
    CC --> R["rebuildRatingCache"]
    R --> F["applyFilters"]
    F --> UI["filteredFiles"]
```

`updateRatingAndAdvance` does four things, in this order:

1. **Find the next photo.** This must come first. If the list shows only *Rejected* and you give the current photo three stars, it leaves the list, and "the one after it" can no longer be found.
2. **Store the rating.** `CullingModel.updateRatings` updates the photo's record, or adds one.
3. **Refresh what is derived.** `refreshCullingDerivedState()` rebuilds the lookup, and filters the list again when a filter is active.
4. **Move the selection.** In a burst, the burst is also marked reviewed if it was still open.

**With several photos selected** all get the rating, the multi-selection is cleared, and the selection does not advance.

### Keys that belong to the burst list

When burst groups are on screen, `Return`, `Esc`, `B`, `K` and `U` are commands for the burst list. They are handled before the rating keys, and *swallowed even when the command can't run right now*. If an unavailable command fell through, it could be read as something else further down.

## A fast lookup

The saved data is a list of records. A grid with 3,000 cells that each searched 3,000 records would do nine million comparisons. `RatingsModel` therefore keeps a dictionary:

```swift
var ratingCache: [String: Int] = [:] {
    didSet { revision &+= 1 }
}
```

A view asks `rating(for: file)` and gets an answer at once. `revision` goes up with each rebuild. Lists that are expensive to build, such as the grouped burst list, use it to know when they are out of date.

## Filtering

`RatingFilter` has four cases. `applyFilters(to:)` applies the rating filter first, then the semantic search result or the similarity order. Opening another folder sets the filter back to `all`.

Two pairs of names look alike and mean different things:

| Name | Which photos |
| --- | --- |
| `RatingFilter.keepers` | Rating exactly `0`: picked, without stars |
| `keeperFileNames` | Rating `0` *or higher*: everything you want to keep. Used when copying. |
| `RatingFilter.stars(3)` | Exactly three stars |
| `taggedFileNames` | Two stars or more |

## Saving

The store is `savedfiles.json` in `Application Support/RawCull`. It holds one entry per folder. Shortened:

```json
{
  "catalog": "file:///Users/me/Pictures/Saturday%20Shoot/",
  "filerecords": [
    { "fileName": "DSC0418.ARW", "rating": -1 },
    { "fileName": "DSC0419.ARW", "rating": 3, "sharpnessScore": 0.82 }
  ],
  "burstWinnerOverrides": [],
  "burstReviewStates": []
}
```

### One write for many keys

Each change calls `scheduleSave()`, which cancels the previous timer and waits 350 ms.

| Time | Event | Timer |
| --- | --- | --- |
| 0 ms | `X` | Save planned for 350 |
| 200 ms | `X` | Moved to 550 |
| 400 ms | `3` | Moved to 750 |
| 750 ms | Quiet | **One write with all three ratings** |

The ratings are already on screen. Only the disk waits.

### A write that finishes late

Suppose a write for revision 10 is slow, and you rate another photo, revision 11, before it ends. When write 10 returns successfully, everything is *not* saved. `persist` checks:

```swift
if revision == persistenceRevision {
    hasUnsavedChanges = false
    persistenceError = nil
}
```

Because 10 ≠ 11, `hasUnsavedChanges` stays true, and quitting will save again.

### Never destroy the only copy

`WriteSavedFilesJSON` copies the current file to `savedfiles.backup.json`, then replaces the file *atomically*: the new content is written beside it and swapped in. After a power cut you have the old file or the new one, never half of one.

When nothing is left to store, both files are deleted, the backup first. If the second deletion fails, the active file is still there to retry with.

`flushPersistence()` saves at once. A folder change and quitting both wait for it.

## When the file can't be read

The dangerous case is not that reading fails. It is what happens next: an app that starts with an empty list and saves it has just deleted every rating. RawCull has a load state for this:

```mermaid
stateDiagram-v2
    [*] --> unloaded
    unloaded --> loading: ensureLoaded()
    loading --> ready: file read, or no file exists
    loading --> failed: file damaged
    failed --> ready: Retry, Restore Backup, or Archive and Reset
```

Changes are accepted only in `ready`. In `failed`, every rating is refused and the damaged file stays untouched. The alert offers:

- **Retry**, for a temporary problem;
- **Restore Backup**, when a readable backup with content exists. The latest changes may be missing.
- **Archive Damaged File and Reset**. The damaged file is renamed and the backup is copied, so both can still be examined.

A *missing* file is not an error. It is a new user.

## Rules to keep

- Change ratings through `CullingController`. A change directly in `CullingModel` leaves the lookup and the list behind.
- Keep `none` and `0` apart.
- Ratings are stored by filename. Code that acts on a saved result must refuse two photos with the same name, as [ReviewDecisionActions](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Model/ReviewDecisionActions.swift) does.
- Never write the store after a failed load.

## Try it

Write a test that rates a photo with a `saveHandler` that fails the first time and works the second. What should `hasUnsavedChanges` be after each? Compare with [CullingModelTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/CullingModelTests.swift).

**Tests:** [CullingModelTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/CullingModelTests.swift), [SavedFilesJSONTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/SavedFilesJSONTests.swift), [ReviewPersistenceTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/ReviewPersistenceTests.swift) and [ThumbnailKeyboardRoutingTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/ThumbnailKeyboardRoutingTests.swift).

---

← Previous: [Viewer Architecture and Keyboard Ownership]({{< relref "/docs/basics/viewer-architecture.md" >}}) · Next: [Copy, JPG Export and XMP]({{< relref "/docs/basics/copy-and-export.md" >}}) →
