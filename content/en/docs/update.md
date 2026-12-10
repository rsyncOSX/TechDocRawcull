---
title: Documentation Review Record
description: Build 472 source review, the 3.5.2 and 3.5.3 incremental reviews, per-page dispositions, and the documentation baseline.
weight: 95
lastmod: 2026-12-10
reviewed_commit: "108c4fa5d851c39b1f123cb9ed4e4058b860aec3"
reviewed_version: "3.5.3"
reviewed_build: 478
reviewed_on: "2026-12-10"
review_scope: "Recorded the 3.5.3 (builds 477 and 478) and 3.5.2 incremental reviews; the build 472 record below is unchanged."
---

# Documentation Review Record

## 3.5.3 build 478 follow-up

On **10 December 2026** the review compared **RawCull 3.5.3 build 478**, commit [108c4fa5](https://github.com/rsyncOSX/RawCull/commit/108c4fa5d851c39b1f123cb9ed4e4058b860aec3), with build 477, [62f18549](https://github.com/rsyncOSX/RawCull/commit/62f18549738f9db9c3cbe6715959424d29d00706). The `v3.5.3` tag, `version-3.5.3` and `main` now point to 108c4fa5. The lockfile is unchanged.

| Change | Main paths |
| --- | --- |
| Revert of the display-ready zoom and loupe images (a365d498, 06aec773), because they caused problems with JPG loading ([75aea8f3](https://github.com/rsyncOSX/RawCull/commit/75aea8f3f0ebdcef09ab2a43337cb12e583fbb3a)) | `DisplayReadyImage.swift` removed; `ZoomPreviewHandler.swift`, `ZoomOverlayModel.swift`, `ZoomOverlayView.swift`, `LoupeSessionModel.swift`, `LoupeImageContent.swift`, `LoupeSessionModelTests.swift` |
| Compact toolbar width read before the `Sendable` geometry closure, a compile fix with no behavior change | `BurstCullingWorkspaceView.swift` |
| Version and build | `README.md`, `project.pbxproj`: 3.5.3, build 478 |

**Finding that affects readers.** The site described zoom and loupe drawing a prepared copy of each image off the main thread. Build 478 draws the loaded image again, so the decode or color conversion is back on the main thread. Viewer Architecture, Performance, the Internal API and the 3.5.3 table on the home page now say so, and keep the build 477 attempt as history. [Viewer Architecture]({{< relref "/docs/viewer-architecture.md" >}}#zoom-and-loupe-draw-the-loaded-image)

The review read the full source diff from 62f18549 to 108c4fa5 and searched the site for every removed name (`DisplayReadyImage`, `displayCGImage`, `displayEmbeddedJPGImage`, `displayDevelopedRAWImage`). No other page named them. The zoom gesture change (9ec5bb80) and the indexed lookups are not affected by the revert. Tests were not run for this review, and the site was not built.

| Page | Build 478 outcome |
| --- | --- |
| [viewer-architecture.md]({{< relref "/docs/viewer-architecture.md" >}}) | Replaced the display-ready section with what zoom and loupe draw now, and recorded the revert |
| [performance.md]({{< relref "/docs/performance.md" >}}) | Removed the display-ready row and recorded the revert |
| [apidocs/rawcull-internal-api.md]({{< relref "/docs/apidocs/rawcull-internal-api.md" >}}) | Removed the `DisplayReadyImage` entry point |
| [_index.md]({{< relref "/docs/_index.md" >}}) | Moved the 3.5.3 row and commit to build 478 |
| [packages/_index.md]({{< relref "/docs/packages/_index.md" >}}) | Moved the pin table to build 478; no pin changed |
| [update.md]({{< relref "/docs/update.md" >}}) | This section |

## 3.5.3 incremental review

On **9 December 2026** the review compared **RawCull 3.5.3 build 477**, commit [62f18549](https://github.com/rsyncOSX/RawCull/commit/62f18549738f9db9c3cbe6715959424d29d00706), then tagged `v3.5.3` and on both `version-3.5.3` and `main`, with the `v3.5.2` tag, [95fe52d9](https://github.com/rsyncOSX/RawCull/commit/95fe52d9d6a9e2f6b8e1650fe41804ff613e2880). This is an incremental review: only the pages below were checked against build 477. The rest of the site keeps the build 472 baseline, or build 474 where a page says so.

| Change | Main paths |
| --- | --- |
| Burst review aligned with AI Assessment: open-burst browsing, Mark Reviewed opens the next open burst, `G` removed, shared title, narrow-window menu | `BurstWorkflowController+Grouping.swift`, `BurstGroupBrowser.swift`, `ReviewTitleBlock.swift`, `BurstWorkspaceHeader.swift`, `AIAssessmentWorkspace.swift` |
| Mark Reviewed / Undo Reviewed labels in every burst view | `BurstWorkspaceHeader.swift`, `BurstGroupHeaderView.swift` |
| Burst map and **View > Show Burst Map** | `BurstMap.swift`, `BurstFramePicksBar.swift`, `MenuCommands.swift` |
| Display-ready zoom and loupe images | `DisplayReadyImage.swift`, `ZoomPreviewHandler.swift`, `ZoomOverlayModel.swift`, `LoupeSessionModel.swift`, `LoupeImageContent.swift` |
| Zoom gesture observation | `ZoomSessionModel.swift` |
| Indexed lookups | `ReviewSubjectMasks.swift`, `CombinedReviewFeature.swift`, `CatalogWorkspace.swift`, `ReviewDecisionActions.swift`, `AIAssessmentComparison.swift`, `BurstMap.swift` |
| Version and build | `README.md`, `project.pbxproj`: 3.5.3, build 477 |

### Findings that affect readers

- **The `G` shortcut is gone.** The burst guide described `G` as the way to the next group. It also deferred an unrated burst without asking. [Burst Groups]({{< relref "/docs/burstgroup.md" >}}#browse-open-bursts-and-the-burst-map)
- **The picks bar.** The guide said the bar above the filmstrip appears only when the best-frame methods disagree. With the burst map on, it is always shown. [Burst Groups]({{< relref "/docs/burstgroup.md" >}}#three-opinions-on-the-best-frame)
- **Display copies.** Zoom and loupe drew a prepared copy of each image while pixel readers kept the original. Build 478 reverted this; see the follow-up above. [Viewer Architecture]({{< relref "/docs/viewer-architecture.md" >}}#zoom-and-loupe-draw-the-loaded-image)
- **Stale baseline.** Features and Competition named build 473 as untagged with `v3.5.1` as the last release. It now names `v3.5.2`. [Features and Competition]({{< relref "/docs/newfeatures.md" >}})

### Open source findings in 3.5.3

None of the findings below was fixed in 3.5.3. RC-06 is narrower: the burst map's catalog-wide URL dictionary in the same view was removed, but `BurstCullingWorkspaceView` still builds a catalog-wide ID dictionary each time it resolves ranked files.

### Validation and limits

The review read the source diff from `v3.5.2` to `v3.5.3` and checked every Swift name this review added against build 477. New source links pin to 62f18549; existing links keep their earlier pins. The application tests touched by the changes passed when the changes were made (zoom, loupe, Review, decision, burst map and batch assessment suites). The full test plan was not run. The site was built with Hugo. No performance figure was measured in RawCull; see [Performance]({{< relref "/docs/performance.md" >}}#what-353-changes-and-does-not-measure). The 3.5.2 changes are recorded in the next section.

| Page | 3.5.3 outcome |
| --- | --- |
| [_index.md]({{< relref "/docs/_index.md" >}}) | Added the 3.5.3 change table |
| [burstgroup.md]({{< relref "/docs/burstgroup.md" >}}) | Added open-burst browsing, the shared title and the burst map; removed `G`; corrected the picks bar |
| [viewer-architecture.md]({{< relref "/docs/viewer-architecture.md" >}}) | Added display-ready images and the zoom gesture observation boundary |
| [performance.md]({{< relref "/docs/performance.md" >}}) | Added the 3.5.3 changes, the `standardizedFileURL` estimate and what is unmeasured |
| [apidocs/rawcull-internal-api.md]({{< relref "/docs/apidocs/rawcull-internal-api.md" >}}) | Replaced `advanceToNextBurstGroup` and added the lookup, zoom and display-image entry points |
| [newfeatures.md]({{< relref "/docs/newfeatures.md" >}}) | Corrected the application source row |
| [update.md]({{< relref "/docs/update.md" >}}) | This section |


## 3.5.2 incremental review

Also on **9 December 2026**, the review compared **RawCull 3.5.2 build 474**, commit [95fe52d9](https://github.com/rsyncOSX/RawCull/commit/95fe52d9d6a9e2f6b8e1650fe41804ff613e2880), tagged `v3.5.2`, with `v3.5.1`, [6f2fc03e](https://github.com/rsyncOSX/RawCull/commit/6f2fc03ed7dcb0faf693a96a55e1ae31af39b7b7). Some pages had been updated for 3.5.2 while it was in development (Close Ups, Burst Groups, Features and Competition, PhotoEvidenceKit and XMPSidecarKit, 4–8 December). This pass covered the rest. Pages it edited describe build 477, because 3.5.3 changed none of the code they describe.

| Change | Main paths |
| --- | --- |
| XMP sidecar rating exchange with XMPSidecarKit 1.0.0, and the import banner above the catalog | `RawCull/Model/XMP/`, `RawCull/Views/XMP/`, `RawCullMainView.swift`, copy workflow |
| One burst-relative sharpness key from PhotoAnalysisKit 1.4.2 | `SharpnessScoringModel.swift`, `RawCullPhotoAnalysisAdapter.swift`, `FocusMaskTypes.swift`, `BurstAnalysisCoordinator.swift`, `ZoomCullingMetadata.swift` |
| Grid and loupe sharpness sort added, then removed in the same release | `CatalogController+Sharpness.swift`, `CullingGridView.swift`, `SharpnessControlsView.swift`, `ImageTableVerticalView.swift` |
| Burst evidence on Close-up cards | `BurstCloseUpEvidence.swift`, `BurstCullingWorkspaceView.swift`, PhotoEvidenceKit 1.1.6 |
| rsync stats parse no longer writes a debug file | `RemoteDataNumbers.swift`, ParseRsyncOutput 1.0.2 |
| Unused code removed (Periphery), lint and format fixes | many files, no behavior change |
| Version and build | `README.md`, `project.pbxproj`: 3.5.2, build 474 |

### Findings that affect readers

- **Sharpness key.** The scoring pages described ranking by `finalScore` with a catalog-wide badge denominator, a grid sharpness sort and an AF-center backfill. 3.5.2 ranks by the focus ratio within each burst and removed the rest. [Detailed Sharpness Scoring]({{< relref "/docs/detailsharpnessscoring.md" >}}#10-the-focus-ratio-rawculls-ranking-key), [Focus Mask and Sharpness]({{< relref "/docs/focusmask.md" >}})
- **Algorithm 8.** The scoring reference described PhotoAnalysisKit 1.4.1. 1.4.2 adds the focus ratio and the AF robust score, makes measured noise opt-in and removes the density factor. [Detailed Sharpness Scoring]({{< relref "/docs/detailsharpnessscoring.md" >}}#what-changed-since-algorithm-7)
- **Pins.** The package page listed 24 pins. There are 25. [Packages]({{< relref "/docs/packages/_index.md" >}})
- **File access.** The file and security tables did not list XMP sidecars or the exchange state. [File Read and Write]({{< relref "/docs/filereadandwrite.md" >}}), [Security]({{< relref "/docs/security.md" >}})
- **Removed APIs.** `loadMissingAFPointScores(for:)`, `handleSharpnessSortingChange(isEnabled:)` and `afPointScores` were still named in the burst guide and the internal API. [Internal API]({{< relref "/docs/apidocs/rawcull-internal-api.md" >}})

### Validation and limits

The review read the 3.5.2 commit messages, the source diff of the sharpness, XMP and rsync paths, and the PhotoAnalysisKit 1.4.2 commit (0f8f047b). It did not reread the 1.4.1 walkthroughs, the XMPSidecarKit sources (audited on 5 December) or the removed sort code beyond confirming it is gone at build 477. Every name this pass added was checked against build 477, and every new link against its pinned revision. The 3.5.2 application tests were not run for this review.

| Page | 3.5.2 outcome |
| --- | --- |
| [detailsharpnessscoring.md]({{< relref "/docs/detailsharpnessscoring.md" >}}) | Moved to 1.4.2 algorithm 8; added section 10 on the focus ratio and RawCull's key; removed the density factor and the catalog denominator |
| [focusmask.md]({{< relref "/docs/focusmask.md" >}}) | Moved to 1.4.2; rewrote the label section; removed the sort and backfill |
| [detailsfocusmask.md]({{< relref "/docs/detailsfocusmask.md" >}}) | Noted that 1.4.2 leaves mask rendering unchanged for RawCull |
| [packages/_index.md]({{< relref "/docs/packages/_index.md" >}}) | Pin table at build 477; XMPSidecarKit added; rsync debug file |
| [packages/photoanalysiskit.md]({{< relref "/docs/packages/photoanalysiskit.md" >}}) | Added the 1.4.2 change; the 1.4.1 walkthrough stands |
| [burstgroup.md]({{< relref "/docs/burstgroup.md" >}}) | Corrected the filmstrip sort and the AF backfill section |
| [apidocs/rawcull-internal-api.md]({{< relref "/docs/apidocs/rawcull-internal-api.md" >}}) | Replaced the removed sharpness entry points |
| [filereadandwrite.md]({{< relref "/docs/filereadandwrite.md" >}}), [security.md]({{< relref "/docs/security.md" >}}) | Added XMP sidecar rows; the rest of each page was not reviewed again |
| [_index.md]({{< relref "/docs/_index.md" >}}) | Added the 3.5.2 change table |

## Reviewed source

On **30 November 2026** the review compared **RawCull 3.5.1 build 472**, commit [6f2fc03e](https://github.com/rsyncOSX/RawCull/commit/6f2fc03ed7dcb0faf693a96a55e1ae31af39b7b7), with the previous 3.5.0 build 469 baseline, [328b570b](https://github.com/rsyncOSX/RawCull/commit/328b570bf14d44bcf33efc58dc23da94bfadf439). The commit is tagged `v3.5.1` and is on both `version-3.5.1` and `main`; the application checkout was clean. `v3.5.0` points to [c2e04a2a](https://github.com/rsyncOSX/RawCull/commit/c2e04a2a07c917a9132f67787421a279efc33f77). All 24 package pins are unchanged.

The source delta covers nine paths:

| Path | Change |
| --- | --- |
| `BurstBatchAssessment.swift`, `BurstBatchAssessmentCard.swift`, `BurstGroupsHomeView.swift`, `BurstBatchAssessmentTests.swift` | New closest-calls scope for the burst AI assessment, a second button and per-scope confirmation |
| `AIAssessmentPreviews.swift` | The AI Assessment filmstrip orders the left pane's frame before the right pane's |
| `CombinedReviewLayouts.swift` | The Review magnifier zoom is view state, no longer `@AppStorage` |
| `ReleaseMetadataTests.swift` | Dropped the README DMG version check; releases go through the App Store only |
| `README.md`, `project.pbxproj` | Version 3.5.1, build 472 |

The selector named 28 candidate pages and no unmapped paths. Each candidate was checked against the delta above. Every source link pinned to 328b570b moved to 6f2fc03e, after checking that all 219 linked paths exist in that commit. Deliberately historical links to older commits are unchanged. Apart from the nine paths, the linked files are identical in both commits.

The site has 39 technical pages and four site pages. The new page is [Code Complexity]({{< relref "/docs/code-complexity.md" >}}), an assessment of where the source is large, dense or hard to follow.

## Findings that affect readers

- **Closest calls.** The burst card now offers **Assess Closest Calls (N)** next to **Assess All Bursts**. The separate **Reassess** label is gone; both buttons ask first when results exist. [Burst Groups]({{< relref "/docs/burstgroup.md" >}}#assess-the-ranked-pair-in-each-burst)
- **Magnifier.** The AI guide said the magnifier zoom was remembered. In 3.5.1 it is view state and Review opens with it off. [AI Models]({{< relref "/docs/ai/aiinrawcull.md" >}}#read-a-result)
- **Release path.** The developer guide now says releases go through the App Store only. [Developer guide]({{< relref "/docs/apidocs/rawcullapidoc.md" >}})

### From the 3.5.0 review

- **Sharpness formula.** The scoring guide described scalar algorithm 4. The app ships algorithm 7, where a frame without a detected subject keeps its global score, the AF region is shifted inside the frame, and missing measurements no longer count as zero. [Detailed Sharpness Scoring]({{< relref "/docs/detailsharpnessscoring.md" >}}#what-changed-since-algorithm-4)
- **Focus-mask threshold.** The mask guide described a threshold that adapts to each image. The current cutoff is fixed. [Detailed Focus Mask]({{< relref "/docs/detailsfocusmask.md" >}})
- **AF coordinates.** AF points are rotated to the upright image once, at scan time. Several pages said each consumer does it. [Metadata parsers]({{< relref "/docs/sonymakernoteparser.md" >}})
- **Burst review.** The target order follows capture time. A high-confidence recommendation still needs review. No screen sets a manual winner. [Burst Groups]({{< relref "/docs/burstgroup.md" >}})
- **Review in 3.5.0.** Focus check is preselected, the button names the run, and the photo has focus and magnifier layers. [AI Models]({{< relref "/docs/ai/aiinrawcull.md" >}})
- **AI runtime.** An earlier edit removed most of the object-graph walkthrough. It was restored from source, including the lease and the generation gate. [AI Runtime]({{< relref "/docs/ai/airuntime.md" >}})

## Open source findings

These are limits in the application source at commit 6f2fc03e, build 472. None of their files changed in 3.5.1, so all remain open. They are listed so that the guides do not describe intended behavior as actual behavior. RC numbers refer to the app's own [3.4.9 engineering review](https://github.com/rsyncOSX/RawCull/blob/6f2fc03ed7dcb0faf693a96a55e1ae31af39b7b7/Docs/review349.md). Every item was checked by reading the source. DOC-01 was also reproduced by a failing test before it was fixed; the others were not reproduced at run time.

| ID | What happens | Where | The rule it breaks |
| --- | --- | --- | --- |
| RC-02 | Reviewed and deferred marks share the burst snapshot. Its filename is the Base64 of the catalog path, which is too long for paths of about 188 bytes or more. The failed save of a mark is discarded, and Delete Cache removes the marks. | [BurstAnalysisCache](https://github.com/rsyncOSX/RawCull/blob/6f2fc03ed7dcb0faf693a96a55e1ae31af39b7b7/RawCull/Intelligence/Persistence/BurstAnalysisCache.swift), [BurstAnalysisCoordinator](https://github.com/rsyncOSX/RawCull/blob/6f2fc03ed7dcb0faf693a96a55e1ae31af39b7b7/RawCull/Intelligence/BurstAnalysis/BurstAnalysisCoordinator.swift) | Keep decisions apart from derived data, and report failed saves |
| RC-03 | Reloading one comparison pane can discard a bulk load that other panes still need. | [ComparisonSessionModel](https://github.com/rsyncOSX/RawCull/blob/6f2fc03ed7dcb0faf693a96a55e1ae31af39b7b7/RawCull/Model/ViewModels/ComparisonSessionModel.swift) | Match the unit of invalidation to the unit of publication |
| RC-04 | A late focus result can restore the previous group's images. | [ComparisonSessionModel](https://github.com/rsyncOSX/RawCull/blob/6f2fc03ed7dcb0faf693a96a55e1ae31af39b7b7/RawCull/Model/ViewModels/ComparisonSessionModel.swift) | Publish only the fields the work produced |
| RC-05 | The rsync details table drops its last 11 records, including failure diagnostics. | [DetailsView](https://github.com/rsyncOSX/RawCull/blob/6f2fc03ed7dcb0faf693a96a55e1ae31af39b7b7/RawCull/Views/OutputViews/DetailsView.swift) | Filter by meaning, not by count |
| RC-06 | The burst workspace builds a catalog-wide lookup several times per update. The cost is unmeasured. Still open in 3.5.3. | [BurstCullingWorkspaceView](https://github.com/rsyncOSX/RawCull/blob/6f2fc03ed7dcb0faf693a96a55e1ae31af39b7b7/RawCull/Views/ComparisonGridView/BurstCullingWorkspaceView.swift) | Derive once, then reuse |
| RC-01 | A thumbnail request for size 0 could be answered by a cached 200 px image. No caller passes 0. | [ThumbnailLoader](https://github.com/rsyncOSX/RawCull/blob/6f2fc03ed7dcb0faf693a96a55e1ae31af39b7b7/RawCull/Actors/ThumbnailLoader.swift) | Resolve defaults before choosing a path |
| RC-07 | The similarity comparator orders the anchor before itself. | [CatalogController+Loading](https://github.com/rsyncOSX/RawCull/blob/6f2fc03ed7dcb0faf693a96a55e1ae31af39b7b7/RawCull/Model/ViewModels/CatalogController+Loading.swift) | A sort predicate must be a strict weak ordering |
| DOC-02 | `FocusMaskAnalysisResolutionPolicy.calibrationScaled` is tested but no view calls it. A mask drawn from an image of another size uses a threshold calibrated near 1616 px. | [FocusMaskTypes](https://github.com/rsyncOSX/RawCull/blob/6f2fc03ed7dcb0faf693a96a55e1ae31af39b7b7/RawCull/Model/ViewModels/FocusandSharpness/FocusMaskTypes.swift) | A threshold is valid only at the scale where it was measured |
| DOC-03 | The subject-mask stores, repository and segmentation service are rebuilt with the SAM provider, and no feature reads them. `upsertBurstWinnerOverride` has no app caller. | [RawCullAIModelRuntime](https://github.com/rsyncOSX/RawCull/blob/6f2fc03ed7dcb0faf693a96a55e1ae31af39b7b7/RawCull/Intelligence/Composition/RawCullAIModelRuntime.swift), [CullingModel](https://github.com/rsyncOSX/RawCull/blob/6f2fc03ed7dcb0faf693a96a55e1ae31af39b7b7/RawCull/Model/ViewModels/CullingModel.swift) | Remove or reconnect what a retired feature left behind |
| DOC-04 | Several labels still say “Deep Review” or “Combined Review”, for example in AI settings and the subject-outline help. | [AISettingsTab](https://github.com/rsyncOSX/RawCull/blob/6f2fc03ed7dcb0faf693a96a55e1ae31af39b7b7/RawCull/Views/Settings/AISettingsTab.swift), [SubjectOutlineControlsView](https://github.com/rsyncOSX/RawCull/blob/6f2fc03ed7dcb0faf693a96a55e1ae31af39b7b7/RawCull/Views/FocusPeek/SubjectOutlineControlsView.swift) | Rename visible text together with the feature |

### Fixed after the main review

**DOC-01.** If Qwen had no identity yet, `BurstBatchAssessment.run` and the MCP follow-up refreshed the models while holding the AI lease. The refresh invalidated the lease owner, which was the caller, so the preparation cancelled itself. The rule it broke: do not wait for a resource you hold. Commit [328b570b](https://github.com/rsyncOSX/RawCull/commit/328b570bf14d44bcf33efc58dc23da94bfadf439) lets a run refresh the models for itself, with regression tests for both callers. See [AI Runtime]({{< relref "/docs/ai/airuntime.md" >}}#shared-inference-the-lease-and-the-generation-gate). [CombinedReviewLease](https://github.com/rsyncOSX/RawCull/blob/6f2fc03ed7dcb0faf693a96a55e1ae31af39b7b7/RawCull/Intelligence/CombinedReview/Storage/CombinedReviewLease.swift) · [BurstBatchAssessment](https://github.com/rsyncOSX/RawCull/blob/6f2fc03ed7dcb0faf693a96a55e1ae31af39b7b7/RawCull/Model/ViewModels/BurstBatchAssessment.swift) · [MCPAnalysisController+FollowUp](https://github.com/rsyncOSX/RawCull/blob/6f2fc03ed7dcb0faf693a96a55e1ae31af39b7b7/RawCull/Main/MCPAnalysisController+FollowUp.swift) · [BurstBatchAssessmentTests](https://github.com/rsyncOSX/RawCull/blob/6f2fc03ed7dcb0faf693a96a55e1ae31af39b7b7/RawCullTests/BurstBatchAssessmentTests.swift) · [MCPAnalysisControllerTests](https://github.com/rsyncOSX/RawCull/blob/6f2fc03ed7dcb0faf693a96a55e1ae31af39b7b7/RawCullTests/MCPAnalysisControllerTests.swift)

## Validation and limits

The review ran scripts over all pages. They checked that every immutable GitHub source link resolves in the local repositories, that every linked file is identical to the current revision except for deliberately historical links, that code-formatted Swift names exist in current source, and that excerpts labelled as source match it. Line anchors in the Full Review guide were compared with the linked lines. Internal links and heading anchors were checked against the content files.

The code complexity figures were not checked by a second method. They come from a script that matches braces and declarations, so treat them as approximate.

For 3.5.1 the review read the full source diff, checked that every linked path exists at 6f2fc03e, and confirmed that the lockfile is unchanged. The app tests were not run for this review, and the site was not built with Hugo. The 3.5.0 record stands: after the DOC-01 fix the app's test plan was run on the tree committed as 328b570b and 753 tests passed, without Thread Sanitizer and without the opt-in tests that need real models. The package test suites were not run. The app UI, installed models, TestFlight upload and benchmarks were not run. Historical links remain in the performance guide, the model recipe and one viewer design note, because those documents were removed from the app repository. Competitor research keeps its date, 5 November 2026.

## Page dispositions

| Page | Review outcome |
| --- | --- |
| [_index.md]({{< relref "/docs/_index.md" >}}) | Moved the baseline to 3.5.1 build 472 and added the 3.5.1 change table. |
| [ai/_index.md]({{< relref "/docs/ai/_index.md" >}}) | Checked against the 3.5.1 delta; only source links moved. |
| [ai/aiinrawcull.md]({{< relref "/docs/ai/aiinrawcull.md" >}}) | Corrected the magnifier persistence for 3.5.1: it is view state and starts off. |
| [ai/airuntime.md]({{< relref "/docs/ai/airuntime.md" >}}) | Checked against the 3.5.1 delta; only source links and the review marker moved. |
| [ai/full-review.md]({{< relref "/docs/ai/full-review.md" >}}) | Rechecked against build 472: the run is unchanged and only the magnifier stopped being saved. |
| [ai/rawcullai.md]({{< relref "/docs/ai/rawcullai.md" >}}) | Moved the current build reference to 472. The dated exporter and model recipe remains historical. |
| [apidocs/_index.md]({{< relref "/docs/apidocs/_index.md" >}}) | Checked the reading route against build 472. |
| [apidocs/rawcull-internal-api.md]({{< relref "/docs/apidocs/rawcull-internal-api.md" >}}) | Added the 3.5.1 burst assessment scope to makePlan and the closest-call helpers. |
| [apidocs/rawcullapidoc.md]({{< relref "/docs/apidocs/rawcullapidoc.md" >}}) | Moved to build 472 and stated that releases go through the App Store only. |
| [burstgroup.md]({{< relref "/docs/burstgroup.md" >}}) | Added the 3.5.1 closest-calls run, the two-button confirmation and the AI Assessment filmstrip order. |
| [cache-accounting.md]({{< relref "/docs/cache-accounting.md" >}}) | Checked against the 3.5.1 delta; only source links and the review marker moved. |
| [cache.md]({{< relref "/docs/cache.md" >}}) | Checked against the 3.5.1 delta; only source links and the review marker moved. |
| [closeups.md]({{< relref "/docs/closeups.md" >}}) | Checked against the 3.5.1 delta; only source links and the review marker moved. |
| [code-complexity.md]({{< relref "/docs/code-complexity.md" >}}) | New page. Assessed type size, function length, nesting and line density at build 472, using the graphify knowledge graph and a heuristic source scan. Test targets were excluded, and the metrics are approximate. |
| [concurrency.md]({{< relref "/docs/concurrency.md" >}}) | Checked against the 3.5.1 delta; only source links and the review marker moved. |
| [detailsfocusmask.md]({{< relref "/docs/detailsfocusmask.md" >}}) | Moved the resolving app version to 3.5.1; the pin is unchanged and the package sources were not reread. |
| [detailsharpnessscoring.md]({{< relref "/docs/detailsharpnessscoring.md" >}}) | Moved the resolving app version to 3.5.1; the pin is unchanged and the package sources were not reread. |
| [filereadandwrite.md]({{< relref "/docs/filereadandwrite.md" >}}) | Named both in-app burst assessment runs for 3.5.1. Storage rules are unchanged. |
| [focusmask.md]({{< relref "/docs/focusmask.md" >}}) | Moved the resolving app version to 3.5.1; the pin is unchanged and the package sources were not reread. |
| [heavy.md]({{< relref "/docs/heavy.md" >}}) | Checked against the 3.5.1 delta; only source links and the review marker moved. |
| [mcp.md]({{< relref "/docs/mcp.md" >}}) | Checked tool flow against unchanged helper sources, moved the source map to build 472 and named both in-app burst runs. |
| [memorypressure.md]({{< relref "/docs/memorypressure.md" >}}) | Checked against the 3.5.1 delta; only source links and the review marker moved. |
| [newfeatures.md]({{< relref "/docs/newfeatures.md" >}}) | Recorded the 3.5.1 delta and the release tags, and kept the ranked plan. Competitor evidence remains dated 5 November. |
| [packages/_index.md]({{< relref "/docs/packages/_index.md" >}}) | Confirmed all 24 pins are unchanged at build 472. |
| [packages/package-modules.md]({{< relref "/docs/packages/package-modules.md" >}}) | Checked against the 3.5.1 delta; only source links and the review marker moved. |
| [packages/photoaikit.md]({{< relref "/docs/packages/photoaikit.md" >}}) | Moved the resolving app version to 3.5.1; the pin is unchanged and the package sources were not reread. |
| [packages/photoanalysiskit.md]({{< relref "/docs/packages/photoanalysiskit.md" >}}) | Moved the resolving app version to 3.5.1; the pin is unchanged and the package sources were not reread. |
| [packages/photoevidencekit.md]({{< relref "/docs/packages/photoevidencekit.md" >}}) | Moved the resolving app version to 3.5.1; the pin is unchanged and the package sources were not reread. |
| [packages/rawcullcore.md]({{< relref "/docs/packages/rawcullcore.md" >}}) | Moved the resolving app version to 3.5.1; the pin is unchanged and the package sources were not reread. |
| [packages/rawparserkit.md]({{< relref "/docs/packages/rawparserkit.md" >}}) | Moved the resolving app version to 3.5.1; the pin is unchanged and the package sources were not reread. |
| [performance.md]({{< relref "/docs/performance.md" >}}) | Stated what 3.5.0 and 3.5.1 leave unmeasured. Recorded measurements are unchanged. |
| [pushpull.md]({{< relref "/docs/pushpull.md" >}}) | Checked against the 3.5.1 delta; only source links and the review marker moved. |
| [raw-inspection.md]({{< relref "/docs/raw-inspection.md" >}}) | Checked against the 3.5.1 delta; renderer, registry and session are unchanged. |
| [security.md]({{< relref "/docs/security.md" >}}) | Checked against the 3.5.1 delta; only source links and the review marker moved. |
| [sonymakernoteparser.md]({{< relref "/docs/sonymakernoteparser.md" >}}) | Checked against the 3.5.1 delta; only source links and the review marker moved. |
| [thumbnail.md]({{< relref "/docs/thumbnail.md" >}}) | Checked against the 3.5.1 delta; only source links and the review marker moved. |
| [update.md]({{< relref "/docs/update.md" >}}) | Recorded the 3.5.1 delta, the page dispositions and the validation limits. |
| [viewer-architecture.md]({{< relref "/docs/viewer-architecture.md" >}}) | Rechecked Review layer state and the AI Assessment filmstrip at build 472. |

The four site pages cover the home page, About, site information and search. They were checked against the 3.5.1 delta and have no relevant change. Their records are in the manifest.

## Next review

Run the read-only selector from the documentation repository:

```sh
python3 scripts/review_docs.py --source /path/to/RawCull
```

For a committed target other than the checkout's HEAD:

```sh
python3 scripts/review_docs.py --source /path/to/RawCull --target COMMIT
```

The selector reads `data/documentation-review.json`. It compares committed paths,
flags staged/unstaged/untracked source paths when reviewing HEAD, checks resolved
pins, and detects documentation edits using recorded SHA-256 hashes. Each page
has explicit source-path patterns and package identities in that file. Immutable
source references also contribute exact-path triggers.

A report is a **review candidate list**, not a semantic approval. It never edits
files or advances the baseline. Unmapped source changes are printed prominently
and return exit status 2; inspect them and extend the map before deciding which
pages can be skipped. If source ownership moves across subsystems, review the map
itself. Externally dated research, recipes and historical measurements are not
silently requalified by an empty app diff.

For a manual comparison:

```sh
git -C /path/to/RawCull log --oneline 6f2fc03ed7dcb0faf693a96a55e1ae31af39b7b7..HEAD
git -C /path/to/RawCull diff --stat 6f2fc03ed7dcb0faf693a96a55e1ae31af39b7b7..HEAD
```

After reviewing the candidate pages, record the new actual commit, project
version/build, full lockfile pins, per-page dispositions and document hashes in
`data/documentation-review.json`; update this page and the documentation index.
Advance a page's `reviewed_*` front matter only after checking its relevant delta.
An unchanged subsystem can receive a delta-verification marker while preserving
its content `lastmod` and historical audit links. Never advance the baseline just
because the selector ran or the site rebuilt.
