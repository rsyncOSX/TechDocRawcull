---
title: RawCull Tech Documentation
linkTitle: Documentation
menu: { main: { weight: 20 } }
lastmod: 2026-12-19

reviewed_commit: "09d7be69f080bb6a753d711c67e7b1e62fd7777e"
reviewed_version: "3.5.4"
reviewed_build: 492
reviewed_on: "2026-12-19"
review_scope: "Checked against 3.5.4 build 492 at 09d7be69: baseline, build 492 and what is new. Before that: Checked against 3.5.4 build 491 at 074359db: baseline, build 491 and what is new. Before that: Checked against 3.5.4 build 487 at 55f630d6: baseline, build 487 and what is new. Before that: Checked against 3.5.4 build 486 at fff584d1: baseline, build 486 and what is new. Before that: Checked against 3.5.4 build 485 at 61b8a2b9: baseline, build 485 and what is new. Before that: Checked against 3.5.4 build 484 at 562f4350: outline sharpness added to What is new and the baseline moved. Before that: Checked against 3.5.4 build 483 at ea6a14db: burst labels; the three changes listed under What is new. Before that: Checked against 3.5.4 build 482 at 02d117d4: group People Ranking added to What is new and the baseline moved to build 482; build 481 as reviewed at aae5c498; the rest as reviewed at 2c0c483b."
---

## RawCull Developer Notes

These pages explain RawCull from a developer's point of view. They are intended
for readers who already understand Swift and SwiftUI and now need to learn where
behavior lives, how data moves through the app, and which invariants must
survive a change.

Source paths in these pages are relative to the named repository. App paths such
as [RawCull/Model/ViewModels/RawCullViewModel.swift](https://github.com/rsyncOSX/RawCull/blob/6f2fc03ed7dcb0faf693a96a55e1ae31af39b7b7/RawCull/Model/ViewModels/RawCullViewModel.swift) belong to the RawCull
repository. Package paths belong to the separately versioned Swift packages
referenced by `RawCull.xcodeproj`; this documentation repository does not
contain or compile source snapshots.

## Start Here

Read these pages in this order when learning the project:

1. [Thumbnails and Scan Pipeline](thumbnail/) follows a selected catalog from
   directory discovery to visible images.
2. [Viewer Architecture and Keyboard Ownership]({{< relref "viewer-architecture.md" >}})
   follows screen sessions, task identity, overlays and keyboard routing.
3. [Concurrency](concurrency-revised/) explains `@MainActor`, actor ownership,
   cancellation, and bounded parallelism across that pipeline.
4. [Cache System](cache/) explains why grid, preview, disk, full-size, and
   analysis caches are separate.
5. [Focus Mask and Sharpness](focusmask/) follows scoring and focus evidence
   into persisted culling data.
6. [Burst Groups](burstgroup/) combines sharpness, similarity artifacts,
   grouping, ranking, and the burst-review UI.
7. [Artificial Intelligence](ai/) covers Review presets, model requirements and saved evidence. Read
   [AI Runtime](ai/airuntime/) for the object graph and [Full Review Execution](ai/full-review/) for one run from button to saved file.
8. [RawCull Packages](packages/) explains the reusable package boundaries behind the app.
9. [Review Record]({{< relref "update.md" >}}#open-source-findings) lists known defects. They are useful exercises: each one
   names the code, the mistake and the rule that would have prevented it.

Use [File Read and Write](filereadandwrite/) and
[Security-Scoped URLs](security/) whenever a change touches persistence, caches,
user-selected folders, export, or copying.

## Repository And Target Map

| Area                       | Primary source                                                            | Responsibility                                                                                                                |
| -------------------------- | ------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| App composition            | [RawCull/Main/RawCullApp.swift](https://github.com/rsyncOSX/RawCull/blob/6f2fc03ed7dcb0faf693a96a55e1ae31af39b7b7/RawCull/Main/RawCullApp.swift)                                           | Uses `RawCullApplicationState.live()` to assemble stable models/features, inject environment state, and define windows and commands |
| Main presentation          | [RawCull/Main/RawCullMainView.swift](https://github.com/rsyncOSX/RawCull/blob/6f2fc03ed7dcb0faf693a96a55e1ae31af39b7b7/RawCull/Main/RawCullMainView.swift)                                      | Switches between loupe, grid, similarity, rated, comparison, and Review modes and owns top-level sheets and overlays                  |
| App orchestration          | [RawCull/Model/ViewModels/RawCullViewModel.swift](https://github.com/rsyncOSX/RawCull/blob/6f2fc03ed7dcb0faf693a96a55e1ae31af39b7b7/RawCull/Model/ViewModels/RawCullViewModel.swift) | Assembles catalog, culling, burst, presentation and AI owners for environment injection                         |
| Background ownership       | `RawCull/Actors/`                                                         | Serializes scans, thumbnail requests, caches, persistence, extraction, and contention gates                                   |
| App services and adapters  | `RawCull/Model/`                                                          | Connects the UI model to RAW parsing, sharpness analysis, AI providers, persistence, diagnostics, and rsync                   |
| Reusable domain logic      | `RawCullCore` package                                                     | Value models and pure algorithms such as burst grouping and ranking                                                           |
| RAW decoding               | `RawParserKit` package                                                    | Dedicated ARW/NEF/DNG and generic macOS-backed RAW dispatch, metadata normalization, MakerNote parsing, thumbnail extraction, and preview creation              |
| Image analysis             | `PhotoAnalysisKit` package                                                | Sharpness, saliency, focus evidence, masks, and analysis descriptors                                                          |
| AI contracts and workflows | `PhotoAIKit` package products                                             | Typed similarity artifacts, Vision/CLIP backends, semantic search, segmentation, and storage contracts                        |
| Tests                      | `RawCullTests/` and package test targets                                  | Executable behavior contracts, concurrency checks, cache identity checks, and integration coverage                            |

## Architectural Shape

```mermaid
flowchart TD
    App["RawCullApp: composition root"] --> Main["RawCullMainView: presentation router"]
    App --> VM["RawCullViewModel: workspace composition"]
    VM --> Owners["Observable state and workflow controllers"]
    Main --> Owners
    Owners --> Feature["Feature models: culling, sharpness, similarity, Review, settings"]
    Owners --> Actors["Actors: scan, thumbnail, cache, persistence, export"]
    Feature --> Analysis["PhotoAnalysisKit"]
    Feature --> AI["PhotoAIKit services and typed artifacts"]
    Actors --> Parser["RawParserKit"]
    Owners --> Core["RawCullCore pure models and algorithms"]
    Actors --> Storage["Application Support, Caches, selected folders"]
```

The boundaries are based on ownership:

- SwiftUI views render observable state and translate gestures, commands, and
  bindings into model actions.
- `RawCullViewModel` and feature view models are `@MainActor` because their
  state drives presentation.
- Actors own shared mutable background state and serialize work such as cache
  access, thumbnail coalescing, and writes.
- `RawCullCore` contains reusable value models and pure decisions that do not
  need UI isolation.
- `RawParserKit`, `PhotoAnalysisKit`, and `PhotoAIKit` hide specialized parsing
  and analysis implementations behind typed boundaries.
- Security-scoped access remains alive at the app or operation boundary for as
  long as user-selected files are used.

## Workspace owners in 3.5.1

[RawCullViewModel.swift](https://github.com/rsyncOSX/RawCull/blob/6f2fc03ed7dcb0faf693a96a55e1ae31af39b7b7/RawCull/Model/ViewModels/RawCullViewModel.swift) wires the long-lived workspace objects together.
`workspaceEnvironment(_:)` supplies those objects to SwiftUI. Views read the
state and operations they use through the environment or explicit inputs.

| Owner | State or actions |
| --- | --- |
| `CatalogWorkspace` | Open source, scanned and filtered files, scan progress, focus-point lookup |
| `CatalogController` | Catalog loading, sorting and filtering, grid and zoom projections, sharpness and AI input |
| `CatalogLifecycleCoordinator` | Catalog transitions, load tasks and security grant |
| `SelectionModel` and `RatingsModel` | Focus, selection and comparison IDs, plus culling store and rating revision |
| `CullingController` | Rating changes, selection advance and culling-store recovery |
| `BurstWorkflowController` | Analysis coordination, review queue, keep-best, undo and review state |
| `WorkspaceNavigationModel`, `ZoomOverlayModel` and `LoupeViewportModel` | View mode, overlay lifecycle and result metadata, and persistent loupe pan/zoom |
| `WorkspacePresentationModel` and `FileOperationsModel` | Window chrome, sheets and banners, plus JPG work and progress |

See [Internal Swift API]({{< relref "/docs/apidocs/rawcull-internal-api.md" >}}) for call sites and
[Viewer Architecture]({{< relref "/docs/viewer-architecture.md" >}}) for presentation lifetimes.

## Follow One Feature Through The Code

When investigating a behavior, read it in this direction:

1. Find the SwiftUI control or lifecycle trigger.
2. Find the environment model or controller that handles the action.
3. Identify which actor, adapter, or package owns the expensive or mutable work.
4. Follow the value returned to main-actor state.
5. Read the tests named after the actor, model, or feature before changing the
   invariant.

This approach is more reliable than starting with an individual utility type
because it shows both ownership and the complete lifetime of the operation.

## Focused References

| Page                                                  | Use it when changing                                          |
| ----------------------------------------------------- | ------------------------------------------------------------- |
| [Memory Pressure](memorypressure/)                    | Cache limits, pressure events, or diagnostics                 |
| [Detailed Sharpness Scoring](detailsharpnessscoring/) | Formula-level sharpness behavior and score-impacting factors  |
| [Detailed Focus Mask Computation](detailsfocusmask/)  | Focus-mask rendering, region selection, and visual thresholds |
| [Synchronous Code](heavy/)                            | Blocking ImageIO, RAW parsing, or explicit executor bridges   |
| [Sony/Nikon MakerNote Parser](sonymakernoteparser/)   | Focus-point metadata and vendor-specific parsing              |
| [AI Model Downloads](ai/rawcullai/)            | Model installation, validation, signing, and activation       |
| [Repository Git Workflow](pushpull/)                  | The documentation repository's linear-history workflow        |

## Reviewed source baseline

Reviewed on **19 December 2026** against **RawCull 3.5.4 build 492**,
commit [09d7be69](https://github.com/rsyncOSX/RawCull/commit/09d7be69f080bb6a753d711c67e7b1e62fd7777e), on `main` and tagged `v3.5.4-492`. The tag first pointed to
[93a838f1](https://github.com/rsyncOSX/RawCull/commit/93a838f1670af49b10db9468eb6d0970ae7da458) and was moved for a correction of the Help text. Build 491 was
[074359db](https://github.com/rsyncOSX/RawCull/commit/074359db7dd3c30e26c347389a19f332a860d15e), tagged `v3.5.4-491`. That tag first pointed to
[b08e26bb](https://github.com/rsyncOSX/RawCull/commit/b08e26bb7273eb2525dfc7f7934f2813a663fac7) and was moved the next day without a new build number. Build 487 was
[55f630d6](https://github.com/rsyncOSX/RawCull/commit/55f630d67314f9a40aa209b6aae8f0d46a38fb1b), tagged `v3.5.4-487`. Build 486 was
[fff584d1](https://github.com/rsyncOSX/RawCull/commit/fff584d1ab5e8ecaf1dd8ce346e3cfd1ab072eb5). It was merged to `main` as [ff05e519](https://github.com/rsyncOSX/RawCull/commit/ff05e51936534b25e15bc49d290e1db7400dd2a7). The tag `v3.5.4-486` is on
[5c514bc6](https://github.com/rsyncOSX/RawCull/commit/5c514bc6d6702f40a49fefbaacf1f4e0424c6581), two commits later, with no change in behavior. Build 485 was
[61b8a2b9](https://github.com/rsyncOSX/RawCull/commit/61b8a2b988a0b93b04563c383cb3c7d792b6e435). The tag `v3.5.4-485` is on its merge to
`main`, [ba3d8384](https://github.com/rsyncOSX/RawCull/commit/ba3d8384b69b3816b87c397a58fe9e932d6150c0), with the same source. Build 484 was
[562f4350](https://github.com/rsyncOSX/RawCull/commit/562f43507ce57f9fa89abcb019c54e71f85c15c6). The tag `v3.5.4-484` is on its merge to
`main`, [b1e405da](https://github.com/rsyncOSX/RawCull/commit/b1e405da077bb71c05cacf60c4017492a9591170), with the same source. Build 483 was
[ea6a14db](https://github.com/rsyncOSX/RawCull/commit/ea6a14dbc8503a2a4872335c68d6d29846cde760). The tag `v3.5.4-483` is on its merge to
`main`, [0f1f206e](https://github.com/rsyncOSX/RawCull/commit/0f1f206e3ff728fc7c5d0308fcf234b2623e967f), with the same source. Build 482 was [02d117d4](https://github.com/rsyncOSX/RawCull/commit/02d117d44d9714f5e1459c3e272daf5f31052637). Build 481 was [aae5c498](https://github.com/rsyncOSX/RawCull/commit/aae5c4984f588307ccf343646d443260034a54fc), tagged `v3.5.4-481`, where the tag moved from
2c0c483b after the review fixes and the `SimilarityScoringModel` refactor were
merged. The Xcode workspace resolves
25 remote pins. Every page was checked in full against build 478 and against the
deltas to builds 480, 481, 482, 483, 484, 485, 486, 487, 491 and 492; see the
[build 492 review]({{< relref "/docs/update.md" >}}#354-build-492-review),
[build 491 review]({{< relref "/docs/update.md" >}}#354-build-491-review),
[build 487 review]({{< relref "/docs/update.md" >}}#354-build-487-review),
[build 486 review]({{< relref "/docs/update.md" >}}#354-build-486-review),
[build 485 review]({{< relref "/docs/update.md" >}}#354-build-485-review),
[build 484 review]({{< relref "/docs/update.md" >}}#354-build-484-review),
[build 483 review]({{< relref "/docs/update.md" >}}#354-build-483-review),
[build 482 review]({{< relref "/docs/update.md" >}}#354-build-482-review),
[package snapshot]({{< relref "/docs/packages/_index.md" >}}),
[build 481 review]({{< relref "/docs/update.md" >}}#354-build-481-review),
[build 481 retag review]({{< relref "/docs/update.md" >}}#354-build-481-retag-review),
[build 480 follow-up]({{< relref "/docs/update.md" >}}#353-build-480-follow-up) and
[full-site review]({{< relref "/docs/update.md" >}}#353-build-478-full-site-review). The previous full-site
baseline was 3.5.1 build 472. Historical measurements retain their original source revisions.

Build 492 lets the soft-frame check judge the animal's head; the
[build 492 review]({{< relref "/docs/update.md" >}}#354-build-492-review) lists the pages updated for it.
Builds 488 to 491 guide the cull, gather the burst checks and let the soft-frame check rank bursts; the
[build 491 review]({{< relref "/docs/update.md" >}}#354-build-491-review) lists the pages updated for them.
Build 487 fixed the findings of a code review; the
[build 487 review]({{< relref "/docs/update.md" >}}#354-build-487-review) lists the pages updated for it.
Build 486 added the soft-frame check for one burst or many; the
[build 486 review]({{< relref "/docs/update.md" >}}#354-build-486-review) lists the pages updated for it.
Build 485 ranks analysed bursts again after a grid **Re-score**; the
[build 485 review]({{< relref "/docs/update.md" >}}#354-build-485-review) lists the pages updated for it.
Build 484 added optional sharpness scoring inside the subject's outline; the
[build 484 review]({{< relref "/docs/update.md" >}}#354-build-484-review) lists the pages updated for it.
Build 483 changed sharpness size, review marks, the one-click burst actions and the burst labels; the
[build 483 review]({{< relref "/docs/update.md" >}}#354-build-483-review) lists the pages updated for it.
Build 482 changed only People Ranking, which now ranks groups. The pages
that describe it, [Burst Groups]({{< relref "burstgroup.md" >}}#people-ranking-in-the-comparison-workspace),
[Roadmap and Competition]({{< relref "newfeatures.md" >}}) and
[What is new in 3.5.4](#what-is-new-in-354), were updated for it. Pages not updated for build 492 are delta-verified against it.

Read [Viewer Architecture and Keyboard Ownership]({{< relref "viewer-architecture.md" >}})
for screen sessions, task identity and key routing, and
[RAW Formats and Exposure Inspection]({{< relref "raw-inspection.md" >}})
for generic RAW admission, temporary EV rendering, histogram and clipping.
The [developer guide]({{< relref "apidocs/rawcullapidoc.md" >}})
provides the application tour; its detailed method reference is separate.

## What is new in 3.5.4

3.5.4 build 492, commit [09d7be69](https://github.com/rsyncOSX/RawCull/commit/09d7be69f080bb6a753d711c67e7b1e62fd7777e), is on `main` and tagged `v3.5.4-492`. Its soft-frame check judges the animal's head, so it can say that a whole burst is soft, and `Z` works in the zoom view; see the [build 492 review]({{< relref "/docs/update.md" >}}#354-build-492-review).

Build 491 was commit [074359db](https://github.com/rsyncOSX/RawCull/commit/074359db7dd3c30e26c347389a19f332a860d15e), tagged `v3.5.4-491`. Builds 488 to 491 add the next-step bar, **Burst checks**, saved AI comments and Help, and replace catalog scoring inside the outline with a soft-frame check that ranks bursts; see the [build 491 review]({{< relref "/docs/update.md" >}}#354-build-491-review).

Build 487, commit [55f630d6](https://github.com/rsyncOSX/RawCull/commit/55f630d67314f9a40aa209b6aae8f0d46a38fb1b), tagged `v3.5.4-487`, added no new features and fixed the confirmed findings of a code review; see the [build 487 review]({{< relref "/docs/update.md" >}}#354-build-487-review).

Build 486 was commit [fff584d1](https://github.com/rsyncOSX/RawCull/commit/fff584d1ab5e8ecaf1dd8ce346e3cfd1ab072eb5); it was merged to `main` as [ff05e519](https://github.com/rsyncOSX/RawCull/commit/ff05e51936534b25e15bc49d290e1db7400dd2a7), and the tag `v3.5.4-486` is on [5c514bc6](https://github.com/rsyncOSX/RawCull/commit/5c514bc6d6702f40a49fefbaacf1f4e0424c6581), two commits later, with no change in behavior. It checks one burst or many for soft frames; see the [build 486 review]({{< relref "/docs/update.md" >}}#354-build-486-review).

Build 485 was commit [61b8a2b9](https://github.com/rsyncOSX/RawCull/commit/61b8a2b988a0b93b04563c383cb3c7d792b6e435); the tag `v3.5.4-485` is on its merge to `main`, [ba3d8384](https://github.com/rsyncOSX/RawCull/commit/ba3d8384b69b3816b87c397a58fe9e932d6150c0), with the same source. Build 485 ranks analysed bursts again after a grid **Re-score**; see the [build 485 review]({{< relref "/docs/update.md" >}}#354-build-485-review).

Build 484 was commit [562f4350](https://github.com/rsyncOSX/RawCull/commit/562f43507ce57f9fa89abcb019c54e71f85c15c6); the tag `v3.5.4-484` is on its merge to `main`, [b1e405da](https://github.com/rsyncOSX/RawCull/commit/b1e405da077bb71c05cacf60c4017492a9591170), with the same source. Build 484 added optional sharpness scoring inside the subject's outline; see the [build 484 review]({{< relref "/docs/update.md" >}}#354-build-484-review).

Build 483 was commit [ea6a14db](https://github.com/rsyncOSX/RawCull/commit/ea6a14dbc8503a2a4872335c68d6d29846cde760); the tag `v3.5.4-483` is on its merge to `main`, [0f1f206e](https://github.com/rsyncOSX/RawCull/commit/0f1f206e3ff728fc7c5d0308fcf234b2623e967f), with the same source. Build 483 scores sharpness at 1,024 px, keeps review marks with the ratings, stops the one-click actions from rejecting frames and says *sharpest* instead of *best*; see the [build 483 review]({{< relref "/docs/update.md" >}}#354-build-483-review). Build 482, commit [02d117d4](https://github.com/rsyncOSX/RawCull/commit/02d117d44d9714f5e1459c3e272daf5f31052637), added People Ranking for groups. Build 481 was commit [aae5c498](https://github.com/rsyncOSX/RawCull/commit/aae5c4984f588307ccf343646d443260034a54fc), tagged `v3.5.4-481`. See the [build 481 review]({{< relref "/docs/update.md" >}}#354-build-481-review) and the [retag review]({{< relref "/docs/update.md" >}}#354-build-481-retag-review).

| Area | Change | Guide |
| --- | --- | --- |
| Eye state | Each detected face in Close Up shows **Eyes open**, **Eyes closed** or **Eyes unclear**, measured from Vision eye contours and, when Qwen is installed, a one-word Qwen check of the eye line. **Settings › AI › Check eyes with Qwen** switches the Qwen check; it pauses while another AI task holds the lease | [Close Up]({{< relref "closeups.md" >}}#eye-state-on-human-faces), [AI Runtime]({{< relref "ai/airuntime.md" >}}#shared-inference-the-lease-and-the-generation-gate) |
| People Ranking | Frames whose face has closed eyes move last; the button's help says how many moved | [Burst Groups]({{< relref "burstgroup.md" >}}#people-ranking-in-the-comparison-workspace) |
| People Ranking for groups | Build 482: People Ranking also ranks frames with several faces. Each face is matched to the face it overlaps most in the previous frame, and a frame scores by its least detailed face, so one soft face spoils it. A frame where any face has closed eyes moves last. A changed face count, an unmatched face or faces that vary too much in size stop the ranking, and the alert names the frame. The face strip shows **N faces ready** instead of a warning | [Burst Groups]({{< relref "burstgroup.md" >}}#people-ranking-in-the-comparison-workspace) |
| Review | A report-selection retry now names the single-ID rule, so Qwen no longer repeats the allowed-ID list in every report key; a report that failed synthesis keeps its coverage limitations | [Full Review Execution]({{< relref "ai/full-review.md" >}}) |
| Fixes | Memory-pressure warnings stop at 50 MiB (preview) and 16 MiB (grid) instead of shrinking toward 0, which `NSCache` treats as unlimited; file discovery skips hidden AppleDouble files; a new thumbnail preload waits for the old one to drain; disk cache cleanup deletes only cache-named files; Review no longer marks a previous finished run as cancelled and redoes a stage whose subject mask could not be saved | [Memory Pressure]({{< relref "memorypressure.md" >}}), [Thumbnails]({{< relref "thumbnail.md" >}}), [Full Review Execution]({{< relref "ai/full-review.md" >}}) |
| Code structure | Burst grouping moved out of `SimilarityScoringModel` into `SimilarityBurstGroupingModel`, and the semantic-search forwarding layer was removed; no visible change | [Code Complexity]({{< relref "code-complexity.md" >}}), [Burst Groups]({{< relref "burstgroup.md" >}}) |
| Sharpness size | Build 483: sharpness is scored at 1,024 px or more instead of 512 px, because burst picks changed too easily at the smaller size. Catalogs scored before need scoring once more ([c7944f78](https://github.com/rsyncOSX/RawCull/commit/c7944f78082c06371aaac473b077f29dca82d680)) | [Detailed Sharpness Scoring]({{< relref "detailsharpnessscoring.md" >}}#preset-and-quality) |
| Keep Best and Keep Top Two | Build 483: they rate their picks and leave every other frame unchanged; before, they rejected the rest of the burst ([f035eb92](https://github.com/rsyncOSX/RawCull/commit/f035eb92d2000e66927657d273bd94d941eda7a0)) | [Burst Groups]({{< relref "burstgroup.md" >}}#user-actions) |
| Burst labels | Build 483: **Sharpest** and **Clearly sharpest** replace *Best* and *High confidence*, and the weighted *Best Frame* score is called the ranking, because it measures sharpness and not which photograph is best ([ea6a14db](https://github.com/rsyncOSX/RawCull/commit/ea6a14dbc8503a2a4872335c68d6d29846cde760)) | [Burst Groups]({{< relref "burstgroup.md" >}}#confidence-and-one-click-safety) |
| Re-score | Build 485: a grid **Re-score** also ranks the analysed bursts again; before, they kept the old order and suggested frame ([fbe48962](https://github.com/rsyncOSX/RawCull/commit/fbe48962ab71d7bfb819eabf06f39548b9686e6b)) | [Burst Groups]({{< relref "burstgroup.md" >}}#grouping-rules) |
| Review marks | Build 483: reviewed and deferred marks are saved with the ratings, so Delete Cache, reindexing and long catalog paths no longer lose them ([5fe2e055](https://github.com/rsyncOSX/RawCull/commit/5fe2e055175885cb57bd5b0ca54bdf229540ce48)) | [Burst Groups]({{< relref "burstgroup.md" >}}#review-marks) |
| Soft-frame check | Build 486: **Check for Soft Frames** measures detail inside the subject's outline, found with SAM 3, in one burst or many ([b18c154b](https://github.com/rsyncOSX/RawCull/commit/b18c154b), [d449e8ae](https://github.com/rsyncOSX/RawCull/commit/d449e8ae)). Build 492: a frame with little fine detail in the head is **Possibly soft**, also when the whole burst is soft; without a clear head, a frame below half of the burst's sharpest is. A frame without an animal is marked **No subject** ([549a07e2](https://github.com/rsyncOSX/RawCull/commit/549a07e248d9d2cae9ee3bba8f62a5e77e47944d)). Build 491: a checked burst is ranked again with it, so the suggested frame can change; nothing is rated or rejected ([fe0e264a](https://github.com/rsyncOSX/RawCull/commit/fe0e264a42f540982a2acf15dadcf86fcf28077b)) | [Burst Groups]({{< relref "burstgroup.md" >}}#check-a-burst-for-soft-frames) |
| Zoom view | Build 492: `Z` shows the embedded JPG at actual pixels, centered on the AF point, as in Loupe and the grids ([74e4349f](https://github.com/rsyncOSX/RawCull/commit/74e4349fd22d167db8676b31b09d738d0e65e257)) | [Viewer Architecture]({{< relref "viewer-architecture.md" >}}) |
| Outline scoring removed | Builds 484 to 490 could score the whole catalog inside the outline with a **Subject Outline** setting. It is gone; catalog scoring is always the quick standard score, and catalogs scored with it are scored again once ([fe0e264a](https://github.com/rsyncOSX/RawCull/commit/fe0e264a42f540982a2acf15dadcf86fcf28077b)) | [Detailed Sharpness Scoring]({{< relref "detailsharpnessscoring.md" >}}#11-optional-outline-score) |
| Next-step bar | Build 488: a bar names the next step from adding a catalog to copying, with one button. Copies and skipped steps are saved with the ratings ([805cf178](https://github.com/rsyncOSX/RawCull/commit/805cf1785ac02d05aaedf278d2ace21421481af7), [f649b9cf](https://github.com/rsyncOSX/RawCull/commit/f649b9cfc163922e1c3e167d03029dd01bf5157b)) | [Burst Groups]({{< relref "burstgroup.md" >}}#the-next-step-bar) |
| Burst preparation | Build 488: it can be cancelled, and the next run reuses the photos already compared ([04035f34](https://github.com/rsyncOSX/RawCull/commit/04035f342f324eeb9b88d660762ce4122f933a00), [286352fd](https://github.com/rsyncOSX/RawCull/commit/286352fda0ed33f3054a98ed962b5c929f1d25d0)) | [Burst Groups]({{< relref "burstgroup.md" >}}#the-next-step-bar) |
| Copy Keepers | Build 488: copying takes photos marked with `P` or rated 2 stars or more; before, `P` alone was not copied ([33873ce1](https://github.com/rsyncOSX/RawCull/commit/33873ce1ba4b59b618cee5dec8e50a74c2d24655)) | [Internal API]({{< relref "apidocs/rawcull-internal-api.md" >}}) |
| Burst checks | Build 491: one panel shows which checks the bursts have had and runs soft frames, AI comments or both ([a895e57b](https://github.com/rsyncOSX/RawCull/commit/a895e57b4ede1d94707bb62f3f647381ecf8b6b2)) | [Burst Groups]({{< relref "burstgroup.md" >}}#burst-checks) |
| AI comments | Build 491: saved per catalog, and **Delete Cache** also clears them, soft frames, faces, eye states and subject masks ([bd03c7ea](https://github.com/rsyncOSX/RawCull/commit/bd03c7eab6796d86287c72204c5127fdf6700ba3)) | [File Read and Write]({{< relref "filereadandwrite.md" >}}#burst-assessment-storage) |
| MCP | Build 489: a burst assessment checks for soft frames first ([faed409c](https://github.com/rsyncOSX/RawCull/commit/faed409cef66ced5bd7a73daf260b1a1acb08f00)). Build 491: rankings match the app ([074359db](https://github.com/rsyncOSX/RawCull/commit/074359db7dd3c30e26c347389a19f332a860d15e)) | [AI Assessment]({{< relref "ai/aiassessment.md" >}}) |
| Help | Build 491: **Help › RawCull Help** opens at the topic for the current view and says which model each control uses ([ec0a43fa](https://github.com/rsyncOSX/RawCull/commit/ec0a43fae7726b95163c34b54e4701df20bb48b2)) | [Internal API]({{< relref "apidocs/rawcull-internal-api.md" >}}#next-step-and-help) |
| Filmstrip | Build 491: the thumbnail strip no longer stays blank after going from a long burst to a short one ([4c53bb2d](https://github.com/rsyncOSX/RawCull/commit/4c53bb2da38a081913563399084bf71480565d02)) | [Viewer Architecture]({{< relref "viewer-architecture.md" >}}) |
| Recovery | Build 487: a damaged ratings file offers **Restore Backup**, and a reset keeps a copy of the backup ([2a9ab979](https://github.com/rsyncOSX/RawCull/commit/2a9ab979cf20ce4138cebbbc094853a0c6a7fc65)). Unreadable settings are copied before they are replaced ([7099ba1a](https://github.com/rsyncOSX/RawCull/commit/7099ba1a5bc2b50fdc8a1b87125555221fbf911e)) | [File Read and Write]({{< relref "filereadandwrite.md" >}}#persistence-initialization-and-recovery) |
| Copying | Build 487: a copy stops when ratings cannot be written to sidecars, with **Copy Anyway** to go on ([2a9ab979](https://github.com/rsyncOSX/RawCull/commit/2a9ab979cf20ce4138cebbbc094853a0c6a7fc65)). Folder access is kept until rsync has ended ([7099ba1a](https://github.com/rsyncOSX/RawCull/commit/7099ba1a5bc2b50fdc8a1b87125555221fbf911e)) | [XMPSidecarKit]({{< relref "packages/xmpsidecarkit.md" >}}#copy-with-sidecars) |
| Burst state | Build 487: rating a frame keeps a decision, chosen winner or deferral ([72b0126a](https://github.com/rsyncOSX/RawCull/commit/72b0126a2b76a394a8808a60875601852ad993df)), and a chosen winner comes first in Keep Top Two ([2a9ab979](https://github.com/rsyncOSX/RawCull/commit/2a9ab979cf20ce4138cebbbc094853a0c6a7fc65)) | [Burst Groups]({{< relref "burstgroup.md" >}}#review-states) |
| Indexing and caches | Build 487: similarity results are saved 64 photos at a time, and disk cache entries unused for 30 days are removed ([82e45033](https://github.com/rsyncOSX/RawCull/commit/82e45033c48cbb8a393f0042263f5f6e08ee2e3c)) | [Cache System]({{< relref "cache.md" >}}#disk-caches) |
| AI models | Build 487: downloaded files are checked against pinned hashes ([82e45033](https://github.com/rsyncOSX/RawCull/commit/82e45033c48cbb8a393f0042263f5f6e08ee2e3c)); an idle Qwen model is unloaded, and an unchanged one is kept ([7099ba1a](https://github.com/rsyncOSX/RawCull/commit/7099ba1a5bc2b50fdc8a1b87125555221fbf911e)) | [AI Models]({{< relref "ai/aiinrawcull.md" >}}), [AI Runtime]({{< relref "ai/airuntime.md" >}}#qwen-model-lifetime) |
| Packages and tests | Nine pins updated, among them PhotoAnalysisKit 1.4.3; still 25 pins. Opt-in performance, installed-model and release tests and their scripts moved to the separate RawCull-test repository; the smoke manifest expects 385 identifiers. Release tags now name the build (`v3.5.4-481`) | [Packages]({{< relref "packages/_index.md" >}}), [Developer guide]({{< relref "apidocs/rawcullapidoc.md" >}}#tests-and-release-checks) |

## What is new in 3.5.3

3.5.3 build 480, commit [40a6dbf0](https://github.com/rsyncOSX/RawCull/commit/40a6dbf0221913a52bdd5af257f68cc77a2a9a4c), tagged `v3.5.3`. Build 478 reverts the display-ready zoom and loupe images that build 477 added. Build 480 lets a cancelled AI assessment continue. See the [review record]({{< relref "/docs/update.md" >}}#353-incremental-review) and the [build 480 follow-up]({{< relref "/docs/update.md" >}}#353-build-480-follow-up).

| Area | Change | Guide |
| --- | --- | --- |
| Burst review | **Previous Burst** and **Next Burst** visit only bursts that are not reviewed or deferred; **Mark Reviewed** opens the next open burst; the `G` shortcut and its silent defer are removed | [Burst Groups]({{< relref "burstgroup.md" >}}#browse-open-bursts-and-the-burst-map) |
| AI Assessment | **Previous Assessment** and **Next Assessment** skip assessments whose burst is closed; both views share one title and burst number | [Burst Groups]({{< relref "burstgroup.md" >}}#browse-open-bursts-and-the-burst-map) |
| Burst AI assessment | Build 480: a cancelled or interrupted run offers **Continue (N left)** and keeps its results; opening Settings no longer stops the run or unloads Qwen | [Burst Groups]({{< relref "burstgroup.md" >}}#continue-a-cancelled-run), [AI Runtime]({{< relref "ai/airuntime.md" >}}#an-unchanged-refresh-leaves-a-running-task-alone) |
| Burst map | One tick per burst with its state and AI assessment, an overview of every burst, and **View > Show Burst Map** | [Burst Groups]({{< relref "burstgroup.md" >}}#browse-open-bursts-and-the-burst-map) |
| Zoom | Pan and pinch no longer rebuild the whole zoom overlay. Preparing zoom and loupe images off the main actor was tried in build 477 and reverted in build 478 | [Viewer Architecture]({{< relref "viewer-architecture.md" >}}#zoom-and-loupe-draw-the-loaded-image) |
| Lookups | Review masks, Review decisions, AI Assessment and the burst map use cached indexes instead of catalog scans | [Performance]({{< relref "performance.md" >}}#what-353-changes-and-does-not-measure), [Internal API]({{< relref "apidocs/rawcull-internal-api.md" >}}) |

## What is new in 3.5.2

3.5.2 build 474, commit [95fe52d9](https://github.com/rsyncOSX/RawCull/commit/95fe52d9d6a9e2f6b8e1650fe41804ff613e2880), tagged `v3.5.2`. See the [review record]({{< relref "/docs/update.md" >}}#352-incremental-review).

| Area | Change | Guide |
| --- | --- | --- |
| XMP sidecars | Export and import of ratings and rejects with a preview, a banner when sidecars hold new ratings, a per-photo conflict choice, and copying sidecars with tagged files, through XMPSidecarKit 1.0.0 | [XMPSidecarKit]({{< relref "packages/xmpsidecarkit.md" >}}#9-rawcull-integration), [File Read and Write]({{< relref "filereadandwrite.md" >}}) |
| Sharpness | One ranking key, the gain-invariant focus ratio from PhotoAnalysisKit 1.4.2, compared within each burst; labels and the info panel are relative to the burst's best frame | [Detailed Sharpness Scoring]({{< relref "detailsharpnessscoring.md" >}}#10-the-focus-ratio-rawculls-ranking-key), [Focus Mask and Sharpness]({{< relref "focusmask.md" >}}) |
| Grid and loupe | Sort by name or similarity only; burst views order frames by sharpness. The AF-center sort key and its backfill are removed | [Focus Mask and Sharpness]({{< relref "focusmask.md" >}}) |
| Close Up | Each card in a burst shows the burst evidence and why the recommended frame was chosen | [Close Ups]({{< relref "closeups.md" >}}), [Burst Groups]({{< relref "burstgroup.md" >}}) |
| Packages | 25 pins: ParseRsyncOutput 1.0.2, PhotoAnalysisKit 1.4.2, PhotoEvidenceKit 1.1.6 and the new XMPSidecarKit 1.0.0. A failed rsync stats parse no longer writes a debug file to the home folder | [Packages]({{< relref "packages/_index.md" >}}) |

## What is new in 3.5.1

| Area | Change | Guide |
| --- | --- | --- |
| Burst assessment | **Assess Closest Calls** assesses only low- and medium-confidence bursts with two distinct top frames, low confidence first. **Assess All Bursts** keeps the earlier behavior | [Burst Groups]({{< relref "burstgroup.md" >}}#assess-the-ranked-pair-in-each-burst) |
| AI Assessment window | The filmstrip keeps the left pane's frame before the right pane's | [Burst Groups]({{< relref "burstgroup.md" >}}#three-opinions-on-the-best-frame) |
| Review photo | The magnifier is no longer saved, so Review opens with it off | [AI Models]({{< relref "ai/aiinrawcull.md" >}}#read-a-result) |

## What is new in 3.5.0

| Area | Change | Guide |
| --- | --- | --- |
| Review controls | Focus check is preselected, and choosing a type is separate from running it | [AI Models]({{< relref "ai/aiinrawcull.md" >}}) |
| Review photo | Focus point, focus mask and magnifier layers | [AI Models]({{< relref "ai/aiinrawcull.md" >}}#read-a-result), [Viewer Architecture]({{< relref "viewer-architecture.md" >}}) |
| Burst frames | AI top, Sharpest and Ranked first marks, with a bar when they differ | [Burst Groups]({{< relref "burstgroup.md" >}}#three-opinions-on-the-best-frame) |
| Burst assessment | Starting a new run over existing results asks first, and the toolbar and maintenance actions are disabled during a run | [Burst Groups]({{< relref "burstgroup.md" >}}) |
| Developer tools | `make test-full` syncs version and build into the README | [Developer guide]({{< relref "apidocs/rawcullapidoc.md" >}}) |

## State ownership and historical catalog performance

`BurstWorkflowController` retains [BurstReviewSessionModel.swift](https://github.com/rsyncOSX/RawCull/blob/6f2fc03ed7dcb0faf693a96a55e1ae31af39b7b7/RawCull/Model/ViewModels/BurstReviewSessionModel.swift)
for review decisions, independently of viewport/image sessions.
`SimilarityScoringModel` retains [RawCullSemanticSearchModel.swift](https://github.com/rsyncOSX/RawCull/blob/6f2fc03ed7dcb0faf693a96a55e1ae31af39b7b7/RawCull/Intelligence/SemanticSearch/RawCullSemanticSearchModel.swift)
for semantic evidence, provider configuration and queries, and
[SimilarityBurstGroupingModel.swift](https://github.com/rsyncOSX/RawCull/blob/aae5c4984f588307ccf343646d443260034a54fc/RawCull/Intelligence/Similarity/SimilarityBurstGroupingModel.swift) for burst groups. Callers
reach both directly, as `semanticSearchModel` and `burstGrouping`; the old
forwarding API was removed in build 481. Combined Review still has one mutable feature/run
owner, with orchestration, work support and comparison in separate extensions.

Preload workers await disk saves before releasing worker slots, but release
each file's grid gate before the save. See
[Performance Measurement]({{< relref "performance.md" >}}) for the historical
October 25 catalog reference, coalesced progress, cache-state limits and deferred
validation. The phase 3–6 encoder, grid and source-load candidates were deferred; reduced
sampled main-thread work does not establish faster loading or smoother frames.
The smoke manifest expects 427 unique test identifiers at build 492; build 491 expected 424, build 487 expected 419, build 486 expected 413, builds 484 and 485 expected 392, build 483 expected 386, build 481 expected 385, build 478 expected 382 and build 472 384. [Test targets](https://github.com/rsyncOSX/RawCull/blob/2c0c483bf71b993bab795ca8f0f1bd955261b425/Makefile)

## RAW previews in ZoomView

Fit-to-window RAW viewing can render bounded, eagerly completed pixels while
retaining native geometry. Native zoom preserves the developed-JPEG path; temporary
exposure inspection stays native. ZoomView says whether the displayed result is a
reduced preview or full detail, shows preparation progress and reports the latest
request duration, including cache retrieval. The current image stays visible while a
replacement loads. Read [RAW viewing policy]({{< relref "raw-inspection.md" >}}),
[performance results]({{< relref "performance.md" >}}) and
[the internal API]({{< relref "apidocs/rawcull-internal-api.md" >}}).

## Close Up

The burst and Single Images workspace embeds PhotoEvidenceKit's manual Close-ups
panel, with comparison membership, retained references, source-labeled crops, saved
regions and AF assistance from upright camera points. A strip above the manual cards
shows human faces and an animal head and eye pilot from the embedded previews of the
compared frames. The crops are inspection evidence. **Apply People Ranking** uses
face evidence for a temporary comparison order. See
[Close Up]({{< relref "closeups.md" >}}),
[Burst Groups]({{< relref "burstgroup.md" >}}) and
[Viewer Architecture]({{< relref "viewer-architecture.md" >}}).
