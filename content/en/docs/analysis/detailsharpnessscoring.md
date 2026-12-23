+++
aliases = ["/docs/detailsharpnessscoring/"]
weight = 40
author = "Thomas Evensen"
title = "Detailed Sharpness Scoring"
date = "2026-08-21"
lastmod = "2026-12-19"
tags = ["sharpness", "focus", "scoring", "vision", "metal", "saliency"]
categories = ["technical details"]
mermaid = true
reviewed_commit = "d899e03620a101804e97788cdf5141a64b5f1d4d"
reviewed_version = "3.5.5"
reviewed_build = 495
reviewed_on = "2026-12-23"
review_scope = "Checked against 3.5.5 build 495 at d899e036: build 495 changes, names, source links and package versions, and moved into the new structure; not re-read claim by claim. Before that: Checked against 3.5.4 build 492 at 09d7be69: the head measurement, label order and tagged-photo result. Before that: Checked against 3.5.4 build 491 at 074359db: the outline measurement belongs to the soft-frame check. Before that: Delta-verified against 3.5.4 build 487 at 55f630d6 (code review fixes): nothing this page describes changed. Before that: Checked against 3.5.4 build 486 at fff584d1: the outline measurement for one burst. Before that: Checked against 3.5.4 build 485 at 61b8a2b9: current scores behind the Possibly soft badge, and re-ranking after Re-score. Before that: Checked against 3.5.4 build 484 at 562f4350: new section on the optional outline score. Before that: Checked against 3.5.4 build 483 at ea6a14db: burst labels; the 1,024 px scoring size. Before that: Delta-verified against 3.5.4 build 482 at 02d117d4 (People Ranking for groups): nothing this page describes changed. Before that: Delta-verified against 3.5.4 build 481 at aae5c498 (review fixes and the SimilarityScoringModel refactor): nothing this page describes changed. Before that: Checked against 3.5.4 build 481: releaseafcomparison and its guide moved to RawCull-test; scoring as reviewed at build 478."
+++

# Detailed Sharpness Scoring

This is the algorithm-level reference for scalar sharpness at **PhotoAnalysisKit
1.4.2**, revision **0f8f047bacbcbef2e0ba4e0a07277f9870d71705**, the version RawCull 3.5.2 and 3.5.3 resolve. Its scalar
algorithm version is **8**. Earlier editions described versions 4 and 7; what changed
is listed at the end ([since algorithm 7](#what-changed-since-algorithm-7),
[since algorithm 4](#what-changed-since-algorithm-4)).

The package returns two kinds of value. Sections 2–8 describe `finalScore`, the
blended detail score. Section 10 describes `focusRatio`, which RawCull has used as
its ranking key since 3.5.2. Section 11 describes the outline measurement, which
the soft-frame check uses to rank a burst again, and the head measurement, which decides its labels. RawCull chooses files and image sources, maps UI
settings, bounds work, publishes progress, compares scores within bursts, and
persists results. PhotoAnalysisKit owns the analysis formulas.

For ownership, cancellation, calibration, and UI flow, start with
[Focus Mask And Sharpness]({{< relref "/docs/analysis/focusmask.md" >}}). This page concentrates on the package
algorithm and names RawCull policy only where it changes package input or
consumes package output.

## Compact Worked Example

Consider a wildlife frame after Laplacian sampling:

```text
full-frame robust score                 0.18
AF broad score                          0.30
Vision salient broad score              0.24
best AF-local patch                     0.34
best salient-interior patch             0.28
wildlife salient weight                 0.85
subject saliency area                   ignored because a usable AF point exists
subject border fraction                 0.50 (below silhouette trigger)
subject micro-contrast                  0.020
aperture                                f/5.6 -> wide gate 0.010...0.025
```

The actual pipeline combines the evidence in stages:

```text
broad subject = 0.6 * 0.30 + 0.4 * 0.24 = 0.276

local detail  = 0.6 * 0.34 + 0.4 * 0.28 = 0.316
subject       = 0.75 * 0.276 + 0.25 * 0.316 = 0.286

base          = 0.15 * 0.18 + 0.85 * 0.286 = 0.2701

blur t        = (0.020 - 0.010) / (0.025 - 0.010) = 0.6667
attenuation   = 0.20 + 0.80 * 0.6667 = 0.7333

final         = 0.2701 * 0.7333 = about 0.198
```

There is no silhouette penalty because 50% is below 62%, and no subject-size
bonus because the frame has a usable AF point. The final value is a raw relative score, not
a percentage. RawCull 3.5.2 and later do not rank or label frames by it; they use
the [focus ratio](#10-the-focus-ratio-rawculls-ranking-key).

The numeric values above are illustrative inputs to the current formulas; they
are not fixture output from a particular image.

## End-To-End Boundary

```mermaid
flowchart TD
    UI["RawCull controls"] --> RVM["CatalogController target files"]
    RVM --> SM["SharpnessScoringModel<br/>preset + quality + source + size"]
    SM --> ADAPTER["RawCullPhotoAnalysisAdapter"]
    ADAPTER --> DECODE{"Host-owned decode"}
    DECODE -->|"embedded"| RPK["RawParserKitImageLoader"]
    DECODE -->|"RAW"| CIRAW["CIRAWFilter"]
    RPK --> INPUT["PhotoAnalysisInput"]
    CIRAW --> INPUT
    INPUT --> BATCH["PhotoAnalyzer.analyzeBatch"]
    BATCH --> ANALYZE["PhotoAnalyzer.analyze"]
    ANALYZE --> VISION["Vision saliency/classification"]
    ANALYZE --> LAPLACIAN["Metal Laplacian + robust region metrics"]
    VISION --> BLEND["subject/full blend, adjustments, blur gate"]
    LAPLACIAN --> BLEND
    BLEND --> RESULT["PhotoAnalysisResult / SharpnessBreakdown"]
    RESULT --> SM
    SM --> PERSIST["focusRatio key, burst comparison, persistence"]
```

## 1. RawCull-Owned Input Policy

### Target Files

`CatalogController.sharpnessScoringTargetFiles` chooses, in order:

1. explicitly selected files, keeping visible selected files first and appending
   selected files hidden by the current projection;
2. the exact active star-rating set;
3. otherwise the active catalog set, including semantic-search scope, sorted by
   filename.

Burst analysis uses a different list, sorted by capture time. Order does not affect
a score. It only decides which frames are scored first.

Calibration uses embedded previews capped at 1616 px. Scoring uses the
selected source and effective size. Calibration adjusts only the visual mask threshold; it does not calibrate
the scalar score. After a non-cancelled,
nonempty result, RawCull merges scores and subject labels into `CullingModel`
and reapplies catalog sorting.

Protected by: [RawCullTests/CullingModelTests.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCullTests/CullingModelTests.swift) target-scope and
`calibrateAndScoreCurrentCatalog` tests.

### Preset And Quality

RawCull starts from the shared focus config, initially `.birdsInFlight`, then
applies the selected PhotoAnalysisKit preset and quality. Auto preserves that
config; it does not infer a photo type from classification. Unlike the explicit
Birds/Wildlife preset, `.birdsInFlight` leaves the explicit salient override nil,
so the f/8 aperture fallback can reduce Auto's subject weight to 0.55.

| RawCull photo type | Package changes from the input config                                                                                                                  |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Auto               | No preset change                                                                                                                                       |
| Birds/Wildlife     | pre-blur 2.2; border 0.05; salient weight and explicit override 0.85; size factor 0.05; silhouette strength 0.55; AF radius 0.06; classify and isolate |
| Portrait           | pre-blur at most 1.7; salient weight/override 0.80; size factor 0.08; silhouette 0.25; AF radius 0.10; classify and isolate                            |
| Landscape          | pre-blur at most 1.55; salient weight 0.35 with explicit override 0.35; size factor 0; silhouette 0.15; AF radius 0; do not isolate mask               |
| Action             | pre-blur 2.0; salient weight/override 0.65; size factor 0.05; silhouette 0.40; AF radius 0.09; classify and isolate                                    |

| Quality        |               Package fine-detail weight | RawCull minimum size | Requested concurrency |
| -------------- | ---------------------------------------: | -------------------: | ------------------: |
| Fast           |                                        0 |                 1024 |                   6 |
| Balanced       |                            at least 0.25 |                 1024 |                   4 |
| High Precision | at least 0.45 and classification enabled |                 1024 |                   3 |

The effective maximum pixel size is clamped between 1024, the default and minimum
for every quality, and 2048; a nonpositive setting resolves to 2048. RAW demosaic further caps
concurrency at two. Embedded-preview scoring uses the quality limit in the table. The shared Vision gate serializes blocking request bodies across these jobs. [SharpnessScoringModel](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Model/ViewModels/FocusandSharpness/SharpnessScoringModel.swift)

**Why not smaller.** Up to build 482, Fast used 512 px and Balanced 768 px. The
same 336 bursts (2,123 photos, default settings) were scored at three sizes. Of the
high-confidence picks made at 512 px, 49 % were still the pick at 2048 px; at
1024 px, 97 % were. A full run, grouping included, took 88 s at 512 px, 109 s at
1024 px and 155 s at 2048 px on one Mac. 2048 px is more detailed, not a proven
truth, so this shows stable picks rather than correct ones. Changed in [c7944f78](https://github.com/rsyncOSX/RawCull/commit/c7944f78082c06371aaac473b077f29dca82d680).

Protected by: [RawCullTests/SharpnessScoringTests.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCullTests/SharpnessScoringTests.swift) preset, quality, size,
and concurrency assertions; package policy also has
[PhotoAnalysisKitTests/SharpnessMetricsTests.swift](https://github.com/rsyncOSX/PhotoAnalysisKit/blob/88c7fa67348607063d47d588b922b056195dc542/Tests/PhotoAnalysisKitTests/SharpnessMetricsTests.swift).

### Image Source

| Source           | RawCull implementation                                                                                                   |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------ |
| Embedded Preview | `RawParserKitImageLoader.shared.thumbnailCGImage` at the effective size                                                  |
| RAW Demosaic     | `RawScoringDemosaic.render`: `CIRAWFilter` with the preferred RAW 9 decoder when supported, sharpness 0, detail 0.6, contrast 1.0, exposure 0; longest side scaled to the effective size; written as 8-bit sRGB |

The sRGB step matters. The engine measures edge energy on *gamma-encoded* pixels.
A linear RAW render has different energies for the same photo, so it would produce
different scores and a different mask. Every scoring path therefore uses the same
render function and the same color handling.

The adapter returns `PhotoAnalysisInput(image:iso:aperture:normalizedAFPoint:)`.
RawCull passes ISO 400 when the file has none. PhotoAnalysisKit never opens RawCull
files and does not choose a source. The AF point is already in upright image
coordinates. `SharpnessScoringSignature.inputPipelineVersion` 1 records both facts,
so scores made before AF rotation and sRGB encoding are not reused.

Protected by: [RawCullTests/PhotoAnalysisKitIntegrationTests.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCullTests/PhotoAnalysisKitIntegrationTests.swift) and adapter
overrides in [RawCullTests/SharpnessScoringTests.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCullTests/SharpnessScoringTests.swift).

## 2. Package Defaults And Per-Image Resolution

The default `SharpnessConfiguration` values at the pinned revision are:

| Value                         | Default | Role                                                          |
| ----------------------------- | ------: | ------------------------------------------------------------- |
| `preBlurRadius`               |    1.92 | Shared edge-energy input                                      |
| `iso`                         |     400 | Replaced by capture ISO; used as the fallback when it is absent |
| `threshold`                   |    0.46 | Mask presentation only. Fixed cutoff, effective range 0.01–0.95 |
| `energyMultiplier`            |    7.62 | Stable scoring and shared edge gain                           |
| `borderInsetFraction`         |    0.04 | Scalar full-frame border exclusion, clamped to 0–0.10         |
| `salientWeight`               |    0.75 | Scalar subject/full blend, clamped to 0–1                     |
| `subjectSizeFactor`           |    0.10 | Scalar saliency-only size bonus                               |
| `silhouettePenaltyStrength`   |    0.55 | Scalar penalty maximum                                        |
| `fineDetailBlendWeight`       |       0 | Scalar second pass                                            |
| `enableSubjectClassification` |    true | Label only; saliency candidates are still analysis evidence   |
| `afRegionRadius`              |    0.12 | Broad AF scoring region                                       |
| `afCenterRegionRadius`        |   0.025 | Evidence diagnostic/local region                              |
| `afNeighborhoodRegionRadius`  |   0.075 | Evidence diagnostic/local-patch region                        |
| `apertureHint`                |     mid | Replaced when a valid aperture is present                     |

`PhotoAnalysisInput.resolvingCaptureSettings(in:)` copies the configuration and
overrides it only with metadata that exists. A finite, positive aperture replaces the
hint; a missing one keeps the configured hint. The hints are:

| Aperture              | Hint      | Blur gate low/high | Blur damp | Fallback salient override |
| --------------------- | --------- | ------------------ | --------: | ------------------------: |
| f/5.6 or wider        | wide      | 0.010 / 0.025      |       1.0 |                      none |
| between f/5.6 and f/8 | mid       | 0.008 / 0.022      |       1.0 |                      none |
| f/8 or narrower       | landscape | 0.006 / 0.018      |       0.8 |                      0.55 |
| missing               | configured (default mid) | from that hint | from that hint | from that hint |

The effective weight is the explicit preset override, else the aperture override,
else `salientWeight`. Each is clamped to 0–1, and a nonfinite value is skipped.

Protected by: [PhotoAnalysisKitTests/SharpnessMetricsTests.swift](https://github.com/rsyncOSX/PhotoAnalysisKit/blob/88c7fa67348607063d47d588b922b056195dc542/Tests/PhotoAnalysisKitTests/SharpnessMetricsTests.swift) and
[RawCullTests/SharpnessScoringTests.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCullTests/SharpnessScoringTests.swift).

## 3. Normalization And Vision

Analysis has three steps, so that no cooperative thread waits for Vision:

1. A worker normalizes the decoded `CGImage` to sRGB RGBA. If that fails, there is
   no score. Analysis does not silently continue on unnormalized pixels.
2. The caller awaits saliency through `VisionRequestGate.shared`.
3. A second worker computes the score. A result produced after cancellation is
   discarded.

Vision produces attention-based saliency candidates. Classification runs only when
it is enabled *and* at least one candidate survived filtering. It matches whole
words in the Vision identifier, so `wood` no longer matches inside `woodpecker`.
The label is metadata; it is not itself a score. A Vision error is logged and
treated as "no candidates".

Candidates are retained when normalized area is greater than 0.03 or Vision
confidence is at least 0.9. For each retained candidate, the engine computes a
broad region detail score when it has at least 64 finite samples. Candidate
selection prefers a rectangle that contains the AF point, then the nearest center to
the AF point, then confidence, detail and area. The last tie-break is position, so
the order is deterministic. Vision rectangles use
a bottom-origin coordinate convention; the rendered bitmap is sampled with the Y
coordinate inverted so the intended pixels are measured.

Checked against [FocusMaskEngine+Scoring.swift](https://github.com/rsyncOSX/PhotoAnalysisKit/blob/88c7fa67348607063d47d588b922b056195dc542/Sources/PhotoAnalysisKit/FocusMaskEngine+Scoring.swift). The package facade and
RawCull integration tests check that analysis is available; they do not directly
test candidate filtering, selection tie-breaks, or asymmetric Y-coordinate fixtures.

## 4. Edge-Energy Image

The package applies:

```text
isoFactor:
  ISO < 800          -> 1.0
  800 <= ISO < 3200  -> 1.0 + (ISO - 800) / 2400 * 0.6
  ISO >= 3200        -> min(1.6 + (ISO - 3200) / 6400 * 0.6, 2.2)

resolutionFactor =
  clamp(sqrt(max(longestSide, 512) / 512), 1, 3)

effective blur radius =
  min(preBlurRadius * isoFactor * resolutionFactor * apertureBlurDamp, 100)
```

After Gaussian pre-blur, the Metal `focusLaplacian` kernel computes:

```text
laplace = 8 * center - sum(the 8 neighboring pixels)
energy  = dot(abs(laplace.rgb), [0.299, 0.587, 0.114])
```

A color matrix multiplies that energy by 7.62.

Before blurring, the input is extended with `clampedToExtent()`, and the kernel runs
on the original extent. Repeating the edge pixels outward means the border of a
photo is compared with itself. A blur against transparent black would invent a
strong edge around every frame, and the border inset would then be hiding an
artifact instead of excluding weak evidence.

Balanced and High Precision additionally build a fine pass with:

```text
fine pre-blur = max(0.35, primary pre-blur * 0.58)
combined      = primary * (1 - w) + fine * w
w             = clamped to 0...0.65
```

Protected by: [PhotoAnalysisKitTests/SharpnessMetricsTests.swift](https://github.com/rsyncOSX/PhotoAnalysisKit/blob/88c7fa67348607063d47d588b922b056195dc542/Tests/PhotoAnalysisKitTests/SharpnessMetricsTests.swift) ISO and
numeric helper tests, and [PhotoAnalysisKitTests/PhotoAnalyzerTests.swift](https://github.com/rsyncOSX/PhotoAnalysisKit/blob/88c7fa67348607063d47d588b922b056195dc542/Tests/PhotoAnalysisKitTests/PhotoAnalyzerTests.swift)
end-to-end tests.

## 5. Region Samples And Robust Tail Score

The engine creates these sample sets:

- full frame, excluding `borderInsetFraction` on every edge;
- each Vision candidate;
- a broad AF square with half-size `afRegionRadius`;
- AF-center and AF-neighborhood squares for evidence, plus nine overlapping
  AF-center patches whose median is `FocusEvidence.afRobustScore` (new in 1.4.2,
  steadier than `afCenterScore` when the AF point jitters slightly);
- best local patches within the AF neighborhood and winning saliency region.

Broad AF, saliency, and AF-neighborhood regions need at least 64 finite samples;
the tighter AF center needs 16. Full-frame scoring needs at least two. Local patches
use a separate patch sampling/ranking path.

**The broad AF region keeps its size at the frame edge.** `afScoringRegion` *shifts*
the square inside the frame. The tighter center and neighborhood squares are still
clipped. If the scoring square were clipped, an AF point in a corner would be
measured over a quarter of the area, and its score would not be comparable with the
frames beside it in the burst.

For a sample array with at least two values:

```text
p20 = sample at floor((n - 1) * 0.20)
p90 = sample at floor((n - 1) * 0.90)
p97 = sample at floor((n - 1) * 0.97)

robust tail score = mean(max(0, value - p20))
                    for original samples where p90 <= value <= p97
```

If p97 is not greater than p90, or the band is unexpectedly empty, the fallback
is `max(0, p90 - p20)`. Version 1.4.2 removed the earlier density factor,
`min(1, (bandCount / n) / 0.06)`: the p90...p97 band always holds about 7% of
the samples, so the 6% penalty never applied. Sparse outliers can still score
low because the top 3% is excluded and the band mean is small; dense residual
noise is not ruled out. Micro-contrast
is the standard deviation of finite Laplacian samples, accumulated in `Double` so a
large region does not lose precision.

Protected by: [PhotoAnalysisKitTests/SharpnessMetricsTests.swift](https://github.com/rsyncOSX/PhotoAnalysisKit/blob/88c7fa67348607063d47d588b922b056195dc542/Tests/PhotoAnalysisKitTests/SharpnessMetricsTests.swift) and the
forwarding checks in [RawCullTests/SharpnessScoringTests.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCullTests/SharpnessScoringTests.swift).

## 6. Subject Construction

The broad subject score is:

```text
AF and saliency present -> 0.6 * AF + 0.4 * saliency
only one present        -> that score
neither present         -> nil
```

The local detail score uses the same 0.6/0.4 blend for the best AF-local and
salient-interior patches. The effective subject is conservative:

```text
broad and local present -> 0.75 * broad + 0.25 * local
only one present        -> that score
```

This prevents one tiny high-energy patch from replacing the broad subject
measurement while still rewarding localized detail.

Checked against `conservativeSubjectScore` and `computeSharpnessAnalysis` in
[FocusMaskEngine+Scoring.swift](https://github.com/rsyncOSX/PhotoAnalysisKit/blob/88c7fa67348607063d47d588b922b056195dc542/Sources/PhotoAnalysisKit/FocusMaskEngine+Scoring.swift). The pinned tests do not directly assert this
blend.

### How A Local Patch Is Chosen

"Best" means first selected by composite patch ranking, not necessarily the
patch with the largest robust-tail score. The scoring path reuses
`patchRankings` and `selectEvidencePatches` from
[FocusMaskEngine+MaskGeneration.swift](https://github.com/rsyncOSX/PhotoAnalysisKit/blob/88c7fa67348607063d47d588b922b056195dc542/Sources/PhotoAnalysisKit/FocusMaskEngine+MaskGeneration.swift), applied to the scoring energy image.

When the search region is at most 1,048,576 pixels, the engine reads it back from the
GPU once and slices every overlapping patch out of that buffer. Larger regions keep
one bounded readback per patch. This is a speed change only; a test compares the
shared readback with a direct render.

Patch dimensions are 34% of the search region, bounded to 3.5%...14% of the
full image dimension, with 50% overlap. Ranking combines robust-tail score,
micro-contrast, adaptive-threshold coverage, AF proximity, an interior bonus,
silhouette penalties, and ring/compact/linear shape heuristics. AF-anchored
patches also receive a penalty for being below the AF point. A nearest-to-AF
patch is preferred when the strongest composite score is less than
1.15 times its score. The first selected patch contributes its robust-tail value
to the scalar blend.

A salient-interior patch is favored by an interior bonus; it is not required to
exclude the region border. Landscape sets the broad AF radius to zero, but it
retains the AF-neighborhood radius. An AF-local patch can therefore still
contribute to Landscape scoring. Changes to shared patch-ranking helpers can
change scalar scores even when made in the mask-generation source file.

## 7. Full/Subject Blend And Adjustments

When both full and subject scores exist:

```text
weight = explicit preset override
         ?? aperture hint override
         ?? config.salientWeight

base = full * (1 - weight) + subject * weight
```

Two adjustments occur before the blur gate:

1. **Silhouette penalty.** The package compares average energy in the outer rim
   of the effective subject region with its interior. Rim thickness is
   `max(1, floor(0.12 * min(regionWidth, regionHeight)))` pixels, and the
   comparison is `borderMean / max(borderMean + interiorMean, 1e-6)`, rather
   than the fraction of total energy located in the rim. If the derived border
   fraction exceeds 0.62:

   ```text
   over = min(1, (borderFraction - 0.62) / 0.38)
   base *= 1 - silhouettePenaltyStrength * over
   ```

2. **Subject-size bonus.** Only when the frame has no *usable AF point* and Vision
   supplied the subject. The test is the AF point itself, not whether its region kept
   enough samples, so one frame cannot switch into a different scoring mode:

   ```text
   base *= 1 + saliencyArea * subjectSizeFactor
   ```

When one side is missing, the other is used as it is:

```text
full only    -> full
subject only -> subject
neither      -> no analysis
```

Earlier versions multiplied a full-only score by `(1 - weight)^3`. With the wildlife
weight that is 0.003, so a frame where Vision found no subject dropped to almost
zero whatever its sharpness. Missing evidence is not evidence of blur, and version 7
no longer treats it that way. `FocusMaskAccuracyTests` asserts that a frame without
subject evidence keeps its global score.

## 8. Aperture-Aware Blur Gate

The effective AF analysis is preferred over saliency for subject micro-contrast.
With at least 64 samples in the chosen region:

```text
t = clamp((sigma - blurGateLow) / (blurGateHigh - blurGateLow), 0, 1)
attenuation = 0.20 + 0.80 * t
final score = base * attenuation
```

Without a valid subject sample set, attenuation is 1.0.

Focus-failure classification is diagnostic. Here `subject` means the broad
saliency score, falling back to broad AF; it is not the conservative blended
subject score described above. These labels are heuristic indicators rather than a
reliable diagnosis of the physical cause of blur:

- **motion blur** when global, subject, AF-or-subject and sigma were all *measured*,
  the three scores are below 0.08 and sigma is below 0.012. A missing measurement
  can no longer count as zero;
- **missed focus** when global is at least 0.12 and subject/global is below
  0.55;
- otherwise **none**.

Protected by: [PhotoAnalysisKitTests/SharpnessMetricsTests.swift](https://github.com/rsyncOSX/PhotoAnalysisKit/blob/88c7fa67348607063d47d588b922b056195dc542/Tests/PhotoAnalysisKitTests/SharpnessMetricsTests.swift) focus-failure
and aperture tests.

## 9. Score Range, UI Normalization, And Persistence

The package score is nonnegative for valid finite inputs, but the implementation
does **not** clamp the final score to 1.0. The subject-size multiplier can also
raise the blended value. Treat the output as a stable relative metric, not a
percentage or probability.

Up to 3.5.1, RawCull ranked by this value and divided it by a catalog-wide badge
denominator (the lone score, the small-set maximum or the large-set 90th
percentile). 3.5.2 removed that denominator. RawCull still stores the breakdown,
but ranks and labels by the focus ratio, compared within each burst
([section 10](#10-the-focus-ratio-rawculls-ranking-key)).

`SharpnessAnalysisDescriptor` schema 3 / algorithm 8 identifies package
behavior. It includes scoring-affecting config, policy versions, the fallback ISO
and aperture hint, and, new in schema 3, `noiseCompensation`. It excludes mask-only
settings and actual capture values, and fixes the scoring gain at 7.62. A schema 2
descriptor decodes with no noise setting, which always meant `.exifISO`.
RawCull adds source and effective pixel size, then validates source file size
and modification date on reload. Legacy descriptors decode but are stale.

Protected by:

- [PhotoAnalysisKitTests/SharpnessAnalysisDescriptorTests.swift](https://github.com/rsyncOSX/PhotoAnalysisKit/blob/88c7fa67348607063d47d588b922b056195dc542/Tests/PhotoAnalysisKitTests/SharpnessAnalysisDescriptorTests.swift);
- [RawCullTests/SharpnessScoringTests.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCullTests/SharpnessScoringTests.swift);
- [RawCullTests/CullingModelTests.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCullTests/CullingModelTests.swift).

## 10. The Focus Ratio, RawCull's Ranking Key

PhotoAnalysisKit 1.4.2 adds `SharpnessBreakdown.focusRatio`, a gain-invariant
focus measure in 0...1:

```text
fine   = robust tail score of the Laplacian after a pre-blur of scale s
coarse = robust tail score after a pre-blur of scale 2s
focus ratio = clamp(1 - coarse / fine, 0, 1)     nil when fine <= 1e-4
```

`s` is the fine-detail scale used by scoring, `max(0.35, preBlurRadius * 0.58)`,
and both passes use the stable scoring gain. The region is the AF neighborhood
when the frame has a usable AF point, else the winning saliency region, else the
inset frame; it needs at least 64 pixels. A uniform gain such as exposure or
contrast scales both energies alike and cancels. An in-focus edge loses more
energy to the extra blur than a soft one, so the ratio falls with defocus. Higher
is sharper. The value is only meaningful between frames of the same scene.

1.4.2 also adds `SharpnessConfiguration.noiseCompensation`. The default `.exifISO`
keeps the EXIF ISO table for the pre-blur. `.measured` scales the pre-blur by
noise measured in the decoded image (an Immerkær estimate) and reports
`measuredNoiseSigma`, so identical pixels score the same at any ISO tag. The
mapping is not yet calibrated on real bursts. RawCull does not set it, so it
scores with `.exifISO`.

How RawCull uses the ratio since 3.5.2:

| Use | Rule | Owner |
| --- | --- | --- |
| Ranking key | `rankingScore(for:)` stores the clamped `focusRatio` in `SharpnessScoringModel.scores`. A breakdown without a ratio had no measurable detail and ranks as 0; no breakdown means unscored | `RawCullPhotoAnalysisAdapter` |
| Burst ranking | `SharpnessScoringModel.rankBursts` ranks each burst with `maxScore` set to that burst's own best score | `SharpnessScoringModel` |
| Burst order | `sortedBySharpness` orders frames by score within each burst; bursts keep their catalog place and unscored frames go last | `SharpnessScoringModel` |
| Info panel | `burstRelativeScore` divides by the burst's best score when the burst has at least two scored frames, shown as "78 % of burst’s sharpest" | `ZoomCullingMetadata` |
| Labels | `SharpnessLabel` maps the burst-relative value: Sharp from 0.85, Good from 0.65, Check from 0.35, else Soft | `ImageItemView.swift` |

3.5.2 removed the grid and loupe sharpness sort, the AF-center sort key and its
lazy loading, the "AF Center" row in the info panel, and the catalog-wide
`maxScore`. Badges and labels are relative to the burst's best frame, so the best
frame of an all-soft burst still reads Sharp.

Protected by: [PhotoAnalysisKitTests/SharpnessInvarianceTests.swift](https://github.com/rsyncOSX/PhotoAnalysisKit/blob/88c7fa67348607063d47d588b922b056195dc542/Tests/PhotoAnalysisKitTests/SharpnessInvarianceTests.swift) (contrast,
exposure and ISO invariance, defocus monotonicity, noise estimation and AF-jitter
stability) and [RawCullTests/SharpnessScoringTests.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCullTests/SharpnessScoringTests.swift)
(burst-relative sort, score and ranking). Source:
[FocusMaskEngine+Scoring.swift](https://github.com/rsyncOSX/PhotoAnalysisKit/blob/88c7fa67348607063d47d588b922b056195dc542/Sources/PhotoAnalysisKit/FocusMaskEngine+Scoring.swift),
[SharpnessScoringModel.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Model/ViewModels/FocusandSharpness/SharpnessScoringModel.swift),
[RawCullPhotoAnalysisAdapter.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Model/ViewModels/FocusandSharpness/RawCullPhotoAnalysisAdapter.swift).

## 11. Outline And Head Measurement {#11-optional-outline-score}

RawCull owns two more measurements itself. The outline measurement compares frames within a burst.
The [head measurement](#the-head-measurement) has a fixed scale and decides most labels. The
[soft-frame check]({{< relref "/docs/bursts/checks.md" >}}#check-a-burst-for-soft-frames) uses the outline measurement to mark frames
without a clear head and, since [fe0e264a](https://github.com/rsyncOSX/RawCull/commit/fe0e264a42f540982a2acf15dadcf86fcf28077b), to rank the checked bursts. It needs SAM 3.

Builds 484 to 490, and build 491 before 19 December 2026, could also score a whole catalog this
way, with a **Subject Outline** setting in **Scoring Parameters**
([15e66f4b](https://github.com/rsyncOSX/RawCull/commit/15e66f4b92109330d008797a24d6fb7a81c0d1ba)). The setting is gone: at 2–3 seconds per photo on an M4 it spent
about 45 minutes per 1,000 photos, mostly on frames that were never in doubt. Catalog scoring
always uses the focus ratio of section 10.

**Why.** The focus ratio is measured in a box of 15 % of the frame's width and height, in a
preview of 1024–2048 px. For a small or distant animal that box is mostly background, so a
sharp background hides a soft subject. Slight blur disappears in the reduction. A Sony camera
without focus lock also records the middle of the frame, which looks like a real AF point.

**How.** [SubjectOutlineDetail](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Model/ViewModels/FocusandSharpness/SubjectOutlineDetail.swift) measures, per photo:

```text
image   = upright full-size embedded preview, in gray 0...1
outline = best SAM 3 mask for "bird", else "animal", score >= 0.5, found at 2048 px
inside  = outline without its border, so the background cannot leak in through the blur
detail  = 99.5th percentile of |Laplacian| inside, after a Gaussian blur of 2 px
score   = detail * (pixels inside)^(1/4)
```

The last factor evens out bursts where the animal comes closer and shows less detail per
pixel. The image is read in strips and the percentile comes from a histogram, so a
60-megapixel frame does not need several full-size float copies. The score is not a ratio and
can exceed 1. Unlike the focus ratio it rises with contrast, so it too compares only within a
burst.

| Case | Result |
| --- | --- |
| No outline | Same measure in the 15 % box around the AF point, moved inside the frame at an edge |
| No AF point, or Sony's placeholder in the middle | Same measure over the frame without its outer 4 % |
| Preview unreadable | No measurement; the other frames are still compared |
| SAM 3 missing, or three failures before the first success | The check stops and says why; its results from that run are dropped |
| SAM 3 answers, and finds neither an animal nor a head | The fallback is still measured and ranked, and the frame is labelled **No subject** |

[SharpnessScoringModel+Outline](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Model/ViewModels/FocusandSharpness/SharpnessScoringModel+Outline.swift) holds `SubjectOutlineScoring.measure`, which handles one photo at a
time, because the model does; expect about 4 seconds per photo on an M3 Pro, against 2.4 before the
head was measured. The source, size, quality and
weighting settings do not change this measurement.

**The two kinds are never mixed within a burst.** A burst is ranked either with the focus ratio
or with the check. `SharpnessScoringSignature.outlineVersion` is nil for every score RawCull saves
now. It is still decoded, so scores saved with the removed setting differ from the current
signature and the catalog is scored again once. `measuredInsideOutline` sets it to
`SubjectOutlineDetail.version` (1) for the evidence text of checked bursts only.

**Labels.** Pose and distance change the visible detail, so sharp frames spread more than with
the focus ratio. `OutlineSharpnessLabel` decides in this order:

| Case | Label |
| --- | --- |
| No animal and no head found | **No subject** |
| Head score below 0.042 | **Possibly soft**, whatever the share |
| No head score, and below 0.5 of the burst's sharpest | **Possibly soft** |
| Otherwise, 0.75 or more of the burst's sharpest | Sharp |
| Otherwise | Good, also below 0.5 when the head is sharp enough |

The labels are hints to look: nothing is rejected. `BurstWorkflowController.outlineBurstRelative(for:groupID:)`
gives the share for a frame of a checked burst, `softFrameLabel(for:groupID:)` gives its label, and both
are nil otherwise.

### The head measurement

Since [549a07e2](https://github.com/rsyncOSX/RawCull/commit/549a07e248d9d2cae9ee3bba8f62a5e77e47944d) (build 492). The outline score compares frames within a burst, so it cannot see that a
whole burst is soft. The head has eyes, bill and fine feathers in nearly every pose, so one limit can
work across bursts. [SubjectHeadDetail](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Model/ViewModels/FocusandSharpness/SubjectHeadDetail.swift) measures it:

```text
head    = best SAM 3 mask for "head", score >= 0.5, found at 2048 px
detail  = 99.5th percentile of |Laplacian| inside, after a Gaussian blur of 1 px
score   = detail
soft    = score < 0.042
```

It shares the strip reader and the histogram with the outline measurement, and differs in three ways:

| | Outline | Head |
| --- | --- | --- |
| Blur | 2 px | 1 px, to keep the finest detail |
| Border of the mask | Left out | Included |
| Area factor | Fourth root of the pixel count | None, so the scale is fixed |

A head with fewer than 200 measured pixels has no score, and the burst comparison decides. Nothing links the
head to the outline: the clearest head in the photo is used, also when no animal was found. The
head score never enters the ranking. In a burst that is soft throughout, the suggested frame can
therefore be **Possibly soft** too.

### Storage and fallback cost

**Where it is kept.** `SubjectOutlineMeasurement` records the score, the measured region, the
outline's box, the head score and `subjectIsMissing` per photo, beside the catalog's scores.
`subjectIsMissing` is set only when the model answered; a model failure says nothing about the subject. The
fourth-root factor has a cost here: a frame without an outline may be measured over the whole frame, and
the large area can raise its score above sharp frames measured on the subject. Since the check now
ranks the burst, such a frame can also become the suggested frame. How often that
happens has not been counted.

### What was measured

RawCull-test's `make soft-frames` compares scores with frames marked as
soft. "Order" is how often a soft frame scores below a good one in the same burst; 50 % is
chance.

| Photos | Order, focus ratio | Order, outline | Below 50 %, outline |
| --- | ---: | ---: | --- |
| One puffin card, marked by the photographer, also used for tuning | 82 % | 98 % | 18 of 21 soft, 5 of 61 good |
| 408 new photos of owl, puffin, grouse and others, settings fixed first | 45 % | 98 % | 3 of 12 soft, 0 of 373 good |

Read this with care. The second set has only 12 comparable soft frames and its marks were made
by an AI assistant; 20 borderline frames are left out, and counting them as good gives 87 %.
No single cutoff works on both sets, which is why the score ranks and hints but does not
reject. The first row was measured with the app's code, and again with the same result after
RawCull-test took over that code for build 485. The second was measured with the same method
in RawCull-test's earlier version of it. Portrait-orientation photos were not tested.

**The head rule** was compared with 112 hand-tagged photos on 19 December 2026: 35 rejected as soft
and 77 in focus ([results](https://github.com/rsyncOSX/RawCull-test/blob/main/Docs/Results/2026-12-19-soft-frames-tagged.md)).

| | Outline rule only | With the head rule |
| --- | --- | --- |
| Rejected frames found | 18 of 35 | 31 of 35: 26 **Possibly soft**, 5 **No subject** |
| In-focus frames marked | 1 of 77 | 0 of 77 |

- The 12 frames in bursts where every frame was rejected were all missed before. Now 11 are found.
- Still missed: three frames that are only slightly soft, and one that shows just a wing tip.
- No head scored between 0.0367 and 0.0472, so any limit in between gives the same result.
- **The limit was chosen on these same photos**, mostly puffins, from two cameras. It has not been tested on another
  shoot, on animals facing away, or on portraits of people.

Protected by [SubjectHeadDetailTests](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCullTests/SubjectHeadDetailTests.swift), [SubjectOutlineScoringTests](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCullTests/SubjectOutlineScoringTests.swift) and [SoftFrameCheckTests](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCullTests/SoftFrameCheckTests.swift).

## Assessment And Validation Priorities

Source review on 2026-11-25 confirmed the formulas against 1.4.1. The
2026-12-09 review read the 1.4.2 change (commit 0f8f047b) and updated sections 5, 9
and 10; with the default `.exifISO` noise setting the other sections are unchanged in 1.4.2. The metric is a practical relative-detail heuristic, but the
existing numeric and facade tests do not establish that its ranking is optimal
for real photographs.

Before tuning coefficients, validate these specific policies:

- **Missing subject evidence:** a full-only frame now keeps its global score. That
  removes the old collapse, but a sharp background with no detected subject can rank
  above a frame with a measured, slightly soft subject. Check mixed bursts where
  detection fails on some frames, and expose unavailable subject evidence in the UI.
- **Texture and noise:** band occupancy generally saturates. Evaluate sharp
  low-contrast subjects, sparse real detail, blurred textured backgrounds, and
  high-ISO residual noise before adding an independently measured noise or
  edge-support term.
- **Local subject intent:** test Landscape with and without AF metadata and
  test small wildlife subjects against sharper neighboring/background detail.
  Decide explicitly whether AF-local scoring belongs in Landscape.
- **Blur gate and scale:** test ISO, aperture, thumbnail size, preview processing,
  and RAW decode independently. The fixed sigma thresholds and pre-blur are
  heuristics; larger thumbnails and a higher quality setting do not by themselves
  prove better rankings.
- **Presentation:** labels are relative to the burst's best frame, so the best
  frame of an all-soft burst reads Sharp. They are not absolute focus-quality
  judgments.
- **Focus ratio:** the invariance tests use synthetic images. Check the ratio
  against photographer rankings on real bursts, including frames where the AF
  neighborhood misses the subject, before tuning it.

Use expert-ranked pairs from representative bursts and report pairwise ordering,
top-choice agreement, and severe subject/background mistakes by condition.
Keep evaluation images separate from coefficient tuning. Add deterministic
regressions for the confirmed failure cases, then compare proposed changes with
the current algorithm before replacing it.

## Change Checklist

When changing scoring:

1. change package code and package tests first, including shared patch-ranking
   helpers used by scalar scoring;
2. decide whether the scalar algorithm or ISO/aperture policy version must
   increase;
3. verify descriptor tests include every scalar-affecting setting and exclude
   mask-only presentation;
4. verify RawCull preset, quality, source, and size mapping;
5. test batch cancellation and latest-generation publication;
6. inspect raw score distributions separately from normalized badge labels;
7. update this reference and the overview together.

## What changed since algorithm 7

| Topic | Algorithm 7 (package 1.4.1) | Algorithm 8 (package 1.4.2) |
| --- | --- | --- |
| Robust tail score | Band mean times a density factor | Band mean only; the factor never applied |
| New outputs | None | `focusRatio`, `FocusEvidence.afRobustScore`, `measuredNoiseSigma` |
| Noise pre-blur | EXIF ISO table | EXIF ISO table by default; `.measured` opt-in |
| Cached results | Descriptor schema 2 | Descriptor schema 3, old scores are stale |
| RawCull ranking key | `finalScore`, catalog-wide badge denominator | `focusRatio`, compared within each burst (3.5.2) |

## What changed since algorithm 4

| Topic | Algorithm 4 (package 1.3.1) | Algorithm 7 (package 1.4.1) |
| --- | --- | --- |
| No subject found | `full * (1 - weight)^3` | `full` |
| AF point near an edge | AF square clipped | AF square shifted inside the frame |
| Subject-size bonus | Off when an AF region was used | Off when the frame has a usable AF point |
| Image border | Blurred against transparency, then cropped | Input clamped to extent before the blur |
| Missing ISO or aperture | ISO 400 and mid hint | Configured fallback, recorded in the descriptor |
| Motion-blur label | Missing scores counted as zero | Requires every measurement |
| Failed sRGB normalization | Continued on the original image | No score |
| Classification | Always when enabled, substring match | Only with a candidate, whole-word match |
| Cached results | Descriptor schema 1 | Descriptor schema 2, old scores are stale |

A score stored by an older version is never compared with a new one. The descriptor
differs, so the app recomputes it.

## Validate AF-center ordering separately

Up to 3.5.1 the app could backfill missing AF-center scores and sort by them.
3.5.2 removed both; the opt-in comparison below still exports AF scores.

`make releaseafcomparison RELEASE_CATALOG="/path/to/photos"`, run in
[RawCull-test](https://github.com/rsyncOSX/RawCull-test/tree/66b104c7a911989742f242f6573d5d9890c5b659) since build 481, exports the fixed
Wildlife / Balanced / 1024 px / embedded-preview recipe.
[CompareAFSharpness.py](https://github.com/rsyncOSX/RawCull/blob/6f2fc03ed7dcb0faf693a96a55e1ae31af39b7b7/Scripts/CompareAFSharpness.py) compares exported AF scores against
Laplacian variance and mean Sobel magnitude on matching crops. Production
filtering retains full-frame context; baselines use crop-local OpenCV boundaries.
Compare pair ordering, never absolute scores or units. Keep intended-subject
pairs and blinded photographer labels fixed; track unavailable evidence,
photographer ties, model ties and uncertain labels alongside agreement.

Follow the optional NumPy/OpenCV setup and labeling protocol in
[Release test guide](https://github.com/rsyncOSX/RawCull-test/blob/66b104c7a911989742f242f6573d5d9890c5b659/Docs/ReleaseTests.md) (build 472's copy: [RawCullReleaseTests/README.md](https://github.com/rsyncOSX/RawCull/blob/6f2fc03ed7dcb0faf693a96a55e1ae31af39b7b7/RawCullReleaseTests/README.md)). The report does not
claim statistical significance or change app scoring. This documentation pass
did not run this opt-in comparison or qualify photographic accuracy.

## Target count and execution order

Control labels now read `sharpnessScoringTargetCount`, which computes membership
without sorting `sharpnessScoringTargetFiles`. Execution still uses the ordered
array: visible selections first, hidden selected files in filename order; a star
filter uses visible matching files when available, otherwise matching active files
in filename order; the unfiltered active scope is filename-sorted. This avoids
presentation-only sorting without changing scoring options or package throughput.
See [Viewer Architecture]({{< relref "/docs/basics/viewer-architecture.md" >}}).

---

← Previous: [Focus Mask and Sharpness]({{< relref "/docs/analysis/focusmask.md" >}}) · Next: [Detailed Focus Mask Computation]({{< relref "/docs/analysis/detailsfocusmask.md" >}}) →
