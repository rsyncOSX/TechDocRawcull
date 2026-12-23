+++
author = "Thomas Evensen"
title = "Burst Groups"
date = "2026-07-15"
lastmod = "2026-12-23"
weight = 45
tags = ["burst", "similarity", "grouping", "vision", "sharpness"]
categories = ["technical details"]
mermaid = true

reviewed_commit = "280a79b9f2bbc73ee49540b875e9d056c86ae6bf"
reviewed_version = "3.5.5"
reviewed_build = 495
reviewed_on = "2026-12-23"
review_scope = "Checked against 3.5.5 build 495 at 280a79b9: the burst shortcuts only (B, L, K and 2). The rest of the page was not checked again. Before that: Checked against 3.5.4 build 492 at 09d7be69: labels from the head, No subject and the saved record. Before that: Checked against 3.5.4 build 491 at 074359db: next-step bar, Burst checks, saved AI comments and the ranking of checked bursts. Before that: Checked against 3.5.4 build 487 at 55f630d6: states kept when rating, and the chosen winner in Keep Top Two. Before that: Checked against 3.5.4 build 486 at fff584d1: the soft-frame check and the AI assessment card's closing message. Before that: Checked against 3.5.4 build 485 at 61b8a2b9: re-ranking after Re-score and the Possibly soft comparison. Before that: Checked against 3.5.4 build 484 at 562f4350: outline scores in the ranking, the Possibly soft badge and the snapshot signature. Before that: Checked against 3.5.4 build 483 at ea6a14db: burst labels; review marks and one-click ratings. Before that: Checked against 3.5.4 build 482 at 02d117d4: People Ranking for groups. Before that, build 481 at aae5c498: grouping state now in SimilarityBurstGroupingModel, and stale eye states from an older face detector skipped; the rest as reviewed at 2c0c483b."
+++

# Burst Groups

Burst analysis turns a flat catalog into groups of adjacent, visually similar
frames. It ranks each multi-frame group, presents review queues, and supports
culling decisions such as keeping the best frame, keeping the top two, deferring
a group, or marking it reviewed.

The implementation separates application commands in `BurstWorkflowController`, worker
orchestration in `BurstAnalysisCoordinator`, backend-selectable similarity
indexing behind `RawCullSimilarityFeature`, pure grouping and ranking engines,
two levels of artifact persistence, and the review UI. Vision feature prints are
the safe default. A validated CLIP model can become the active burst-similarity
backend when the user enables it; the rest of the burst pipeline works with
typed `SimilarityArtifact` values rather than assuming one representation.

## Source Map

| Area                                         | Main files                                                                                                                            |
| -------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| Application commands and result publication  | [RawCull/Model/ViewModels/BurstWorkflowController+Grouping.swift](https://github.com/rsyncOSX/RawCull/blob/6f2fc03ed7dcb0faf693a96a55e1ae31af39b7b7/RawCull/Model/ViewModels/BurstWorkflowController+Grouping.swift)                                                                       |
| Worker orchestration and cache compatibility | [RawCull/Intelligence/BurstAnalysis/BurstAnalysisCoordinator.swift](https://github.com/rsyncOSX/RawCull/blob/6f2fc03ed7dcb0faf693a96a55e1ae31af39b7b7/RawCull/Intelligence/BurstAnalysis/BurstAnalysisCoordinator.swift) and coordinator extensions                                        |
| Similarity feature and shared state          | [RawCull/Intelligence/Similarity/RawCullSimilarityFeature.swift](https://github.com/rsyncOSX/RawCull/blob/6f2fc03ed7dcb0faf693a96a55e1ae31af39b7b7/RawCull/Intelligence/Similarity/RawCullSimilarityFeature.swift), [SimilarityScoringModel.swift](https://github.com/rsyncOSX/RawCull/blob/6f2fc03ed7dcb0faf693a96a55e1ae31af39b7b7/RawCull/Intelligence/Similarity/SimilarityScoringModel.swift), [SimilarityBurstGroupingModel.swift](https://github.com/rsyncOSX/RawCull/blob/aae5c4984f588307ccf343646d443260034a54fc/RawCull/Intelligence/Similarity/SimilarityBurstGroupingModel.swift) |
| Backend composition and adapters             | [RawCull/Intelligence/Composition/RawCullAIModelRuntime.swift](https://github.com/rsyncOSX/RawCull/blob/6f2fc03ed7dcb0faf693a96a55e1ae31af39b7b7/RawCull/Intelligence/Composition/RawCullAIModelRuntime.swift), [RawCull/Intelligence/Similarity/RawCullVisionSimilarityService.swift](https://github.com/rsyncOSX/RawCull/blob/6f2fc03ed7dcb0faf693a96a55e1ae31af39b7b7/RawCull/Intelligence/Similarity/RawCullVisionSimilarityService.swift) |
| Per-file durable artifacts                   | [RawCull/Intelligence/Persistence/PerFileAnalysisArtifactStore.swift](https://github.com/rsyncOSX/RawCull/blob/6f2fc03ed7dcb0faf693a96a55e1ae31af39b7b7/RawCull/Intelligence/Persistence/PerFileAnalysisArtifactStore.swift)                                                                 |
| Pure grouping and ranking                    | RawCullCore [Sources/RawCullCore/BurstGroupingEngine.swift](https://github.com/rsyncOSX/RawCullCore/blob/d25a51e65ad32a82bf82f86fa0ec07d6e14498e9/Sources/RawCullCore/BurstGroupingEngine.swift), [BurstRankingEngine.swift](https://github.com/rsyncOSX/RawCullCore/blob/d25a51e65ad32a82bf82f86fa0ec07d6e14498e9/Sources/RawCullCore/BurstRankingEngine.swift)                                               |
| Shared models                                | RawCullCore [Sources/RawCullCore/BurstAnalysisModels.swift](https://github.com/rsyncOSX/RawCullCore/blob/d25a51e65ad32a82bf82f86fa0ec07d6e14498e9/Sources/RawCullCore/BurstAnalysisModels.swift); app [BurstAnalysisModels.swift](https://github.com/rsyncOSX/RawCull/blob/6f2fc03ed7dcb0faf693a96a55e1ae31af39b7b7/RawCull/Intelligence/BurstAnalysis/BurstAnalysisModels.swift), [BurstReviewQueueModels.swift](https://github.com/rsyncOSX/RawCull/blob/6f2fc03ed7dcb0faf693a96a55e1ae31af39b7b7/RawCull/Intelligence/BurstAnalysis/BurstReviewQueueModels.swift)          |
| Cache and repository boundary                | [RawCull/Intelligence/Persistence/BurstAnalysisCache.swift](https://github.com/rsyncOSX/RawCull/blob/6f2fc03ed7dcb0faf693a96a55e1ae31af39b7b7/RawCull/Intelligence/Persistence/BurstAnalysisCache.swift), [RawCull/Intelligence/BurstAnalysis/BurstAnalysisCacheRepository.swift](https://github.com/rsyncOSX/RawCull/blob/6f2fc03ed7dcb0faf693a96a55e1ae31af39b7b7/RawCull/Intelligence/BurstAnalysis/BurstAnalysisCacheRepository.swift)  |
| Ratings and manual overrides                 | [CullingModel.swift](https://github.com/rsyncOSX/RawCull/blob/6f2fc03ed7dcb0faf693a96a55e1ae31af39b7b7/RawCull/Model/ViewModels/CullingModel.swift), [SavedFiles.swift](https://github.com/rsyncOSX/RawCull/blob/6f2fc03ed7dcb0faf693a96a55e1ae31af39b7b7/RawCull/Model/JSON/SavedFiles.swift)                                                                                              |
| Burst home and review list                   | [BurstGroupsHomeView.swift](https://github.com/rsyncOSX/RawCull/blob/6f2fc03ed7dcb0faf693a96a55e1ae31af39b7b7/RawCull/Views/SimilarityGridView/BurstGroupsHomeView.swift), [SimilarityGridSelectionView.swift](https://github.com/rsyncOSX/RawCull/blob/6f2fc03ed7dcb0faf693a96a55e1ae31af39b7b7/RawCull/Views/SimilarityGridView/SimilarityGridSelectionView.swift), [CullingGridView.swift](https://github.com/rsyncOSX/RawCull/blob/6f2fc03ed7dcb0faf693a96a55e1ae31af39b7b7/RawCull/Views/CullingGrid/CullingGridView.swift)                                             |
| Single-burst workspace and comparison        | [BurstCullingWorkspaceView.swift](https://github.com/rsyncOSX/RawCull/blob/6f2fc03ed7dcb0faf693a96a55e1ae31af39b7b7/RawCull/Views/ComparisonGridView/BurstCullingWorkspaceView.swift), [ComparisonGridView.swift](https://github.com/rsyncOSX/RawCull/blob/6f2fc03ed7dcb0faf693a96a55e1ae31af39b7b7/RawCull/Views/ComparisonGridView/ComparisonGridView.swift)                                                                         |
| Batch badge selection and rating              | [CullingGridSelectionCoordinator.swift](https://github.com/rsyncOSX/RawCull/blob/6f2fc03ed7dcb0faf693a96a55e1ae31af39b7b7/RawCull/Views/CullingGrid/CullingGridSelectionCoordinator.swift), [CullingGridView.swift](https://github.com/rsyncOSX/RawCull/blob/6f2fc03ed7dcb0faf693a96a55e1ae31af39b7b7/RawCull/Views/CullingGrid/CullingGridView.swift)                                                                      |
| Review subject outlines | [ReviewSubjectMasks](https://github.com/rsyncOSX/RawCull/blob/6f2fc03ed7dcb0faf693a96a55e1ae31af39b7b7/RawCull/Intelligence/CombinedReview/ReviewSubjectMasks.swift) · [SubjectMaskOutlineRenderer](https://github.com/rsyncOSX/RawCull/blob/6f2fc03ed7dcb0faf693a96a55e1ae31af39b7b7/RawCull/Intelligence/SubjectMasks/SubjectMaskOutlineRenderer.swift) |
| Tests                                        | [RawCullCore/Tests/RawCullCoreTests/BurstGroupingEngineTests.swift](https://github.com/rsyncOSX/RawCullCore/blob/d25a51e65ad32a82bf82f86fa0ec07d6e14498e9/Tests/RawCullCoreTests/BurstGroupingEngineTests.swift), [BurstRankingEngineTests.swift](https://github.com/rsyncOSX/RawCullCore/blob/d25a51e65ad32a82bf82f86fa0ec07d6e14498e9/Tests/RawCullCoreTests/BurstRankingEngineTests.swift), app burst/culling tests         |

## End-to-End Flow

```mermaid
flowchart TD
    A["Analyze Bursts"] --> B["BurstWorkflowController builds immutable request"]
    B --> C["BurstAnalysisCoordinator owns generation and task"]
    C --> H0["Hydrate valid per-file similarity artifacts"]
    H0 --> D{"Valid BurstAnalysisCache and matching artifact digest?"}
    D -->|"yes"| E["Remap cached IDs and apply snapshot"]
    D -->|"no"| F{"Sharpness scores missing?"}
    F -->|"yes"| G["Calibrate and score target files"]
    F -->|"no"| H["Reuse scores"]
    G --> I{"Similarity artifacts missing?"}
    H --> I
    I -->|"yes"| J["Index with active Vision or CLIP service"]
    I -->|"no"| K["Reuse descriptor-valid artifacts"]
    J --> L["Commit per-file artifacts"]
    K --> M["Group adjacent frames"]
    L --> M
    M --> N["Rank multi-frame groups"]
    N --> O["Apply manual winner overrides"]
    O --> P["Save derived snapshot; review marks go to savedfiles.json"]
    P --> R["Restore soft-frame results and rank the checked bursts again"]
    R --> Q["Show dashboard, queues, and workspace"]
```

The coordinator owns the worker generation, task, progress, cache preparation,
missing sharpness/similarity work, grouping, ranking, and the primary cache
save. It receives callbacks for the application-owned catalog validity check and
final result publication. Every awaited phase is therefore protected by both the
coordinator generation and selected catalog; a cancelled or superseded run
cannot publish late results into a newer catalog.

`burstAnalysisOrderedFiles()` chooses the target. If files are selected, it takes
the selected files in the active scope. Otherwise, if a star filter is active, it
takes the files with that rating. Otherwise it takes every active file. The result
is sorted by `effectiveCaptureDate`, with the localized filename as tie-breaker.
Shot order therefore follows the clock, not the filename, so a card that rolled
over from `DSC09999` to `DSC00001` still groups correctly. Order matters because
the grouping engine only ever compares neighbours.

## Similarity Artifacts And Backend Selection

`SimilarityScoringModel` depends on the `RawCullSimilarityServicing` protocol.
The active service supplies a backend descriptor, the descriptors it can
produce, an indexing operation, and a distance operation. This keeps grouping
independent of whether the payload is a Vision feature print or a CLIP image
embedding.

`RawCullAIModelRuntime` owns provider selection and model resources;
`RawCullIntelligenceRuntime` owns stable feature surfaces:

- `RawCullVisionSimilarityService` is always available and is the
  startup/default service.
- `RawCullCLIPSimilarityService` is selected only when CLIP is enabled and the
  chosen model bundle has validated and produced a provider.
- A selected CLIP pass uses `fallbackPolicy: .none`. Failed files are retried
  once with the loaded provider, then once with a newly constructed provider.
  Successful CLIP artifacts survive; remaining failures are recorded and
  excluded from grouping. Vision is the startup/service-selection fallback,
  not an automatic whole-batch replacement for a partially failed CLIP pass.
  The concrete CLIP service lives in [RawCullVisionSimilarityService.swift](https://github.com/rsyncOSX/RawCull/blob/6f2fc03ed7dcb0faf693a96a55e1ae31af39b7b7/RawCull/Intelligence/Similarity/RawCullVisionSimilarityService.swift).

| Setting                     |                                       Current value |
| --------------------------- | --------------------------------------------------: |
| Input thumbnail maximum     |                                              512 px |
| Similarity pipeline version |                                                   3 |
| Artifact schema             | `SimilarityArtifactDescriptor.currentSchemaVersion` |
| Default backend             |                                Vision feature print |
| Optional backends           |          Validated OpenAI or DataComp CLIP provider |

Each `SimilarityArtifact` contains a descriptor and encoded payload. The
descriptor records backend identity, model fingerprint, representation,
preprocessing, normalization, configuration, and schema version.
`RawCullSimilarityArtifactValidation` compares that descriptor and the source
fingerprint before an artifact is admitted.

`PerFileAnalysisArtifactStore` persists individually valid artifacts
independently of the catalog-wide burst snapshot. On a later run,
`hydrateArtifacts(_:)` loads only artifacts allowed by the current service and
pipeline signature. This makes a partial index reusable and lets invalid entries
be removed without discarding every other file.

The same model can rank a catalog by distance from an anchor image. Burst
grouping calculates distances only between adjacent files. Those distances are
cached in memory under the current artifact/backend signature and reused when
regrouping remains compatible.

## Grouping Rules

`BurstGroupingEngine.group(...)` makes one sequential pass. It starts a new
group when any boundary rule fires.

| Boundary reason             | Trigger                                                                                                            |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| Visual distance changed     | Adjacent active-backend distance is at or above `visualDistanceThreshold`                                          |
| Similarity evidence missing | No adjacent distance is available                                                                                  |
| Capture gap                 | Absolute capture-date gap exceeds `maxTimeGapSeconds`; modification-date fallback uses `maxFallbackTimeGapSeconds` |
| Camera changed              | Normalized camera value changed and `requireSameCamera` is enabled                                                 |
| Focal length changed        | Parsed focal-length delta exceeds `maxFocalLengthDeltaMM`                                                          |
| Exposure changed            | Shutter, aperture or ISO delta exceeds 0.5 EV, or exposure compensation exceeds 0.34 EV; unparseable values use conservative text fallback                                      |

Lens changes are recorded as evidence but do not independently split a group.
They do make group metadata unstable during ranking.

Default configuration:

```text
visualDistanceThreshold = 0.25
maxTimeGapSeconds = 2.0
maxFallbackTimeGapSeconds = 10.0
requireSameCamera = true
requireSimilarFocalLength = true
maxFocalLengthDeltaMM = 3.0
algorithmVersion = 4
```

The burst sensitivity control changes only the visual threshold.
`reGroupBursts()` cancels older grouping work, reuses similarity artifacts and
adjacent-distance data, rebuilds rankings, and saves a new cache. The current
home/category presentation is preserved instead of being forced into the grouped
grid.

Since build 485 new scores also reach analysed bursts. After a grid **Re-score**,
`CatalogController` calls `refreshBurstRankings(scoredFileIDs:)`, which keeps the groups and
ranks them again ([fbe48962](https://github.com/rsyncOSX/RawCull/commit/fbe48962ab71d7bfb819eabf06f39548b9686e6b)). Before, the bursts kept their old
ranking until the next analysis. A scoring run replaces every score, so only a burst whose
files were all in the run is ranked again; the others keep their ranking. Review states and
manual winners are kept, and the cache is saved only when the run covered every analysed file.
A cancelled run leaves no scores and changes no ranking, and nothing happens while a burst
analysis is running. Protected by
[BurstRankingRefreshTests](https://github.com/rsyncOSX/RawCull/blob/61b8a2b988a0b93b04563c383cb3c7d792b6e435/RawCullTests/BurstRankingRefreshTests.swift).

Since build 481 the grouping state has its own owner, `SimilarityBurstGroupingModel`,
which `SimilarityScoringModel` holds as `burstGrouping`. It keeps the groups and
their lookup, boundary evidence, sensitivity, burst mode, the running grouping
task and the adjacent-distance cache. `SimilarityScoringModel.groupBursts` hands
it the current embeddings and similarity service. Each run takes a new value of
the grouping run counter, and a catalog reset bumps it too, so a run that was
overtaken or started before the reset never publishes its groups.

## Ranking Formula

`BurstRankingEngine` computes:

```text
overall =
    rankingSharpness * 0.62
  + focusPoint      * 0.12
  + saliency        * 0.10
  + metadata        * 0.16
```

Sharpness is normalized by the burst's own sharpest score:
`SharpnessScoringModel.rankBursts` passes each group's best score as `maxScore`,
so a recommendation never depends on other scenes in the catalog and no
sharpness value compares across bursts. The score itself is PhotoAnalysisKit's
focus ratio, measured around the recorded AF point, else the winning salient
region, else the inner frame. In a burst
[checked for soft frames](#ranking-a-checked-burst) it is the
detail inside the subject's outline. The formula is the same for both. When at least two group members have scores and
their normalized spread is at least 0.03, normalized and burst-relative
(min–max) sharpness are blended:

```text
rankingSharpness = normalizedSharpness * 0.65
                 + burstRelativeSharpness * 0.35
```

The other components are heuristic evidence:

- Focus is 0.70 when camera AF data exists and 0.45 otherwise.
- Saliency is 0.75 when the subject label matches the group's dominant label,
  0.25 on a mismatch, and 0.45–0.60 when evidence is incomplete.
- Metadata starts at 0.70 for stable groups or 0.40 otherwise and gains 0.15
  for tight similarity. Above ISO 1600 it loses 0.05 per stop, capped at 0.15,
  and gains 0.05 at f/5.6 or wider. Lower motion risk adds 0.05; elevated
  motion risk subtracts a stop-based penalty capped at 0.15. The final
  component is clamped to 0...1. High ISO (3200+) is also a candidate caution.

Ties in overall score retain original shot order.

## Confidence And One-Click Safety

| Confidence | Conditions                                                                                                                                                                                     |
| ---------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| High       | Scores exist, group has at least 3 files, best leads second by at least 0.12, best normalized sharpness is at least 0.65, metadata is stable, all members have parsed capture times, and all internal visual distances are below 0.22 |
| Medium     | Best leads by at least 0.05 and metadata is stable                                                                                                                                             |
| Low        | Scores are absent, candidates are close, or evidence is unstable                                                                                                                               |

`isSafeForOneClickCulling` is true only for high-confidence results.
`keepBestInGroup` and `keepTopTwoInGroup` also require the current sharpness
score table to be non-empty; otherwise they return without changing ratings.

The app names these levels for what was measured ([ea6a14db](https://github.com/rsyncOSX/RawCull/commit/ea6a14dbc8503a2a4872335c68d6d29846cde760)):

| Confidence | Level shown | Badge on the recommended frame |
| ---------- | ----------- | ------------------------------ |
| High       | **Clearly sharpest** | **Sharpest** |
| High, but another frame measured sharper | **Clear lead** | **Suggested** |
| Medium     | **Review recommended**, or **Medium confidence** in the burst header and on Close Up cards | **Suggested** |
| Low        | **Low confidence** | **Check frame** |

The second row is a safeguard: the ranking also weighs focus point, subject and
exposure. In 336 measured bursts every high- and medium-confidence pick was the
sharpest frame, and 17 of 173 low-confidence picks were not. A saved AI assessment
stores only the confidence, so it shows **Clearly sharpest** for every high level.

High confidence means that one frame is clearly the *sharpest by the score*, not
that it is the best photograph. The score stretches each burst so that its
sharpest frame gets 1 and its softest 0, so a small lead can reach the 0.12 gap:
in a measurement of 336 bursts at 1,024 px, 18 of 29 high-confidence picks led the
next frame's raw sharpness by less than 5 %. That is why the one-click actions
rate their picks and never reject the other frames ([f035eb92](https://github.com/rsyncOSX/RawCull/commit/f035eb92d2000e66927657d273bd94d941eda7a0)). See
the
[measurement guide](https://github.com/rsyncOSX/RawCull-test/blob/main/Docs/BurstMeasurements.md).

In a burst [checked for soft frames](#check-a-burst-for-soft-frames), a frame below half of the
sharpest also gets a gray **Possibly soft** badge in the grid and the comparison view, unless it is
rejected already. Outline measurements spread more within a burst, so more checked bursts can reach
high confidence; that has not been measured. The one-click actions still only rate their picks.

## Home Dashboard And Review Queues

After analysis, [BurstGroupsHomeView](https://github.com/rsyncOSX/RawCull/blob/074359db7dd3c30e26c347389a19f332a860d15e/RawCull/Views/SimilarityGridView/BurstGroupsHomeView.swift) composes `BurstGroupsHomeHeader`, `BurstChecksPanel`,
the **Review data** card and `BurstGroupsSidebar`. `BurstNextUpCard` shows only while the
[next-step bar](#the-next-step-bar) is hidden, because both say the same. Build 491 removed the queue and
recent-groups cards; the sidebar leads to the bursts, with **Saved for later** among them. The queue
categories are:

| Category        | Selection rule                                                                            |
| --------------- | ----------------------------------------------------------------------------------------- |
| All             | Every computed group, including singleton groups                                          |
| Single Images   | Groups containing exactly one file                                                        |
| Needs Review    | Multi-frame groups the photographer has not finished or deferred, whatever the confidence |
| Deferred        | Multi-frame groups explicitly deferred                                                    |
| Marked Reviewed | Multi-frame groups explicitly marked `.reviewed`                                          |
| Reviewed        | Marked reviewed, one-click decision applied, or a stored manual winner. The dashboard calls this **Completed**. |

The grouped culling grid can collapse a burst to its top three ranked frames. A
group header opens the dedicated workspace and toggles Reviewed or Deferred
state.

The grid can also derive batch selectors from visible burst-rank, saliency, and
sharpness badges. A normal badge action replaces the selection with every
visible match, Command toggles the matching set, and Shift extends/replaces
according to the coordinator's modifier policy. Batch rating applies one rating
to the resulting selected files. The coordinator is a pure value transformation
so these semantics are testable without SwiftUI.

`BurstCullingWorkspaceView` displays one large selected frame plus a bounded
three-frame image window around the current selection and a filmstrip of ranked
candidates. It reuses `ComparisonImagePaneView`,
`ComparisonViewportInteractionState`, `ImageSourceSelectionState`, and
`ZoomMetadataPanel` rather than creating a second image-inspection
implementation. The cache key combines file identity and selected image source.

`P`/`N` and the arrow keys move between frames, and `R` returns to the burst
list. Since 3.5.3 there is no key for the next group: **Previous Burst** and
**Next Burst** replace the removed `G` shortcut (see below). In the loupe and
zoom overlay `R` toggles developed RAW instead. Here the local key monitor claims
it first. For the same reason `P` means *previous frame* here and *keeper* in the
loupe. Use `0` to pick a keeper. The workspace
also exposes zoom, source selection (thumbnail, embedded JPEG with `J`, developed
RAW from the picker), focus evidence, rating, pick/reject, reviewed state, and the
detailed comparison grid. A separate toggle sorts the filmstrip by sharpness,
the focus ratio compared within the burst (since 3.5.2), or the
[soft-frame check](#check-a-burst-for-soft-frames) in a checked burst. It is a display order only. Escape
returns to the active burst list.

After build 495, **B** rates the top frame as **Keep best** does,
when the result is safe for a one-click action, and **L** saves the burst for later.
Holding either key down acts only once. **2** rates the selected frame two stars.
The shortcut guide on the photo lists these keys.

In the burst list, **Return** opens the burst, **B** keeps the best frame, **K** keeps
the top two and **U** undoes the last of these actions. **2** rates the selected photo
two stars there too; before, it kept the top two.

Focus check and Full can produce a subject outline. Press **S** on a reviewed frame to show it. RawCull looks up a retained mask in the displayed Review results by standardized file URL and checks the fingerprint before loading it. [Review presets and subject masks]({{< relref "/docs/ai/aiinrawcull.md" >}})

## Browse open bursts and the burst map

3.5.3 makes Burst review and AI Assessment one workflow.

**Open bursts.** A burst is open for review when it has two or more frames and
its state is `.none`, `.needsReview` or `.algorithmReviewed`. Reviewed,
decision-applied, manual-override and deferred bursts are closed.
`BurstWorkflowController.adjacentOpenBurstGroupID(from:by:)` walks the active
scope from the current burst in either direction and returns the nearest open
burst. `openAdjacentOpenBurstGroup(from:by:)` activates it.
`openBurstGroupIDs` lists the open bursts in order, and
`isBurstClosedForReview(files:)` answers for a set of files that is exactly
one burst in the active scope. Files that are not one burst count as open.

| Control | Where | Effect |
| --- | --- | --- |
| **Previous Burst** / **Next Burst** | Burst review toolbar (`BurstGroupBrowser`) | Open the nearest open burst; disabled when there is none. The review state is not changed |
| **Mark Reviewed** (Command-Return) | [Next-step bar](#the-next-step-bar); the burst header while the bar is hidden | Marks the burst reviewed, then opens the next open burst. After the last one it starts over from the first open burst, so skipped bursts are not missed |
| **Save for Later** (`L`) | [Next-step bar](#the-next-step-bar); `L` in Burst review, also while the bar is hidden | Defers the burst, then opens the next open burst. After the last one it goes back to the burst list |
| **Previous Assessment** / **Next Assessment** (`P`/`N`) | AI Assessment | Skip assessments whose burst is closed. Assessments from a catalog that is not open are never skipped |

The removed `G` shortcut (`advanceToNextBurstGroup(after:)`) deferred the
current burst without asking when none of its frames had a rating. The new
buttons leave the review state alone, so a burst is deferred only by an explicit
action.

**Shared title.** `ReviewTitleBlock` draws the title of both views: the burst
number above one line with the catalog folder and short facts.
`ReviewTitleBlock.burstTitle(position:)` formats the burst's position in the
burst list as "Burst 02", so both views give a burst the same number. Burst
review's line shows the frame count, the confidence and the position among open
bursts, for example "3 of 12 open". The review button reads **Mark Reviewed** or
**Undo Reviewed** after the burst's state, in Burst review, AI Assessment,
Combined Review and on the burst cards.

**Burst map.** `BurstMapModel.items` builds one `BurstMapItem` per burst with
two or more frames in the active scope, in burst-list order: its number, a state
(open, reviewed or deferred) and the first AI assessment whose frames match the
burst. `BurstMapBar` shows `BurstMapBar.windowSize` (60) bursts around the
current one, with counts for the rest at either end. The grid button opens
`BurstMapOverview`, a tile per burst over the image. In AI Assessment the map is
drawn in `.assessments` mode, where bursts without an assessment are greyed out
and cannot be picked. **View > Show Burst Map** (`Shift-Command-B`) stores the
setting under `BurstMapSettings.showsMapKey` and is on by default.

Matching an assessment to a burst looks each frame up with
`CatalogWorkspace.file(atStandardizedURL:)` and requires the same size and
modification date. An edited frame at the same location drops the link.

In narrow windows **Apply People Ranking** and the JPG/RAW source move into a
**More** menu.

[BurstWorkflowController+Grouping](https://github.com/rsyncOSX/RawCull/blob/62f18549738f9db9c3cbe6715959424d29d00706/RawCull/Model/ViewModels/BurstWorkflowController+Grouping.swift) · [BurstGroupBrowser](https://github.com/rsyncOSX/RawCull/blob/62f18549738f9db9c3cbe6715959424d29d00706/RawCull/Views/ComparisonGridView/BurstGroupBrowser.swift) · [ReviewTitleBlock](https://github.com/rsyncOSX/RawCull/blob/62f18549738f9db9c3cbe6715959424d29d00706/RawCull/Views/ComparisonGridView/ReviewTitleBlock.swift) · [BurstMap](https://github.com/rsyncOSX/RawCull/blob/62f18549738f9db9c3cbe6715959424d29d00706/RawCull/Views/ComparisonGridView/BurstMap.swift) · [BurstWorkspaceHeader](https://github.com/rsyncOSX/RawCull/blob/62f18549738f9db9c3cbe6715959424d29d00706/RawCull/Views/ComparisonGridView/BurstWorkspaceHeader.swift) · [CullingGridCoordinatorTests](https://github.com/rsyncOSX/RawCull/blob/62f18549738f9db9c3cbe6715959424d29d00706/RawCullTests/CullingGridCoordinatorTests.swift)

## The next-step bar

Since build 488 ([805cf178](https://github.com/rsyncOSX/RawCull/commit/805cf1785ac02d05aaedf278d2ace21421481af7)) a bar above every main view names the next thing to do, with one main
button (Command-Return). [NextStep](https://github.com/rsyncOSX/RawCull/blob/074359db7dd3c30e26c347389a19f332a860d15e/RawCull/Model/NextStep.swift) decides the step from a plain `NextStepState`:

| Stage | Steps |
| --- | --- |
| Prepare | Add a catalog, find or load burst groups, wait for preparation (with **Cancel**) |
| Review | Open bursts, then bursts saved for later, then single images. The last two can be skipped |
| Finish | **Copy Keepers**, then finished |

Finished copies and skips are saved with the ratings as `NextStepRecord` ([f649b9cf](https://github.com/rsyncOSX/RawCull/commit/f649b9cfc163922e1c3e167d03029dd01bf5157b)). The bar asks again
when there are more deferred bursts or single images than when they were skipped, or new keepers that are
not copied. A copy made with bursts left to review does not finish the catalog. Clearing a catalog's
ratings forgets the record too. The bar is hidden with its close button or **View > Show Next Step**.

**Cancel preparation.** `cancelBurstPreparation()` ([04035f34](https://github.com/rsyncOSX/RawCull/commit/04035f342f324eeb9b88d660762ce4122f933a00)) keeps ratings, review marks and the photos already
compared. Cancelling a re-index puts the replaced groups back. **Find Burst Groups** compares only photos
without a valid artifact ([286352fd](https://github.com/rsyncOSX/RawCull/commit/286352fda0ed33f3054a98ed962b5c929f1d25d0)), so it continues close to where it stopped; sharpness scoring starts
over. Protected by [NextStepTests](https://github.com/rsyncOSX/RawCull/blob/074359db7dd3c30e26c347389a19f332a860d15e/RawCullTests/NextStepTests.swift) and [BurstPreparationCancelTests](https://github.com/rsyncOSX/RawCull/blob/074359db7dd3c30e26c347389a19f332a860d15e/RawCullTests/BurstPreparationCancelTests.swift).

## Burst checks

Since build 491 ([a895e57b](https://github.com/rsyncOSX/RawCull/commit/a895e57b4ede1d94707bb62f3f647381ecf8b6b2)) one panel in Burst Groups replaces the AI assessment, soft-frame and queue
cards. [BurstChecks](https://github.com/rsyncOSX/RawCull/blob/074359db7dd3c30e26c347389a19f332a860d15e/RawCull/Intelligence/SoftFrameCheck/BurstChecks.swift) holds its rules as a value without views, and [BurstChecksPanel](https://github.com/rsyncOSX/RawCull/blob/074359db7dd3c30e26c347389a19f332a860d15e/RawCull/Views/SimilarityGridView/BurstChecksPanel.swift) draws it.

| Row | What it does | What it changes |
| --- | --- | --- |
| **Sharpness ranking** | The standard score of the catalog. No toggle | The suggested frame, until the burst is checked for soft frames |
| **Soft frames** | [The soft-frame check](#check-a-burst-for-soft-frames) on the open, unchecked bursts | Marks, and the ranking of the checked bursts |
| **AI comments** | [Qwen on the ranked pair](#assess-the-ranked-pair-in-each-burst) | Comments only; deletes the catalog's earlier ones first |

- A tag says *Not run*, *Will run*, *Running · burst 3 of 20*, *Done · 13 of 13 bursts*, *Needs SAM 3* or
  *Replaces 26 comments*. One button names what it starts, for example **Run Soft Frames and AI Comments**.
- The scope is **All bursts** or **Only close calls**. Reviewed bursts are skipped by both checks.
- With both on, soft frames run first inside the AI run, and Qwen then gets the best two frames of the new ranking.
- A finished run offers **View Results** and **Run More Checks**; a stopped one offers **Continue**.
- The time estimates follow the measured speed. The time per AI photo is remembered between launches.

Protected by [BurstChecksTests](https://github.com/rsyncOSX/RawCull/blob/074359db7dd3c30e26c347389a19f332a860d15e/RawCullTests/BurstChecksTests.swift).

## Assess the ranked pair in each burst

Turn on **AI comments** in [Burst checks](#burst-checks) and choose the scope:

| Scope | Bursts assessed | Order |
| --- | --- | --- |
| **Only close calls** | Low- and medium-confidence bursts whose recommendation and alternate are two different frames | Low confidence first, then medium; group order within each level |
| **All bursts** | Every ranked burst with two or more frames | Group order |

Both leave out bursts you have reviewed, rated with a one-click action or given a manual winner. A close call is a burst where the ranking was unsure between two distinct top frames, so high-confidence bursts are never close calls.

A run needs an open catalog, at least 16 GB of unified memory, an available Qwen model and a free AI lease. The button stays disabled during catalog preparation or competing AI work.

The plan snapshots the active catalog and burst-analysis generation. It skips Single Images, groups without matching analysis membership and groups with missing files. For each eligible group, it takes the recommendation and distinct alternate when available. If the run includes soft frames, `currentItems` gives the plan's bursts again after the check with their new ranking, in the same order ([fe0e264a](https://github.com/rsyncOSX/RawCull/commit/fe0e264a42f540982a2acf15dadcf86fcf28077b)). The worker reads previews up to 2048 pixels and asks Qwen about composition, exposure and subject visibility. It counts unreadable photos and failed assessments separately from successful findings. If Qwen is not ready yet, the batch refreshes the models itself before the first photo and keeps its AI lease while it does. A model change started elsewhere stops the run. Since build 480, opening the Cache or AI tab in Settings does not: a Settings refresh whose model locations are unchanged only rescans saved burst evidence while the run holds the lease.

**Cancel** stops further work after the current photo. Between bursts the worker checks that the catalog and analysis generation still match. A completed burst with at least one successful assessment gets an entry in **AI Assessments**. While the batch runs, the main toolbar, the catalog maintenance actions and the sidebar in Burst Groups are disabled. Without SAM 3 the run goes on, and its closing message says that soft frames were not checked.

**Comments are saved.** Since build 491 ([bd03c7ea](https://github.com/rsyncOSX/RawCull/commit/bd03c7eab6796d86287c72204c5127fdf6700ba3)) the entries are saved per catalog and come back when it is opened; see [Burst assessment storage]({{< relref "/docs/filereadandwrite.md" >}}#burst-assessment-storage). A new run first deletes all earlier comments of the open catalog, also with **Only close calls**. The tag shows how many, and the confirming button reads **Delete and Run Again**.

### Continue a cancelled run

Since build 480 a run that was cancelled, or stopped because the Qwen model changed or became unavailable, keeps its plan and the bursts it had finished. The panel then offers **Continue**. A burst that was tried and failed counts as finished. Continue assesses only the remaining bursts, keeps the present results, and the progress counts on from where the run stopped. The plan is kept in memory, so an AI run can be continued until RawCull quits; the comments it wrote stay saved.

Continue is refused when the bursts changed since the run: the open catalog or the burst-analysis generation no longer matches the plan, or the burst analysis is not complete. The run that could be continued is then discarded and the status reads *The bursts changed since the run was cancelled. Start a new assessment.* A run that finishes, or that stops because the bursts changed during it, leaves nothing to continue.

**View AI Assessment** also appears for a burst whose saved entry matches its current files. Matching compares relative path, size and modification date for *every* frame, so a regrouped burst or an edited file no longer matches. Opened from the burst viewer, the assessment shows **Back to burst** and, separately, **Burst list**. Opened from the burst list, only **Burst list** is offered. Since build 490 ([3a5bcc87](https://github.com/rsyncOSX/RawCull/commit/3a5bcc8718e8e8aa1553893087b5e5bbd0ef256a)) it shows the **Possibly soft** marks and the sharpness line too, and since build 492 **No subject**.

[BurstBatchAssessment](https://github.com/rsyncOSX/RawCull/blob/074359db7dd3c30e26c347389a19f332a860d15e/RawCull/Model/ViewModels/BurstBatchAssessment.swift) · [AIAssessmentCatalog](https://github.com/rsyncOSX/RawCull/blob/074359db7dd3c30e26c347389a19f332a860d15e/RawCull/Views/AIAssessments/AIAssessmentCatalog.swift) · [BurstBatchAssessmentTests](https://github.com/rsyncOSX/RawCull/blob/074359db7dd3c30e26c347389a19f332a860d15e/RawCullTests/BurstBatchAssessmentTests.swift)

### Three opinions on the best frame

A burst can have three different leading frames. RawCull shows all of them and merges none of them.

| Mark | Source | Shown when |
| --- | --- | --- |
| **Ranked first** | `BurstAnalysisResult.recommendedFileID`, the weighted ranking above | The group has a ranked result |
| **Sharpest** | Highest finite sharpness score; in a checked burst, the highest [soft-frame](#check-a-burst-for-soft-frames) measurement | At least two frames have scores and one is strictly highest |
| **AI top** | Highest mean of the AI rubric scores (1–5) | At least two frames were assessed and one is strictly highest |

`BurstFrameMarks.leader` holds the shared rule: fewer than two values, or a tie for first place, means *no leader*. A single assessed frame cannot be called the best of anything.

```swift
static func leader<ID>(_ values: [(id: ID, value: Double)]) -> ID? {
    guard values.count > 1, let best = values.max(by: { $0.value < $1.value }),
          values.count(where: { $0.value == best.value }) == 1 else { return nil }
    return best.id
}
```

The burst workspace and the AI Assessment window fill in the same `BurstFrameMarks` values, so each filmstrip shows what the other concluded. In the AI Assessment window the filmstrip keeps the frame shown in the left pane before the one in the right pane. Only those two frames swap places; the rest keep their order. The rank toggle still sorts the strip by rank. An assessed frame has an `AI 4.3` chip. `BurstFramePicksBar` shows the picks only when the AI has a clear leader *and* the methods name different files. Clicking a pick selects that frame. It changes no rating. Since 3.5.3 the bar also carries the burst map, so while **Show Burst Map** is on the bar is always shown, with or without picks.

Read the AI score with care. It is the mean of at most three rubric scores from one 2048-pixel preview. Only the ranked pair is normally assessed, so **AI top** usually compares two frames, while **Sharpest** compares the whole burst. [BurstFrameMarks](https://github.com/rsyncOSX/RawCull/blob/6f2fc03ed7dcb0faf693a96a55e1ae31af39b7b7/RawCull/Views/ComparisonGridView/BurstFrameMarks.swift) · [BurstFramePicksBar](https://github.com/rsyncOSX/RawCull/blob/6f2fc03ed7dcb0faf693a96a55e1ae31af39b7b7/RawCull/Views/ComparisonGridView/BurstFramePicksBar.swift) · [BurstFrameMarksTests](https://github.com/rsyncOSX/RawCull/blob/6f2fc03ed7dcb0faf693a96a55e1ae31af39b7b7/RawCullTests/BurstFrameMarksTests.swift)

## Check a burst for soft frames

Since build 486 ([b18c154b](https://github.com/rsyncOSX/RawCull/commit/b18c154b)). It needs the SAM 3 model.

**Check for Soft Frames** in the burst toolbar, or **C**, measures every frame of the burst on
screen inside the subject's outline, with the
[outline measurement]({{< relref "/docs/detailsharpnessscoring.md" >}}#11-optional-outline-score), and,
since build 492 ([549a07e2](https://github.com/rsyncOSX/RawCull/commit/549a07e248d9d2cae9ee3bba8f62a5e77e47944d)), its [head]({{< relref "/docs/detailsharpnessscoring.md" >}}#the-head-measurement).
Expect about 4 seconds per frame on an M3 Pro. It marks frames and ranks the burst again. It never rates,
hides or rejects one.

| Where | What it shows |
| --- | --- |
| Button | Progress with cancel, then **Checked** and the number of possibly soft frames. Click it, or press **V**, to go to the next one; it starts over at the end |
| Filmstrip | **Possibly soft**, or **Soft?** when the frame also has an AI score; **No subject** when no animal was found |
| Beside the image | The label, *little fine detail in the head* when the head decided, the share of the burst's sharpest, and where the frame was measured: on the subject, around the focus point, or over the whole frame |
| **Sharpest** and the **Sharpness** order | Use the check. In a burst that is soft throughout, the *Sharpest* frame is also *Possibly soft* |
| Grid, comparison view and info panel | The same label, from `softFrameLabel(for:groupID:)` |

**How a label is chosen**

1. No animal and no head: **No subject**.
2. A clear head decides by itself, on a fixed scale. A soft one is **Possibly soft**, also when every frame in the burst is soft.
3. Without a clear head, a frame below half of the burst's sharpest is **Possibly soft**.

When SAM 3 fails on a photo, step 1 does not apply, because nothing is known about the subject. **V** and the
counts include only possibly soft frames, not those without a subject.

Read a frame measured around the focus point or over the whole frame with care: no usable
outline was found, and it compares less well with the others.

**Rules**

- A burst has labels only when every readable frame is measured, and at least two are.
- A check started in a burst belongs to that burst. Going to another burst or back to the list stops
  it after the current frame. Measured frames are kept, and the next check continues with the rest.
- It does not start while scoring, indexing or grouping runs, or while Review or an AI
  assessment holds the shared AI lease.
- Without SAM 3 the button explains what is missing and links to Settings.

**Many bursts.** **Soft frames** in [Burst checks](#burst-checks) runs the same check on **All bursts** or
**Only close calls** (low and medium confidence with two distinct top frames, low first).

- Bursts already checked are skipped, and so are those reviewed, rated with a one-click action or
  given a manual winner. Deferred bursts are included.
- After **Cancel**, **Continue** goes on with the same choice. When the run ends, the panel says
  how many frames may be soft and in how many bursts.
- Bursts can be opened and rated during the run, and finished ones show their labels and new ranking.
  Leaving a burst does not stop it. The main toolbar, **Re-score** and AI comments wait until it ends.

[SoftFrameBatchBursts](https://github.com/rsyncOSX/RawCull/blob/074359db7dd3c30e26c347389a19f332a860d15e/RawCull/Intelligence/SoftFrameCheck/SoftFrameBatchBursts.swift) chooses the bursts.

### Ranking a checked burst

Since [fe0e264a](https://github.com/rsyncOSX/RawCull/commit/fe0e264a42f540982a2acf15dadcf86fcf28077b) the check decides the ranking of the bursts it has finished. Before, it only added marks.
The ranking uses the outline measurement; the head decides labels only. The suggested frame can therefore be marked
**Possibly soft**: in a burst that is soft throughout, or when a soft head sits on the frame with the most detail in the body.

1. `SoftFrameCheck.resultsDidChange` calls `BurstWorkflowController.applySoftFrameResults()` after every change.
2. For each burst with every frame checked, `frames(in:)` gives the share of the sharpest. Those shares go
   through the same `rankBursts` and the [same formula](#ranking-formula) as the standard scores. Only bursts whose
   shares changed are ranked.
3. `BurstReviewSessionModel.applyOutlineRankings` keeps the standard ranking it replaces, and the present
   review state. Manual winners are applied again afterwards.

| Event | Effect on a checked burst |
| --- | --- |
| **Re-score** in the grid | The standard ranking underneath is renewed; the check still decides |
| A frame changes on disk, the SAM 3 pack or the method changes | The burst is no longer fully checked and gets its standard ranking back |
| A saved result is older than 30 days | It is pruned when a check starts, so the burst has its standard ranking the next time the catalog is opened |
| **Delete Cache** | All results go; after finding the groups again, bursts have standard rankings |
| The catalog is opened again | The snapshot's standard rankings load first, then saved results are restored and applied |

The burst snapshot stores only standard rankings (`standardResults`), so it never depends on soft-frame
records that may be gone. `startBurstAnalysis` returns the final rankings, which is what MCP publishes
([074359db](https://github.com/rsyncOSX/RawCull/commit/074359db7dd3c30e26c347389a19f332a860d15e)). An active analysis replaces all rankings, so the check is applied when it finishes.

In the burst screen the **Ranking** order can change at the moment a check finishes, and an applied
People Ranking is then cleared, because its candidate order no longer matches.

**Storage.** [SoftFrameCheck](https://github.com/rsyncOSX/RawCull/blob/93a838f1670af49b10db9468eb6d0970ae7da458/RawCull/Intelligence/SoftFrameCheck/SoftFrameCheck.swift) keeps its results beside the
catalog scores and the burst cache, which never hold them. [SoftFrameCache](https://github.com/rsyncOSX/RawCull/blob/93a838f1670af49b10db9468eb6d0970ae7da458/RawCull/Intelligence/SoftFrameCheck/SoftFrameCache.swift)
saves one record per photo in the caches folder, with the score, the measured region, the
outline's box, the head score and whether a subject was found. A record is stale when the photo's size or date,
`Signature.currentMethodVersion` (outline version × 100 + head version) or the SAM 3 pack changes. Records from before
build 492 have version 1, so those bursts have their standard ranking until they are checked again. Records are removed after 30 days. Saved results return when the analysis is
restored or finishes, or when the burst is opened if SAM 3 was not yet identified then.

Protected by [SoftFrameCheckTests](https://github.com/rsyncOSX/RawCull/blob/93a838f1670af49b10db9468eb6d0970ae7da458/RawCullTests/SoftFrameCheckTests.swift). They cover the
ranking, its return to the standard one, the saved snapshot, manual winners and the returned result, and
the rule that leaving a burst stops only its own check, but not that the view applies it.

## Review States

`RawCullCore.BurstReviewState` currently defines:

- `.none`
- `.needsReview`
- `.reviewed`
- `.deferred`
- `.algorithmReviewed`
- `.manualWinnerOverride`
- `.decisionApplied`

The app and package enum are now aligned. `algorithmReviewed` remains for cache
compatibility.

`BurstReviewQueuePolicy.effectiveState(for:)` reduces these seven states to three:

| Stored state | Effective state |
| --- | --- |
| `.reviewed`, `.decisionApplied`, `.manualWinnerOverride` | Reviewed |
| `.deferred` | Deferred |
| `.none`, `.algorithmReviewed`, `.needsReview` | Needs review |

Ranking confidence does not change this. A high-confidence recommendation is
still waiting for a person to apply or accept it, so it stays in Needs Review
until they act. A burst without a ranked result also counts as needing review.
The group list is authoritative, and a missing result must not make a burst
disappear from the counts.

Toggling Reviewed or Deferred a second time resets the result to `.none` and
removes that group from the explicit state dictionary. Review states are
persisted using a catalog-and-membership `BurstGroupSignature`, so they can be
restored after a threshold change even if numeric group IDs change. Unsaved
marks in memory win over states read from disk, including an unsaved *un*-mark.

Since build 483 the marks are saved with the ratings, not only in the burst snapshot;
see [Review Marks](#review-marks).

Rating a frame in an open burst marks it reviewed. Rating one of the Single Images does not (build 488), because
they share one group. Since build 487 a state that the
photographer chose is kept: an applied decision, a manual winner or a deferral
(`markBurstGroupReviewedIfOpen`).

## Manual Winner Overrides

This is a compatibility path. At this revision no screen creates a manual
winner: the command that did was removed, and
`CullingModel.upsertBurstWinnerOverride` has no caller in the app target. Saved
overrides from earlier versions are still read, applied and pruned, so the
invariants below still matter.

A manual winner is stored in `savedfiles.json` as `BurstWinnerOverride`:

| Field             | Meaning                   |
| ----------------- | ------------------------- |
| `winnerFileName`  | User-selected winner      |
| `memberFileNames` | Group membership snapshot |

Overrides use filenames because saved-file persistence is filename-based.
`CullingModel` canonicalizes member names so lookup is order-independent and
prunes overrides whose files no longer exist. Applying an override promotes the
selected file, recalculates second place, and sets `.manualWinnerOverride`.

## User Actions

| Action                   | Method                                                 | Effect                                                                                |
| ------------------------ | ------------------------------------------------------ | ------------------------------------------------------------------------------------- |
| Keep best (`B`)          | `keepBestInGroup`                                      | On a safe result, rate the stored manual winner or the recommendation 3 stars; every other rating is left unchanged |
| Keep top two (`K`)       | `keepTopTwoInGroup`                                    | In the burst list. On a safe result, rate first ranked candidate 3 stars and second 2 stars; a stored manual winner takes first place (build 487). Every other rating is left unchanged |
| Open group               | `compareBurstGroup`                                    | Open the workspace with up to four ranked comparison IDs                              |
| Previous/next open burst | `openAdjacentOpenBurstGroup(from:by:)`                 | Open the nearest burst in the active scope that is not reviewed or deferred; review state unchanged |
| Toggle reviewed/deferred | `toggleBurstGroupReviewed`, `toggleBurstGroupDeferred` | Persist or clear the explicit review state                                            |
| Undo last burst action   | `undoLastBurstAction`                                  | Restore the previous ratings captured for the last one-click action                   |
| Reindex                  | `reindexBurstAnalysis`                                 | Clear loaded analysis, delete the catalog cache, and recompute; review marks are kept |

One-click rating actions capture a `BurstUndoEntry` before writing ratings. Only
the most recent burst action is retained for undo.

## Review Marks

Reviewed, deferred and decision-applied marks are decisions, so since build 483 ([5fe2e055](https://github.com/rsyncOSX/RawCull/commit/5fe2e055175885cb57bd5b0ca54bdf229540ce48)) they are
stored with the ratings in `savedfiles.json`, not only in the burst snapshot.
`SavedFiles.burstReviewStates` holds one `BurstReviewStateSnapshot` per marked
burst, keyed by the burst's member paths.

- [CullingModel](https://github.com/rsyncOSX/RawCull/blob/5fe2e055175885cb57bd5b0ca54bdf229540ce48/RawCull/Model/ViewModels/CullingModel.swift) owns them. `updateBurstReviewStates(_:in:)` sets or removes marks
  for the given bursts and keeps the others, so marks return when a changed
  grouping sensitivity is changed back.
- A failed save uses the ratings' error, retry and quit handling.
- Saved marks win over the snapshot's copy, including a mark that was removed.
- `nil` means that nothing was saved yet. Marks from earlier versions are then read
  from the snapshot and saved when the analysis is restored or run, before a reindex
  deletes the snapshot, and for every catalog before **Delete Cache** clears the cache.
- **Delete Saved Files** removes the saved marks, but a remaining snapshot can
  restore its copy. Use **Delete Cache** as well to remove both.

Protected by [BurstReviewMarkPersistenceTests](https://github.com/rsyncOSX/RawCull/blob/5fe2e055175885cb57bd5b0ca54bdf229540ce48/RawCullTests/BurstReviewMarkPersistenceTests.swift).

## Cache Validity

`BurstAnalysisCache` stores similarity artifacts, scores, saliency, groups,
boundary evidence, standard ranked results, and a copy of the review marks. It is a derived
catalog snapshot; `PerFileAnalysisArtifactStore` is the reusable per-image
artifact layer. The current burst-cache schema is 9. A snapshot is accepted only
when all of these still match:

- cache schema version,
- grouping algorithm version,
- catalog path,
- effective sharpness thumbnail size and complete sharpness signature,
- grouping configuration and active backend descriptor,
- all allowed artifact backend descriptors, artifact schema, input size, and
  pipeline version,
- file count,
- every file path, size, and modification date,
- unique file IDs, paths, group IDs, members, boundary keys and result groups
  (`hasUniqueRestoreKeys`), so a malformed file is rejected instead of trapping,
- a digest of the current descriptor-and-payload artifact set.

The sharpness signature also carries `inputPipelineVersion`. Version 1 means AF
points were rotated into the upright image and RAW renders were encoded to sRGB
before scoring. A missing value decodes as 0, so older scores are not reused as
if they were measured the new way. `outlineVersion` is set only in scores from the removed
**Subject Outline** setting, so an analysis saved with it is stale. A snapshot saved after a review decision is
stamped with the signature the scores were made with (`scoresSignature`), not with the current
setting.

On load, every embedded artifact is revalidated against its source and allowed
backend descriptors. Cached UUIDs are then remapped to the current scan's UUIDs
by file path because `FileItem.id` values are recreated. Cache saves are guarded
by the completed analysis context, generation, catalog, artifact digest, and
similarity signature so stale asynchronous work cannot overwrite a newer result.
Schema 8 can be read only as a migration candidate; individually valid artifacts
and stable review-state signatures may be imported, but the old snapshot is not
treated as a current cache hit.

The file name is a SHA-256 digest of the catalog path. Earlier versions used the
Base64 of the path, which was too long to write for paths of about 188 bytes or
more. A file with an old name is still read, and is removed after the next save.

## What To Check When Changing This Area

- Bump `BurstGroupingConfig.algorithmVersion` when grouping semantics change.
- Update the similarity pipeline version or descriptor/signature when artifact
  inputs or meaning change.
- Preserve descriptor validation and the separation between per-file artifacts
  and the derived burst snapshot.
- Test both the always-available Vision path and validated CLIP
  selection/fallback behavior.
- Update the sharpness scoring signature when score meaning changes.
- After replacing rankings, call `applySoftFrameResults()`, and save `standardResults`, never `results`.
- Keep review-state decoding backward compatible and preserve signature-based
  restoration across regrouping. Save marks through `CullingModel`, never only in
  the burst snapshot.
- Keep manual winner overrides durable across cache invalidation and UUID
  remapping.
- Treat high confidence plus available sharpness scores as the one-click culling
  gate.
- Keep the workspace's bounded image window and source-aware cache identity when
  changing image navigation.

## Grid projection and keyboard ownership

[CullingGridProjection.swift](https://github.com/rsyncOSX/RawCull/blob/6f2fc03ed7dcb0faf693a96a55e1ae31af39b7b7/RawCull/Model/ViewModels/CullingGridProjection.swift) memoizes visible files, burst ordering, selection
IDs and badge data. Its key combines content/similarity/saliency mutation
revisions, source URL, rating and review filters, grouped mode and score
availability. Cache hits avoid rebuilding membership sets during view updates.
The cache itself is observation-ignored; mutation sites must advance the
corresponding revision. [RawCullTests/CullingGridProjectionTests.swift](https://github.com/rsyncOSX/RawCull/blob/6f2fc03ed7dcb0faf693a96a55e1ae31af39b7b7/RawCullTests/CullingGridProjectionTests.swift) checks
reuse and invalidation.

`ReviewKeyboardScope` restricts local event monitors to the anchored key window,
with no sheet/modal and no focused native text/control. Command, Control and
Option combinations are left to their owners. In grouped grid mode,
`ThumbnailKeyboardRouting` consumes Return, Escape, B, K and U as burst commands
before ordinary rating dispatch, including reserved commands that cannot act.
This prevents an unavailable burst command from becoming a rating edit. See
[RawCullTests/ReviewKeyboardScopeTests.swift](https://github.com/rsyncOSX/RawCull/blob/6f2fc03ed7dcb0faf693a96a55e1ae31af39b7b7/RawCullTests/ReviewKeyboardScopeTests.swift) and
[RawCullTests/ThumbnailKeyboardRoutingTests.swift](https://github.com/rsyncOSX/RawCull/blob/6f2fc03ed7dcb0faf693a96a55e1ae31af39b7b7/RawCullTests/ThumbnailKeyboardRoutingTests.swift).

## Single Images is a synthetic review workspace

Singletons remain real one-file groups in the analysis result. In the Single
Images grid projection, [CullingGridProjection.swift](https://github.com/rsyncOSX/RawCull/blob/6f2fc03ed7dcb0faf693a96a55e1ae31af39b7b7/RawCull/Model/ViewModels/CullingGridProjection.swift)
flattens visible singleton files into one presentation group with ID **−1**.
`compareBurstGroup` uses that ID when opening this queue. The workspace obtains
`singleImageReviewFiles` from singleton membership in active catalog order,
so it can traverse all single images rather than opening a separate workspace
for each. That workspace scope can be broader than the visible rating-filtered
grid projection.

ID −1 has no ranking or winner. `burstGroupReviewState(groupID:)` returns a
shared explicit state only when all active singleton groups agree; a mixed set
returns `.none`. Setting Reviewed or Deferred fans out to the constituent
singleton groups with per-group persistence suppressed, then saves once.
Persistence therefore uses real group signatures; −1 is not a stored domain
group and must not become input to the ranking engine.

Read [BurstWorkflowController+Grouping.swift](https://github.com/rsyncOSX/RawCull/blob/6f2fc03ed7dcb0faf693a96a55e1ae31af39b7b7/RawCull/Model/ViewModels/BurstWorkflowController+Grouping.swift),
[BurstCullingWorkspaceView.swift](https://github.com/rsyncOSX/RawCull/blob/6f2fc03ed7dcb0faf693a96a55e1ae31af39b7b7/RawCull/Views/ComparisonGridView/BurstCullingWorkspaceView.swift)
and [CullingGridCoordinatorTests.swift](https://github.com/rsyncOSX/RawCull/blob/6f2fc03ed7dcb0faf693a96a55e1ae31af39b7b7/RawCullTests/CullingGridCoordinatorTests.swift) together. The
tests cover the combined singleton workspace and review-state behavior.

## Workspace components and work ownership

The burst screen now composes `BurstWorkspaceHeader`, `BurstImageStage`,
`BurstWorkspaceFilmstrip` and `BurstEvidenceShelf`. Image-window decoding lives
in `BurstWorkspaceImageCoordinator`, keyboard actions in
`BurstKeyboardController`, and cleanup in `BurstWorkspaceSessionModel`.
[Viewer Architecture]({{< relref "viewer-architecture.md" >}}) explains
the three-frame cache, source identity, focus invalidation and monitor lifetime.
These presentation extractions do not change RawCullCore's ranking formula.

## Review session and membership-based persistence

[BurstReviewSessionModel.swift](https://github.com/rsyncOSX/RawCull/blob/6f2fc03ed7dcb0faf693a96a55e1ae31af39b7b7/RawCull/Model/ViewModels/BurstReviewSessionModel.swift) owns results,
explicit states, queue filter, comparison group and undo entry. `BurstWorkflowController`
keeps its facade and coordinates ratings, navigation, persistence and admission.
Reset clears the same session object rather than replacing it.

Results/states are externally read-only. Commands apply analysis, replace
rankings, restore states, set manual winners and synchronize result state after
undo. Explicit restored workflow state may differ from a ranking's embedded
state. Manual overrides retain precedence when decisions are applied, without
redundant persistence. Rating undo consumes its entry without reverting the
established workflow state. `contentRevision` is in the grid-projection cache key.

[BurstReviewStateMapping.swift](https://github.com/rsyncOSX/RawCull/blob/6f2fc03ed7dcb0faf693a96a55e1ae31af39b7b7/RawCull/Intelligence/BurstAnalysis/BurstReviewStateMapping.swift)
shares snapshot/restore rules across the coordinator and live review. Membership
signatures map decisions onto current group IDs; `.none` and invalid signatures
are omitted. Missing file references are filtered. The persisted schema is
unchanged. Read [CullingGridCoordinatorTests.swift](https://github.com/rsyncOSX/RawCull/blob/6f2fc03ed7dcb0faf693a96a55e1ae31af39b7b7/RawCullTests/CullingGridCoordinatorTests.swift) and
[BurstAnalysisCoordinatorTests.swift](https://github.com/rsyncOSX/RawCull/blob/6f2fc03ed7dcb0faf693a96a55e1ae31af39b7b7/RawCullTests/BurstAnalysisCoordinatorTests.swift) for the contracts.

## Missing AF evidence in older burst caches

Up to 3.5.1, opening a workspace requested `loadMissingAFPointScores(for:)` to fill
AF-center scores missing from older burst caches. 3.5.2 removed it with the
AF-center sort key: ranking reads the focus ratio, and scores saved under an older
descriptor are recomputed. See
[Detailed Sharpness Scoring]({{< relref "detailsharpnessscoring.md" >}}#10-the-focus-ratio-rawculls-ranking-key).

## Manual Close-ups in the current workspace

The [Close Up guide]({{< relref "closeups.md" >}}) walks through frame
selection, pinned references, pixel sources and the automatic detection strip.

The Close-ups button opens a right-side manual comparison panel in the same
workspace used by bursts and Single Images. Comparison membership is a separate
URL set: plain click selects one frame, Command-click toggles, Shift-click selects
a displayed-order range, and Command-Shift-click adds a range. Filmstrip clicks
also activate the clicked frame; inclusion checkboxes only change membership.
With no explicit members, the current frame is inspected.

Each frame has an independent region. A pinned reference survives selection
changes, while changing groups creates a new inspection session. Regions persist
in source-revision-bound UserDefaults records. Linked pan/zoom works around each
frame's own region and does not track the same subject across photos.

JPG/RAW selection is shared with the main stage; RAW 9 wording requires support
across the relevant frames. AF assistance is synchronized with the stage's AF
preference and uses the upright AF point stored at scan time. A recorded location is not evidence of
sharpness. Pinning, region editing and comparison membership do not write a
rating, override a winner, rerank a burst or submit Combined Review automatically.

Since 3.5.2 each manual card also shows the ranking evidence for its frame.
`BurstCullingWorkspaceView.closeUpEvidence` collects the compared frames and the
pinned reference, and `BurstCloseUpEvidencePresenter.cards` turns them into
PhotoEvidenceKit's `CloseUpFrameEvidence`:

| Step | Type | What it does |
| --- | --- | --- |
| Build | `BurstFrameEvidenceBuilder` | Reads the frame's `BurstCandidateScore`, the stored and current `SharpnessScoringSignature`, and `BurstAnalysisProgress`. Marks values loading (scoring or ranking running), stale (the signature fields that differ are named), or missing (not scored, no AF point, burst not analysed) |
| Compare | `BurstEvidenceComparability` | Withholds sharpness, burst-relative sharpness, the ranking score and the rank when the selected frames span bursts, when a pinned reference is outside the burst (that card only), or when frames were scored under different signatures. A `changedFileIDs` rule exists, but no per-file scoring revision is recorded yet, so the workspace passes none |
| Explain | `BurstRecommendationExplanation` | Lead over the runner-up, one result caution with the confidence, and the region limit on the recommended card; a one-line contrast on the second-ranked card; *Your pick* and *Ranked first* lines under a manual winner override |
| Present | `BurstCloseUpEvidencePresenter` | Badge, four rows, provenance and Why; full reasons and the measured region go in help text |

The wording follows the scorer: sharpness is measured around the AF point when
one exists, else on the main subject, and never on the Close-up region.
`focusPointComponent` only records that an AF point exists. `failed` is defined
but unused, because the coordinator does not report per-burst failures. The
evidence reads existing results only; it never changes ratings, rankings,
caches or XMP. Tests: `BurstFrameEvidenceTests`,
`BurstEvidenceComparabilityTests` and `BurstRecommendationExplanationTests`.

A separate automatic
strip shows face crops and preview detail for the compared frames where available, plus
animal head and eye crops when Vision returns usable landmarks. Double-clicking
a burst card thumbnail opens the workspace at that frame. Navigation follows
the active frame for single-frame inspection and preserves explicit multi-frame
membership. See
[viewer ownership]({{< relref "viewer-architecture.md" >}}) and
[remaining unified evidence work]({{< relref "/docs/newfeatures.md#explained-burst-evidence" >}})
(subject region proposals and a Close Up shortlist to Review).

## People Ranking in the comparison workspace

**Apply People Ranking** checks a group of at least two frames using face
evidence. Use it with a consistent subject. It changes the comparison order
while the candidate order matches the current group and its source frames.
**Restore Ranked Order** clears that order. A successful check also marks the
frame with most face detail. If the faces differ too much in size, no order is
applied and the filmstrip says that face detail is unavailable. Persisted burst
recommendations and ratings remain independent.

**Groups.** After build 481, People Ranking also ranks frames with several faces.
Every frame must show the same number of faces, and each face is matched to the
face it overlaps most in the previous frame. Each face's detail is taken relative
to that face's best frame, and a frame scores by its least detailed face, so one
soft face spoils a group frame. The frame marked with most face detail is the one
whose weakest face holds up best. If the face count changes, a face cannot be
matched, or any face differs too much in size, no order is applied and the alert
names the frame. The matching tolerance is experimental and not yet evaluated on
labelled group bursts.

Since 3.5.4 build 481 People Ranking also uses
[eye state]({{< relref "/docs/closeups.md#eye-state-on-human-faces" >}}). Frames
where any face has closed eyes move after every other frame; each group keeps
its face-detail order. Nothing moves when every frame, or no frame, has closed
eyes. A frame without an eye state for each of its faces stays where face
detail puts it. The button's help says how many frames moved. The ranking loads
eye states cache-first, so a burst whose close-ups were already open ranks
without asking Qwen again. A cached eye state from an older face detector
revision is skipped. [EyeAwarePeopleRanking.swift](https://github.com/rsyncOSX/RawCull/blob/2c0c483bf71b993bab795ca8f0f1bd955261b425/RawCull/Intelligence/EyeState/EyeAwarePeopleRanking.swift) [BurstCullingWorkspaceView.swift](https://github.com/rsyncOSX/RawCull/blob/6f2fc03ed7dcb0faf693a96a55e1ae31af39b7b7/RawCull/Views/ComparisonGridView/BurstCullingWorkspaceView.swift)
