+++
author = "Thomas Evensen"
title = "Focus Mask and Sharpness"
date = "2026-08-21"
lastmod = "2026-11-25"
weight = 40
tags = ["sharpness", "focus", "vision", "metal"]
categories = ["technical details"]
mermaid = true

reviewed_commit = "6f2fc03ed7dcb0faf693a96a55e1ae31af39b7b7"
reviewed_version = "3.5.1"
reviewed_build = 472
reviewed_on = "2026-11-30"
review_scope = "Moved the resolving app version to 3.5.1; the pin is unchanged and the package sources were not reread."
+++

# Focus Mask And Sharpness

RawCull exposes four related results, but they are not interchangeable:

| Result               | Meaning                                                                                           | Main consumer                       |
| -------------------- | ------------------------------------------------------------------------------------------------- | ----------------------------------- |
| Scalar sharpness     | A package-computed ranking value based on full-frame, salient-subject, AF, and local-patch detail | Sorting, burst ranking, persistence |
| Saliency evidence    | Vision candidates and an optional classification label/confidence                                 | Subject selection and diagnostics   |
| Focus-point evidence | Camera AF position plus AF-center, neighborhood, and local scores                                 | Region selection and diagnostics    |
| Rendered focus mask  | A thresholded, colorized overlay clipped to selected evidence patches                             | Visual inspection only              |

The scalar score and the overlay share edge-energy and evidence machinery in
PhotoAnalysisKit, but showing more red pixels does not increase a stored score.
Mask presentation does not change scalar analysis. A weak or unfocused image is
allowed to produce an empty overlay; the renderer does not lower its threshold
merely to manufacture visible evidence.

The detailed walkthroughs follow **PhotoAnalysisKit 1.4.1**, revision
**2f41e8b756f006e0218f86b103801ebb47cf8983**, which RawCull 3.5.1 resolves. See the
[package snapshot]({{< relref "/docs/packages/_index.md" >}}). The package owns sharpness,
saliency, calibration, focus evidence, and mask algorithms. RawCull owns UI
settings, file decoding/source selection, workflow lifetime, normalization, and
persistence.

## Ownership From Controls To Package

```mermaid
flowchart TD
    CONTROLS["SharpnessControlsView<br/>start, cancel, photo type"] --> VM["@MainActor CatalogController<br/>target files and persistence"]
    SHEET["ScoringParametersSheetView<br/>quality, source, size, config"] --> MODEL["@MainActor SharpnessScoringModel<br/>request, generation, progress, results"]
    SETTINGS["FocusSettingsTab and FocusMaskControlsView"] --> FM["@MainActor FocusMaskModel<br/>presentation bridge"]
    VM --> MODEL
    MODEL --> ADAPTER["RawCullPhotoAnalysisAdapter<br/>host file/source adapter"]
    ADAPTER --> LOAD{"RawCull-owned input source"}
    LOAD -->|"embeddedPreview"| RPK["RawParserKitImageLoader"]
    LOAD -->|"rawDemosaic"| RAW["CIRAWFilter concurrent worker"]
    RPK --> INPUT["PhotoAnalysisInput<br/>CGImage + ISO + aperture + AF"]
    RAW --> INPUT
    INPUT --> ANALYZER["PhotoAnalysisKit.PhotoAnalyzer"]
    ANALYZER --> RESULTS["PhotoAnalysisResult / batch result<br/>score, saliency, breakdown"]
    ANALYZER --> MASK["CGImage focus mask"]
    RESULTS --> MODEL
    MASK --> FM
    MODEL --> PERSIST["CullingModel and savedfiles.json"]
```

`SharpnessScoringModel` and `FocusMaskModel` are `@Observable @MainActor`
because they publish UI state. Their `PhotoAnalyzer` and adapter values are
immutable, nonisolated boundaries. PhotoAnalysisKit's internal `FocusMaskEngine`
is `@unchecked Sendable` only because Core Image does not declare `CIContext`
Sendable; the documented invariant is an immutable engine with value snapshots
for every operation. All engines share one lazily created `CIContext`. Creating one
is expensive and waits on Metal's shader-cache database, and an engine is created
for every `PhotoAnalyzer()`, often on the main thread.

## Configuration Resolution

A scoring run snapshots one effective `SharpnessConfiguration`:

```text
focusMaskModel.config
  -> SharpnessPhotoType.packagePreset.applying
  -> SharpnessScoringQuality.packageQuality.applying
  -> PhotoAnalyzer applies each input's ISO and aperture, where present
```

RawCull's default focus configuration is `.birdsInFlight`. Photo type maps to
PhotoAnalysisKit presets: Automatic, Birds and Wildlife, Portrait, Landscape, or
General Action. Quality maps to Fast, Balanced, or High Precision. Automatic
preserves the
shared config rather than selecting a preset from image classification; the
default `.birdsInFlight` has no explicit weight override, unlike the explicit
Birds and Wildlife preset.

The selected thumbnail setting is normalized before decode:

```text
effective size = min(max(user value, quality minimum), 2048)

quality minimum:
  Fast           512
  Balanced       768
  High Precision 1024
```

The UI currently offers 1024, 1536, and 2048 px choices. The quality minimum
still matters for old settings and programmatic values. Embedded previews use
RawParserKit's thumbnail loader. RAW demosaic uses `RawScoringDemosaic`: a
`CIRAWFilter` with added sharpness off, detail 0.6, contrast 1.0 and exposure 0,
scaled to the effective size and written as 8-bit sRGB. The size applies when
scoring. A `SharpnessScoringModel` starts at 512 px and Fast quality until stored
settings are applied.

## Analysis Descriptor And Cache Identity

`PhotoAnalyzer.sharpnessDescriptor(for:)` produces
`SharpnessAnalysisDescriptor`, the package-owned identity for non-mask scalar
analysis. At the pinned PhotoAnalysisKit 1.4.1 revision it has:

- descriptor schema version 2;
- scalar algorithm version 7;
- ISO-scaling policy version 1;
- aperture-hint policy version 1;
- the scoring-affecting configuration values and the stable scoring gain 7.62;
- the fallback ISO and aperture hint used when a file has no capture metadata.

It deliberately excludes actual capture ISO and aperture, decoded image size, input
source, source-file identity, and mask-only presentation settings. RawCull adds
the missing host identity in `SharpnessScoringSignature`:

| Identity layer                  | Fields                                                                  |
| ------------------------------- | ----------------------------------------------------------------------- |
| Package descriptor              | Algorithm/policy versions, scoring configuration, stable gain           |
| RawCull signature               | Descriptor + embedded-preview/RAW source + effective maximum pixel size + input pipeline version |
| Per-file persistence validation | Signature + source file size + modification date                        |

Legacy signatures without a package descriptor still decode, but compare stale
to every current signature. On catalog load, RawCull restores a score only when
the full signature matches and the current file size and modification date match
(date tolerance is 0.001 seconds). A change to scalar-affecting config, quality,
source, size, algorithm identity,
or source-file metadata therefore forces recomputation.

## Calibration Lifetime

Calibration is a **visual-threshold** operation, not catalog normalization of
the scalar score. Before scoring, RawCull asks `FocusMaskModel` to load inputs
and call `PhotoAnalyzer.calibrate`, using a dedicated 1616 px maximum rather
than the scoring thumbnail size. PhotoAnalysisKit:

1. loads embedded previews, whatever source scoring uses, with the same bounded
   concurrency;
2. applies each file's ISO and aperture;
3. measures the same native-pixel detail image that the mask renders;
4. samples up to about 4096 positive Laplacian energies per successful image;
5. requires at least five successful images;
6. chooses the requested percentile (RawCull uses 0.90) and clamps the threshold
   to 0.01...0.95.

Only `focusMaskModel.config.threshold` is updated. Scalar scoring uses the
stable gain and package descriptor; it does not depend on the catalog's
calibration distribution. The calibrated threshold remains in the shared focus
model until settings, later calibration, or model reset changes it.

## Scoring, Progress, Cancellation, And Publication

`SharpnessScoringModel.scoreFiles` builds a request identity from ordered file
IDs, the scoring signature, and the concurrency limit.

- An identical request already in flight is coalesced and awaited.
- A different request cancels the old task and installs a new generation UUID.
- Fast, Balanced, and High Precision admit 6, 4, and 3 package tasks
  respectively; RAW demosaic is capped at 2.
- PhotoAnalysisKit keeps a sliding task-group window, reports completion-order
  progress, and restores final results to request order.
- RawCull publishes progress only while the generation matches.
- Cancellation makes the package return nil and partial results are discarded.
- Final score, saliency, and breakdown dictionaries are replaced only if the
  task is not cancelled and the generation still matches.
- A successful run enables sharpness sorting, then `CatalogController` merges the
  results into `CullingModel`.

This is latest-wins state management. Cancelling work alone is insufficient;
every progress and final commit also checks the generation.

Mask tasks have the same presentation rule. SwiftUI views own stored mask tasks,
cancel them on image/config replacement, and check cancellation before assigning
the returned overlay or diagnostics.

## Raw Score Versus UI Label

PhotoAnalysisKit does not promise that the raw scalar is a percentage or clamp
the final value to 0...1. It is a relative detail metric whose scale is kept
stable by the package gain and descriptor.

RawCull computes an O(1) UI denominator when the score dictionary changes:

```text
fewer than 2 scores -> lone score, or 1
2 through 9         -> maximum
10 or more          -> element at floor((n - 1) * 0.90) in sorted scores
denominator floor   -> 1e-6
```

Badge consumers clamp `score / maxScore` to 0...1 before mapping it to
presentation labels. A lone score above the denominator floor therefore displays as 100%, and
an all-soft catalog can still produce Sharp labels. The labels are relative to the
current score set and do not establish absolute focus quality. That UI
normalization is not persisted as the package score.

## Focus Mask Presentation

`FocusMaskModel` offers two package-backed paths:

| Path                                    | Package call                         | Use                                                                                                                                    |
| --------------------------------------- | ------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------- |
| Existing image, optional saved evidence | `PhotoAnalyzer.focusMask`            | Render without repeating classification and, when evidence includes a winning saliency rectangle, without repeating saliency selection |
| Image plus fresh diagnostics            | `PhotoAnalyzer.analyzeWithFocusMask` | Compute scalar/saliency/evidence and render one aligned mask                                                                           |

Views pass a `CGImage`, ISO, aperture, normalized AF point, scale, and a
configuration snapshot. RawCull adapts the package breakdown only to add
`SharpnessScoringSource`; it does not reinterpret the numeric fields.

Presentation-only controls include threshold, dilation, erosion, feathering,
raw-Laplacian display, and subject isolation. The legacy
`guaranteeVisibleFocusEvidence` and `minimumEvidenceCoverage` properties remain
source-compatible but no longer relax rendering. Some shared values such as pre-blur, border inset,
AF radii, ISO, and aperture affect the evidence image or regions used by both
paths. See [Detailed Focus Mask Computation](../detailsfocusmask/) for the exact
stage classification.

## Read These Files In Order

1. **RawCull/Views/GridView/SharpnessControlsView.swift** and
   **ScoringParametersSheetView.swift** — user entry and settings.
2. **RawCull/Model/ViewModels/CatalogController+Sharpness.swift** — target scope,
   persistence handoff, and sort.
3. **RawCull/Model/ViewModels/FocusandSharpness/SharpnessScoringModel.swift** —
   request identity, generation, bounds, progress, and publication.
4. **RawCull/Model/ViewModels/FocusandSharpness/SharpnessScoringOptions.swift**
   — RawCull-to-package preset, quality, source, and size mapping.
5. **RawCull/Model/ViewModels/FocusandSharpness/RawCullPhotoAnalysisAdapter.swift**
   — decode ownership and `PhotoAnalysisInput` construction.
6. **RawCull/Model/ViewModels/FocusandSharpness/FocusMaskModel.swift** and
   **FocusMaskTypes.swift** — mask bridge and result adaptation.
7. **PhotoAnalysisKit/Sources/PhotoAnalysisKit/PhotoAnalyzer.swift** and
   **PhotoAnalysisBatch.swift** — public package facade and bounded batch.
8. **SharpnessConfiguration.swift**, **SharpnessPresets.swift**, and
   **SharpnessAnalysisDescriptor.swift** — defaults, policy, and identity.
9. **FocusMaskEngine+Scoring.swift**, **FocusMaskEngine+MaskGeneration.swift**,
   and **Resources/Kernels.ci.metal** — algorithm implementation.

Continue with [Detailed Sharpness Scoring](../detailsharpnessscoring/) for the
numeric algorithm, or [Detailed Focus Mask Computation](../detailsfocusmask/)
for overlay rendering.

## Protecting Tests

| Boundary or invariant                                                                                | Tests                                                          |
| ---------------------------------------------------------------------------------------------------- | -------------------------------------------------------------- |
| RawCull/package Metal integration and scoring-source adaptation                                      | [RawCullTests/PhotoAnalysisKitIntegrationTests.swift](https://github.com/rsyncOSX/RawCull/blob/6f2fc03ed7dcb0faf693a96a55e1ae31af39b7b7/RawCullTests/PhotoAnalysisKitIntegrationTests.swift)          |
| Preset/quality mapping, descriptor signatures, legacy invalidation, coalesced runs, UI normalization | [RawCullTests/SharpnessScoringTests.swift](https://github.com/rsyncOSX/RawCull/blob/6f2fc03ed7dcb0faf693a96a55e1ae31af39b7b7/RawCullTests/SharpnessScoringTests.swift)                     |
| Persistence merge and file/signature validation behavior                                             | [RawCullTests/CullingModelTests.swift](https://github.com/rsyncOSX/RawCull/blob/6f2fc03ed7dcb0faf693a96a55e1ae31af39b7b7/RawCullTests/CullingModelTests.swift)                         |
| Batch bounds, ordering, progress, decode failure, cancellation                                       | [PhotoAnalysisKitTests/PhotoAnalysisBatchTests.swift](https://github.com/rsyncOSX/PhotoAnalysisKit/blob/2f41e8b756f006e0218f86b103801ebb47cf8983/Tests/PhotoAnalysisKitTests/PhotoAnalysisBatchTests.swift)          |
| Descriptor inclusions/exclusions and policy versions                                                 | [PhotoAnalysisKitTests/SharpnessAnalysisDescriptorTests.swift](https://github.com/rsyncOSX/PhotoAnalysisKit/blob/2f41e8b756f006e0218f86b103801ebb47cf8983/Tests/PhotoAnalysisKitTests/SharpnessAnalysisDescriptorTests.swift) |
| Numeric score helpers, aperture policy, ISO curve, focus-failure classification                      | [PhotoAnalysisKitTests/SharpnessMetricsTests.swift](https://github.com/rsyncOSX/PhotoAnalysisKit/blob/2f41e8b756f006e0218f86b103801ebb47cf8983/Tests/PhotoAnalysisKitTests/SharpnessMetricsTests.swift)            |
| Analyze, mask, calibration, and cancellation facade                                                  | [PhotoAnalysisKitTests/PhotoAnalyzerTests.swift](https://github.com/rsyncOSX/PhotoAnalysisKit/blob/2f41e8b756f006e0218f86b103801ebb47cf8983/Tests/PhotoAnalysisKitTests/PhotoAnalyzerTests.swift)               |

## Restoring scores without repeated normalization

[CatalogController+Sharpness.swift](https://github.com/rsyncOSX/RawCull/blob/6f2fc03ed7dcb0faf693a96a55e1ae31af39b7b7/RawCull/Model/ViewModels/CatalogController+Sharpness.swift) restores persisted scores by building one
filename index and validating the scoring signature, source byte size and
modification date (within 0.001 seconds). It collects the valid values before
publishing dictionaries, so normalization runs once per restoration. AF-center
scores additionally require a valid current AF point, finite value and value
above 1e-6. Empty restoration clears stale evidence. Store recovery invokes this
same path before refreshing filters and selection; see
[RawCullTests/ReviewPersistenceTests.swift](https://github.com/rsyncOSX/RawCull/blob/6f2fc03ed7dcb0faf693a96a55e1ae31af39b7b7/RawCullTests/ReviewPersistenceTests.swift).

## Current presentation owners

Loupe mask task/generation state now lives in
[LoupeFocusPresentationModel.swift](https://github.com/rsyncOSX/RawCull/blob/6f2fc03ed7dcb0faf693a96a55e1ae31af39b7b7/RawCull/Model/ViewModels/LoupeFocusPresentationModel.swift); zoom mask
coordination lives in
[ZoomOverlayAnalysisCoordinator.swift](https://github.com/rsyncOSX/RawCull/blob/6f2fc03ed7dcb0faf693a96a55e1ae31af39b7b7/RawCull/Model/Handlers/ZoomOverlayAnalysisCoordinator.swift).
The PhotoAnalysisKit pin and scalar algorithm are unchanged by these view
extractions. A mask may remain visible during a same-photo source transition,
while new-file/config transitions reset presentation. See
[Viewer Architecture]({{< relref "viewer-architecture.md" >}}) for guards,
task IDs and regression tests. The displayed zoom source and dedicated analysis
image can differ; follow the coordinator's actual input when evaluating detail.

## Hydrate missing AF evidence without reranking

Older burst caches can contain blended scores without AF-center scores.
`loadMissingAFPointScores(for:)` in
[SharpnessScoringModel.swift](https://github.com/rsyncOSX/RawCull/blob/6f2fc03ed7dcb0faf693a96a55e1ae31af39b7b7/RawCull/Model/ViewModels/FocusandSharpness/SharpnessScoringModel.swift)
analyzes valid AF points with missing evidence unless ordinary scoring is active.
It retains access, checks cancellation and the scoring signature, and publishes
only AF-center values. Existing blended scores and winners remain intact. The
workspace requests this when its file set changes; package formulas are unchanged.

## Close-up AF assistance is independent of scoring

The burst workspace synchronizes its AF-overlay preference with
`CloseUpModel.usesAFPoint`. The model centers available manual regions on current
camera AF targets and removes displaced viewport pan. The points are already in
upright image coordinates, because `RawParserKitImageLoader.fileMetadata` applies
`AFPointOrientation` during the scan.
Group changes preserve that preference while resetting the inspection session.
This does not call `PhotoAnalyzer`, rerank candidates or replace AF-center scores.
Moving a manual region is not a request to recompute the focus mask or score.
See [viewer ownership]({{< relref "viewer-architecture.md" >}}).

## Calibration source and display scale

The visual mask cutoff is calibrated on embedded previews at a 1616-pixel
target even when scalar scoring uses RAW demosaic. A helper,
`FocusMaskAnalysisResolutionPolicy.calibrationScaled`, can rescale an analysis image
to that size, but no view calls it at this revision. A late burst
calibration result is applied only while its run is still active.
[FocusMaskTypes.swift](https://github.com/rsyncOSX/RawCull/blob/6f2fc03ed7dcb0faf693a96a55e1ae31af39b7b7/RawCull/Model/ViewModels/FocusandSharpness/FocusMaskTypes.swift)
