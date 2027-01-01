---
aliases: ["/docs/filereadandwrite/"]
weight: 70
title: File Read and Write Reference
description: Files, folders, and persistent data touched by RawCull
mermaid: true
lastmod: 2026-12-30
reviewed_commit: "de69823f0732a976e574f6198c9cd54f6dad11fb"
reviewed_version: "3.5.6"
reviewed_build: 499
reviewed_on: "2026-12-30"
review_scope: "Read in full against the source at 3.5.6 build 499 and rewritten as a learning chapter. Earlier reviews are in the review record."
---

**You will learn** which files RawCull reads and writes, why each one is where it is, and what is lost if you delete it. Use this page as a reference when you change saving, caching or export.

## Three questions for every file

1. **Can it be made again?** If yes, it is a *cache* and belongs in Caches, where macOS may delete it. If no, or only after hours of work, it belongs in Application Support.
2. **Whose folder is it in?** RawCull's own container needs no permission. Your folders need an active [security-scoped grant]({{< relref "/docs/basics/security.md" >}}).
3. **What if the app stops halfway?** Data that matters is written *atomically*: the new version is written completely and then swapped in.

**Example.** A thumbnail can be made again in milliseconds: Caches. An AI comment can also be made again, but takes minutes of model time: Application Support. A rating can never be made again: Application Support, with a backup.

## In your folders

| File | RawCull | Owner |
| --- | --- | --- |
| RAW files | Reads, never changes | `ScanFiles`, thumbnails, zoom, analysis, export |
| `DSC0419.jpg` beside the RAW | Reads, as a full-size preview | `FullSizePreviewLoader` |
| `focuspoints.json` | Reads, when the RAW files have no focus points | `ScanFiles` |
| `DSC0419.xmp` | Reads; writes the rating when you ask | `XMPExchangeController` |
| Exported `.jpg` in a folder you choose | Writes, never overwrites | `ExtractAndSaveJPGs`, `SaveJPGImage` |
| Copied files at the destination | rsync writes | `ExecuteCopyFiles` |

## In Application Support

The folder is `~/Library/Application Support/RawCull/`. For a sandboxed app this is inside the container, `~/Library/Containers/no.blogspot.RawCull/Data/`.

| File or folder | Content | If you delete it |
| --- | --- | --- |
| `savedfiles.json` | Ratings, sharpness scores, burst marks and chosen winners, next-step choices | **Your decisions are gone** |
| `savedfiles.backup.json` | The version before the last write | No way back after damage |
| `savedfiles-corrupt-<time>.json` | A damaged store, kept when you reset or restore | Nothing the app uses |
| `savedfiles-backup-<time>.json` | The backup, copied before a reset | Nothing the app uses |
| `settings.json` | Settings for thumbnails, caches and scoring | Defaults return |
| `settings-corrupt-<time>.json` | Settings that could not be read | Nothing the app uses |
| `xmp-exchange.json` | The last exchanged ratings | Conflicts can't be told from first exchanges |
| `AnalysisArtifacts/Similarity/` | Image embeddings, one file per photo | Indexing runs again |
| `AnalysisArtifacts/CombinedReview/` | Reviews: results, masks and input images | Review history is gone |
| `BurstAnalysis/` | Groups and rankings per folder | Burst analysis runs again |
| `AIComments/` | AI comments, one file per folder | They must be generated again |
| `Models/` | Downloaded AI models | They must be downloaded again |
| `ModelLicenceAcceptances.json` | Accepted licenses | You are asked again |
| `CopyLists/` | File lists for a running copy | Nothing, when no copy runs |

## In Caches

| Cache | Content |
| --- | --- |
| Thumbnails | JPEG previews, by source, size and orientation |
| Full-size JPG | Large previews and developed RAW, for zoom |
| Faces and eye states | Face positions, detail and eyes, for close-ups and People Ranking |
| Soft frames | Sharpness of the subject outline and head per photo |
| Subject masks | Prepared by the model runtime; Review keeps its own masks |

Deleting any of these only costs time. Entries not used for 30 days are removed in the background. See [Cache system]({{< relref "/docs/speed/cache.md" >}}#disk-caches).

## In UserDefaults

| Value | Why not in `settings.json`? |
| --- | --- |
| Destination bookmark (`destBookmark`) | It is permission data from macOS, not a setting |
| AI model selection, MCP authorization | Separate features with their own lifetime |
| Close-up regions (`PhotoEvidenceKit.ManualRegion.v1.…`) | Small view preferences, one per photo |

A close-up region is stored with the file's size, date and file number. If the file is replaced, the region is ignored: a crop chosen for one picture means nothing on another.

## The ratings file

[Rating, filtering and saving]({{< relref "/docs/basics/rating-and-saving.md" >}}) follows a rating to disk and explains the backup and the recovery alert. Two details belong here:

- `ensureLoaded()` lets many callers share one read. The first starts it and the rest wait for it.
- `loadPersistedScoringandSaliency()` restores a sharpness score only when the scoring settings, file size and date still match. An old number under a new setting would be compared with new numbers, and give a wrong order without any error.

## The settings file

`SettingsViewModel` writes readable, sorted JSON. The main actor makes a complete copy of the settings, and the `SettingsFileWriter` actor writes it.

Background code asks for settings with `asyncgetsettings()`, which first waits for the file to be read. Without that wait, a fast thumbnail request at launch would use the default size, and fill the cache with pictures of the wrong size.

If the file can't be read, RawCull starts with defaults, tells you, and copies the unreadable file before the next save replaces it.

## rsync copy workflow

[Copy, JPG export and XMP]({{< relref "/docs/basics/copy-and-export.md" >}}) explains the steps. This section is the reference for failures and cleanup.

| Part | Role |
| --- | --- |
| [OpencatalogView.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Views/CopyFiles/OpencatalogView.swift) | Destination picker; saves the bookmark |
| [ArgumentsSynchronize.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Model/ParametersRsync/ArgumentsSynchronize.swift) | Base arguments, without paths |
| [ExecuteCopyFiles.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Model/ParametersRsync/ExecuteCopyFiles.swift) | Owns the process, folder access and list file |
| [PrepareOutputFromRsync.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Model/ParametersRsync/PrepareOutputFromRsync.swift) | Cleans the output for display |
| [RemoteDataNumbers.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Model/ParametersRsync/RemoteDataNumbers.swift) | File counts and sizes |

**Failures before rsync starts** are values of `CopyStartupFailure`:

| Failure | Meaning |
| --- | --- |
| `noMatchingFiles` | No photo has the chosen rating |
| `sourceFilesMissing` | None of the chosen files exist any more |
| `sourceAccessFailed` | Open the catalog again |
| `destinationAccessFailed` | Choose the destination again. RawCull never falls back to a plain path. |
| `includeFileWriteFailed`, `applicationSupportDirectoryUnavailable` | The list could not be written |
| `rsyncArgumentsUnavailable`, `processLaunchFailed` | rsync could not be prepared or started |

**Cleanup** is one function, used after success, failure, cancel, close and `deinit`. `didCleanUp` makes it safe to call twice. It ends the progress stream, gives back both folder grants, and deletes this copy's list file.

**Errors stay visible.** `CopyDataResult.diagnostics` holds the failure text separately from rsync's normal output. The statistics at the end of the output are removed by finding the line `Number of files:`, not by cutting a fixed number of lines. A short failed run has fewer lines, and a fixed cut would remove the error message.

## Two delete buttons in Settings

| | **Delete Saved Files** | **Delete Cache** |
| --- | --- | --- |
| Ratings, sharpness scores, burst marks | Deleted | Kept |
| Thumbnails, previews, faces, soft frames, masks | Kept | Deleted |
| Similarity data and burst groups | Kept | Deleted |
| AI comments and saved Reviews | Kept | Deleted |
| Photos, settings and AI models | Kept | Kept |

"Cache" is wider here than the Caches folder. The dialog lists everything, because Reviews and comments take a long time to make again.

**Order matters when deleting.** Reviews go first; if that fails, nothing else is touched. Older versions kept burst marks only in the burst cache, so before that cache is cleared, `importBurstReviewStates(from:)` moves such marks to the ratings file. If they can't be saved, the burst cache is kept. The button is disabled while an analysis runs, since the analysis would write its result back afterwards.

## AI comments

[AICommentStore.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Intelligence/Persistence/AICommentStore.swift) writes one JSON file per folder, named by a SHA-256 hash of the folder's path.

- Each finished burst is saved at once, so a stopped run keeps what it had.
- A burst that finishes after you opened another folder is added to *its own* folder's file.
- A new run deletes only the open folder's comments.
- An unreadable file counts as an empty list. Quitting waits for the last save.

Assessments that come from MCP use a separate shared store. See [Jobs and shared files]({{< relref "/docs/mcp/jobs.md" >}}).

## Rules to keep

- Put a new file in the right place by answering the three questions first.
- Store enough with a cached result to recognize when it is outdated: source size and date, settings and version.
- Give back every folder grant exactly once, in the code that asked for it.
- When you add a cache, add it to **Delete Cache** and to its dialog text.

## Try it

You add a cache of color histograms per photo. Answer the three questions, choose the key, and list the places that must know about it.

**Tests:** [SavedFilesJSONTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/SavedFilesJSONTests.swift), [ReviewPersistenceTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/ReviewPersistenceTests.swift), [SettingsPersistenceTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/SettingsPersistenceTests.swift), [AICommentStoreTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/AICommentStoreTests.swift) and [RawImageLoadingIntegrationTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/RawImageLoadingIntegrationTests.swift).

---

← Previous: [Copy, JPG Export and XMP]({{< relref "/docs/basics/copy-and-export.md" >}}) · Next: [Security-Scoped URLs]({{< relref "/docs/basics/security.md" >}}) →
