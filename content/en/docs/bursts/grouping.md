+++
weight = 10
description = "How RawCull decides which frames belong together and which to suggest."
aliases = ["/docs/burstgroup/"]
author = "Thomas Evensen"
title = "Similarity, Grouping and Ranking"
date = "2026-07-15"
lastmod = "2026-12-23"
tags = ["burst", "similarity", "grouping", "vision", "sharpness"]
categories = ["technical details"]
mermaid = true

reviewed_commit = "d899e03620a101804e97788cdf5141a64b5f1d4d"
reviewed_version = "3.5.5"
reviewed_build = 495
reviewed_on = "2026-12-23"
review_scope = "Checked against 3.5.5 build 495 at d899e036: build 495 changes, names, source links and package versions, and moved into the new structure; not re-read claim by claim. Before that: Checked against 3.5.5 build 495 at 280a79b9: the burst shortcuts only (B, L, K and 2). The rest of the page was not checked again. Before that: Checked against 3.5.4 build 492 at 09d7be69: labels from the head, No subject and the saved record. Before that: Checked against 3.5.4 build 491 at 074359db: next-step bar, Burst checks, saved AI comments and the ranking of checked bursts. Before that: Checked against 3.5.4 build 487 at 55f630d6: states kept when rating, and the chosen winner in Keep Top Two. Before that: Checked against 3.5.4 build 486 at fff584d1: the soft-frame check and the AI assessment card's closing message. Before that: Checked against 3.5.4 build 485 at 61b8a2b9: re-ranking after Re-score and the Possibly soft comparison. Before that: Checked against 3.5.4 build 484 at 562f4350: outline scores in the ranking, the Possibly soft badge and the snapshot signature. Before that: Checked against 3.5.4 build 483 at ea6a14db: burst labels; review marks and one-click ratings. Before that: Checked against 3.5.4 build 482 at 02d117d4: People Ranking for groups. Before that, build 481 at aae5c498: grouping state now in SimilarityBurstGroupingModel, and stale eye states from an older face detector skipped; the rest as reviewed at 2c0c483b."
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

**You will learn** which function runs when you ask for burst groups, then the rules it applies.

**Read these files in order:**
[BurstWorkflowController+Grouping.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Model/ViewModels/BurstWorkflowController+Grouping.swift),
[BurstAnalysisCoordinator.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Intelligence/BurstAnalysis/BurstAnalysisCoordinator.swift),
[SimilarityScoringModel.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Intelligence/Similarity/SimilarityScoringModel.swift),
then `BurstGroupingEngine` and `BurstRankingEngine` in
[RawCullCore]({{< relref "/docs/reference/packages/rawcullcore.md" >}}).

## Follow one analysis

**Find Burst Groups** or **Full Re-index** ends in `reindexBurstAnalysis(reusesComparedPhotos:)`:

1. Advance `burstCatalogPreparationGeneration`, so an older preparation stops at its next check.
2. Keep the review states and the old snapshot, then delete the burst cache. The snapshot is put back
   if you cancel.
3. Load or make similarity artifacts for every photo. A full re-index computes them again; finding
   groups the first time reuses photos already compared.
4. Call `startBurstAnalysis(catalog:files:)` with the files in capture-time order.

`startBurstAnalysis` starts a new generation in the coordinator and runs `BurstAnalysisCoordinator.run`:

| Step | Function | What it does |
| --- | --- | --- |
| Cache | `prepareCache` | Loads artifacts and looks for a compatible snapshot. If one fits, `applyCachedResult` publishes it and the run ends here |
| Sharpness | `prepareSharpness` | Reuses scores with the same signature, or calibrates and scores |
| Similarity | `prepareSimilarity` | Indexes only when some file has no artifact |
| Grouping | `groupBursts(files:configuration:)` | Splits the ordered files into bursts |
| Ranking | `rankBursts` | Ranks every group of two or more |
| Publish | `applyResult` | Puts the result on the main-actor state, only if still current |
| Save | `cacheRepository.save` | Only when the run covered the whole catalog with the current scores |

Between steps the coordinator asks `isCurrent()`, which is false after a newer run or a folder change.
After publishing, `finishBurstAnalysis` applies a pending regroup and restores the rankings of bursts
that were [checked for soft frames]({{< relref "/docs/bursts/checks.md" >}}#ranking-a-checked-burst).

## Source Map

| Area                                         | Main files                                                                                                                            |
| -------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| Application commands and result publication  | [RawCull/Model/ViewModels/BurstWorkflowController+Grouping.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Model/ViewModels/BurstWorkflowController+Grouping.swift)                                                                       |
| Worker orchestration and cache compatibility | [RawCull/Intelligence/BurstAnalysis/BurstAnalysisCoordinator.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Intelligence/BurstAnalysis/BurstAnalysisCoordinator.swift) and coordinator extensions                                        |
| Similarity feature and shared state          | [RawCull/Intelligence/Similarity/RawCullSimilarityFeature.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Intelligence/Similarity/RawCullSimilarityFeature.swift), [SimilarityScoringModel.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Intelligence/Similarity/SimilarityScoringModel.swift), [SimilarityBurstGroupingModel.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Intelligence/Similarity/SimilarityBurstGroupingModel.swift) |
| Backend composition and adapters             | [RawCull/Intelligence/Composition/RawCullAIModelRuntime.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Intelligence/Composition/RawCullAIModelRuntime.swift), [RawCull/Intelligence/Similarity/RawCullVisionSimilarityService.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Intelligence/Similarity/RawCullVisionSimilarityService.swift) |
| Per-file durable artifacts                   | [RawCull/Intelligence/Persistence/PerFileAnalysisArtifactStore.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Intelligence/Persistence/PerFileAnalysisArtifactStore.swift)                                                                 |
| Pure grouping and ranking                    | RawCullCore [Sources/RawCullCore/BurstGroupingEngine.swift](https://github.com/rsyncOSX/RawCullCore/blob/ea8ac2fc6611949af2b55ec433456bfe502cf886/Sources/RawCullCore/BurstGroupingEngine.swift), [BurstRankingEngine.swift](https://github.com/rsyncOSX/RawCullCore/blob/ea8ac2fc6611949af2b55ec433456bfe502cf886/Sources/RawCullCore/BurstRankingEngine.swift)                                               |
| Shared models                                | RawCullCore [Sources/RawCullCore/BurstAnalysisModels.swift](https://github.com/rsyncOSX/RawCullCore/blob/ea8ac2fc6611949af2b55ec433456bfe502cf886/Sources/RawCullCore/BurstAnalysisModels.swift); app [BurstAnalysisModels.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Intelligence/BurstAnalysis/BurstAnalysisModels.swift), [BurstReviewQueueModels.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Intelligence/BurstAnalysis/BurstReviewQueueModels.swift)          |
| Cache and repository boundary                | [RawCull/Intelligence/Persistence/BurstAnalysisCache.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Intelligence/Persistence/BurstAnalysisCache.swift), [RawCull/Intelligence/BurstAnalysis/BurstAnalysisCacheRepository.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Intelligence/BurstAnalysis/BurstAnalysisCacheRepository.swift)  |
| Ratings and manual overrides                 | [CullingModel.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Model/ViewModels/CullingModel.swift), [SavedFiles.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Model/JSON/SavedFiles.swift)                                                                                              |
| Burst home and review list                   | [BurstGroupsHomeView.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Views/SimilarityGridView/BurstGroupsHomeView.swift), [SimilarityGridSelectionView.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Views/SimilarityGridView/SimilarityGridSelectionView.swift), [CullingGridView.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Views/CullingGrid/CullingGridView.swift)                                             |
| Single-burst workspace and comparison        | [BurstCullingWorkspaceView.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Views/ComparisonGridView/BurstCullingWorkspaceView.swift), [ComparisonGridView.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Views/ComparisonGridView/ComparisonGridView.swift)                                                                         |
| Batch badge selection and rating              | [CullingGridSelectionCoordinator.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Views/CullingGrid/CullingGridSelectionCoordinator.swift), [CullingGridView.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Views/CullingGrid/CullingGridView.swift)                                                                      |
| Review subject outlines | [ReviewSubjectMasks](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Intelligence/CombinedReview/ReviewSubjectMasks.swift) · [SubjectMaskOutlineRenderer](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Intelligence/SubjectMasks/SubjectMaskOutlineRenderer.swift) |
| Tests                                        | [RawCullCore/Tests/RawCullCoreTests/BurstGroupingEngineTests.swift](https://github.com/rsyncOSX/RawCullCore/blob/ea8ac2fc6611949af2b55ec433456bfe502cf886/Tests/RawCullCoreTests/BurstGroupingEngineTests.swift), [BurstRankingEngineTests.swift](https://github.com/rsyncOSX/RawCullCore/blob/ea8ac2fc6611949af2b55ec433456bfe502cf886/Tests/RawCullCoreTests/BurstRankingEngineTests.swift), app burst/culling tests         |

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
  The concrete CLIP service lives in [RawCullVisionSimilarityService.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Intelligence/Similarity/RawCullVisionSimilarityService.swift).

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
[BurstRankingRefreshTests](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCullTests/BurstRankingRefreshTests.swift).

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
[checked for soft frames]({{< relref "/docs/bursts/checks.md" >}}#ranking-a-checked-burst) it is the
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

In a burst [checked for soft frames]({{< relref "/docs/bursts/checks.md" >}}#check-a-burst-for-soft-frames), a frame below half of the
sharpest also gets a gray **Possibly soft** badge in the grid and the comparison view, unless it is
rejected already. Outline measurements spread more within a burst, so more checked bursts can reach
high confidence; that has not been measured. The one-click actions still only rate their picks.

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

## Missing AF evidence in older burst caches

Up to 3.5.1, opening a workspace requested `loadMissingAFPointScores(for:)` to fill
AF-center scores missing from older burst caches. 3.5.2 removed it with the
AF-center sort key: ranking reads the focus ratio, and scores saved under an older
descriptor are recomputed. See
[Detailed Sharpness Scoring]({{< relref "/docs/analysis/detailsharpnessscoring.md" >}}#10-the-focus-ratio-rawculls-ranking-key).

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

---

← Previous: [Subject Outline, Head and Focus Landing]({{< relref "/docs/analysis/subject-outline.md" >}}) · Next: [Reviewing Bursts]({{< relref "/docs/bursts/review.md" >}}) →
