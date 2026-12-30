+++
title = "What Is New"
weight = 80
description = "Changes by version and build, and the commits each review used."
reviewed_commit = "de69823f0732a976e574f6198c9cd54f6dad11fb"
reviewed_version = "3.5.6"
reviewed_build = 499
reviewed_on = "2026-12-30"
review_scope = "Rewritten for 3.5.6 build 499: builds 496 to 499 added from the source changes, baselines moved to the review record. Entries for older versions describe those versions."
+++

**You will learn** what changed in each version, and where the book explains it.

Read this page when you come back after a while. New versions are at the top. What each set of pages was checked against is in the [review record]({{< relref "/docs/reference/update.md" >}}).

## 3.5.6 builds 497 to 499

Build 499 is commit [de69823f](https://github.com/rsyncOSX/RawCull/commit/de69823f0732a976e574f6198c9cd54f6dad11fb), on `main` and tagged `v3.5.6-499`.

This version changes how you *find* things. No score, ranking or AI rule changed.

| Area | Change | Read |
| --- | --- | --- |
| Toolbar | Four places, **Photos**, **Bursts**, **Rated** and **AI Review**, stay in the middle of the toolbar and are ⌘1 to ⌘4 in the View menu ([6dba227d](https://github.com/rsyncOSX/RawCull/commit/6dba227dc9f385ee2dda3fc1837c336885df5641), [5ddd4ed2](https://github.com/rsyncOSX/RawCull/commit/5ddd4ed2cabcd91fda58a1d170c9f1c21950c972)) | [Viewer Architecture]({{< relref "/docs/basics/viewer-architecture.md" >}}) |
| Menus | **Score Sharpness** and **Find Burst Groups** are menu commands. They go to the place that shows the progress ([31efd1c5](https://github.com/rsyncOSX/RawCull/commit/31efd1c529a5494f929a24ff3e4af214c9c0d842)) | [Internal API]({{< relref "/docs/reference/apidocs/rawcull-internal-api.md" >}}#workspace-places-and-commands) |
| Burst header | Two menus, **Checks** and **Display**, replace a row of buttons ([3ef17274](https://github.com/rsyncOSX/RawCull/commit/3ef17274cd836c41703e6390f3f7821394c5a390)) | [Burst checks]({{< relref "/docs/bursts/checks.md" >}}) |
| Wording | *Defer* is **Save for Later**, and *AI Assessment* is **AI Comments** ([31efd1c5](https://github.com/rsyncOSX/RawCull/commit/31efd1c529a5494f929a24ff3e4af214c9c0d842)) | [Reviewing bursts]({{< relref "/docs/bursts/review.md" >}}) |
| Close-ups | The panel floats over the photo instead of squeezing it, and the photo comes first on each card. **Scoring** and **Region** fold away ([005c3335](https://github.com/rsyncOSX/RawCull/commit/005c33350e6aad197791c78aea2951320f621f40), [b6364cb4](https://github.com/rsyncOSX/RawCull/commit/b6364cb44415a611cbe8c8688bca7fff8e66b27e)) | [Close Ups]({{< relref "/docs/bursts/closeups.md" >}}) |
| Comparison | Escape closes a comparison you picked by hand and returns to where you came from. Photos selected in the grid are deselected when you leave it ([fdf26ddb](https://github.com/rsyncOSX/RawCull/commit/fdf26ddb3d3694b7e2057419a9671ed3c9ab4d54)) | [Viewer Architecture]({{< relref "/docs/basics/viewer-architecture.md" >}}) |
| Packages | PhotoEvidenceKit 1.1.7 and five indirect packages | [Packages]({{< relref "/docs/reference/packages/_index.md" >}}) |

## 3.5.5 build 496

| Area | Change | Read |
| --- | --- | --- |
| Soft-frame marks | **Highlight** colours one kind of mark in the filmstrip: possibly soft, no subject or off subject ([df0f9786](https://github.com/rsyncOSX/RawCull/commit/df0f9786e09a966152fcdff4966005a6497bdb6e)) | [Burst checks]({{< relref "/docs/bursts/checks.md" >}}#check-a-burst-for-soft-frames) |

## 3.5.5 build 495

| Area | Change |
| --- | --- |
| Soft-frame check | Each checked frame says where the focus point landed, and the burst list marks checked bursts. See [Burst checks]({{< relref "/docs/bursts/checks.md" >}}) |
| Shortcuts | **L** saves a burst for later, **B** rates the top frame in the burst screen, **2** rates two stars everywhere and **K** is Keep Top Two in the burst list |
| Copy | Missing files are left out and reported, and rsync errors have their own box. See [Copy, JPG export and XMP]({{< relref "/docs/basics/copy-and-export.md" >}}) |
| Previews | A request for the preview size is no longer answered with a 200 px grid image, and a late focus result cannot replace a newer comparison group |

## What is new in 3.5.4

The last build was 492, commit [09d7be69](https://github.com/rsyncOSX/RawCull/commit/09d7be69f080bb6a753d711c67e7b1e62fd7777e), tagged `v3.5.4-492`. The version was built many times while the burst checks took shape. Where a row names a build, the change came with it. Later builds sometimes replaced earlier ones, so read the book for how it works now.

| Area | Change | Guide |
| --- | --- | --- |
| Eye state | Each detected face in Close Up shows **Eyes open**, **Eyes closed** or **Eyes unclear**, measured from Vision eye contours and, when Qwen is installed, a one-word Qwen check of the eye line. **Settings › AI › Check eyes with Qwen** switches the Qwen check; it pauses while another AI task holds the lease | [Close Up]({{< relref "/docs/bursts/closeups.md" >}}#eye-state-on-human-faces), [AI Runtime]({{< relref "/docs/ai/airuntime.md" >}}#shared-inference-the-lease-and-the-generation-gate) |
| People Ranking | Frames whose face has closed eyes move last; the button's help says how many moved | [Burst Groups]({{< relref "/docs/bursts/review.md" >}}#people-ranking-in-the-comparison-workspace) |
| People Ranking for groups | Build 482: People Ranking also ranks frames with several faces. Each face is matched to the face it overlaps most in the previous frame, and a frame scores by its least detailed face, so one soft face spoils it. A frame where any face has closed eyes moves last. A changed face count, an unmatched face or faces that vary too much in size stop the ranking, and the alert names the frame. The face strip shows **N faces ready** instead of a warning | [Burst Groups]({{< relref "/docs/bursts/review.md" >}}#people-ranking-in-the-comparison-workspace) |
| Review | A report-selection retry now names the single-ID rule, so Qwen no longer repeats the allowed-ID list in every report key; a report that failed synthesis keeps its coverage limitations | [Full Review Execution]({{< relref "/docs/ai/full-review.md" >}}) |
| Fixes | Memory-pressure warnings stop at 50 MiB (preview) and 16 MiB (grid) instead of shrinking toward 0, which `NSCache` treats as unlimited; file discovery skips hidden AppleDouble files; a new thumbnail preload waits for the old one to drain; disk cache cleanup deletes only cache-named files; Review no longer marks a previous finished run as cancelled and redoes a stage whose subject mask could not be saved | [Memory Pressure]({{< relref "/docs/speed/memorypressure.md" >}}), [Thumbnails]({{< relref "/docs/basics/thumbnail.md" >}}), [Full Review Execution]({{< relref "/docs/ai/full-review.md" >}}) |
| Code structure | Burst grouping moved out of `SimilarityScoringModel` into `SimilarityBurstGroupingModel`, and the semantic-search forwarding layer was removed; no visible change | [Code Complexity]({{< relref "/docs/reference/code-complexity.md" >}}), [Burst Groups]({{< relref "/docs/bursts/grouping.md" >}}) |
| Sharpness size | Build 483: sharpness is scored at 1,024 px or more instead of 512 px, because burst picks changed too easily at the smaller size. Catalogs scored before need scoring once more ([c7944f78](https://github.com/rsyncOSX/RawCull/commit/c7944f78082c06371aaac473b077f29dca82d680)) | [Detailed Sharpness Scoring]({{< relref "/docs/analysis/detailsharpnessscoring.md" >}}#preset-and-quality) |
| Keep Best and Keep Top Two | Build 483: they rate their picks and leave every other frame unchanged; before, they rejected the rest of the burst ([f035eb92](https://github.com/rsyncOSX/RawCull/commit/f035eb92d2000e66927657d273bd94d941eda7a0)) | [Burst Groups]({{< relref "/docs/bursts/review.md" >}}#user-actions) |
| Burst labels | Build 483: **Sharpest** and **Clearly sharpest** replace *Best* and *High confidence*, and the weighted *Best Frame* score is called the ranking, because it measures sharpness and not which photograph is best ([ea6a14db](https://github.com/rsyncOSX/RawCull/commit/ea6a14dbc8503a2a4872335c68d6d29846cde760)) | [Burst Groups]({{< relref "/docs/bursts/grouping.md" >}}#confidence-and-one-click-safety) |
| Re-score | Build 485: a grid **Re-score** also ranks the analysed bursts again; before, they kept the old order and suggested frame ([fbe48962](https://github.com/rsyncOSX/RawCull/commit/fbe48962ab71d7bfb819eabf06f39548b9686e6b)) | [Burst Groups]({{< relref "/docs/bursts/grouping.md" >}}#grouping-rules) |
| Review marks | Build 483: reviewed and deferred marks are saved with the ratings, so Delete Cache, reindexing and long catalog paths no longer lose them ([5fe2e055](https://github.com/rsyncOSX/RawCull/commit/5fe2e055175885cb57bd5b0ca54bdf229540ce48)) | [Burst Groups]({{< relref "/docs/bursts/review.md" >}}#review-marks) |
| Soft-frame check | Build 486: **Check for Soft Frames** measures detail inside the subject's outline, found with SAM 3, in one burst or many ([b18c154b](https://github.com/rsyncOSX/RawCull/commit/b18c154b), [d449e8ae](https://github.com/rsyncOSX/RawCull/commit/d449e8ae)). Build 492: a frame with little fine detail in the head is **Possibly soft**, also when the whole burst is soft; without a clear head, a frame below half of the burst's sharpest is. A frame without an animal is marked **No subject** ([549a07e2](https://github.com/rsyncOSX/RawCull/commit/549a07e248d9d2cae9ee3bba8f62a5e77e47944d)). Build 491: a checked burst is ranked again with it, so the suggested frame can change; nothing is rated or rejected ([fe0e264a](https://github.com/rsyncOSX/RawCull/commit/fe0e264a42f540982a2acf15dadcf86fcf28077b)) | [Burst Groups]({{< relref "/docs/bursts/checks.md" >}}#check-a-burst-for-soft-frames) |
| Zoom view | Build 492: `Z` shows the embedded JPG at actual pixels, centered on the AF point, as in Loupe and the grids ([74e4349f](https://github.com/rsyncOSX/RawCull/commit/74e4349fd22d167db8676b31b09d738d0e65e257)) | [Viewer Architecture]({{< relref "/docs/basics/viewer-architecture.md" >}}) |
| Outline scoring removed | Builds 484 to 490 could score the whole catalog inside the outline with a **Subject Outline** setting. It is gone; catalog scoring is always the quick standard score, and catalogs scored with it are scored again once ([fe0e264a](https://github.com/rsyncOSX/RawCull/commit/fe0e264a42f540982a2acf15dadcf86fcf28077b)) | [Detailed Sharpness Scoring]({{< relref "/docs/analysis/detailsharpnessscoring.md" >}}#11-optional-outline-score) |
| Next-step bar | Build 488: a bar names the next step from adding a catalog to copying, with one button. Copies and skipped steps are saved with the ratings ([805cf178](https://github.com/rsyncOSX/RawCull/commit/805cf1785ac02d05aaedf278d2ace21421481af7), [f649b9cf](https://github.com/rsyncOSX/RawCull/commit/f649b9cfc163922e1c3e167d03029dd01bf5157b)) | [Burst Groups]({{< relref "/docs/bursts/review.md" >}}#the-next-step-bar) |
| Burst preparation | Build 488: it can be cancelled, and the next run reuses the photos already compared ([04035f34](https://github.com/rsyncOSX/RawCull/commit/04035f342f324eeb9b88d660762ce4122f933a00), [286352fd](https://github.com/rsyncOSX/RawCull/commit/286352fda0ed33f3054a98ed962b5c929f1d25d0)) | [Burst Groups]({{< relref "/docs/bursts/review.md" >}}#the-next-step-bar) |
| Copy Keepers | Build 488: copying takes photos marked with `P` or rated 2 stars or more; before, `P` alone was not copied ([33873ce1](https://github.com/rsyncOSX/RawCull/commit/33873ce1ba4b59b618cee5dec8e50a74c2d24655)) | [Internal API]({{< relref "/docs/reference/apidocs/rawcull-internal-api.md" >}}) |
| Burst checks | Build 491: one panel shows which checks the bursts have had and runs soft frames, AI comments or both ([a895e57b](https://github.com/rsyncOSX/RawCull/commit/a895e57b4ede1d94707bb62f3f647381ecf8b6b2)) | [Burst Groups]({{< relref "/docs/bursts/checks.md" >}}#burst-checks) |
| AI comments | Build 491: saved per catalog, and **Delete Cache** also clears them, soft frames, faces, eye states and subject masks ([bd03c7ea](https://github.com/rsyncOSX/RawCull/commit/bd03c7eab6796d86287c72204c5127fdf6700ba3)) | [File Read and Write]({{< relref "/docs/basics/filereadandwrite.md" >}}#ai-comments) |
| MCP | Build 489: a burst assessment checks for soft frames first ([faed409c](https://github.com/rsyncOSX/RawCull/commit/faed409cef66ced5bd7a73daf260b1a1acb08f00)). Build 491: rankings match the app ([074359db](https://github.com/rsyncOSX/RawCull/commit/074359db7dd3c30e26c347389a19f332a860d15e)) | [AI Assessment]({{< relref "/docs/ai/aiassessment.md" >}}) |
| Help | Build 491: **Help › RawCull Help** opens at the topic for the current view and says which model each control uses ([ec0a43fa](https://github.com/rsyncOSX/RawCull/commit/ec0a43fae7726b95163c34b54e4701df20bb48b2)) | [Internal API]({{< relref "/docs/reference/apidocs/rawcull-internal-api.md" >}}#next-step-and-help) |
| Filmstrip | Build 491: the thumbnail strip no longer stays blank after going from a long burst to a short one ([4c53bb2d](https://github.com/rsyncOSX/RawCull/commit/4c53bb2da38a081913563399084bf71480565d02)) | [Viewer Architecture]({{< relref "/docs/basics/viewer-architecture.md" >}}) |
| Recovery | Build 487: a damaged ratings file offers **Restore Backup**, and a reset keeps a copy of the backup ([2a9ab979](https://github.com/rsyncOSX/RawCull/commit/2a9ab979cf20ce4138cebbbc094853a0c6a7fc65)). Unreadable settings are copied before they are replaced ([7099ba1a](https://github.com/rsyncOSX/RawCull/commit/7099ba1a5bc2b50fdc8a1b87125555221fbf911e)) | [File Read and Write]({{< relref "/docs/basics/filereadandwrite.md" >}}#the-ratings-file) |
| Copying | Build 487: a copy stops when ratings cannot be written to sidecars, with **Copy Anyway** to go on ([2a9ab979](https://github.com/rsyncOSX/RawCull/commit/2a9ab979cf20ce4138cebbbc094853a0c6a7fc65)). Folder access is kept until rsync has ended ([7099ba1a](https://github.com/rsyncOSX/RawCull/commit/7099ba1a5bc2b50fdc8a1b87125555221fbf911e)) | [XMPSidecarKit]({{< relref "/docs/reference/packages/xmpsidecarkit.md" >}}#copy-with-sidecars) |
| Burst state | Build 487: rating a frame keeps a decision, chosen winner or deferral ([72b0126a](https://github.com/rsyncOSX/RawCull/commit/72b0126a2b76a394a8808a60875601852ad993df)), and a chosen winner comes first in Keep Top Two ([2a9ab979](https://github.com/rsyncOSX/RawCull/commit/2a9ab979cf20ce4138cebbbc094853a0c6a7fc65)) | [Burst Groups]({{< relref "/docs/bursts/review.md" >}}#review-states) |
| Indexing and caches | Build 487: similarity results are saved 64 photos at a time, and disk cache entries unused for 30 days are removed ([82e45033](https://github.com/rsyncOSX/RawCull/commit/82e45033c48cbb8a393f0042263f5f6e08ee2e3c)) | [Cache System]({{< relref "/docs/speed/cache.md" >}}#disk-caches) |
| AI models | Build 487: downloaded files are checked against pinned hashes ([82e45033](https://github.com/rsyncOSX/RawCull/commit/82e45033c48cbb8a393f0042263f5f6e08ee2e3c)); an idle Qwen model is unloaded, and an unchanged one is kept ([7099ba1a](https://github.com/rsyncOSX/RawCull/commit/7099ba1a5bc2b50fdc8a1b87125555221fbf911e)) | [AI Models]({{< relref "/docs/ai/aiinrawcull.md" >}}), [AI Runtime]({{< relref "/docs/ai/airuntime.md" >}}#qwen-model-lifetime) |
| Packages and tests | Nine pins updated, among them PhotoAnalysisKit 1.4.3; still 25 pins. Opt-in performance, installed-model and release tests and their scripts moved to the separate RawCull-test repository; the smoke manifest expects 385 identifiers. Release tags now name the build (`v3.5.4-481`) | [Packages]({{< relref "/docs/reference/packages/_index.md" >}}), [Developer guide]({{< relref "/docs/reference/apidocs/rawcullapidoc.md" >}}#tests-and-release-checks) |

## What is new in 3.5.3

3.5.3 build 480, commit [40a6dbf0](https://github.com/rsyncOSX/RawCull/commit/40a6dbf0221913a52bdd5af257f68cc77a2a9a4c), tagged `v3.5.3`. Build 478 reverts the display-ready zoom and loupe images that build 477 added. Build 480 lets a cancelled AI assessment continue. See the [review record]({{< relref "/docs/reference/update.md" >}}#353-incremental-review) and the [build 480 follow-up]({{< relref "/docs/reference/update.md" >}}#353-build-480-follow-up).

| Area | Change | Guide |
| --- | --- | --- |
| Burst review | **Previous Burst** and **Next Burst** visit only bursts that are not reviewed or deferred; **Mark Reviewed** opens the next open burst; the `G` shortcut and its silent defer are removed | [Burst Groups]({{< relref "/docs/bursts/review.md" >}}#browse-open-bursts-and-the-burst-map) |
| AI Assessment | **Previous Assessment** and **Next Assessment** skip assessments whose burst is closed; both views share one title and burst number | [Burst Groups]({{< relref "/docs/bursts/review.md" >}}#browse-open-bursts-and-the-burst-map) |
| Burst AI assessment | Build 480: a cancelled or interrupted run offers **Continue (N left)** and keeps its results; opening Settings no longer stops the run or unloads Qwen | [Burst Groups]({{< relref "/docs/bursts/checks.md" >}}#continue-a-cancelled-run), [AI Runtime]({{< relref "/docs/ai/airuntime.md" >}}#an-unchanged-refresh-leaves-a-running-task-alone) |
| Burst map | One tick per burst with its state and AI assessment, an overview of every burst, and **View > Show Burst Map** | [Burst Groups]({{< relref "/docs/bursts/review.md" >}}#browse-open-bursts-and-the-burst-map) |
| Zoom | Pan and pinch no longer rebuild the whole zoom overlay. Preparing zoom and loupe images off the main actor was tried in build 477 and reverted in build 478 | [Viewer Architecture]({{< relref "/docs/basics/viewer-architecture.md" >}}#follow-a-slow-image) |
| Lookups | Review masks, Review decisions, AI Assessment and the burst map use cached indexes instead of catalog scans | [Performance]({{< relref "/docs/speed/performance.md" >}}), [Internal API]({{< relref "/docs/reference/apidocs/rawcull-internal-api.md" >}}) |

## What is new in 3.5.2

3.5.2 build 474, commit [95fe52d9](https://github.com/rsyncOSX/RawCull/commit/95fe52d9d6a9e2f6b8e1650fe41804ff613e2880), tagged `v3.5.2`. See the [review record]({{< relref "/docs/reference/update.md" >}}#352-incremental-review).

| Area | Change | Guide |
| --- | --- | --- |
| XMP sidecars | Export and import of ratings and rejects with a preview, a banner when sidecars hold new ratings, a per-photo conflict choice, and copying sidecars with tagged files, through XMPSidecarKit 1.0.0 | [XMPSidecarKit]({{< relref "/docs/reference/packages/xmpsidecarkit.md" >}}#9-rawcull-integration), [File Read and Write]({{< relref "/docs/basics/filereadandwrite.md" >}}) |
| Sharpness | One ranking key, the gain-invariant focus ratio from PhotoAnalysisKit 1.4.2, compared within each burst; labels and the info panel are relative to the burst's best frame | [Detailed Sharpness Scoring]({{< relref "/docs/analysis/detailsharpnessscoring.md" >}}#10-the-focus-ratio-rawculls-ranking-key), [Focus Mask and Sharpness]({{< relref "/docs/analysis/focusmask.md" >}}) |
| Grid and loupe | Sort by name or similarity only; burst views order frames by sharpness. The AF-center sort key and its backfill are removed | [Focus Mask and Sharpness]({{< relref "/docs/analysis/focusmask.md" >}}) |
| Close Up | Each card in a burst shows the burst evidence and why the recommended frame was chosen | [Close Ups]({{< relref "/docs/bursts/closeups.md" >}}), [Burst Groups]({{< relref "/docs/bursts/grouping.md" >}}) |
| Packages | 25 pins: ParseRsyncOutput 1.0.2, PhotoAnalysisKit 1.4.2, PhotoEvidenceKit 1.1.6 and the new XMPSidecarKit 1.0.0. A failed rsync stats parse no longer writes a debug file to the home folder | [Packages]({{< relref "/docs/reference/packages/_index.md" >}}) |

## What is new in 3.5.1

| Area | Change | Guide |
| --- | --- | --- |
| Burst assessment | **Assess Closest Calls** assesses only low- and medium-confidence bursts with two distinct top frames, low confidence first. **Assess All Bursts** keeps the earlier behavior | [Burst Groups]({{< relref "/docs/bursts/checks.md" >}}#assess-the-ranked-pair-in-each-burst) |
| AI Assessment window | The filmstrip keeps the left pane's frame before the right pane's | [Burst Groups]({{< relref "/docs/bursts/checks.md" >}}#three-opinions-on-the-best-frame) |
| Review photo | The magnifier is no longer saved, so Review opens with it off | [AI Models]({{< relref "/docs/ai/aiinrawcull.md" >}}#read-a-result) |

## What is new in 3.5.0

| Area | Change | Guide |
| --- | --- | --- |
| Review controls | Focus check is preselected, and choosing a type is separate from running it | [AI Models]({{< relref "/docs/ai/aiinrawcull.md" >}}) |
| Review photo | Focus point, focus mask and magnifier layers | [AI Models]({{< relref "/docs/ai/aiinrawcull.md" >}}#read-a-result), [Viewer Architecture]({{< relref "/docs/basics/viewer-architecture.md" >}}) |
| Burst frames | AI top, Sharpest and Ranked first marks, with a bar when they differ | [Burst Groups]({{< relref "/docs/bursts/checks.md" >}}#three-opinions-on-the-best-frame) |
| Burst assessment | Starting a new run over existing results asks first, and the toolbar and maintenance actions are disabled during a run | [Burst Groups]({{< relref "/docs/bursts/grouping.md" >}}) |
| Developer tools | `make test-full` syncs version and build into the README | [Developer guide]({{< relref "/docs/reference/apidocs/rawcullapidoc.md" >}}) |

