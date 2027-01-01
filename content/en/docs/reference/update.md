---
aliases: ["/docs/update/"]
weight: 90
title: Documentation Review Record
description: What each review of these pages compared, corrected and did not check, the known defects in the source, and how to run the next review.
lastmod: 2027-01-01
reviewed_commit: "de69823f0732a976e574f6198c9cd54f6dad11fb"
reviewed_version: "3.5.6"
reviewed_build: 499
reviewed_on: "2026-12-30"
review_scope: "Records the 3.5.6 build 499 review and rewrite. The open findings were rechecked in the source at build 499. Older entries are kept as they were written."
---

# Documentation Review Record

**You will learn** what these pages were checked against, what was *not* checked, and which defects in RawCull are known.

A page about code is only true for one commit. This record says which one. The newest review is at the top. Older entries describe the pages as they were then, and use the page names of that time.

## MCP Server part

On **1 January 2027** MCP became a part of its own, [6. MCP Server]({{< relref "/docs/mcp/_index.md" >}}). *Test Results* is now part 7 and *Reference* part 8. The baseline is still build 499. The MCP source is the same in build 500.

**Moved.** The old page is now [How it works]({{< relref "/docs/mcp/overview.md" >}}). Its address, `/docs/ai/mcp/`, redirects there, and `/docs/mcp/` is the front page of the new part.

**New pages.** [Connect an AI client]({{< relref "/docs/mcp/connect.md" >}}), [Tools]({{< relref "/docs/mcp/tools.md" >}}), [Inside the server]({{< relref "/docs/mcp/server.md" >}}) and [Jobs and shared files]({{< relref "/docs/mcp/jobs.md" >}}).

**Mistakes found in the old page**

| Was | Is |
| --- | --- |
| There is no server | There is a server, `rawcull-mcp`. What is missing is a port and a network |
| **Approve This Job** holds for the analysis only | It also covers assessments of photos from that job |
| RawCull always asks | Not if the folder has a saved permission that allows analysis |
| The client never gets a path | It can get back the path it wrote itself |
| A job is recovered or failed when the app quits | Cancelled when you quit. Failed, or interrupted for an assessment, when the app crashes |
| Every large file is checked before it is read | Only the two kinds of assessment files |

**How it was checked.** The helper and the controller were read in full. The helper was built, its 22 tests passed, and its `tools/list` answer was compared with the Tools page: 14 tools with the same arguments. Links were checked with a script.

**What was not checked.** Hugo was not run for this review, and no AI client was connected.

## 3.5.6 build 499 review and rewrite

On **30 December 2026** all pages were read in full against **RawCull 3.5.6 build 499**, commit [de69823f](https://github.com/rsyncOSX/RawCull/commit/de69823f0732a976e574f6198c9cd54f6dad11fb), on `main` and tagged `v3.5.6-499`. The previous baseline was 3.5.5 build 495, [d899e036](https://github.com/rsyncOSX/RawCull/commit/d899e03620a101804e97788cdf5141a64b5f1d4d).

**Rewritten as a learning book.** The seven parts and all addresses are unchanged. The chapters now have one form: what you will learn, which files to read, the problem, how the code solves it, an example with numbers, rules to keep, and something to try. Many examples follow the same five photos, `DSC0417` to `DSC0421`. The times and scores in them are invented unless the text says *measured*. Version history was moved out of the chapters to [What is new]({{< relref "/docs/reference/whats-new.md" >}}).

**New in the source since build 495**

| Change | Pages |
| --- | --- |
| Four places in the toolbar, the View menu and ⌘1 to ⌘4, and menu commands for scoring and grouping ([6dba227d](https://github.com/rsyncOSX/RawCull/commit/6dba227dc9f385ee2dda3fc1837c336885df5641), [31efd1c5](https://github.com/rsyncOSX/RawCull/commit/31efd1c529a5494f929a24ff3e4af214c9c0d842), [5ddd4ed2](https://github.com/rsyncOSX/RawCull/commit/5ddd4ed2cabcd91fda58a1d170c9f1c21950c972)) | [Viewer Architecture]({{< relref "/docs/basics/viewer-architecture.md" >}}), [Internal API]({{< relref "/docs/reference/apidocs/rawcull-internal-api.md" >}}#workspace-places-and-commands) |
| Checks and Display menus, and highlighting one kind of soft-frame mark ([3ef17274](https://github.com/rsyncOSX/RawCull/commit/3ef17274cd836c41703e6390f3f7821394c5a390), [df0f9786](https://github.com/rsyncOSX/RawCull/commit/df0f9786e09a966152fcdff4966005a6497bdb6e)) | [Burst checks]({{< relref "/docs/bursts/checks.md" >}}) |
| The floating Close-ups panel with the photo first ([005c3335](https://github.com/rsyncOSX/RawCull/commit/005c33350e6aad197791c78aea2951320f621f40), [b6364cb4](https://github.com/rsyncOSX/RawCull/commit/b6364cb44415a611cbe8c8688bca7fff8e66b27e)) | [Close Ups]({{< relref "/docs/bursts/closeups.md" >}}), [Viewer Architecture]({{< relref "/docs/basics/viewer-architecture.md" >}}) |
| Escape in comparisons, and the grid selection that is cleared ([fdf26ddb](https://github.com/rsyncOSX/RawCull/commit/fdf26ddb3d3694b7e2057419a9671ed3c9ab4d54)) | [Viewer Architecture]({{< relref "/docs/basics/viewer-architecture.md" >}}) |
| *Save for Later* and *AI Comments* as names ([31efd1c5](https://github.com/rsyncOSX/RawCull/commit/31efd1c529a5494f929a24ff3e4af214c9c0d842)) | [Reviewing bursts]({{< relref "/docs/bursts/review.md" >}}), [AI Assessment]({{< relref "/docs/ai/aiassessment.md" >}}) |
| PhotoEvidenceKit 1.1.7 and five indirect packages | [Packages]({{< relref "/docs/reference/packages/_index.md" >}}) |

**Mistakes found in the old text**

| Page | Was | Is |
| --- | --- | --- |
| [PhotoAnalysisKit]({{< relref "/docs/reference/packages/photoanalysiskit.md" >}}) | Result schema 2, algorithm 7, and a penalty for few edge pixels | Schema 3, algorithm 8, and no such penalty |
| [RawParserKit]({{< relref "/docs/reference/packages/rawparserkit.md" >}}) | 23 generic file extensions | 24 |
| [Packages]({{< relref "/docs/reference/packages/_index.md" >}}) | XMPSidecarKit not yet used by RawCull | Used, with both its products |
| [Internal API]({{< relref "/docs/reference/apidocs/rawcull-internal-api.md" >}}) | `SelectionModel.select(_:)` updates the multi-selection | It only sets the current photo |
| [Developer guide]({{< relref "/docs/reference/apidocs/rawcullapidoc.md" >}}) | The rsync details table drops its last 11 records | Fixed in build 495; see RC-05 below |

**What was not checked.** Hugo was not run, so the look of the pages, the diagrams and the redirects are not tested. Nothing was tried in the running app, no app tests were run, and the recipes for building models were not repeated. Statements about behaviour come from reading the source. Measured numbers are quoted from earlier measurements and were not repeated.

**How it was checked.** Links to source files were compared with the files in the pinned commits, type and function names were searched for in the source, and internal links and headings were checked with a script. The baseline in `data/documentation-review.json` is now build 499.

## 3.5.5 build 495 review and reorganization

On **23 December 2026** the documentation was compared with **RawCull 3.5.5 build 495**, commit [d899e036](https://github.com/rsyncOSX/RawCull/commit/d899e03620a101804e97788cdf5141a64b5f1d4d) on `main`, tag `v3.5.5-495`. The package pins are the same as at build 492.

**Reorganized.** The pages are now in seven parts that are read in order: Start Here, Basics, Speed and Memory, Image Analysis, Bursts, AI and Automation, and Reference. Old addresses redirect through page aliases. The long Burst Groups page is split into three.

**New pages.** [One photograph’s journey]({{< relref "/docs/start/photo-journey.md" >}}), [Swift patterns]({{< relref "/docs/start/swift-patterns.md" >}}), [App launch]({{< relref "/docs/basics/app-launch.md" >}}), [Opening a catalog]({{< relref "/docs/basics/opening-a-catalog.md" >}}), [Rating and saving]({{< relref "/docs/basics/rating-and-saving.md" >}}), [Copy and export]({{< relref "/docs/basics/copy-and-export.md" >}}), [Subject outline]({{< relref "/docs/analysis/subject-outline.md" >}}), [Semantic search]({{< relref "/docs/ai/semantic-search.md" >}}), [Eye state]({{< relref "/docs/ai/eye-state.md" >}}), [Settings and Help]({{< relref "/docs/reference/settings-and-help.md" >}}), [What is new]({{< relref "/docs/reference/whats-new.md" >}}) and a contents page for each part.

**Corrected for build 495.** Preview size selection, the focus result and bulk load order, where the focus point landed in the soft-frame check, missing files during copy, the Focus Landing status in the roadmap and the PhotoAnalysisKit version on two pages.

**What was not checked.** Existing pages were compared for the build 492 to 495 changes, type and function names, source links, line anchors and package versions. They were not all read again claim by claim. Hugo was not run and nothing was tried in the app. Links to app documents and scripts that are no longer on `main` still point to the older commit that has them. Earlier entries below use the old page names.

## 3.5.4 build 492 review

On **19 December 2026** the review compared **RawCull 3.5.4 build 492**, commit [09d7be69](https://github.com/rsyncOSX/RawCull/commit/09d7be69f080bb6a753d711c67e7b1e62fd7777e), with build 491 at [074359db](https://github.com/rsyncOSX/RawCull/commit/074359db7dd3c30e26c347389a19f332a860d15e). The commit is on `main` and the tag `v3.5.4-492` points to it. The tag first pointed to [93a838f1](https://github.com/rsyncOSX/RawCull/commit/93a838f1670af49b10db9468eb6d0970ae7da458) and was moved here with the build number unchanged; only the Help text differs. The lockfile is unchanged, so the 25 pins are those of build 491.

| Change | Main paths |
| --- | --- |
| Soft frames are judged by the animal's head, and frames without an animal are marked **No subject** ([549a07e2](https://github.com/rsyncOSX/RawCull/commit/549a07e248d9d2cae9ee3bba8f62a5e77e47944d)) | `SubjectHeadDetail.swift`, `SubjectOutlineDetail.swift`, `SubjectOutlineMeasurement.swift`, `RawCullAIModelRuntime.swift`, `SoftFrameCheck.swift`, `SoftFrameCache.swift`, `MCPAnalysisController+SoftFrames.swift`, `ImageItemView.swift` |
| `Z` in the zoom view ([74e4349f](https://github.com/rsyncOSX/RawCull/commit/74e4349fd22d167db8676b31b09d738d0e65e257)) | `ZoomOverlayKeyAction.swift`, `ZoomKeyboardController.swift`, `ZoomOverlayView.swift` |
| Build 492 ([93a838f1](https://github.com/rsyncOSX/RawCull/commit/93a838f1670af49b10db9468eb6d0970ae7da458)) | `README.md`, `project.pbxproj` |

The review read the full source diff. The selector named no unmapped paths and no pin changes. Pages were searched for the old label rule, the time per photo, the saved record and the smoke count; the pages below needed a change. The others were not read again in full.

**Help text.** At 93a838f1 the in-app Help for **Soft frames** still described build 491. [09d7be69](https://github.com/rsyncOSX/RawCull/commit/09d7be69f080bb6a753d711c67e7b1e62fd7777e) corrected `HelpContent.swift`.

The head limit was chosen on the same 112 tagged photos that the result is reported for; see [what was measured]({{< relref "/docs/analysis/detailsharpnessscoring.md" >}}#what-was-measured). The smoke manifest expects 427 identifiers. The `HelpTopicTests` suite passed on the Help change; no other app tests were run for this review, and nothing was tried in the running app. Both documentation sites built with Hugo 0.172.3 and Dart Sass 1.102.0. A check of internal links found 11 broken ones, all relative links on the combined print pages.

| Page | Build 492 outcome |
| --- | --- |
| [detailsharpnessscoring.md]({{< relref "/docs/analysis/detailsharpnessscoring.md" >}}) | New: the head measurement. Label order, saved fields and the tagged-photo result |
| [burstgroup.md]({{< relref "/docs/bursts/grouping.md" >}}), [aiassessment.md]({{< relref "/docs/ai/aiassessment.md" >}}) | How a label is chosen, **No subject**, time per photo. Corrected: the suggested frame can be possibly soft |
| [mcp.md]({{< relref "/docs/mcp/overview.md" >}}) | Labels from the head, time limit, what the result leaves out |
| [cache.md]({{< relref "/docs/speed/cache.md" >}}), [filereadandwrite.md]({{< relref "/docs/basics/filereadandwrite.md" >}}) | Fields and version of the soft-frame record |
| [airuntime.md]({{< relref "/docs/ai/airuntime.md" >}}), [photoaikit.md]({{< relref "/docs/reference/packages/photoaikit.md" >}}) | The extra SAM 3 request for a head |
| [focusmask.md]({{< relref "/docs/analysis/focusmask.md" >}}), [closeups.md]({{< relref "/docs/bursts/closeups.md" >}}) | Labels of a checked burst; the head score is not on the cards |
| [viewer-architecture.md]({{< relref "/docs/basics/viewer-architecture.md" >}}) | `Z` in the zoom view |
| [internal API]({{< relref "/docs/reference/apidocs/rawcull-internal-api.md" >}}), [developer guide]({{< relref "/docs/reference/apidocs/rawcullapidoc.md" >}}) | `softFrameLabel(for:groupID:)`, smoke count |
| [newfeatures.md]({{< relref "/docs/reference/newfeatures.md" >}}) | Two more decisions on the check, the tests still open, finished tasks |
| [_index.md]({{< relref "/docs/_index.md" >}}) | *What is new in 3.5.4*; baseline moved to build 492 |

**Baseline.** `data/documentation-review.json` now records build 492 at 09d7be69, with the previous commit 074359db, the unchanged 25 pins and a fresh hash for every page. Pages not edited for this build are marked delta-verified and keep their content and `lastmod`. XMPSidecarKit keeps its package revision as `reviewed_commit`.

## 3.5.4 build 491 review

On **19 December 2026** the review compared **RawCull 3.5.4 build 491**, commit [074359db](https://github.com/rsyncOSX/RawCull/commit/074359db7dd3c30e26c347389a19f332a860d15e), with build 487 at [55f630d6](https://github.com/rsyncOSX/RawCull/commit/55f630d67314f9a40aa209b6aae8f0d46a38fb1b). It covers builds 488 ([b5d341c8](https://github.com/rsyncOSX/RawCull/commit/b5d341c8d4c041ba164c7113aed823404e8dce08)), 489 ([ff67f955](https://github.com/rsyncOSX/RawCull/commit/ff67f955e43be9fc6ee2ad0b91405290eb3297cc)) and 490 ([bd03c7ea](https://github.com/rsyncOSX/RawCull/commit/bd03c7eab6796d86287c72204c5127fdf6700ba3)), named by where their tags point, which had no review of their own. The commit is on `main`. The tag `v3.5.4-491` first pointed to [b08e26bb](https://github.com/rsyncOSX/RawCull/commit/b08e26bb7273eb2525dfc7f7934f2813a663fac7) and was moved here with the build number unchanged, so two different states are called build 491. The lockfile is unchanged, so the 25 pins are those of build 487.

| Change | Main paths |
| --- | --- |
| Next-step bar, remembered copies and skips ([805cf178](https://github.com/rsyncOSX/RawCull/commit/805cf1785ac02d05aaedf278d2ace21421481af7), [f649b9cf](https://github.com/rsyncOSX/RawCull/commit/f649b9cfc163922e1c3e167d03029dd01bf5157b)) | `NextStep.swift`, `NextStepActions.swift`, `NextStepBar.swift`, `SavedFiles.swift`, `CullingModel.swift` |
| Cancel burst preparation and reuse compared photos ([04035f34](https://github.com/rsyncOSX/RawCull/commit/04035f342f324eeb9b88d660762ce4122f933a00), [286352fd](https://github.com/rsyncOSX/RawCull/commit/286352fda0ed33f3054a98ed962b5c929f1d25d0)) | `BurstWorkflowController+Grouping.swift`, `BurstAnalysisCoordinator.swift` |
| Copy Keepers includes `P` ([33873ce1](https://github.com/rsyncOSX/RawCull/commit/33873ce1ba4b59b618cee5dec8e50a74c2d24655)) | `ExecuteCopyFiles.swift`, `RatingsModel.swift`, `CopyOptionsSection.swift` |
| Soft frames before Qwen, in the app and for MCP ([093f30ea](https://github.com/rsyncOSX/RawCull/commit/093f30ea17354fa4e1bdfc0e270e2aaa6a0e3ae5), [faed409c](https://github.com/rsyncOSX/RawCull/commit/faed409cef66ced5bd7a73daf260b1a1acb08f00)) | `BurstBatchAssessment.swift`, `MCPAnalysisController+SoftFrames.swift`, `AnalysisTools.swift`, `AssessBursts.py` |
| Burst checks panel, saved AI comments, wider Delete Cache, Help ([a895e57b](https://github.com/rsyncOSX/RawCull/commit/a895e57b4ede1d94707bb62f3f647381ecf8b6b2), [bd03c7ea](https://github.com/rsyncOSX/RawCull/commit/bd03c7eab6796d86287c72204c5127fdf6700ba3), [ec0a43fa](https://github.com/rsyncOSX/RawCull/commit/ec0a43fae7726b95163c34b54e4701df20bb48b2)) | `BurstChecks.swift`, `BurstChecksPanel.swift`, `AICommentStore.swift`, `PhotoAnalysisCaches.swift`, `CacheSettingsTab.swift`, `HelpTopic.swift`, `HelpContent.swift` |
| The soft-frame check ranks bursts, and the Subject Outline setting is removed ([fe0e264a](https://github.com/rsyncOSX/RawCull/commit/fe0e264a42f540982a2acf15dadcf86fcf28077b)) | `BurstWorkflowController+Grouping.swift`, `BurstReviewSessionModel.swift`, `SoftFrameCheck.swift`, `SharpnessScoringModel.swift`, `ScoringParametersSheetView.swift` |
| MCP publishes the final ranking ([074359db](https://github.com/rsyncOSX/RawCull/commit/074359db7dd3c30e26c347389a19f332a860d15e)) | `BurstWorkflowController+Grouping.swift` |
| Filmstrip identity per burst ([4c53bb2d](https://github.com/rsyncOSX/RawCull/commit/4c53bb2da38a081913563399084bf71480565d02)) | `BurstCullingWorkspaceView.swift` |

Two things came and went between the two baselines and are described only as history: the opening view's panel with scoring settings and models ([539f2248](https://github.com/rsyncOSX/RawCull/commit/539f224821866861d7278e14b3c1f087b5cd41f7), removed in [fe0e264a](https://github.com/rsyncOSX/RawCull/commit/fe0e264a42f540982a2acf15dadcf86fcf28077b)), and the time estimate for outline scoring ([aa1b6988](https://github.com/rsyncOSX/RawCull/commit/aa1b6988b19c8c96103dbaf1bcda61492c8fdf11)).

The changes of 19 December were written and documented in the same session, so this is not an independent review. The selector named no unmapped paths and no pin changes. Pages were searched for the removed and renamed symbols, labels and storage rules; the pages below needed a change. The others were not read again in full.

The full `RawCullTests` suite passed on the last source change (1,119 tests), as did the MCP helper tests, their Release build and the Python script tests. The smoke manifest expects 424 identifiers. `make release-check` and Thread Sanitizer were not run for this review. Not tried in the running app with real photos: the ranking of a checked burst, the filmstrip fix and a live MCP job.

| Page | Build 491 outcome |
| --- | --- |
| [burstgroup.md]({{< relref "/docs/bursts/grouping.md" >}}) | New: next-step bar, Burst checks, ranking a checked burst. Rewritten: AI comments and runs over many bursts |
| [aiassessment.md]({{< relref "/docs/ai/aiassessment.md" >}}) | Written against build 489; now in the review map. Panel, routes, ranking and saved comments |
| [detailsharpnessscoring.md]({{< relref "/docs/analysis/detailsharpnessscoring.md" >}}), [focusmask.md]({{< relref "/docs/analysis/focusmask.md" >}}), [closeups.md]({{< relref "/docs/bursts/closeups.md" >}}) | The outline measurement belongs to the check, not to catalog scoring |
| [cache.md]({{< relref "/docs/speed/cache.md" >}}), [filereadandwrite.md]({{< relref "/docs/basics/filereadandwrite.md" >}}), [security.md]({{< relref "/docs/basics/security.md" >}}) | AI comments, the next-step record, what Delete Cache removes |
| [airuntime.md]({{< relref "/docs/ai/airuntime.md" >}}), [photoaikit.md]({{< relref "/docs/reference/packages/photoaikit.md" >}}), [concurrency.md]({{< relref "/docs/speed/concurrency.md" >}}), [AI overview]({{< relref "/docs/ai/_index.md" >}}), [aiinrawcull.md]({{< relref "/docs/ai/aiinrawcull.md" >}}) | Who uses SAM 3, new owners, labels |
| [mcp.md]({{< relref "/docs/mcp/overview.md" >}}) | Soft frames in assessments, rankings that match the app |
| [viewer-architecture.md]({{< relref "/docs/basics/viewer-architecture.md" >}}) | Filmstrip identity |
| [internal API]({{< relref "/docs/reference/apidocs/rawcull-internal-api.md" >}}), [developer guide]({{< relref "/docs/reference/apidocs/rawcullapidoc.md" >}}) | New and removed calls, next step, Help, smoke count |
| [newfeatures.md]({{< relref "/docs/reference/newfeatures.md" >}}) | Two decisions on the soft-frame check reversed; the guided cull is mostly built |
| [_index.md]({{< relref "/docs/_index.md" >}}) | *What is new in 3.5.4*; baseline moved to build 491 |

**Baseline.** `data/documentation-review.json` now records build 491 at 074359db, with the previous commit 55f630d6, the unchanged 25 pins and a fresh hash for every page. AI Assessment is added to the map. Pages not edited for this build are marked delta-verified and keep their content and `lastmod`. XMPSidecarKit keeps its package revision as `reviewed_commit`.

## 3.5.4 build 487 review

On **17 December 2026** the review compared **RawCull 3.5.4 build 487**, commit [55f630d6](https://github.com/rsyncOSX/RawCull/commit/55f630d67314f9a40aa209b6aae8f0d46a38fb1b), with build 486 at [fff584d1](https://github.com/rsyncOSX/RawCull/commit/fff584d1ab5e8ecaf1dd8ce346e3cfd1ab072eb5). The commit is on `main` and the tag `v3.5.4-487` points to it. Both lockfiles are unchanged, so the 25 pins are those of build 486. The difference also contains the two commits after build 486 that were already recorded [below](#354-build-486-review); they do not change behavior.

| Change | Main paths |
| --- | --- |
| Restore ratings from the backup, stop a copy when sidecars cannot be written, damaged licence acceptance, chosen winner in Keep Top Two ([2a9ab979](https://github.com/rsyncOSX/RawCull/commit/2a9ab979cf20ce4138cebbbc094853a0c6a7fc65)) | `CullingModel.swift`, `ReadSavedFilesJSON.swift`, `XMPExchangeController.swift`, `CopyFilesView.swift`, `RawCullAIModelLicenceAcceptance.swift`, `BurstWorkflowController+Grouping.swift` |
| Burst state kept when a frame is rated, comparison reload (RC-03), early cancel of exports, whole-word check of comparison text, grid thumbnails of extended-range images ([72b0126a](https://github.com/rsyncOSX/RawCull/commit/72b0126a2b76a394a8808a60875601852ad993df)) | `ComparisonSessionModel.swift`, `CullingController+Ratings.swift`, `ExtractAndSaveJPGs.swift`, `ScanAndExtractJPGs.swift`, `ReviewEvidence.swift`, `GridThumbnailResizer.swift` |
| Indexing in batches, pruning of disk caches, model file hashes, retry of a failed provider, damaged MCP follow-up records ([82e45033](https://github.com/rsyncOSX/RawCull/commit/82e45033c48cbb8a393f0042263f5f6e08ee2e3c)) | `SimilarityScoringModel.swift`, `SharedMemoryCache.swift`, `DiskCacheManager.swift`, `RawCullAIModelFileHashes.swift`, `RawCullAIModelResourceManager.swift`, `AnalysisJobStore+FollowUps.swift` |
| rsync cleanup and output, scan order, similarity sort (RC-07), settings archive, Review storage, Qwen lifetime and queue, single-eye side, MCP file sizes and replay history ([7099ba1a](https://github.com/rsyncOSX/RawCull/commit/7099ba1a5bc2b50fdc8a1b87125555221fbf911e)) | `ExecuteCopyFiles.swift`, `ArgumentsSynchronize.swift`, `ItemizedOutput.swift`, `ScanFiles.swift`, `CatalogController+Loading.swift`, `SettingsViewModel.swift`, `ReviewArtifactStore.swift`, `QwenInferenceRuntime.swift`, `QwenGenerationGate.swift`, `EyeStateAnalyzer.swift`, `AnalysisJobStore.swift` |
| Build 487 ([55f630d6](https://github.com/rsyncOSX/RawCull/commit/55f630d67314f9a40aa209b6aae8f0d46a38fb1b)) | `README.md`, `project.pbxproj` |

The fixes were written and documented in the same session, so this is not an independent review. The selector named no unmapped paths and no pin changes. Pages were searched for the changed behavior; the pages below needed a change.

**A consequence to plan for.** The app now removes a downloaded model whose files differ from the pinned hashes. A new SAM 3 pack therefore needs a new app build, and build 487 cannot install it. The roadmap and the model recipe said otherwise and are corrected.

The full `RawCullTests` suite passed on the last fix commit (1,070 tests), as did the 22 MCP helper tests. The smoke manifest expects 419 identifiers. `make release-check` was not run for this review. Not tried in the running app: a real model download in a packaged build, a long indexing run and the idle unload of Qwen, which also has no automated test.

| Page | Build 487 outcome |
| --- | --- |
| [filereadandwrite.md]({{< relref "/docs/basics/filereadandwrite.md" >}}), [cache.md]({{< relref "/docs/speed/cache.md" >}}), [security.md]({{< relref "/docs/basics/security.md" >}}) | Recovery files, cache pruning, rsync cleanup |
| [burstgroup.md]({{< relref "/docs/bursts/grouping.md" >}}) | States kept when rating; chosen winner in Keep Top Two; removed a known limit that build 483 had fixed |
| [viewer-architecture.md]({{< relref "/docs/basics/viewer-architecture.md" >}}), [concurrency.md]({{< relref "/docs/speed/concurrency.md" >}}) | RC-03 fixed; RC-04 still open |
| [aiinrawcull.md]({{< relref "/docs/ai/aiinrawcull.md" >}}), [airuntime.md]({{< relref "/docs/ai/airuntime.md" >}}), [full-review.md]({{< relref "/docs/ai/full-review.md" >}}), [rawcullai.md]({{< relref "/docs/ai/rawcullai.md" >}}) | Model file check, Qwen lifetime and queue, Review inputs, packaging steps |
| [closeups.md]({{< relref "/docs/bursts/closeups.md" >}}), [mcp.md]({{< relref "/docs/mcp/overview.md" >}}), [xmpsidecarkit.md]({{< relref "/docs/reference/packages/xmpsidecarkit.md" >}}) | Single eye; follow-up records; **Copy Anyway** |
| [internal API]({{< relref "/docs/reference/apidocs/rawcull-internal-api.md" >}}), [developer guide]({{< relref "/docs/reference/apidocs/rawcullapidoc.md" >}}) | New recovery entry point, errors, troubleshooting, smoke count |
| [newfeatures.md]({{< relref "/docs/reference/newfeatures.md" >}}) | Fixes in build 487, RC findings, SAM 3 pack |
| [code-complexity.md]({{< relref "/docs/reference/code-complexity.md" >}}) | `SimilarityScoringModel` sizes; the other measurements were not repeated |
| [_index.md]({{< relref "/docs/_index.md" >}}) | *What is new in 3.5.4*; baseline moved to build 487 |

**Baseline.** `data/documentation-review.json` now records build 487 at 55f630d6, with the previous commit fff584d1, the unchanged 25 pins and a fresh hash for every page. The watch paths are unchanged. Pages not edited for this build are marked delta-verified and keep their content and `lastmod`. XMPSidecarKit keeps its package revision as `reviewed_commit`.

## 3.5.4 build 486 review

On **16 December 2026** the review compared **RawCull 3.5.4 build 486**, commit [fff584d1](https://github.com/rsyncOSX/RawCull/commit/fff584d1ab5e8ecaf1dd8ce346e3cfd1ab072eb5), with build 485 at [61b8a2b9](https://github.com/rsyncOSX/RawCull/commit/61b8a2b988a0b93b04563c383cb3c7d792b6e435). It was merged to `main` as [ff05e519](https://github.com/rsyncOSX/RawCull/commit/ff05e51936534b25e15bc49d290e1db7400dd2a7), where the tag `v3.5.4-486` first pointed. The tag was then moved to [5c514bc6](https://github.com/rsyncOSX/RawCull/commit/5c514bc6d6702f40a49fefbaacf1f4e0424c6581), which adds a formatting pass ([59dae14a](https://github.com/rsyncOSX/RawCull/commit/59dae14ac6e41df73e494edb5685dafcf5452f03)), a fix so that the test target compiles after it, and the removal of an unused initializer. The app behaves the same, so the reviewed commit is unchanged. Both lockfiles are unchanged, so the 25 pins are those of build 485.

| Change | Main paths |
| --- | --- |
| **Check for Soft Frames** on the burst screen, with badges, an evidence line and the keys C and V ([b18c154b](https://github.com/rsyncOSX/RawCull/commit/b18c154b)) | `SoftFrameCheck.swift`, `SoftFrameCache.swift`, `SubjectOutlineMeasurement.swift`, `BurstSoftFrames.swift`, `SoftFrameCheckButton.swift`, `BurstCullingWorkspaceView.swift` |
| The same check for the closest calls or all bursts, and the Burst Groups sidebar disabled during AI work ([d449e8ae](https://github.com/rsyncOSX/RawCull/commit/d449e8ae)) | `SoftFrameBatchBursts.swift`, `SoftFrameBatchCard.swift`, `BurstGroupsHomeView.swift` |
| The AI assessment card says what a run completed instead of offering **Dismiss** ([9e4a5adb](https://github.com/rsyncOSX/RawCull/commit/9e4a5adbdfaf1a9a7e7e18084849345e5b93230a)) | `BurstBatchAssessment.swift`, `BurstBatchAssessmentCard.swift` |
| Build 486 ([fff584d1](https://github.com/rsyncOSX/RawCull/commit/fff584d1ab5e8ecaf1dd8ce346e3cfd1ab072eb5)); `SyncReadmeVersion.sh` also keeps the build number in the README's tag commands ([3e617984](https://github.com/rsyncOSX/RawCull/commit/3e617984d782ab22517dcdec31a309f017b41b78)) | `README.md`, `project.pbxproj`, `SyncReadmeVersion.sh` |

The source was written and documented in the same session, so this is not an independent review. The selector named no unmapped paths and no pin changes. Pages were searched for the AI lease, SAM 3 users, the disk caches, burst keys, the disabled toolbar and the smoke count; the pages below needed a change.

`make test-full` passed with Thread Sanitizer (875 tests) before the build number was raised, and `make release-check` passed on the tagged merge. The smoke manifest expects 413 identifiers. The photographer tried the check for one burst and for many in the running app. The final completion messages, the sidebar lock and the stop when a burst is left were not seen in the app at this review.

| Page | Build 486 outcome |
| --- | --- |
| [burstgroup.md]({{< relref "/docs/bursts/grouping.md" >}}), [detailsharpnessscoring.md]({{< relref "/docs/analysis/detailsharpnessscoring.md" >}}), [newfeatures.md]({{< relref "/docs/reference/newfeatures.md" >}}) | The soft-frame check; the AI assessment card's closing message; the roadmap |
| [airuntime.md]({{< relref "/docs/ai/airuntime.md" >}}) | A third user of SAM 3 that holds the lease |
| [cache.md]({{< relref "/docs/speed/cache.md" >}}), [filereadandwrite.md]({{< relref "/docs/basics/filereadandwrite.md" >}}) | The soft-frame cache |
| [viewer-architecture.md]({{< relref "/docs/basics/viewer-architecture.md" >}}) | The keys C and V |
| [internal API]({{< relref "/docs/reference/apidocs/rawcull-internal-api.md" >}}), [developer guide]({{< relref "/docs/reference/apidocs/rawcullapidoc.md" >}}) | `SoftFrameCheck`, startup, smoke count |
| [_index.md]({{< relref "/docs/_index.md" >}}) | *What is new in 3.5.4*; baseline moved to build 486 |

**Baseline.** `data/documentation-review.json` now records build 486 at fff584d1, with the previous commit 61b8a2b9, the unchanged 25 pins and a fresh hash for every page. The watch paths are unchanged. Pages not edited for this build are marked delta-verified and keep their content and `lastmod`. XMPSidecarKit keeps its package revision as `reviewed_commit`.

## Roadmap merge, 16 December 2026

*Open Tasks* was merged into [Roadmap and Competition]({{< relref "/docs/reference/newfeatures.md" >}}), formerly *Features and Competition*. The old Open Tasks address redirects there, and older records below link to the merged page. Finished work is collected in its **Completed** section, the comparison is cut to five applications, and the next features are ranked again. The open RC findings, CI gaps and Review follow-ups were checked against the build 485 source; no app code changed, so the baseline stays at build 485. MCP and TestFlight items were carried over without a new test.

## 3.5.4 build 485 review

On **16 December 2026** the review compared **RawCull 3.5.4 build 485**, commit [61b8a2b9](https://github.com/rsyncOSX/RawCull/commit/61b8a2b988a0b93b04563c383cb3c7d792b6e435), with build 484 at [562f4350](https://github.com/rsyncOSX/RawCull/commit/562f43507ce57f9fa89abcb019c54e71f85c15c6). The tag `v3.5.4-485` is on its merge to `main`, [ba3d8384](https://github.com/rsyncOSX/RawCull/commit/ba3d8384b69b3816b87c397a58fe9e932d6150c0), with the same source. Both lockfiles are unchanged, so the 25 pins are those of build 484.

| Change | Main paths |
| --- | --- |
| A grid **Re-score** ranks the analysed bursts again, and **Possibly soft** compares current scores ([fbe48962](https://github.com/rsyncOSX/RawCull/commit/fbe48962ab71d7bfb819eabf06f39548b9686e6b)) | `BurstWorkflowController+Grouping.swift`, `CatalogController+Sharpness.swift`, `SharpnessScoringModel.swift`, `ImageItemView.swift`, `ComparisonPane.swift` |
| The help of the burst sort control no longer says that sharpness is always measured around the AF point ([fbe48962](https://github.com/rsyncOSX/RawCull/commit/fbe48962ab71d7bfb819eabf06f39548b9686e6b)) | `BurstWorkspaceHeader.swift` |
| Build 485 ([61b8a2b9](https://github.com/rsyncOSX/RawCull/commit/61b8a2b988a0b93b04563c383cb3c7d792b6e435)) | `README.md`, `project.pbxproj` |

The review read the full source diff from 562f4350 to 61b8a2b9. The selector named no unmapped paths and no pin changes. Pages were searched for re-scoring, burst ranking, the **Possibly soft** badge and the smoke count; the pages below needed a change.

`make test-full` passed with Thread Sanitizer on this source before it was committed. The two new tests in `BurstRankingRefreshTests` fail without the fix. The smoke manifest still expects 392 identifiers. RawCull-test was synced to this build and now measures outlines with the app's own code. The fix was not tried in the running app.

| Page | Build 485 outcome |
| --- | --- |
| [burstgroup.md]({{< relref "/docs/bursts/grouping.md" >}}), [detailsharpnessscoring.md]({{< relref "/docs/analysis/detailsharpnessscoring.md" >}}) | Ranking again after **Re-score**; the badge compares current scores |
| [internal API]({{< relref "/docs/reference/apidocs/rawcull-internal-api.md" >}}), [developer guide]({{< relref "/docs/reference/apidocs/rawcullapidoc.md" >}}) | `refreshBurstRankings(scoredFileIDs:)`, smoke count |
| [_index.md]({{< relref "/docs/_index.md" >}}) | *What is new in 3.5.4*; baseline moved to build 485 |

**Baseline.** `data/documentation-review.json` now records build 485 at 61b8a2b9, with the previous commit 562f4350, the unchanged 25 pins and a fresh hash for every page. The watch paths are unchanged. Pages not edited for this build are marked delta-verified and keep their content and `lastmod`. XMPSidecarKit keeps its package revision as `reviewed_commit`.

## 3.5.4 build 484 review

On **16 December 2026** the review compared **RawCull 3.5.4 build 484**, commit [562f4350](https://github.com/rsyncOSX/RawCull/commit/562f43507ce57f9fa89abcb019c54e71f85c15c6), with build 483 at [ea6a14db](https://github.com/rsyncOSX/RawCull/commit/ea6a14dbc8503a2a4872335c68d6d29846cde760). The tag `v3.5.4-484` is on its merge to `main`, [b1e405da](https://github.com/rsyncOSX/RawCull/commit/b1e405da077bb71c05cacf60c4017492a9591170), with the same source. The tag first pointed to [7401f5d7](https://github.com/rsyncOSX/RawCull/commit/7401f5d7868aee6e5f123433c2f1b60746696902) and was moved the same day, when this review found that the burst evidence still described outline scores as measured around the AF point. Both lockfiles are unchanged, so the 25 pins are those of build 483.

| Change | Main paths |
| --- | --- |
| Optional sharpness scoring inside the subject's outline, with its own signature, fallback, notice and **Possibly soft** label ([15e66f4b](https://github.com/rsyncOSX/RawCull/commit/15e66f4b92109330d008797a24d6fb7a81c0d1ba)) | `SubjectOutlineDetail.swift`, `SharpnessScoringModel.swift`, `SharpnessScoringModel+Outline.swift`, `RawCullAIModelRuntime.swift`, `RawCullIntelligenceRuntime.swift`, `ScoringParametersSheetView.swift`, `ImageItemView.swift` |
| A burst snapshot saved after a review decision carries the signature its scores were made with, not the current setting ([15e66f4b](https://github.com/rsyncOSX/RawCull/commit/15e66f4b92109330d008797a24d6fb7a81c0d1ba)) | `BurstWorkflowController+Grouping.swift`, `BurstAnalysisCoordinator.swift` |
| Build 484 ([76a9d864](https://github.com/rsyncOSX/RawCull/commit/76a9d86412d873a6a0570750c918b498aa24cd6a)) | `README.md`, `project.pbxproj` |
| Close Up cards, the recommendation text and the scan statistics name the outline, and a switched option marks older scores as out of date ([562f4350](https://github.com/rsyncOSX/RawCull/commit/562f43507ce57f9fa89abcb019c54e71f85c15c6)) | `BurstFrameEvidence.swift`, `BurstEvidenceComparability.swift`, `BurstCloseUpEvidence.swift`, `BurstRecommendationExplanation.swift`, `ScanStatsSheetView.swift` |

The review read the full source diff from ea6a14db to 562f4350. The selector named no unmapped paths and no pin changes. Pages were searched for the sharpness score and its region, the scoring signature, the burst snapshot, the users of SAM 3 and the smoke count; the pages below needed a change.

`make test-full` passed with Thread Sanitizer on 76a9d864. After the evidence fix the full RawCull test plan passed on 562f4350 without it. The smoke manifest expects 392 identifiers. The app's scoring code was run on 92 real photos through RawCull-test; the option was not tried in the running app. RawCull-test's copied sources were not synced to build 484.

| Page | Build 484 outcome |
| --- | --- |
| [detailsharpnessscoring.md]({{< relref "/docs/analysis/detailsharpnessscoring.md" >}}) | New section 11: the outline score, its fallback, signature, labels and measurement |
| [focusmask.md]({{< relref "/docs/analysis/focusmask.md" >}}), [concurrency.md]({{< relref "/docs/speed/concurrency.md" >}}) | The outline pass, its signature field and publication |
| [burstgroup.md]({{< relref "/docs/bursts/grouping.md" >}}), [closeups.md]({{< relref "/docs/bursts/closeups.md" >}}) | Ranking input, **Possibly soft**, snapshot signature, card wording |
| [AI Runtime]({{< relref "/docs/ai/airuntime.md" >}}), [PhotoAIKit]({{< relref "/docs/reference/packages/photoaikit.md" >}}) | Sharpness scoring as a second user of SAM 3 |
| [internal API]({{< relref "/docs/reference/apidocs/rawcull-internal-api.md" >}}), [developer guide]({{< relref "/docs/reference/apidocs/rawcullapidoc.md" >}}) | Outline properties, smoke count |
| [newfeatures.md]({{< relref "/docs/reference/newfeatures.md" >}}) | Measured soft-frame ranking, and what it means for the guided burst cull |
| [_index.md]({{< relref "/docs/_index.md" >}}) | *What is new in 3.5.4*; baseline moved to build 484 |

**Baseline.** `data/documentation-review.json` now records build 484 at 562f4350, with the previous commit ea6a14db, the unchanged 25 pins and a fresh hash for every page. The watch paths are unchanged. Pages not edited for this build are marked delta-verified and keep their content and `lastmod`. XMPSidecarKit keeps its package revision as `reviewed_commit`.

## 3.5.4 build 483 review

On **15 December 2026** the review compared **RawCull 3.5.4 build 483**, commit [ea6a14db](https://github.com/rsyncOSX/RawCull/commit/ea6a14dbc8503a2a4872335c68d6d29846cde760), with build 482 at [02d117d4](https://github.com/rsyncOSX/RawCull/commit/02d117d44d9714f5e1459c3e272daf5f31052637). The tag `v3.5.4-483` is on its merge to `main`, [0f1f206e](https://github.com/rsyncOSX/RawCull/commit/0f1f206e3ff728fc7c5d0308fcf234b2623e967f), which has the same files and is also the head of `version-3.5.4`. The tag was moved twice the same day: from [157b9158](https://github.com/rsyncOSX/RawCull/commit/157b91580d61b1ce05cf2d5e058c04cb11f69f9b) to ea6a14db to include the new burst labels, then to 0f1f206e when the branches were synced. Both lockfiles are unchanged, so the 25 pins are those of build 482. The tag `v3.5.4-482` on GitHub has since moved to d686a545, which differs from 02d117d4 only in `README.md` and `Scripts/VerifyAIImportBoundary.sh`.

| Change | Main paths |
| --- | --- |
| Sharpness is scored at 1,024 px or more; smaller saved sizes are raised when settings load ([c7944f78](https://github.com/rsyncOSX/RawCull/commit/c7944f78082c06371aaac473b077f29dca82d680)) | `SharpnessScoringOptions.swift`, `SettingsViewModel.swift`, `ScoringParametersSheetView.swift` |
| Keep Best and Keep Top Two no longer reject the other frames ([f035eb92](https://github.com/rsyncOSX/RawCull/commit/f035eb92d2000e66927657d273bd94d941eda7a0)) | `BurstWorkflowController+Grouping.swift` |
| RC-02: review marks saved with the ratings; burst cache files named by digest ([5fe2e055](https://github.com/rsyncOSX/RawCull/commit/5fe2e055175885cb57bd5b0ca54bdf229540ce48)) | `CullingModel.swift`, `SavedFiles.swift`, `BurstAnalysisCache.swift`, `CacheSettingsTab.swift` |
| Build 483, and README sections on scoring size and review marks ([157b9158](https://github.com/rsyncOSX/RawCull/commit/157b91580d61b1ce05cf2d5e058c04cb11f69f9b)) | `README.md`, `project.pbxproj` |
| Burst labels: *Sharpest* and *Clearly sharpest* for *Best* and *High confidence*, *ranking* for *Best Frame*; the grid badge filter recognises *Suggested* ([ea6a14db](https://github.com/rsyncOSX/RawCull/commit/ea6a14dbc8503a2a4872335c68d6d29846cde760)) | `BurstAnalysisModels.swift`, `BurstRecommendationExplanation.swift`, `BurstCloseUpEvidence.swift` and the views that show the labels |

The review read the full source diff from 02d117d4 to 157b9158 (22 paths, 35 candidate pages), then from 157b9158 to ea6a14db (23 paths, 25 candidate pages). The selector named no unmapped paths and no pin changes. Every page was searched for the scoring size, Keep Best and Keep Top Two, review marks, the burst cache, Delete Cache and the old labels; the pages below needed a change.

`make test-full` passed on the source of ea6a14db: 844 tests with Thread Sanitizer. The smoke manifest expects 386 identifiers. The changes were not tried in the running app. The measurements come from RawCull-test's `make burst-agreement`.

| Page | Build 483 outcome |
| --- | --- |
| [burstgroup.md]({{< relref "/docs/bursts/grouping.md" >}}) | New *Review Marks* section, one-click actions, what high confidence means and how it is labelled, cache file names |
| [closeups.md]({{< relref "/docs/bursts/closeups.md" >}}) | Badge, ranking score and *Why* wording |
| [detailsharpnessscoring.md]({{< relref "/docs/analysis/detailsharpnessscoring.md" >}}), [focusmask.md]({{< relref "/docs/analysis/focusmask.md" >}}) | 1,024 px default and minimum, with the measurement |
| [cache.md]({{< relref "/docs/speed/cache.md" >}}), [filereadandwrite.md]({{< relref "/docs/basics/filereadandwrite.md" >}}) | Marks survive Delete Cache |
| [internal API]({{< relref "/docs/reference/apidocs/rawcull-internal-api.md" >}}), [developer guide]({{< relref "/docs/reference/apidocs/rawcullapidoc.md" >}}) | Keep Best, Keep Top Two, troubleshooting, smoke count |
| [open-tasks.md]({{< relref "/docs/reference/newfeatures.md" >}}) | RC-02 and its product question closed |
| [newfeatures.md]({{< relref "/docs/reference/newfeatures.md" >}}) | Measured agreement added; the guided burst cull moved to rank 1 and eye state to rank 3 |
| [concurrency.md]({{< relref "/docs/speed/concurrency.md" >}}), [code-complexity.md]({{< relref "/docs/reference/code-complexity.md" >}}) | `CullingModel` also owns review marks; the size of `BurstWorkflowController` |
| [_index.md]({{< relref "/docs/_index.md" >}}) | The four changes listed under *What is new in 3.5.4*; baseline moved to build 483 |

**Baseline.** `data/documentation-review.json` now records build 483 at ea6a14db, with the previous commit 02d117d4, the unchanged 25 pins and a fresh hash for every page. The watch paths are unchanged. Pages not edited for this build are marked delta-verified and keep their content and `lastmod`. XMPSidecarKit keeps its package revision as `reviewed_commit`.

## 3.5.4 build 482 review

On **14 December 2026** the review compared **RawCull 3.5.4 build 482**, commit [02d117d4](https://github.com/rsyncOSX/RawCull/commit/02d117d44d9714f5e1459c3e272daf5f31052637), tagged `v3.5.4-482` on `main`, with build 481 at [aae5c498](https://github.com/rsyncOSX/RawCull/commit/aae5c4984f588307ccf343646d443260034a54fc). `version-3.5.4` ([f6f2b61e](https://github.com/rsyncOSX/RawCull/commit/f6f2b61e8bbd1cea929bb460303f7609b38c9388)) holds the same source. Both lockfiles are unchanged, so the 25 pins are those of build 481.

| Change | Main paths |
| --- | --- |
| People Ranking ranks frames with several faces: faces matched frame to frame by overlap (at least 0.3, one to one), the face-size check per face, each frame scored by its least detailed face relative to that face's best frame, and frames where any face has closed eyes moved last. A changed face count or an unmatched face stops the ranking and names the frame. `EyeStateResult.frameState` and `EyeStatePolicy.frame` replace `singleFaceState`; the face strip shows **N faces ready** instead of *Multiple faces detected* ([d8cd7148](https://github.com/rsyncOSX/RawCull/commit/d8cd71486e5b22c43f527fea520dbb25def9a7fd)) | `PeopleRankingPreview.swift`, `EyeState.swift`, `EyeAwarePeopleRanking.swift`, `BurstDetectedFacesView.swift`, `BurstWorkspaceFilmstrip.swift`, `BurstCloseUpTests.swift`, `EyeStateTests.swift` |
| Build 482 ([f6f2b61e](https://github.com/rsyncOSX/RawCull/commit/f6f2b61e8bbd1cea929bb460303f7609b38c9388)) | `README.md`, `project.pbxproj`: 3.5.4, build 482 |

**Findings that affect readers.** People Ranking no longer stops on a frame with several faces; it ranks groups, and one soft face or one blink spoils a group frame. The frame marked *Most face detail* is, for groups, the frame whose weakest face holds up best. The new alerts are *The number of faces changes at …* and *The faces in … could not be matched to the previous frame*. A face seen in only some frames, such as a passer-by, stops the ranking. The overlap tolerance is experimental and has not been measured on labelled group bursts. [Burst Groups]({{< relref "/docs/bursts/review.md" >}}#people-ranking-in-the-comparison-workspace), [Features and Competition]({{< relref "/docs/reference/newfeatures.md" >}}), [What is new in 3.5.4]({{< relref "/docs/reference/whats-new.md" >}}#what-is-new-in-354)

The review read the full source diff from aae5c498 to 02d117d4: nine paths. The selector named 28 candidate pages, no unmapped paths and no pin changes. Most pages were listed only because they watch `README.md`, the project file or whole folders such as `Intelligence/`, `RawCullTests/` or `Views/ComparisonGridView/`. Every candidate page was searched for People Ranking, the changed types and members, the face strip labels and the single-face rule; only the three pages below needed a change. The People Ranking and eye-state suites passed (28 tests). `make test-full` was not run for this build.

| Page | Build 482 outcome |
| --- | --- |
| [burstgroup.md]({{< relref "/docs/bursts/grouping.md" >}}) | People Ranking for groups: matching, weakest-face score, stop conditions; any closed face moves a frame last |
| [newfeatures.md]({{< relref "/docs/reference/newfeatures.md" >}}) | Application source moved to 02d117d4; groups in the capability table, the closed-eye verdict, rank 1 and the shipped eye-state table; a test step for group ranking |
| [_index.md]({{< relref "/docs/_index.md" >}}) | *What is new in 3.5.4* names build 482 and adds *People Ranking for groups*; a note under the reviewed baseline |

**RawCull-test.** The copied sources and tests were synced to build 482 ([80843acb](https://github.com/rsyncOSX/RawCull-test/commit/80843acb1ae0b526938b479e5447b656915a38f8)); `make check-drift` shows no changed copies. `EvaluatePeopleRanking.py --group` now also matches faces automatically the way the app does, moves closed-eye frames last, and reports whether the matching agrees with labelled tracks (group policy version 2, [1c334c15](https://github.com/rsyncOSX/RawCull-test/commit/1c334c1518e3b1b8313bb614addb9e9a85bda589)).

**Baseline.** `data/documentation-review.json` now records build 482 at 02d117d4 on `main`, with the previous commit aae5c498, the unchanged 25 pins and a fresh hash for every page. The watch paths are unchanged. Every page that carried aae5c498 as `reviewed_commit` now carries 02d117d4 and `reviewed_build: 482`; the 39 pages not edited for this build are marked delta-verified and keep their content and `lastmod`. XMPSidecarKit keeps its package revision as `reviewed_commit`.

## 3.5.4 build 481 retag review

On **14 December 2026** the tag `v3.5.4-481` moved from [2c0c483b](https://github.com/rsyncOSX/RawCull/commit/2c0c483bf71b993bab795ca8f0f1bd955261b425) to [aae5c498](https://github.com/rsyncOSX/RawCull/commit/aae5c4984f588307ccf343646d443260034a54fc) on `main`; `version-3.5.4` ([51971141](https://github.com/rsyncOSX/RawCull/commit/51971141a5bd819ed8a4e8ab1d196d012dcc2c50)) holds the same source. Version and build stay 3.5.4 (481), and both lockfiles are unchanged. The delta has two parts:

| Change | Source |
|---|---|
| Review fixes in caching, scanning and Combined Review ([1069f980](https://github.com/rsyncOSX/RawCull/commit/1069f980c8950122695134f82794f626377da803)) | `Actors/`, `Intelligence/CombinedReview/`, `EyeStateLoader`, `SubjectMasks/`, `ObjectInstanceDeduplicator`, `SettingsViewModel` |
| `SimilarityScoringModel` refactor: semantic forwarding layer removed ([87e7fa19](https://github.com/rsyncOSX/RawCull/commit/87e7fa19)), burst grouping moved to `SimilarityBurstGroupingModel` ([8f831c32](https://github.com/rsyncOSX/RawCull/commit/8f831c32)) | `Intelligence/Similarity/`, `Intelligence/SemanticSearch/`, callers and tests |

The review read the full diff from 2c0c483b to aae5c498. The selector named 29 candidate pages, no unmapped paths and no pin changes. Many pages were listed only because they watch whole folders such as `Intelligence/` or `RawCullTests/`; they were searched for every changed type, member and behaviour and needed no change. Not documented anywhere, so not added: the subject-priority mask decoding, the AF-point clamp and the `CGContext` buffer fixes. `make test-full` (full test plan with Thread Sanitizer) passed on the refactor branch: 830 of 830 tests.

| Page | Retag outcome |
|---|---|
| [Code Complexity]({{< relref "/docs/reference/code-complexity.md" >}}) | Remeasured at aae5c498; `SimilarityScoringModel` now ~730 lines; its follow-up recorded as done |
| [Burst Groups]({{< relref "/docs/bursts/grouping.md" >}}) | Grouping state owner `SimilarityBurstGroupingModel`; stale eye states from an older face detector skipped |
| [Concurrency]({{< relref "/docs/speed/concurrency.md" >}}) | Ownership table split for the grouping model |
| [Documentation index]({{< relref "/docs/_index.md" >}}) | Baseline moved to aae5c498; fixes and code structure added to *What is new in 3.5.4* |
| [AI Models in RawCull]({{< relref "/docs/ai/aiinrawcull.md" >}}), [internal API]({{< relref "/docs/reference/apidocs/rawcull-internal-api.md" >}}), [PhotoAIKit]({{< relref "/docs/reference/packages/photoaikit.md" >}}) | Forwarding API removed; grouping model linked |
| [Open Tasks]({{< relref "/docs/reference/newfeatures.md" >}}) | Thread Sanitizer run done; `SimilarityScoringModel` split partly done |
| [Memory Pressure]({{< relref "/docs/speed/memorypressure.md" >}}), [Cache]({{< relref "/docs/speed/cache.md" >}}) | Warning floors at 50 MiB and 16 MiB; critical caps the grid too; cleanup deletes only cache-named files |
| [Thumbnails]({{< relref "/docs/basics/thumbnail.md" >}}), [File Read and Write]({{< relref "/docs/basics/filereadandwrite.md" >}}) | Hidden files skipped by discovery; preload supersession; focus points cleared per scan; settings snapshot waits for the load |
| [Close Up]({{< relref "/docs/bursts/closeups.md" >}}) | Eye-state cache tied to the face detector revision |
| [Full Review Execution]({{< relref "/docs/ai/full-review.md" >}}) | Cancellation of the stopped run only, required mask writes, fresh file identity, source-unavailable failure, replacement of undecodable records |
| [New Features]({{< relref "/docs/reference/newfeatures.md" >}}) | Application source moved to aae5c498 |

**Baseline.** `data/documentation-review.json` records build 481 at aae5c498 on `main`, with the previous commit 2c0c483b, the unchanged 25 pins and a fresh hash for every page. Code Complexity also watches `SimilarityBurstGroupingModel.swift`. Every page that carried 2c0c483b as `reviewed_commit` now carries aae5c498; unedited pages keep their content and `lastmod`.

## 3.5.4 build 481 review

On **13 December 2026** the review compared **RawCull 3.5.4 build 481**, commit [2c0c483b](https://github.com/rsyncOSX/RawCull/commit/2c0c483bf71b993bab795ca8f0f1bd955261b425), tagged `v3.5.4-481` and on `version-3.5.4` and `main`, with build 480, [40a6dbf0](https://github.com/rsyncOSX/RawCull/commit/40a6dbf0221913a52bdd5af257f68cc77a2a9a4c). It first documented the eye-state feature, then reviewed the rest of the delta and moved the baseline. The MCP helper lockfile is unchanged.

| Change | Main paths |
| --- | --- |
| Eye state per detected face: Vision eye-contour aperture plus an optional Qwen check of the eye line, a badge on the face strip, closed-eye frames last in People Ranking, a Settings › AI toggle and a pause while the lease is held ([6d10b369](https://github.com/rsyncOSX/RawCull/commit/6d10b36912f0210b4dda5996da23d6b2e8c56d5a)) | `RawCull/Intelligence/EyeState/`, `PeopleRankingPreview.swift`, `CombinedReviewLease.swift`, `RawCullAISettingsModel.swift`, `BurstDetectedFacesView.swift`, `BurstCullingWorkspaceView.swift`, `AISettingsTab.swift` |
| Review report-selection retries name the single-ID rule; failed-synthesis reports keep coverage limitations ([62655abb](https://github.com/rsyncOSX/RawCull/commit/62655abb2ffa34fd49381bdb4cac5f3a8a0f94f6)) | `CombinedReviewResponse.swift`, `CombinedReviewExecution.swift` |
| Nine pins updated (EventSource 1.6.1, PhotoAnalysisKit 1.4.3, swift-asn1 1.7.6, swift-collections 1.7.7, swift-huggingface 1.0.2, swift-jinja 3.4.0, swift-log 1.18.0, swift-nio 2.106.0, swift-system 1.9.1) ([0229ceef](https://github.com/rsyncOSX/RawCull/commit/0229ceef3db3fceb7943b42ea884f7faf9c939cb)) | `Package.resolved` |
| Opt-in performance, installed-model and release tests, their schemes, test plans, Make targets and scripts moved to [RawCull-test](https://github.com/rsyncOSX/RawCull-test) ([92474c02](https://github.com/rsyncOSX/RawCull/commit/92474c02b516e41750d29dcdf233a3cb50a280db), [1628d9f3](https://github.com/rsyncOSX/RawCull/commit/1628d9f30d4e941914b3b80e8c9f33f0e5288a7e)); the smoke manifest expects 385 identifiers; release tags name the build and uploads use the project build number ([53be8ed1](https://github.com/rsyncOSX/RawCull/commit/53be8ed1c3d1f4446bade42cb368b2ecbb88a7cc), [2c0c483b](https://github.com/rsyncOSX/RawCull/commit/2c0c483bf71b993bab795ca8f0f1bd955261b425)) | `Makefile`, `RawCullPerformanceTests/`, `RawCullReleaseTests/`, `Scripts/`, `*.xctestplan`, `xcschemes/`, `README.md` |
| Version and build ([3780907c](https://github.com/rsyncOSX/RawCull/commit/3780907c153dfeacffae4f40d1898b5a73eef957), [18ca981c](https://github.com/rsyncOSX/RawCull/commit/18ca981c719bd1128fcc809563a40665ecb34b90)) | `README.md`, `project.pbxproj`: 3.5.4, build 481 |

**Findings that affect readers.** Faces now carry an eye state, and People Ranking moves closed-eye frames last. Qwen has a fourth in-app caller that never takes the lease but pauses while it is held. Features and Competition moved eye state from the largest gap to a shipped first version, and rank 1 is now to finish it. The opt-in `make combinedreviewtest`, `combinedinputstest`, `combinedselectiontest`, `releasesharpnesstest`, `releaseafcomparison` and `catalog-performance` targets, and the catalog benchmark scripts, are no longer in RawCull; the site pointed to them there. The smoke count was 382. The release tag was `v<marketing version>`; it is now `v<version>-<build>`. A Review report that failed synthesis no longer drops its coverage limitations. [Developer guide]({{< relref "/docs/reference/apidocs/rawcullapidoc.md" >}}#tests-and-release-checks), [Performance]({{< relref "/docs/speed/performance.md" >}}#run-the-catalog-benchmark), [Full Review Execution]({{< relref "/docs/ai/full-review.md" >}}) [Close Up]({{< relref "/docs/bursts/closeups.md" >}}#eye-state-on-human-faces), [Burst Groups]({{< relref "/docs/bursts/review.md" >}}#people-ranking-in-the-comparison-workspace), [AI Runtime]({{< relref "/docs/ai/airuntime.md" >}}#shared-inference-the-lease-and-the-generation-gate), [Features and Competition]({{< relref "/docs/reference/newfeatures.md" >}})

The review read the full source diff from 40a6dbf0 to 2c0c483b. The selector named 34 candidate pages and three unmapped paths, the deleted `CatalogPerformance`, `ReleaseObjects` and `ReleaseSharpness` test plans; they are covered under the developer guide and the AI model recipe. Pages listed only for the README, the project file, the deleted schemes or test files, or the eye-state views were read for statements about those and needed no change. PhotoAnalysisKit 1.4.3 adds only `Tools/CatalogEvaluation`; its library diff from 1.4.2 is empty. The transitive pin updates touch no documented behaviour. Tests were not run for this review.

**Baseline.** `data/documentation-review.json` now records build 481 at 2c0c483b on `version-3.5.4`, with the previous commit 40a6dbf0, the 25 pins of the build 481 lockfile and a fresh hash for every page. Close Up and Burst Groups now also watch `RawCull/Intelligence/EyeState/*`. Every page carries `reviewed_build: 481`. The pages in the table below were edited; the others are delta-verified, with content and `lastmod` as reviewed at build 480. XMPSidecarKit keeps its package revision as `reviewed_commit`.

| Page | Build 481 outcome |
| --- | --- |
| [closeups.md]({{< relref "/docs/bursts/closeups.md" >}}) | Added *Eye state on human faces* and the badge in the face tile row |
| [burstgroup.md]({{< relref "/docs/bursts/grouping.md" >}}) | People Ranking moves closed-eye frames last |
| [ai/airuntime.md]({{< relref "/docs/ai/airuntime.md" >}}) | Eye state as a Qwen caller paused by the lease; the Settings toggle |
| [ai/aiinrawcull.md]({{< relref "/docs/ai/aiinrawcull.md" >}}) | Added the `EyeState` folder and Qwen's eye-state job |
| [newfeatures.md]({{< relref "/docs/reference/newfeatures.md" >}}) | Eye state shipped; capability tables, verdicts and rank 1 updated |
| [_index.md]({{< relref "/docs/_index.md" >}}) | Added *What is new in 3.5.4*, moved the baseline to build 481 and the smoke count to 385 |
| [ai/full-review.md]({{< relref "/docs/ai/full-review.md" >}}) | The single-ID selection rule and coverage limitations on a failed-synthesis report |
| [ai/rawcullai.md]({{< relref "/docs/ai/rawcullai.md" >}}) | The installed-model probes and release test plans moved to RawCull-test |
| [apidocs/rawcullapidoc.md]({{< relref "/docs/reference/apidocs/rawcullapidoc.md" >}}) | Smoke count 385, opt-in tests in RawCull-test, per-build release tag and upload build number |
| [performance.md]({{< relref "/docs/speed/performance.md" >}}) | The catalog benchmark runs from RawCull-test |
| [detailsharpnessscoring.md]({{< relref "/docs/analysis/detailsharpnessscoring.md" >}}) | `releaseafcomparison` and its guide moved to RawCull-test |
| [open-tasks.md]({{< relref "/docs/reference/newfeatures.md" >}}) | The SAM 3 qualification probes run in RawCull-test |
| [packages/_index.md]({{< relref "/docs/reference/packages/_index.md" >}}) | Pin table moved to build 481; nine pins changed |
| [packages/photoanalysiskit.md]({{< relref "/docs/reference/packages/photoanalysiskit.md" >}}) | Noted 1.4.3 and the moved AF comparison |

## 3.5.3 build 480 follow-up

On **10 December 2026** the review compared **RawCull 3.5.3 build 480**, commit [40a6dbf0](https://github.com/rsyncOSX/RawCull/commit/40a6dbf0221913a52bdd5af257f68cc77a2a9a4c), with build 478, [108c4fa5](https://github.com/rsyncOSX/RawCull/commit/108c4fa5d851c39b1f123cb9ed4e4058b860aec3). The `v3.5.3` tag, `version-3.5.3` and `main` now point to 40a6dbf0. Both lockfiles are unchanged.

| Change | Main paths |
| --- | --- |
| An unchanged Settings refresh no longer stops the AI task holding the lease or unloads Qwen; a cancelled or interrupted burst AI assessment can **Continue** with the bursts it had not finished ([485f0cad](https://github.com/rsyncOSX/RawCull/commit/485f0cad118503b42f22873964c18c49ca0e7b24)) | `CombinedReviewLease.swift`, `RawCullAISettingsModel.swift`, `BurstBatchAssessment.swift`, `BurstBatchAssessmentCard.swift`, `BurstGroupsHomeView.swift`, `BurstBatchAssessmentTests.swift` |
| Version and build ([9a6830e2](https://github.com/rsyncOSX/RawCull/commit/9a6830e238f2fed5bcf3ef8ce04c516e3bc41d9c), [40a6dbf0](https://github.com/rsyncOSX/RawCull/commit/40a6dbf0221913a52bdd5af257f68cc77a2a9a4c)) | `README.md`, `project.pbxproj`: 3.5.3, build 480 |

**Findings that affect readers.** The site said a model refresh started elsewhere, for example from Settings, stops a running AI task. Since build 480 that holds only when the model locations changed. Opening the Cache or AI tab during a run now only rescans saved burst evidence. A cancelled burst AI assessment could only start over; it now offers **Continue (N left)**. The confirmation for starting over reads **Clear and Start Over**. [Burst Groups]({{< relref "/docs/bursts/checks.md" >}}#continue-a-cancelled-run), [AI Runtime]({{< relref "/docs/ai/airuntime.md" >}}#an-unchanged-refresh-leaves-a-running-task-alone)

The review read the full source diff from 108c4fa5 to 40a6dbf0; the project file changed only `CURRENT_PROJECT_VERSION`. The selector named 29 candidate pages and no unmapped paths. Twelve of them were listed only for the README or the project file. The other 17 watch the lease, the Settings model or the burst batch, and their text about those was read against the diff. Only the pages in the table below needed a change. Tests were not run for this review.

**Baseline.** The baseline in `data/documentation-review.json` now records build 480 at 40a6dbf0, with the previous commit 108c4fa5, the same 25 pins and a fresh hash for every page. Every page carries `reviewed_build: 480`. The pages in the table below were edited. The others are delta-verified: their scope names what was checked, and their content and `lastmod` are as reviewed at build 478. XMPSidecarKit keeps its package revision as `reviewed_commit`.

| Page | Build 480 outcome |
| --- | --- |
| [burstgroup.md]({{< relref "/docs/bursts/grouping.md" >}}) | Added *Continue a cancelled run*, the Settings refresh exception and the **Clear and Start Over** label |
| [ai/airuntime.md]({{< relref "/docs/ai/airuntime.md" >}}) | Added the unchanged-refresh deferral and the batch's Continue path |
| [apidocs/rawcull-internal-api.md]({{< relref "/docs/reference/apidocs/rawcull-internal-api.md" >}}) | Added `resumablePlan`, `remainingBursts`, `canResume`, `resume` and `discardResumableRun` |
| [_index.md]({{< relref "/docs/_index.md" >}}) | Moved the 3.5.3 commit to build 480 and added the burst AI assessment row |
| [packages/_index.md]({{< relref "/docs/reference/packages/_index.md" >}}) | Moved the pin table to build 480; no pin changed |
| [update.md]({{< relref "/docs/reference/update.md" >}}) | This section |

## 3.5.3 build 478 full-site review

On **10 December 2026** every page was checked against **RawCull 3.5.3 build 478**, commit [108c4fa5](https://github.com/rsyncOSX/RawCull/commit/108c4fa5d851c39b1f123cb9ed4e4058b860aec3), tagged `v3.5.3` and on `version-3.5.3` and `main`. The previous full-site baseline was 3.5.1 build 472, [6f2fc03e](https://github.com/rsyncOSX/RawCull/commit/6f2fc03ed7dcb0faf693a96a55e1ae31af39b7b7). This review covers the whole delta between them: 34 commits, 112 files. The 3.5.2 and 3.5.3 passes below had already checked the pages those releases changed most. This pass checked the rest and moved the baseline in `data/documentation-review.json` to build 478 with all 25 pins.

### Method

- The selector named 39 candidate pages and no unmapped paths. Its page map was stale: two entries pointed to a `newfeatures/` folder that no longer exists, and Open Tasks and XMPSidecarKit had no entry. The map now has one entry per page.
- For every page, each RawCull source link was compared with build 478. Where the linked file had changed, the text around the link was read against the diff. Links stay at the revision they were checked at unless the text was edited.
- Every Swift name that exists at build 472 and not at build 478 was searched for in the site. The only hits are deliberate history (`advanceToNextBurstGroup`, `loadMissingAFPointScores`, `handleSharpnessSortingChange`, `afPointScores`).
- Each open task and open source finding was checked against build 478 source.
- Package checkouts were compared with the pins. All match; RawCullCore has one unreleased doc-comment commit after 1.1.5.

### Findings that affect readers

- **Grid sharpness order.** The developer guide said similarity ordering takes precedence over sharpness ordering in the grid. Since 3.5.2 the grid has no sharpness order. [Developer guide]({{< relref "/docs/reference/apidocs/rawcullapidoc.md" >}})
- **Smoke manifest.** Two pages said 384 smoke tests. Build 478 expects 382, after the sharpness sort tests were removed ([67427c37](https://github.com/rsyncOSX/RawCull/commit/67427c378c481d96896eef5f58b1dc15721cc37b)). [Developer guide]({{< relref "/docs/reference/apidocs/rawcullapidoc.md" >}}), [Documentation index]({{< relref "/docs/_index.md" >}})
- **Copy startup.** With **Copy XMP sidecars** on, copying acquires the source scope before it writes the include list and adds existing sidecar names to it. The file and synchronous-code pages described the 3.5.1 order. [File Read and Write]({{< relref "/docs/basics/filereadandwrite.md" >}}), [Synchronous Code]({{< relref "/docs/speed/heavy.md" >}})
- **Burst normalization.** The RawCullCore page called the first sharpness term catalog-normalized. RawCull now passes each burst's own best score. [RawCullCore]({{< relref "/docs/reference/packages/rawcullcore.md" >}}#72-score-each-candidate)
- **Open tasks.** The `periphery` run is done. [Open Tasks]({{< relref "/docs/reference/newfeatures.md" >}})
- **Package layout.** The module guide described PhotoEvidenceKit 1.1.5; 1.1.6 adds the evidence value and its views. [Package Modules]({{< relref "/docs/reference/packages/package-modules.md" >}})
- **Complexity figures.** `BurstCullingWorkspaceView.swift` grew from about 590 to about 710 lines; the page now says which figures moved. [Code Complexity]({{< relref "/docs/reference/code-complexity.md" >}})

### Validation and limits

The review read source diffs, not running code. The app tests were not run and the site was not built with Hugo. Package sources were not reread unless their pin moved; PhotoAIKit, RawParserKit and RawCullCore guides keep their earlier audits. The code complexity measurements were not repeated; only file line counts were. Competitor research in Features and Competition keeps its date, 5 November 2026. Every page now carries `reviewed_build: 478`. A "Delta-verified" scope means the page was checked and needed no content change.

### Page dispositions at build 478

| Page | Outcome |
| --- | --- |
| [_index.md]({{< relref "/docs/_index.md" >}}) | Moved the full-site baseline to 3.5.3 build 478, with the 3.5.3 and 3.5.2 change tables and the smoke count. |
| [ai/_index.md]({{< relref "/docs/ai/_index.md" >}}) | Delta-verified against 3.5.3 build 478: Review, AI Assessment and model downloads are unchanged in behavior; the linked decision record is history. |
| [ai/aiinrawcull.md]({{< relref "/docs/ai/aiinrawcull.md" >}}) | Delta-verified against 3.5.3 build 478: Review results now carry a revision and masks are indexed, but the mask lookup still uses the last displayed result; Periphery removals touched no named API. |
| [ai/airuntime.md]({{< relref "/docs/ai/airuntime.md" >}}) | Delta-verified against 3.5.3 build 478: the runtime, MCP follow-up and batch assessment paths changed only by Periphery removals. |
| [ai/full-review.md]({{< relref "/docs/ai/full-review.md" >}}) | Delta-verified against 3.5.3 build 478: the Full run is unchanged; the PhotoAIKit and Core AI pins are the same. |
| [ai/rawcullai.md]({{< relref "/docs/ai/rawcullai.md" >}}) | Delta-verified against 3.5.3 build 478: model packs, the provenance catalog and the probe targets are unchanged. |
| [apidocs/_index.md]({{< relref "/docs/reference/apidocs/_index.md" >}}) | Delta-verified against 3.5.3 build 478: the reading route is unchanged. |
| [apidocs/rawcull-internal-api.md]({{< relref "/docs/reference/apidocs/rawcull-internal-api.md" >}}) | Replaced advanceToNextBurstGroup with the 3.5.3 open-burst helpers and added the catalog lookups and zoom flag. Build 478 removed DisplayReadyImage. |
| [apidocs/rawcullapidoc.md]({{< relref "/docs/reference/apidocs/rawcullapidoc.md" >}}) | Rechecked against build 478: removed the grid sharpness ordering, added XMPSidecarKit and XMP sidecars, and moved the smoke count to 382. |
| [burstgroup.md]({{< relref "/docs/bursts/grouping.md" >}}) | Delta-verified against 3.5.3 build 478: 3.5.3 build 478 changed only a compile detail in BurstCullingWorkspaceView; content as reviewed at build 477. |
| [cache-accounting.md]({{< relref "/docs/speed/cache-accounting.md" >}}) | Delta-verified against 3.5.3 build 478: cache accounting is unchanged; Periphery removed the unused prune wrappers in SharedMemoryCache. |
| [cache.md]({{< relref "/docs/speed/cache.md" >}}) | Delta-verified against 3.5.3 build 478: cache layers, the burst snapshot schema 9 and the purge are unchanged; Periphery removed unused prune wrappers. |
| [closeups.md]({{< relref "/docs/bursts/closeups.md" >}}) | Delta-verified against 3.5.3 build 478: the burst evidence on each card is unchanged since 3.5.2; 3.5.3 changed burst browsing, not Close Up. |
| [code-complexity.md]({{< relref "/docs/reference/code-complexity.md" >}}) | Rechecked against 3.5.3 build 478: the measurements stay at build 472; added a note on which figures moved, from a file-level line count. |
| [concurrency.md]({{< relref "/docs/speed/concurrency.md" >}}) | Delta-verified against 3.5.3 build 478: actor ownership, the Vision gate and scoring coalescing are unchanged; 3.5.2 changed the sharpness key, not its scheduling. |
| [detailsfocusmask.md]({{< relref "/docs/analysis/detailsfocusmask.md" >}}) | Delta-verified against 3.5.3 build 478: edited for PhotoAnalysisKit 1.4.2 in the 3.5.2 review; no linked source changed since. |
| [detailsharpnessscoring.md]({{< relref "/docs/analysis/detailsharpnessscoring.md" >}}) | Delta-verified against 3.5.3 build 478: unchanged since build 477. |
| [filereadandwrite.md]({{< relref "/docs/basics/filereadandwrite.md" >}}) | Rechecked against 3.5.3 build 478: XMP sidecars and exchange state (3.5.2), and the copy startup order with sidecar names. |
| [focusmask.md]({{< relref "/docs/analysis/focusmask.md" >}}) | Delta-verified against 3.5.3 build 478: unchanged since build 477. |
| [heavy.md]({{< relref "/docs/speed/heavy.md" >}}) | Rechecked against 3.5.3 build 478: added the XMP sidecar existence checks to rsync startup; the rest is unchanged. |
| [mcp.md]({{< relref "/docs/mcp/overview.md" >}}) | Delta-verified against 3.5.3 build 478: the tool flow and helper are unchanged; Periphery removed two unused accessors and a follow-up helper that the page does not name. |
| [memorypressure.md]({{< relref "/docs/speed/memorypressure.md" >}}) | Delta-verified against 3.5.3 build 478: pressure handling is unchanged. |
| [newfeatures.md]({{< relref "/docs/reference/newfeatures.md" >}}) | Delta-verified against 3.5.3 build 478: the 3.5.3 burst browsing and map do not change a ranked gap; competitor evidence remains dated 5 November. |
| [open-tasks.md]({{< relref "/docs/reference/newfeatures.md" >}}) | Rechecked every task against 3.5.3 build 478: the Periphery run is done, RC-06 is narrower, and everything else is still open. |
| [packages/_index.md]({{< relref "/docs/reference/packages/_index.md" >}}) | Moved the pin table to build 478: 3.5.2 updated three pins and added XMPSidecarKit (25 pins); 3.5.3 builds 477 and 478 changed none. |
| [packages/package-modules.md]({{< relref "/docs/reference/packages/package-modules.md" >}}) | Rechecked against 3.5.3 build 478: moved the manifest link to PhotoEvidenceKit 1.1.6 (manifest unchanged) and completed the source tree. |
| [packages/photoaikit.md]({{< relref "/docs/reference/packages/photoaikit.md" >}}) | Delta-verified against 3.5.3 build 478: the 3.1.0 pin is unchanged and the package sources were not reread. |
| [packages/photoanalysiskit.md]({{< relref "/docs/reference/packages/photoanalysiskit.md" >}}) | Delta-verified against 3.5.3 build 478: the 1.4.2 pin is unchanged; the 1.4.1 walkthrough was not reread. |
| [packages/photoevidencekit.md]({{< relref "/docs/reference/packages/photoevidencekit.md" >}}) | Delta-verified against 3.5.3 build 478: the 1.1.6 pin is unchanged. |
| [packages/rawcullcore.md]({{< relref "/docs/reference/packages/rawcullcore.md" >}}) | Rechecked against 3.5.3 build 478: the 1.1.5 pin is unchanged; noted that RawCull now passes each burst's own best score as maxScore. |
| [packages/rawparserkit.md]({{< relref "/docs/reference/packages/rawparserkit.md" >}}) | Delta-verified against 3.5.3 build 478: the 1.3.3 pin is unchanged and the package sources were not reread. |
| [packages/xmpsidecarkit.md]({{< relref "/docs/reference/packages/xmpsidecarkit.md" >}}) | XMPSidecarKit 1.0.0 sources and tests read in full. The integration section describes RawCull at 2c8db3b0dd9f6705bd75740baac4fb5d895ecfa6, the first commit that pins the package, and the banner fix at ee94765614770da0bac0ffa571bef1837f3a5d57. Integration links rechecked against RawCull 3.5.3 build 478 (108c4fa5): only formatting and the Show Burst Map menu item changed in the linked files. |
| [performance.md]({{< relref "/docs/speed/performance.md" >}}) | Added the 3.5.3 main-thread changes, the build 478 revert of display-ready images, and what they leave unmeasured. Recorded measurements are unchanged. |
| [pushpull.md]({{< relref "/docs/reference/pushpull.md" >}}) | Delta-verified against 3.5.3 build 478: no linked source changed. |
| [raw-inspection.md]({{< relref "/docs/analysis/raw-inspection.md" >}}) | Delta-verified against 3.5.3 build 478: renderer, registry and session are unchanged; the 3.5.3 zoom flag is described in Viewer Architecture. |
| [security.md]({{< relref "/docs/basics/security.md" >}}) | Delta-verified against 3.5.3 build 478: the XMP sidecar scope row was added for 3.5.2; copy scopes and cleanup are unchanged. |
| [sonymakernoteparser.md]({{< relref "/docs/analysis/sonymakernoteparser.md" >}}) | Delta-verified against 3.5.3 build 478: RawParserKit 1.3.3 is still pinned. |
| [thumbnail.md]({{< relref "/docs/basics/thumbnail.md" >}}) | Delta-verified against 3.5.3 build 478: the scan pipeline and caches are unchanged; the grid lost its sharpness sort and FullSizePreviewLoader its single-use protocol. |
| [viewer-architecture.md]({{< relref "/docs/basics/viewer-architecture.md" >}}) | Added the 3.5.3 zoom gesture observation boundary and recorded the build 478 revert of display-ready zoom and loupe images; the rest is unchanged from build 472. |
| [update.md]({{< relref "/docs/reference/update.md" >}}) | This section, and the build 478 follow-up below. |

The four site pages (home, About, site information and search) were checked too and need no change. Their records are in the manifest.

## 3.5.3 build 478 follow-up

On **10 December 2026** the review compared **RawCull 3.5.3 build 478**, commit [108c4fa5](https://github.com/rsyncOSX/RawCull/commit/108c4fa5d851c39b1f123cb9ed4e4058b860aec3), with build 477, [62f18549](https://github.com/rsyncOSX/RawCull/commit/62f18549738f9db9c3cbe6715959424d29d00706). The `v3.5.3` tag, `version-3.5.3` and `main` now point to 108c4fa5. The lockfile is unchanged.

| Change | Main paths |
| --- | --- |
| Revert of the display-ready zoom and loupe images (a365d498, 06aec773), because they caused problems with JPG loading ([75aea8f3](https://github.com/rsyncOSX/RawCull/commit/75aea8f3f0ebdcef09ab2a43337cb12e583fbb3a)) | `DisplayReadyImage.swift` removed; `ZoomPreviewHandler.swift`, `ZoomOverlayModel.swift`, `ZoomOverlayView.swift`, `LoupeSessionModel.swift`, `LoupeImageContent.swift`, `LoupeSessionModelTests.swift` |
| Compact toolbar width read before the `Sendable` geometry closure, a compile fix with no behavior change | `BurstCullingWorkspaceView.swift` |
| Version and build | `README.md`, `project.pbxproj`: 3.5.3, build 478 |

**Finding that affects readers.** The site described zoom and loupe drawing a prepared copy of each image off the main thread. Build 478 draws the loaded image again, so the decode or color conversion is back on the main thread. Viewer Architecture, Performance, the Internal API and the 3.5.3 table on the home page now say so, and keep the build 477 attempt as history. [Viewer Architecture]({{< relref "/docs/basics/viewer-architecture.md" >}}#follow-a-slow-image)

The review read the full source diff from 62f18549 to 108c4fa5 and searched the site for every removed name (`DisplayReadyImage`, `displayCGImage`, `displayEmbeddedJPGImage`, `displayDevelopedRAWImage`). No other page named them. The zoom gesture change (9ec5bb80) and the indexed lookups are not affected by the revert. Tests were not run for this review, and the site was not built.

| Page | Build 478 outcome |
| --- | --- |
| [viewer-architecture.md]({{< relref "/docs/basics/viewer-architecture.md" >}}) | Replaced the display-ready section with what zoom and loupe draw now, and recorded the revert |
| [performance.md]({{< relref "/docs/speed/performance.md" >}}) | Removed the display-ready row and recorded the revert |
| [apidocs/rawcull-internal-api.md]({{< relref "/docs/reference/apidocs/rawcull-internal-api.md" >}}) | Removed the `DisplayReadyImage` entry point |
| [_index.md]({{< relref "/docs/_index.md" >}}) | Moved the 3.5.3 row and commit to build 478 |
| [packages/_index.md]({{< relref "/docs/reference/packages/_index.md" >}}) | Moved the pin table to build 478; no pin changed |
| [update.md]({{< relref "/docs/reference/update.md" >}}) | This section |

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

- **The `G` shortcut is gone.** The burst guide described `G` as the way to the next group. It also deferred an unrated burst without asking. [Burst Groups]({{< relref "/docs/bursts/review.md" >}}#browse-open-bursts-and-the-burst-map)
- **The picks bar.** The guide said the bar above the filmstrip appears only when the best-frame methods disagree. With the burst map on, it is always shown. [Burst Groups]({{< relref "/docs/bursts/checks.md" >}}#three-opinions-on-the-best-frame)
- **Display copies.** Zoom and loupe drew a prepared copy of each image while pixel readers kept the original. Build 478 reverted this; see the follow-up above. [Viewer Architecture]({{< relref "/docs/basics/viewer-architecture.md" >}}#follow-a-slow-image)
- **Stale baseline.** Features and Competition named build 473 as untagged with `v3.5.1` as the last release. It now names `v3.5.2`. [Features and Competition]({{< relref "/docs/reference/newfeatures.md" >}})

### Open source findings in 3.5.3

None of the findings below was fixed in 3.5.3. RC-06 is narrower: the burst map's catalog-wide URL dictionary in the same view was removed, but `BurstCullingWorkspaceView` still builds a catalog-wide ID dictionary each time it resolves ranked files.

### Validation and limits

The review read the source diff from `v3.5.2` to `v3.5.3` and checked every Swift name this review added against build 477. New source links pin to 62f18549; existing links keep their earlier pins. The application tests touched by the changes passed when the changes were made (zoom, loupe, Review, decision, burst map and batch assessment suites). The full test plan was not run. The site was built with Hugo. No performance figure was measured in RawCull; see [Performance]({{< relref "/docs/speed/performance.md" >}}#what-has-not-been-measured). The 3.5.2 changes are recorded in the next section.

| Page | 3.5.3 outcome |
| --- | --- |
| [_index.md]({{< relref "/docs/_index.md" >}}) | Added the 3.5.3 change table |
| [burstgroup.md]({{< relref "/docs/bursts/grouping.md" >}}) | Added open-burst browsing, the shared title and the burst map; removed `G`; corrected the picks bar |
| [viewer-architecture.md]({{< relref "/docs/basics/viewer-architecture.md" >}}) | Added display-ready images and the zoom gesture observation boundary |
| [performance.md]({{< relref "/docs/speed/performance.md" >}}) | Added the 3.5.3 changes, the `standardizedFileURL` estimate and what is unmeasured |
| [apidocs/rawcull-internal-api.md]({{< relref "/docs/reference/apidocs/rawcull-internal-api.md" >}}) | Replaced `advanceToNextBurstGroup` and added the lookup, zoom and display-image entry points |
| [newfeatures.md]({{< relref "/docs/reference/newfeatures.md" >}}) | Corrected the application source row |
| [update.md]({{< relref "/docs/reference/update.md" >}}) | This section |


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

- **Sharpness key.** The scoring pages described ranking by `finalScore` with a catalog-wide badge denominator, a grid sharpness sort and an AF-center backfill. 3.5.2 ranks by the focus ratio within each burst and removed the rest. [Detailed Sharpness Scoring]({{< relref "/docs/analysis/detailsharpnessscoring.md" >}}#10-the-focus-ratio-rawculls-ranking-key), [Focus Mask and Sharpness]({{< relref "/docs/analysis/focusmask.md" >}})
- **Algorithm 8.** The scoring reference described PhotoAnalysisKit 1.4.1. 1.4.2 adds the focus ratio and the AF robust score, makes measured noise opt-in and removes the density factor. [Detailed Sharpness Scoring]({{< relref "/docs/analysis/detailsharpnessscoring.md" >}}#what-changed-since-algorithm-4)
- **Pins.** The package page listed 24 pins. There are 25. [Packages]({{< relref "/docs/reference/packages/_index.md" >}})
- **File access.** The file and security tables did not list XMP sidecars or the exchange state. [File Read and Write]({{< relref "/docs/basics/filereadandwrite.md" >}}), [Security]({{< relref "/docs/basics/security.md" >}})
- **Removed APIs.** `loadMissingAFPointScores(for:)`, `handleSharpnessSortingChange(isEnabled:)` and `afPointScores` were still named in the burst guide and the internal API. [Internal API]({{< relref "/docs/reference/apidocs/rawcull-internal-api.md" >}})

### Validation and limits

The review read the 3.5.2 commit messages, the source diff of the sharpness, XMP and rsync paths, and the PhotoAnalysisKit 1.4.2 commit (0f8f047b). It did not reread the 1.4.1 walkthroughs, the XMPSidecarKit sources (audited on 5 December) or the removed sort code beyond confirming it is gone at build 477. Every name this pass added was checked against build 477, and every new link against its pinned revision. The 3.5.2 application tests were not run for this review.

| Page | 3.5.2 outcome |
| --- | --- |
| [detailsharpnessscoring.md]({{< relref "/docs/analysis/detailsharpnessscoring.md" >}}) | Moved to 1.4.2 algorithm 8; added section 10 on the focus ratio and RawCull's key; removed the density factor and the catalog denominator |
| [focusmask.md]({{< relref "/docs/analysis/focusmask.md" >}}) | Moved to 1.4.2; rewrote the label section; removed the sort and backfill |
| [detailsfocusmask.md]({{< relref "/docs/analysis/detailsfocusmask.md" >}}) | Noted that 1.4.2 leaves mask rendering unchanged for RawCull |
| [packages/_index.md]({{< relref "/docs/reference/packages/_index.md" >}}) | Pin table at build 477; XMPSidecarKit added; rsync debug file |
| [packages/photoanalysiskit.md]({{< relref "/docs/reference/packages/photoanalysiskit.md" >}}) | Added the 1.4.2 change; the 1.4.1 walkthrough stands |
| [burstgroup.md]({{< relref "/docs/bursts/grouping.md" >}}) | Corrected the filmstrip sort and the AF backfill section |
| [apidocs/rawcull-internal-api.md]({{< relref "/docs/reference/apidocs/rawcull-internal-api.md" >}}) | Replaced the removed sharpness entry points |
| [filereadandwrite.md]({{< relref "/docs/basics/filereadandwrite.md" >}}), [security.md]({{< relref "/docs/basics/security.md" >}}) | Added XMP sidecar rows; the rest of each page was not reviewed again |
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

The site has 39 technical pages and four site pages. The new page is [Code Complexity]({{< relref "/docs/reference/code-complexity.md" >}}), an assessment of where the source is large, dense or hard to follow.

## Findings that affect readers

- **Closest calls.** The burst card now offers **Assess Closest Calls (N)** next to **Assess All Bursts**. The separate **Reassess** label is gone; both buttons ask first when results exist. [Burst Groups]({{< relref "/docs/bursts/checks.md" >}}#assess-the-ranked-pair-in-each-burst)
- **Magnifier.** The AI guide said the magnifier zoom was remembered. In 3.5.1 it is view state and Review opens with it off. [AI Models]({{< relref "/docs/ai/aiinrawcull.md" >}}#read-a-result)
- **Release path.** The developer guide now says releases go through the App Store only. [Developer guide]({{< relref "/docs/reference/apidocs/rawcullapidoc.md" >}})

### From the 3.5.0 review

- **Sharpness formula.** The scoring guide described scalar algorithm 4. The app ships algorithm 7, where a frame without a detected subject keeps its global score, the AF region is shifted inside the frame, and missing measurements no longer count as zero. [Detailed Sharpness Scoring]({{< relref "/docs/analysis/detailsharpnessscoring.md" >}}#what-changed-since-algorithm-4)
- **Focus-mask threshold.** The mask guide described a threshold that adapts to each image. The current cutoff is fixed. [Detailed Focus Mask]({{< relref "/docs/analysis/detailsfocusmask.md" >}})
- **AF coordinates.** AF points are rotated to the upright image once, at scan time. Several pages said each consumer does it. [Metadata parsers]({{< relref "/docs/analysis/sonymakernoteparser.md" >}})
- **Burst review.** The target order follows capture time. A high-confidence recommendation still needs review. No screen sets a manual winner. [Burst Groups]({{< relref "/docs/bursts/grouping.md" >}})
- **Review in 3.5.0.** Focus check is preselected, the button names the run, and the photo has focus and magnifier layers. [AI Models]({{< relref "/docs/ai/aiinrawcull.md" >}})
- **AI runtime.** An earlier edit removed most of the object-graph walkthrough. It was restored from source, including the lease and the generation gate. [AI Runtime]({{< relref "/docs/ai/airuntime.md" >}})

## Open source findings

These are limits in the application source. They were first recorded at commit 6f2fc03e, build 472. The table shows what is still open at 3.5.6 build 499; the fixed ones are below it. They are listed so that the guides do not describe intended behavior as actual behavior. RC numbers refer to the app's own [3.4.9 engineering review](https://github.com/rsyncOSX/RawCull/blob/6f2fc03ed7dcb0faf693a96a55e1ae31af39b7b7/Docs/review349.md). Every item was checked by reading the source. DOC-01 was also reproduced by a failing test before it was fixed; the others were not reproduced at run time.

| ID | What happens | Where | The rule it breaks |
| --- | --- | --- | --- |
| RC-04 | Partly fixed in [0e146fc9](https://github.com/rsyncOSX/RawCull/commit/0e146fc9d28239828a2f401bcb6d5c53fc10eea5): a late focus result can no longer restore the previous group. It still replaces whole image states, where only the focus fields are new. | [ComparisonSessionModel](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Model/ViewModels/ComparisonSessionModel.swift) | Publish only the fields the work produced |
| RC-06 | The burst workspace builds a catalog-wide lookup several times per update. The cost is unmeasured. | [BurstCullingWorkspaceView](https://github.com/rsyncOSX/RawCull/blob/6f2fc03ed7dcb0faf693a96a55e1ae31af39b7b7/RawCull/Views/ComparisonGridView/BurstCullingWorkspaceView.swift) | Derive once, then reuse |
| DOC-02 | `FocusMaskAnalysisResolutionPolicy.calibrationScaled` is tested but no view calls it. A mask drawn from an image of another size uses a threshold calibrated near 1616 px. | [FocusMaskTypes](https://github.com/rsyncOSX/RawCull/blob/6f2fc03ed7dcb0faf693a96a55e1ae31af39b7b7/RawCull/Model/ViewModels/FocusandSharpness/FocusMaskTypes.swift) | A threshold is valid only at the scale where it was measured |
| DOC-03 | The subject-mask stores, repository and segmentation service are rebuilt with the SAM provider, and no feature reads them. `upsertBurstWinnerOverride` has no app caller. | [RawCullAIModelRuntime](https://github.com/rsyncOSX/RawCull/blob/6f2fc03ed7dcb0faf693a96a55e1ae31af39b7b7/RawCull/Intelligence/Composition/RawCullAIModelRuntime.swift), [CullingModel](https://github.com/rsyncOSX/RawCull/blob/6f2fc03ed7dcb0faf693a96a55e1ae31af39b7b7/RawCull/Model/ViewModels/CullingModel.swift) | Remove or reconnect what a retired feature left behind |
| DOC-04 | Several labels still say “Deep Review” or “Combined Review”, for example in AI settings and the subject-outline help. | [AISettingsTab](https://github.com/rsyncOSX/RawCull/blob/6f2fc03ed7dcb0faf693a96a55e1ae31af39b7b7/RawCull/Views/Settings/AISettingsTab.swift), [SubjectOutlineControlsView](https://github.com/rsyncOSX/RawCull/blob/6f2fc03ed7dcb0faf693a96a55e1ae31af39b7b7/RawCull/Views/FocusPeek/SubjectOutlineControlsView.swift) | Rename visible text together with the feature |

### Fixed after the main review

**RC-01.** A thumbnail request for size 0, which means *the size in Settings*, could be answered with a 200 px grid image. The rule it broke: resolve defaults before you choose a path. Commit [0e146fc9](https://github.com/rsyncOSX/RawCull/commit/0e146fc9d28239828a2f401bcb6d5c53fc10eea5) resolves the size first.

**RC-05.** The details table always dropped the last 11 lines from rsync, to hide the summary. When rsync failed there was no summary, so the error messages were dropped instead. The rule it broke: filter by meaning, not by count. Commit [fd641af5](https://github.com/rsyncOSX/RawCull/commit/fd641af5fe28fdf3b2c2b091900b33f654b1ad10) looks for the line that starts the summary, and shows messages in a box of their own.

**RC-03.** Reloading one comparison pane advanced a revision for the whole session, so a running bulk load was discarded for the other panes too. The rule it broke: match the unit of invalidation to the unit of publication. Commit [72b0126a](https://github.com/rsyncOSX/RawCull/commit/72b0126a2b76a394a8808a60875601852ad993df) keeps the bulk result for every file that was not reloaded. See [Viewer Architecture]({{< relref "/docs/basics/viewer-architecture.md" >}}#when-everything-is-on-the-main-actor-and-still-wrong).

**RC-07.** The similarity comparator ordered the anchor before itself. The rule it broke: a sort predicate must be a strict weak ordering. Fixed in [7099ba1a](https://github.com/rsyncOSX/RawCull/commit/7099ba1a5bc2b50fdc8a1b87125555221fbf911e).

**RC-02.** Reviewed and deferred marks shared the burst snapshot. Its file name was the Base64 of the catalog path, too long for paths of about 188 bytes or more, the failed save was discarded, and Delete Cache and reindexing removed the marks. The rule it broke: keep decisions apart from derived data, and report failed saves. Commit [5fe2e055](https://github.com/rsyncOSX/RawCull/commit/5fe2e055175885cb57bd5b0ca54bdf229540ce48) stores the marks with the ratings. See [Burst Groups]({{< relref "/docs/bursts/review.md" >}}#review-marks).

**DOC-01.** If Qwen had no identity yet, `BurstBatchAssessment.run` and the MCP follow-up refreshed the models while holding the AI lease. The refresh invalidated the lease owner, which was the caller, so the preparation cancelled itself. The rule it broke: do not wait for a resource you hold. Commit [328b570b](https://github.com/rsyncOSX/RawCull/commit/328b570bf14d44bcf33efc58dc23da94bfadf439) lets a run refresh the models for itself, with regression tests for both callers. See [AI Runtime]({{< relref "/docs/ai/airuntime.md" >}}#shared-inference-the-lease-and-the-generation-gate). [CombinedReviewLease](https://github.com/rsyncOSX/RawCull/blob/6f2fc03ed7dcb0faf693a96a55e1ae31af39b7b7/RawCull/Intelligence/CombinedReview/Storage/CombinedReviewLease.swift) · [BurstBatchAssessment](https://github.com/rsyncOSX/RawCull/blob/6f2fc03ed7dcb0faf693a96a55e1ae31af39b7b7/RawCull/Model/ViewModels/BurstBatchAssessment.swift) · [MCPAnalysisController+FollowUp](https://github.com/rsyncOSX/RawCull/blob/6f2fc03ed7dcb0faf693a96a55e1ae31af39b7b7/RawCull/Main/MCPAnalysisController+FollowUp.swift) · [BurstBatchAssessmentTests](https://github.com/rsyncOSX/RawCull/blob/6f2fc03ed7dcb0faf693a96a55e1ae31af39b7b7/RawCullTests/BurstBatchAssessmentTests.swift) · [MCPAnalysisControllerTests](https://github.com/rsyncOSX/RawCull/blob/6f2fc03ed7dcb0faf693a96a55e1ae31af39b7b7/RawCullTests/MCPAnalysisControllerTests.swift)

## Validation and limits

The review ran scripts over all pages. They checked that every immutable GitHub source link resolves in the local repositories, that every linked file is identical to the current revision except for deliberately historical links, that code-formatted Swift names exist in current source, and that excerpts labelled as source match it. Line anchors in the Full Review guide were compared with the linked lines. Internal links and heading anchors were checked against the content files.

The code complexity figures were not checked by a second method. They come from a script that matches braces and declarations, so treat them as approximate.

For 3.5.1 the review read the full source diff, checked that every linked path exists at 6f2fc03e, and confirmed that the lockfile is unchanged. The app tests were not run for this review, and the site was not built with Hugo. The 3.5.0 record stands: after the DOC-01 fix the app's test plan was run on the tree committed as 328b570b and 753 tests passed, without Thread Sanitizer and without the opt-in tests that need real models. The package test suites were not run. The app UI, installed models, TestFlight upload and benchmarks were not run. Historical links remain in the performance guide, the model recipe and one viewer design note, because those documents were removed from the app repository. Competitor research keeps its date, 5 November 2026.

## Page dispositions at build 472

| Page | Review outcome |
| --- | --- |
| [_index.md]({{< relref "/docs/_index.md" >}}) | Moved the baseline to 3.5.1 build 472 and added the 3.5.1 change table. |
| [ai/_index.md]({{< relref "/docs/ai/_index.md" >}}) | Checked against the 3.5.1 delta; only source links moved. |
| [ai/aiinrawcull.md]({{< relref "/docs/ai/aiinrawcull.md" >}}) | Corrected the magnifier persistence for 3.5.1: it is view state and starts off. |
| [ai/airuntime.md]({{< relref "/docs/ai/airuntime.md" >}}) | Checked against the 3.5.1 delta; only source links and the review marker moved. |
| [ai/full-review.md]({{< relref "/docs/ai/full-review.md" >}}) | Rechecked against build 472: the run is unchanged and only the magnifier stopped being saved. |
| [ai/rawcullai.md]({{< relref "/docs/ai/rawcullai.md" >}}) | Moved the current build reference to 472. The dated exporter and model recipe remains historical. |
| [apidocs/_index.md]({{< relref "/docs/reference/apidocs/_index.md" >}}) | Checked the reading route against build 472. |
| [apidocs/rawcull-internal-api.md]({{< relref "/docs/reference/apidocs/rawcull-internal-api.md" >}}) | Added the 3.5.1 burst assessment scope to makePlan and the closest-call helpers. |
| [apidocs/rawcullapidoc.md]({{< relref "/docs/reference/apidocs/rawcullapidoc.md" >}}) | Moved to build 472 and stated that releases go through the App Store only. |
| [burstgroup.md]({{< relref "/docs/bursts/grouping.md" >}}) | Added the 3.5.1 closest-calls run, the two-button confirmation and the AI Assessment filmstrip order. |
| [cache-accounting.md]({{< relref "/docs/speed/cache-accounting.md" >}}) | Checked against the 3.5.1 delta; only source links and the review marker moved. |
| [cache.md]({{< relref "/docs/speed/cache.md" >}}) | Checked against the 3.5.1 delta; only source links and the review marker moved. |
| [closeups.md]({{< relref "/docs/bursts/closeups.md" >}}) | Checked against the 3.5.1 delta; only source links and the review marker moved. |
| [code-complexity.md]({{< relref "/docs/reference/code-complexity.md" >}}) | New page. Assessed type size, function length, nesting and line density at build 472, using the graphify knowledge graph and a heuristic source scan. Test targets were excluded, and the metrics are approximate. |
| [concurrency.md]({{< relref "/docs/speed/concurrency.md" >}}) | Checked against the 3.5.1 delta; only source links and the review marker moved. |
| [detailsfocusmask.md]({{< relref "/docs/analysis/detailsfocusmask.md" >}}) | Moved the resolving app version to 3.5.1; the pin is unchanged and the package sources were not reread. |
| [detailsharpnessscoring.md]({{< relref "/docs/analysis/detailsharpnessscoring.md" >}}) | Moved the resolving app version to 3.5.1; the pin is unchanged and the package sources were not reread. |
| [filereadandwrite.md]({{< relref "/docs/basics/filereadandwrite.md" >}}) | Named both in-app burst assessment runs for 3.5.1. Storage rules are unchanged. |
| [focusmask.md]({{< relref "/docs/analysis/focusmask.md" >}}) | Moved the resolving app version to 3.5.1; the pin is unchanged and the package sources were not reread. |
| [heavy.md]({{< relref "/docs/speed/heavy.md" >}}) | Checked against the 3.5.1 delta; only source links and the review marker moved. |
| [mcp.md]({{< relref "/docs/mcp/overview.md" >}}) | Checked tool flow against unchanged helper sources, moved the source map to build 472 and named both in-app burst runs. |
| [memorypressure.md]({{< relref "/docs/speed/memorypressure.md" >}}) | Checked against the 3.5.1 delta; only source links and the review marker moved. |
| [newfeatures.md]({{< relref "/docs/reference/newfeatures.md" >}}) | Recorded the 3.5.1 delta and the release tags, and kept the ranked plan. Competitor evidence remains dated 5 November. |
| [packages/_index.md]({{< relref "/docs/reference/packages/_index.md" >}}) | Confirmed all 24 pins are unchanged at build 472. |
| [packages/package-modules.md]({{< relref "/docs/reference/packages/package-modules.md" >}}) | Checked against the 3.5.1 delta; only source links and the review marker moved. |
| [packages/photoaikit.md]({{< relref "/docs/reference/packages/photoaikit.md" >}}) | Moved the resolving app version to 3.5.1; the pin is unchanged and the package sources were not reread. |
| [packages/photoanalysiskit.md]({{< relref "/docs/reference/packages/photoanalysiskit.md" >}}) | Moved the resolving app version to 3.5.1; the pin is unchanged and the package sources were not reread. |
| [packages/photoevidencekit.md]({{< relref "/docs/reference/packages/photoevidencekit.md" >}}) | Moved the resolving app version to 3.5.1; the pin is unchanged and the package sources were not reread. |
| [packages/rawcullcore.md]({{< relref "/docs/reference/packages/rawcullcore.md" >}}) | Moved the resolving app version to 3.5.1; the pin is unchanged and the package sources were not reread. |
| [packages/rawparserkit.md]({{< relref "/docs/reference/packages/rawparserkit.md" >}}) | Moved the resolving app version to 3.5.1; the pin is unchanged and the package sources were not reread. |
| [performance.md]({{< relref "/docs/speed/performance.md" >}}) | Stated what 3.5.0 and 3.5.1 leave unmeasured. Recorded measurements are unchanged. |
| [pushpull.md]({{< relref "/docs/reference/pushpull.md" >}}) | Checked against the 3.5.1 delta; only source links and the review marker moved. |
| [raw-inspection.md]({{< relref "/docs/analysis/raw-inspection.md" >}}) | Checked against the 3.5.1 delta; renderer, registry and session are unchanged. |
| [security.md]({{< relref "/docs/basics/security.md" >}}) | Checked against the 3.5.1 delta; only source links and the review marker moved. |
| [sonymakernoteparser.md]({{< relref "/docs/analysis/sonymakernoteparser.md" >}}) | Checked against the 3.5.1 delta; only source links and the review marker moved. |
| [thumbnail.md]({{< relref "/docs/basics/thumbnail.md" >}}) | Checked against the 3.5.1 delta; only source links and the review marker moved. |
| [update.md]({{< relref "/docs/reference/update.md" >}}) | Recorded the 3.5.1 delta, the page dispositions and the validation limits. |
| [viewer-architecture.md]({{< relref "/docs/basics/viewer-architecture.md" >}}) | Rechecked Review layer state and the AI Assessment filmstrip at build 472. |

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
git -C /path/to/RawCull log --oneline de69823f0732a976e574f6198c9cd54f6dad11fb..HEAD
git -C /path/to/RawCull diff --stat de69823f0732a976e574f6198c9cd54f6dad11fb..HEAD
```

After reviewing the candidate pages, record the new actual commit, project
version/build, full lockfile pins, per-page dispositions and document hashes in
`data/documentation-review.json`; update this page and the documentation index.
Advance a page's `reviewed_*` front matter only after checking its relevant delta.
An unchanged subsystem can receive a delta-verification marker while preserving
its content `lastmod` and historical audit links. Never advance the baseline just
because the selector ran or the site rebuilt.
