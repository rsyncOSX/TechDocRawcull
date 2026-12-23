+++
aliases = ["/docs/focusmask/"]
weight = 30
author = "Thomas Evensen"
title = "Focus Mask and Sharpness"
date = "2026-08-21"
lastmod = "2026-12-19"
tags = ["sharpness", "focus", "vision", "metal"]
categories = ["technical details"]
mermaid = true
reviewed_commit = "d899e03620a101804e97788cdf5141a64b5f1d4d"
reviewed_version = "3.5.5"
reviewed_build = 495
reviewed_on = "2026-12-23"
review_scope = "Checked against 3.5.5 build 495 at d899e036: build 495 changes, names, source links and package versions, and moved into the new structure; not re-read claim by claim. Before that: Checked against 3.5.4 build 492 at 09d7be69: labels of a checked burst. Before that: Checked against 3.5.4 build 491 at 074359db: outline scoring removed from catalog scoring. Before that: Delta-verified against 3.5.4 build 487 at 55f630d6 (code review fixes): nothing this page describes changed. Before that: Delta-verified against 3.5.4 build 486 at fff584d1 (soft-frame check, AI assessment card): nothing this page describes changed. Before that: Delta-verified against 3.5.4 build 485 at 61b8a2b9 (re-ranking after Re-score): nothing this page describes changed. Before that: Checked against 3.5.4 build 484 at 562f4350: the outline pass, its signature field and label. Before that: Checked against 3.5.4 build 483 at ea6a14db: the 1,024 px scoring size. Before that: Delta-verified against 3.5.4 build 482 at 02d117d4 (People Ranking for groups): nothing this page describes changed. Before that: Delta-verified against 3.5.4 build 481 at aae5c498 (review fixes and the SimilarityScoringModel refactor): nothing this page describes changed. Before that: Delta-verified against 3.5.4 build 481: the PhotoAnalysisKit 1.4.3 library is unchanged from 1.4.2; content as reviewed at build 478."
+++

# Focus Mask And Sharpness

RawCull exposes four related results, but they are not interchangeable:

| Result               | Meaning                                                                                           | Main consumer                       |
| -------------------- | ------------------------------------------------------------------------------------------------- | ----------------------------------- |
| Scalar sharpness     | `finalScore`, a blended detail value, and `focusRatio`, the gain-invariant value RawCull ranks by since 3.5.2 | Burst ranking and order, persistence |
| Saliency evidence    | Vision candidates and an optional classification label/confidence                                 | Subject selection and diagnostics   |
| Focus-point evidence | Camera AF position plus AF-center, neighborhood, and local scores                                 | Region selection and diagnostics    |
| Rendered focus mask  | A thresholded, colorized overlay clipped to selected evidence patches                             | Visual inspection only              |

The scalar score and the overlay share edge-energy and evidence machinery in
PhotoAnalysisKit, but showing more red pixels does not increase a stored score.
Mask presentation does not change scalar analysis. A weak or unfocused image is
allowed to produce an empty overlay; the renderer does not lower its threshold
merely to manufacture visible evidence.

The detailed walkthroughs follow **PhotoAnalysisKit 1.4.2**, revision
**0f8f047bacbcbef2e0ba4e0a07277f9870d71705**, which RawCull 3.5.2 and 3.5.3 resolve. See the
[package snapshot]({{< relref "/docs/reference/packages/_index.md" >}}). The package owns sharpness,
saliency, calibration, focus evidence, and mask algorithms. RawCull owns UI
settings, file decoding/source selection, workflow lifetime, comparison within
bursts, and persistence.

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
effective size = min(max(user value, 1024), 2048)
```

1024 px is the default and the minimum at every quality ([c7944f78](https://github.com/rsyncOSX/RawCull/commit/c7944f78082c06371aaac473b077f29dca82d680)), and the UI offers
1024, 1536, and 2048 px. A smaller size saved by an earlier version is raised when
settings load, so those catalogs are scored again. The reason is measured in
[Detailed Sharpness Scoring]({{< relref "/docs/analysis/detailsharpnessscoring.md" >}}#preset-and-quality). Embedded previews use
RawParserKit's thumbnail loader. RAW demosaic uses `RawScoringDemosaic`: a
`CIRAWFilter` with added sharpness off, detail 0.6, contrast 1.0 and exposure 0,
scaled to the effective size and written as 8-bit sRGB. The size applies when
scoring. A `SharpnessScoringModel` starts at 1024 px and Fast quality until stored
settings are applied.

## Analysis Descriptor And Cache Identity

`PhotoAnalyzer.sharpnessDescriptor(for:)` produces
`SharpnessAnalysisDescriptor`, the package-owned identity for non-mask scalar
analysis. At the pinned PhotoAnalysisKit 1.4.2 revision it has:

- descriptor schema version 3;
- scalar algorithm version 8;
- the noise compensation setting (`.exifISO` unless a host opts into `.measured`);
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
| RawCull signature               | Descriptor + embedded-preview/RAW source + effective maximum pixel size + input pipeline version + outline version (nil for every score saved now; set in scores from the removed Subject Outline setting, which are stale) |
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
- A successful run merges the results into `CullingModel` through
  `CatalogController`. Since 3.5.2 it no longer turns on a sort; the grid sorts
  only by name or similarity.

This is latest-wins state management. Cancelling work alone is insufficient;
every progress and final commit also checks the generation.

Mask tasks have the same presentation rule. SwiftUI views own stored mask tasks,
cancel them on image/config replacement, and check cancellation before assigning
the returned overlay or diagnostics.

## Raw Score Versus UI Label

PhotoAnalysisKit does not promise that `finalScore` is a percentage or clamp it to
0...1. It is a relative detail metric whose scale is kept stable by the package
gain and descriptor.

Since 3.5.2 RawCull ranks and labels by `focusRatio` instead, which is in 0...1 and
does not rise with exposure or contrast. It is compared only within a burst:
`SharpnessScoringModel.burstRelativeScore` divides by the best score in the burst
when at least two frames are scored, and `SharpnessLabel` maps that value to Sharp
(from 0.85), Good (from 0.65), Check (from 0.35) or Soft. The catalog-wide
denominator of 3.5.1 (lone score, small-set maximum or 90th percentile) is gone.
The best frame of an all-soft burst still reads Sharp; the labels do not establish
absolute focus quality. See
[Detailed Sharpness Scoring]({{< relref "/docs/analysis/detailsharpnessscoring.md" >}}#10-the-focus-ratio-rawculls-ranking-key).

A burst that was [checked for soft frames]({{< relref "/docs/bursts/checks.md" >}}#check-a-burst-for-soft-frames) is
ranked and labelled with the [outline measurement]({{< relref "/docs/analysis/detailsharpnessscoring.md" >}}#11-optional-outline-score)
instead, with its own labels. Since build 492 the sharpness of the animal's
[head]({{< relref "/docs/analysis/detailsharpnessscoring.md" >}}#the-head-measurement) decides **Possibly soft** on a fixed scale, so there an
all-soft burst does say so. **No subject** marks a frame without an animal.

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
paths. See [Detailed Focus Mask Computation]({{< relref "/docs/analysis/detailsfocusmask.md" >}}) for the exact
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

Continue with [Detailed Sharpness Scoring]({{< relref "/docs/analysis/detailsharpnessscoring.md" >}}) for the
numeric algorithm, or [Detailed Focus Mask Computation]({{< relref "/docs/analysis/detailsfocusmask.md" >}})
for overlay rendering.

## Protecting Tests

| Boundary or invariant                                                                                | Tests                                                          |
| ---------------------------------------------------------------------------------------------------- | -------------------------------------------------------------- |
| RawCull/package Metal integration and scoring-source adaptation                                      | [RawCullTests/PhotoAnalysisKitIntegrationTests.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCullTests/PhotoAnalysisKitIntegrationTests.swift)          |
| Preset/quality mapping, descriptor signatures, legacy invalidation, coalesced runs, UI normalization | [RawCullTests/SharpnessScoringTests.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCullTests/SharpnessScoringTests.swift)                     |
| Persistence merge and file/signature validation behavior                                             | [RawCullTests/CullingModelTests.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCullTests/CullingModelTests.swift)                         |
| Batch bounds, ordering, progress, decode failure, cancellation                                       | [PhotoAnalysisKitTests/PhotoAnalysisBatchTests.swift](https://github.com/rsyncOSX/PhotoAnalysisKit/blob/88c7fa67348607063d47d588b922b056195dc542/Tests/PhotoAnalysisKitTests/PhotoAnalysisBatchTests.swift)          |
| Descriptor inclusions/exclusions and policy versions                                                 | [PhotoAnalysisKitTests/SharpnessAnalysisDescriptorTests.swift](https://github.com/rsyncOSX/PhotoAnalysisKit/blob/88c7fa67348607063d47d588b922b056195dc542/Tests/PhotoAnalysisKitTests/SharpnessAnalysisDescriptorTests.swift) |
| Numeric score helpers, aperture policy, ISO curve, focus-failure classification                      | [PhotoAnalysisKitTests/SharpnessMetricsTests.swift](https://github.com/rsyncOSX/PhotoAnalysisKit/blob/88c7fa67348607063d47d588b922b056195dc542/Tests/PhotoAnalysisKitTests/SharpnessMetricsTests.swift)            |
| Focus ratio invariance (contrast, exposure, ISO), defocus monotonicity, measured noise, AF jitter | [PhotoAnalysisKitTests/SharpnessInvarianceTests.swift](https://github.com/rsyncOSX/PhotoAnalysisKit/blob/88c7fa67348607063d47d588b922b056195dc542/Tests/PhotoAnalysisKitTests/SharpnessInvarianceTests.swift) |
| Analyze, mask, calibration, and cancellation facade                                                  | [PhotoAnalysisKitTests/PhotoAnalyzerTests.swift](https://github.com/rsyncOSX/PhotoAnalysisKit/blob/88c7fa67348607063d47d588b922b056195dc542/Tests/PhotoAnalysisKitTests/PhotoAnalyzerTests.swift)               |

## Restoring scores without repeated normalization

[CatalogController+Sharpness.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Model/ViewModels/CatalogController+Sharpness.swift) restores persisted scores by building one
filename index and validating the scoring signature, source byte size and
modification date (within 0.001 seconds). It collects the valid values before
publishing dictionaries, so observers update once per restoration. Empty
restoration clears stale evidence. Scores saved before 3.5.2 carry an older
descriptor and are recomputed. Store recovery invokes this
same path before refreshing filters and selection; see
[RawCullTests/ReviewPersistenceTests.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCullTests/ReviewPersistenceTests.swift).

## Current presentation owners

Loupe mask task/generation state now lives in
[LoupeFocusPresentationModel.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Model/ViewModels/LoupeFocusPresentationModel.swift); zoom mask
coordination lives in
[ZoomOverlayAnalysisCoordinator.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Model/Handlers/ZoomOverlayAnalysisCoordinator.swift).
The PhotoAnalysisKit pin and scalar algorithm are unchanged by these view
extractions. A mask may remain visible during a same-photo source transition,
while new-file/config transitions reset presentation. See
[Viewer Architecture]({{< relref "/docs/basics/viewer-architecture.md" >}}) for guards,
task IDs and regression tests. The displayed zoom source and dedicated analysis
image can differ; follow the coordinator's actual input when evaluating detail.

## AF-center backfill was removed

Up to 3.5.1, `loadMissingAFPointScores(for:)` analyzed frames whose AF-center
evidence was missing from older burst caches, because a grid sort used that score.
3.5.2 removed the sort key, its lazy loading and the backfill. AF-center scores
still appear as evidence where an analysis produced them.

## Close-up AF assistance is independent of scoring

The burst workspace synchronizes its AF-overlay preference with
`CloseUpModel.usesAFPoint`. The model centers available manual regions on current
camera AF targets and removes displaced viewport pan. The points are already in
upright image coordinates, because `RawParserKitImageLoader.fileMetadata` applies
`AFPointOrientation` during the scan.
Group changes preserve that preference while resetting the inspection session.
This does not call `PhotoAnalyzer`, rerank candidates or change scores.
Moving a manual region is not a request to recompute the focus mask or score.
See [viewer ownership]({{< relref "/docs/basics/viewer-architecture.md" >}}).

## Calibration source and display scale

The visual mask cutoff is calibrated on embedded previews at a 1616-pixel
target even when scalar scoring uses RAW demosaic. A helper,
`FocusMaskAnalysisResolutionPolicy.calibrationScaled`, can rescale an analysis image
to that size, but no view calls it at this revision. A late burst
calibration result is applied only while its run is still active.
[FocusMaskTypes.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Model/ViewModels/FocusandSharpness/FocusMaskTypes.swift)

---

← Previous: [Sony, Nikon, and DNG Metadata Parsers]({{< relref "/docs/analysis/sonymakernoteparser.md" >}}) · Next: [Detailed Sharpness Scoring]({{< relref "/docs/analysis/detailsharpnessscoring.md" >}}) →
