---
aliases: ["/docs/filereadandwrite/"]
weight: 70
title: File Read and Write Reference
description: Files, folders, and persistent data touched by RawCull
mermaid: true
lastmod: 2026-12-19
reviewed_commit: "d899e03620a101804e97788cdf5141a64b5f1d4d"
reviewed_version: "3.5.5"
reviewed_build: 495
reviewed_on: "2026-12-23"
review_scope: "Checked against 3.5.5 build 495 at d899e036: build 495 changes, names, source links and package versions, and moved into the new structure; not re-read claim by claim. Before that: Checked against 3.5.4 build 492 at 09d7be69: what the soft-frame record holds. Before that: Checked against 3.5.4 build 491 at 074359db: AI comments and the next-step record. Before that: Checked against 3.5.4 build 487 at 55f630d6: recovery files, pruning and rsync cleanup. Before that: Checked against 3.5.4 build 486 at fff584d1: the soft-frame cache. Before that: Delta-verified against 3.5.4 build 485 at 61b8a2b9 (re-ranking after Re-score): nothing this page describes changed. Before that: Delta-verified against 3.5.4 build 484 at 562f4350 (optional outline sharpness): nothing this page describes changed. Before that: Checked against 3.5.4 build 483 at ea6a14db: review marks. Before that: Delta-verified against 3.5.4 build 482 at 02d117d4 (People Ranking for groups): nothing this page describes changed. Before that: Checked against 3.5.4 build 481 at aae5c498: hidden files skipped by discovery, settings snapshot waits for the load; the rest as reviewed at 2c0c483b."
---

# File Read and Write Reference

This page lists the main places RawCull reads and writes files. Use it before
changing sandbox access, cache locations, persistence, or export behavior.

## File Map

| File/folder                                        | Access                                   | Owner                                                                |
| -------------------------------------------------- | ---------------------------------------- | -------------------------------------------------------------------- |
| User-selected catalog folder                       | Read                                     | `CatalogController`, `ScanFiles`, `DiscoverFiles`, parser package     |
| RAW files (dedicated and generic registered extensions)                 | Read                                     | scan, thumbnails, focus parsing, zoom, export, diagnostics           |
| `focuspoints.json` beside catalog                  | Read optional                            | `ScanFiles` fallback                                                 |
| App Support `savedfiles.json` and backups          | Read/write/move                          | `CullingModel`, `ReadSavedFilesJSON`, `WriteSavedFilesJSON`          |
| App Support `settings.json`                        | Read/write                               | `SettingsViewModel`, `SettingsFileWriter`                            |
| App Support analysis artifacts and burst snapshots | Read/write/delete                        | `PerFileAnalysisArtifactStore`, `BurstAnalysisCache`                 |
| App Support AI models and licence acceptance       | Read/write                               | AI model download/resource and licence services                      |
| Thumbnail cache directory                          | Read/write/prune/delete                  | `DiskCacheManager`                                                   |
| Full-size JPEG preview cache                       | Read/write/prune                         | `FullSizeJPGDiskCache`, `ZoomPreviewHandler`                         |
| Subject-mask cache                                 | Created at launch                        | PhotoAIKit stores configured by `RawCullAIModelRuntime`. Review keeps its own masks, and no feature reads this cache at this revision. |
| Face evidence cache                                | Read/write/prune                         | `FaceEvidenceCache`, used by close-ups and People Ranking            |
| Soft-frame cache (build 486)                       | Read/write/prune                         | `SoftFrameCache`, used by `SoftFrameCheck`                           |
| App Support `AIComments/` (build 491)               | Read/write/delete                        | `AICommentStore`, used by `AIAssessmentNavigation`                   |
| `.xmp` sidecars beside RAW files (3.5.2)           | Read/write by text patch                 | `XMPExchangeController` through XMPSidecarKit; see [XMPSidecarKit]({{< relref "/docs/reference/packages/xmpsidecarkit.md" >}}#9-rawcull-integration) |
| App Support `xmp-exchange.json` and its lock file  | Read/write                               | XMPSidecarKit exchange state, separate from `savedfiles.json`        |
| Exported `.jpg` files in a chosen destination      | Write                                    | `ExtractAndSaveJPGs`, `SaveJPGImage`                                 |
| Temporary rsync include lists / process streams    | Write/delete/read                        | `ExecuteCopyFiles`, `ArgumentsSynchronize`, `PrepareOutputFromRsync` |
| Destination security-scoped bookmark               | Read/write UserDefaults                  | `OpencatalogView`, copy workflow                                     |
| AI selections and managed-model metadata           | Read/write UserDefaults and app metadata | `RawCullAISettingsModel`, model download service                     |

## Catalog Reads

The active catalog comes from the sidebar folder selection.
`CatalogController.startCatalogLoad(for:)` starts security-scoped access and then
runs the scan.

Catalog reads include:

- directory enumeration,
- URL resource values,
- EXIF metadata via ImageIO,
- MakerNote focus points via `RawParserKit`,
- embedded thumbnails/JPEGs,
- optional `focuspoints.json`.

`DiscoverFiles` uses `RawFormatRegistry.allExtensions` so it follows the parser
registry, and skips hidden files (such as AppleDouble `._` companions) as
`ScanFiles` does.

## App Support Files

Application Support is used for durable app-owned data:

```text
~/Library/Application Support/RawCull/
```

Important files:

| File                                  | Purpose                                                                              |
| ------------------------------------- | ------------------------------------------------------------------------------------ |
| `savedfiles.json`                     | Ratings, burst review marks, sharpness/saliency persistence, manual burst winner overrides, and since build 488 the next-step bar's copies and skipped steps (`nextStep`) |
| `savedfiles.backup.json`              | Atomic backup of the previous valid saved-file store before replacement              |
| `savedfiles-corrupt-<timestamp>.json` | User-approved archive of a store that failed decoding                                |
| `savedfiles-backup-<timestamp>.json`  | Copy of the backup, made before a reset (build 487)                                  |
| `settings-corrupt-<timestamp>.json`   | Copy of settings that could not be loaded, made before the next save (build 487)     |
| `settings.json`                       | Thumbnail, cache, scoring, and focus-mask settings                                   |
| `AnalysisArtifacts/Similarity/`       | Per-file, descriptor-valid Vision/CLIP similarity artifacts                          |
| `AnalysisArtifacts/CombinedReview/`   | Review runs, stage artifacts and retained inputs                                     |
| `BurstAnalysis/`                      | Derived catalog snapshots containing grouping, ranking, artifacts, and a copy of the review marks |
| `AIComments/`                         | AI comments from in-app burst assessments, one file per catalog (build 491)          |
| `Models/`                             | Installed AI model bundles grouped by model identity                                 |
| `ModelLicenceAcceptances.json`        | Recorded model-licence acceptance state; since build 487 a damaged file is renamed with `.damaged` and the licence is asked for again |
| `CopyLists/`                          | Operation-unique NUL-separated rsync include lists, removed during cleanup           |

`savedfiles.json` is written atomically after the old data is copied atomically
to `savedfiles.backup.json`. A decode failure is surfaced to the UI; rating
mutations are blocked until the user retries or explicitly archives the damaged
store. `settings.json`, per-file artifacts, and burst snapshots also use atomic
replacement. When a readable backup with records exists, the alert also offers
**Restore Backup** (build 487). Saving an empty culling store removes the backup first and then the
active file, so a failure in between leaves the active store available for retry.
Burst-analysis validity is checked against file metadata,
descriptors, artifact digest, and algorithm/signature versions before reuse.

## Cache Files

Generated caches live under the user cache directory for the RawCull app
identifier. They are performance data, not source-of-truth data.

| Cache                                | Purpose                                                                                                            |
| ------------------------------------ | ------------------------------------------------------------------------------------------------------------------ |
| Schema-specific thumbnail disk cache | Stores generated JPEG representations keyed by source fingerprint, purpose, requested size, and orientation policy |
| Full-size JPEG disk cache            | Stores larger embedded JPEG previews for zoom                                                                      |
| Subject-mask cache                   | Segmentation mask store kept ready by the model runtime                                                            |
| Face evidence, eye states            | Human face geometry, detail and eye state for close-ups and People Ranking, pruned after 30 days                  |
| Soft frames                          | Outline and head measurements per photo, which rank and label the checked bursts                                  |

Since build 487 thumbnail and full-size entries that have not been used for 30 days are
removed in the background, once per launch. See [Cache System]({{< relref "/docs/speed/cache.md" >}}#disk-caches).

Deleting these directories should only make RawCull slower until they are rebuilt.
The **Delete Cache** action in Settings is wider than that. It also clears burst
snapshots, AI comments and saved reviews in Application Support. Ratings and reviewed or
deferred marks are in `savedfiles.json` and survive.

## Exported JPEGs

`ExtractAndSaveJPGs` exports the current selection into a user-selected
destination catalog. It supports two modes:

| Mode           | Input path                                  | Output name                            |
| -------------- | ------------------------------------------- | -------------------------------------- |
| Embedded JPG   | `EmbeddedJPGExportLoader.jpegData(for:)` | Original basename plus `.jpg`          |
| Demosaiced RAW | `SonyRawFormat.createFullSizeJPEG`          | Original basename plus `_demosaic.jpg` |

The actor bounds parallel extraction, tracks progress and per-file failures, and
passes JPEG `Data` to `SaveJPGImage`; non-Sendable image objects do not cross
the save boundary. `SaveJPGImage` creates files without overwriting. If a name
already exists, it retries with ` (1)`, ` (2)`, and so on; the filesystem
enforces exclusivity for case-insensitive and simultaneous-export collisions.
`FileOperationsModel.startSelectedJPGExtraction` starts destination security-scoped
access before constructing the actor and stops it on the main actor after the
awaited result returns.

## rsync Copy Workflow

The copy workflow is separate from thumbnail/scoring export. It uses `rsync` to
copy selected RAW files based on rating/tag choices.

Main files:

| File                           | Role                                            |
| ------------------------------ | ----------------------------------------------- |
| [CopyFilesView.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Views/CopyFiles/CopyFilesView.swift)          | UI and execution lifecycle                      |
| [OpencatalogView.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Views/CopyFiles/OpencatalogView.swift)        | Destination picker and bookmark creation        |
| [ExecuteCopyFiles.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Model/ParametersRsync/ExecuteCopyFiles.swift)       | Process owner and progress/result state         |
| [ArgumentsSynchronize.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Model/ParametersRsync/ArgumentsSynchronize.swift)   | Builds rsync arguments                          |
| [PrepareOutputFromRsync.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Model/ParametersRsync/PrepareOutputFromRsync.swift) | Parses process output                           |
| [RemoteDataNumbers.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Model/ParametersRsync/RemoteDataNumbers.swift)      | Summarizes copied file counts and sizes         |

`ExecuteCopyFiles.startCopyFiles()` first derives the selected filenames from the
current `CatalogController`. Since 3.5.2 it then acquires the source scope, before
writing anything, because with **Copy XMP sidecars** on it must look in the source
folder: `XMPExchangeController.existingSidecarNames` returns the sidecars that exist
for the selected RAW files, and their names follow the RAW names in the same list,
so one rsync run copies both. It then creates an operation-unique file under
`Application Support/RawCull/CopyLists/`. Each UTF-8 filename is terminated by
NUL, and rsync receives `--from0` plus `--files-from=<path>`. This preserves
spaces and newlines without converting the list into command-line arguments.
[ExecuteCopyFiles.swift at build 478](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Model/ParametersRsync/ExecuteCopyFiles.swift)

The source is the currently selected catalog URL and the destination is restored
only from `destBookmark`; there is no arbitrary path fallback. Both successful
scope acquisitions remain owned by the `ExecuteCopyFiles` instance while
`/usr/bin/rsync` runs. A stale destination bookmark is refreshed while its
resolved grant is active. Process handlers stream progress and a typed
`CopyOutcome` (`success`, `failed`, or `cancelled`) back to main-actor state.

Startup returns a typed `CopyStartupFailure` for unavailable arguments, missing
model state, an empty selection, Application Support/include-list failures,
security-scope failures, and process-launch failures. All failure paths call the
same idempotent cleanup used by completion, cancellation, `close()`, and
deinitialization. Since build 487 `close()` only cancels a running rsync; cleanup waits until
the process has ended, because it may still be reading and writing. Arguments without the two
expected empty path slots are refused, so rsync never gets a path RawCull did not choose.
Cleanup finishes the progress stream, stops both acquired
scopes exactly once, removes only this operation's include-list file, and
releases process handlers.

### Missing files and errors

openrsync copies nothing listed after a missing name. Since build 495
[`CopySourceCheck`](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Model/ParametersRsync/CopyDataResult.swift) therefore splits the copy list
before the include file is written:

1. Names found in the source folder go to rsync. If none are left, startup fails with
   `CopyStartupFailure.sourceFilesMissing`.
2. Missing names are left out. When rsync ends, `outcome(after:)` turns the result into
   `.failed` with the missing names first, unless the run was cancelled. A run that left
   files out is never a success.

`CopyDataResult.diagnostics` holds the failure text apart from rsync's standard output, and the
details view shows it in its own **Errors** box. `PrepareOutputFromRsync.removingStatistics(_:)`
removes the `--stats` summary by finding the line that starts with `Number of files:`. Before build
495 the view dropped a fixed number of lines, which hid the errors of a short failed run.

## Security-Scoped Bookmarks

The copy workflow stores destination bookmark `Data` in `UserDefaults` after the
user picks a folder. Picker access is balanced immediately after bookmark
creation. At execution time, `ExecuteCopyFiles` starts a fresh scope for the
active catalog URL and resolves `destBookmark` with `.withSecurityScope` for the
operation-lifetime destination scope. Failure asks the user to reopen the
catalog or reselect the destination rather than attempting a plain-path fallback.

The catalog browsing flow is different: `CatalogLifecycleCoordinator` owns one active
security-scoped catalog URL and stops it during catalog transition or successful
application termination. Do not transfer that ownership implicitly to a child
actor.

See [Security-Scoped URLs]({{< relref "/docs/basics/security.md" >}}) for lifecycle details.

## Settings

`SettingsViewModel` stores its `SavedSettings` value as pretty-printed, sorted
JSON in `Application Support/RawCull/settings.json`, not in `UserDefaults`.
Settings affect:

- thumbnail sizes,
- cache size maximums,
- focus/scoring options,
- memory/cache defaults.

The main-actor model loads once through `ensureLoaded()`. Encoding happens on
the main actor from a consistent observable snapshot, and `SettingsFileWriter`
performs directory creation and atomic writing through an actor. Background
actors use `SettingsViewModel.shared.asyncgetsettings()` to obtain a Sendable
`SavedSettings` value. It first waits for the initial load, so a caller never
gets the defaults in place of the saved settings. Callers take this value
rather than reading observable properties across isolation boundaries.

AI model selection and copy bookmarks are separate preferences and may still use
`UserDefaults`; do not treat those as part of `settings.json` without an
explicit migration.

## Diagnostics Reads

Combined Review has durable diagnostic/evidence storage in
`Application Support/RawCull/AnalysisArtifacts/CombinedReview/`, owned by
`ReviewArtifactStore`. It stores run manifests, typed stage artifacts, optional
exact PNG inputs and opt-in rejected responses. `maximumInputBytes` defaults to
256,000,000 bytes for retained inputs; this is not a universal limit on every
artifact category. Run inspection is backed by `ReviewDiagnostics` and the
Review Record window. Retained inputs and rejected model text can contain
photographic content: follow the selected retention policy when sharing bundles.
OSLog and focused tests remain separate diagnostic channels.

## What To Check When Changing This Area

- Writes outside the app container need active security-scoped access.
- App-owned durable data belongs in Application Support, not Caches.
- Rebuildable performance data belongs in Caches, not Application Support.
- Keep `savedfiles.json` backup/corruption recovery semantics when changing
  culling persistence.
- Keep `settings.json` separate from bookmarks and AI-selection preferences
  unless a migration is designed.
- If a cache stores derived algorithm output, include enough version/signature
  metadata to reject stale data.
- Keep process-output parsing separate from process lifecycle management.
- Keep rsync include lists operation-unique and remove them on success, failure,
  cancellation, and deinitialization.
- Balance every successful security-scope start exactly once at the layer that
  owns its lifetime.

## Persistence initialization and recovery

The live `CullingModel` begins `.unloaded`. `ensureLoaded()` coalesces concurrent
callers onto one load task; mutation is admitted only in `.ready` with no load
failure. A missing store means a valid empty start, while a decoding/read failure
preserves the original and enters `.failed`. `flushPersistence()` also ensures
initialization, so switching catalog cannot overwrite an unread store with an
empty snapshot.

`retryCullingPersistence()` retries a failed load or pending save. After a load
recovery, `restoreCullingPresentation()` rebuilds rating lookups, valid scores,
filters and selection. Archive/reset also refreshes the UI when the subsequent
write fails, because the in-memory store has already changed. Failed saves remain
dirty. Rating edits refresh `dateTagged`, including edits of existing records.
Since build 487 a failed load also checks the backup (`hasRestorableBackup`).
`archiveCorruptStoreAndRestoreBackup()` archives the damaged store and continues with the backup,
which may lack the latest changes. A reset first copies the backup, because saving the
empty store deletes it.
See [CullingModel.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Model/ViewModels/CullingModel.swift), [CullingController+Ratings.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Model/ViewModels/CullingController+Ratings.swift) and
[RawCullTests/ReviewPersistenceTests.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCullTests/ReviewPersistenceTests.swift).

`loadPersistedScoringandSaliency()` builds a filename lookup once, validates
signature/size/modification date, and publishes score dictionaries in a batch.
It keeps the first legacy duplicate and accepts AF scores only with a valid AF
point and a finite positive score. This avoids repeated normalization after each
restored item. See [CatalogController+Sharpness.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Model/ViewModels/CatalogController+Sharpness.swift).

Settings failures are represented separately by `SettingsPersistenceFailure`
with `.load` or `.save`. `SettingsView` exposes the failure and retry/dismiss
controls; a missing settings file uses defaults without reporting corruption.
Since build 487 the first save after a failed load copies the unreadable file before replacing it.
See [RawCullTests/SettingsPersistenceTests.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCullTests/SettingsPersistenceTests.swift).

## Embedded export is independent of display preview

`EmbeddedJPGExportLoader` reads camera JPEG ranges from ARW, NEF or DNG parser
locations. It validates candidate data as JPEG and returns the original bytes
when standalone orientation is present or the RAW orientation is upright.
Otherwise it normalizes orientation and encodes a standalone JPEG. It does not
export a same-basename sidecar or a lossy display-cache entry. No usable embedded
JPEG is a per-file export failure. The Sony demosaic mode remains a separate
path. [RawCullTests/RawImageLoadingIntegrationTests.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCullTests/RawImageLoadingIntegrationTests.swift) protects this boundary.

## Saved Files and cache deletion in Settings

The old Saved Files menu/sheet presentation has been removed from
`RawCullMainView`. [RawCullApp.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Main/RawCullApp.swift) passes the stable
view model into Settings; [CacheSettingsTab.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Views/Settings/CacheSettingsTab.swift)
shows Saved Files separately from the cache total.

`WriteSavedFilesJSON.diskUsage()` runs through the shared writer actor and sums
the current `savedfiles.json` and `savedfiles.backup.json` sizes. It does not
count corrupt archives or every file in Application Support. The confirmed
Delete Saved Files action calls `clearAllCullingState()`, awaits
`flushPersistence()` and refreshes the size. Persistence errors retain their
existing failure/dirty-state contract; a refreshed byte count is not proof of
a successful write. This operation resets culling records, not source photos.
A burst snapshot that still exists can restore its copy of the review marks.

Delete Cache is a different confirmed operation: it removes saved Combined
Reviews before clearing thumbnail, full-size, similarity and burst caches, and since
build 491 also AI comments, soft frames, faces, eye states and subject masks.
The confirmation includes report history, masks and retained inputs. The button
is disabled while the Combined lease is held or an analysis runs. If review deletion throws, the
later purge steps are not executed and the error is surfaced. Before the burst
cache is cleared, `CullingModel.importBurstReviewStates(from:)` saves marks that
exist only there; if that fails, the burst cache is kept and the error is shown. See
[Cache System]({{< relref "/docs/speed/cache.md" >}}) for the category boundary.

Temporary exposure inspection writes neither a RAW editing sidecar nor an
exported JPEG. Generic RAW browsing does not extend embedded-byte export beyond
the loader's ARW/NEF/DNG cases. See
[RAW Formats and Exposure Inspection]({{< relref "/docs/analysis/raw-inspection.md" >}}).

## Shared review-state serialization

[BurstReviewStateMapping.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Intelligence/BurstAnalysis/BurstReviewStateMapping.swift)
implements snapshot/restore rules for cached analysis and live review. It derives
membership signatures, omits `.none`, filters missing file references and
restores compatible decisions onto current group IDs. Groups without a valid
signature cannot restore state. The stored schema is unchanged.

`BurstReviewSessionModel` owns live decisions. Since build 483 the burst workflow
saves them through `CullingModel` with the ratings; the snapshot keeps a copy. Thumbnail preload now also owns its saves
through completion: each worker awaits saving before returning its slot. The
interactive save path is unchanged.

## October 31 integration

Normal ZoomView fit requests reuse an existing developed JPEG before rendering a bounded RAW preview. New direct fit pixels and adjusted exposure inspection do not write that persistent cache. Normal native development, loupe, burst and exports retain their established JPEG paths. See [RAW viewing policy]({{< relref "/docs/analysis/raw-inspection.md" >}}).

## Close-up regions are a separate preference store

`BurstCloseUpRegionStore` in
[BurstCloseUpsView.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Views/ComparisonGridView/BurstCloseUpsView.swift)
encodes `CloseUpRegionRecord` as JSON `Data` in UserDefaults. Keys begin with
`PhotoEvidenceKit.ManualRegion.v1.` followed by a SHA-256 hash of the standardized
source URL string. The record stores schema version, source URL/revision and
normalized region; it does not store crop images, viewport pan/zoom, ratings or
manual winners. Loading rejects a replaced source revision; moving a file changes
its URL identity.

The key namespace is separate from `savedfiles.json`, burst-cache snapshots and
Combined Review stores. Existing Delete Saved Files and Delete Cache paths do not
explicitly clear these keys. Do not promise that either action resets manual
regions. A preview-sidecar change updates render identity without invalidating a
manual region still bound to the unchanged RAW file.

The host supplies synchronous main-actor storage methods. Package save failures
remain pending for retry and surface in the panel; successful rendering does not
establish that a region was saved. See the
[PhotoEvidenceKit guide]({{< relref "/docs/reference/packages/photoevidencekit.md" >}}).

## Burst assessment storage

The in-app **AI comments** check publishes its results to AI Assessments, where they show alongside saved MCP assessments. Since build 491 ([bd03c7ea](https://github.com/rsyncOSX/RawCull/commit/bd03c7eab6796d86287c72204c5127fdf6700ba3)) [AICommentStore](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Intelligence/Persistence/AICommentStore.swift) also saves them, one JSON file per catalog in `Application Support/RawCull/AIComments`, named by a SHA-256 hash of the catalog path:

- `AIAssessmentNavigation.openCatalog(_:)` loads the open catalog's comments and drops the previous catalog's from memory.
- Every finished burst is saved at once, atomically. Saves and loads wait for each other, and quitting waits for the last save (`finishSaving()`).
- A new run deletes the open catalog's comments first and leaves other catalogs alone. **Delete Cache** deletes them for every catalog.
- A burst finished after another catalog was opened is added to its own catalog's file.
- A file that cannot be read, or has another schema version, gives an empty list.

They live in Application Support and not in Caches, because the system may empty Caches and Qwen needs minutes to write them again. MCP assessments still use the shared job store and its retention rules. Protected by [AICommentStoreTests](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCullTests/AICommentStoreTests.swift).

---

← Previous: [Copy, JPG Export and XMP]({{< relref "/docs/basics/copy-and-export.md" >}}) · Next: [Security-Scoped URLs]({{< relref "/docs/basics/security.md" >}}) →
