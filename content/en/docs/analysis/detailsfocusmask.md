+++
aliases = ["/docs/detailsfocusmask/"]
weight = 50
author = "Thomas Evensen"
title = "Detailed Focus Mask Computation"
date = "2026-08-21"
lastmod = "2026-12-30"
tags = ["focus mask", "sharpness", "focus", "vision", "metal", "saliency"]
categories = ["technical details"]
mermaid = true
reviewed_commit = "de69823f0732a976e574f6198c9cd54f6dad11fb"
reviewed_version = "3.5.6"
reviewed_build = 499
reviewed_on = "2026-12-30"
review_scope = "Read in full against the source at 3.5.6 build 499 and rewritten as a learning chapter. Earlier reviews are in the review record."
+++

**You will learn** how the red focus overlay is made, why it is sometimes empty, and why it can't be used as a score. It describes PhotoAnalysisKit 1.4.3.

Read [the overview]({{< relref "/docs/analysis/focusmask.md" >}}) first. [Scoring]({{< relref "/docs/analysis/detailsharpnessscoring.md" >}}#3-measure-the-edges) explains the Laplacian, which is used here too.

**Read these files in order:** [FocusMaskModel.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Model/ViewModels/FocusandSharpness/FocusMaskModel.swift), [FocusMaskEngine+MaskGeneration.swift](https://github.com/rsyncOSX/PhotoAnalysisKit/blob/88c7fa67348607063d47d588b922b056195dc542/Sources/PhotoAnalysisKit/FocusMaskEngine+MaskGeneration.swift), [LoupeFocusPresentationModel.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Model/ViewModels/LoupeFocusPresentationModel.swift), [ZoomOverlayAnalysisCoordinator.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Model/Handlers/ZoomOverlayAnalysisCoordinator.swift).

## What it shows

Red means: *here is fine detail, stronger than the cutoff.* It does not mean "here the camera focused", and not "this photo is good". The camera's focus point only helps to choose where to look. It is drawn by another overlay.

## From photo to overlay

```mermaid
flowchart LR
    A["Photo as sRGB"] --> B["Light blur"]
    B --> C["Edge strength"]
    C --> D["Which area?"]
    D --> E["Cutoff"]
    E --> F["Clean and colour"]
    F --> G["Overlay"]
```

### 1. Edge strength, at full resolution

The mask uses the pixels it gets, without the size factor of the scoring. The blur is only 0.52 of the normal one. It should show *where*, precisely, so detail matters more than a stable number.

### 2. Which area?

With *isolate to subject* on, the mask looks only where the subject is: around the focus point, or in Vision's area. If neither is known, it looks everywhere. For Landscape that setting is off.

This has a consequence. If the focus point is on the bird, sharp reeds elsewhere stay unmarked. Turn isolation off if you want to see where the focus *did* land.

If the photo has been scored, the area from the scoring is used again. This saves a Vision request, and score and mask speak about the same place.

### 3. One fixed cutoff

```text
cutoff = threshold, limited to 0.01 … 0.95     (0.46, or the calibrated value)
```

A pixel is red when its edge strength is above the cutoff. That is all.

An earlier version chose the cutoff from *each photo*, for instance its strongest 10 %. Then there is always something red. A blurred frame lit up as much as a sharp one, and comparing two frames told you nothing.

**Example.** Strongest edge values in two frames of a burst: 0.80 and 0.35.

| | Sharp frame | Blurred frame |
| --- | --- | --- |
| Cutoff from each photo | Red | Red |
| Fixed cutoff 0.46 | Red | **Empty** |

**An empty mask is an answer:** nothing here is above the cutoff.

### 4. Clean and colour

The selected pixels can be thickened or thinned (both off by default). They are coloured warm red with 92 % opacity, cut to the search area, and softened by half a pixel.

## The cutoff fits one image size

Edge strength depends on how large the image is. The same photo has other values at 1616 px than at full size. [Calibration]({{< relref "/docs/analysis/focusmask.md" >}}#calibration-belongs-to-the-mask) measures at 1616 px, while a mask can be drawn on an image of another size, such as the 2048 px overview in Review. The cutoff then fits less well.

`FocusMaskAnalysisResolutionPolicy.calibrationScaled` can bring an image to the calibrated size, but no view uses it yet. So compare masks only between photos shown in the same way.

## Best patches

Beside the overlay the package ranks small patches of the area. They explain *why* an area was chosen, and appear in the diagnostics. They don't limit what is red.

A patch gets points for:

| | Weight |
| --- | ---: |
| Strong detail (the robust tail score) | 1 |
| Variation | 0.35 |
| Closeness to the focus point | 0.12 |
| Part of the patch above the cutoff | 0.08 |
| Being mostly a silhouette | −0.45 (−0.18 near the focus point) |

Small bonuses go to round, compact detail such as an eye, and small deductions to long straight lines and to patches far below the focus point. An eye is usually *at* the focus point, a foot or a branch below it.

At most three patches with little overlap are kept. The nearest to the focus point wins if the strongest is less than 15 % better.

## Mask settings and score settings

| Changes only the mask | Changes the score too |
| --- | --- |
| Cutoff | Blur |
| Thicken, thin, soften | Size of the focus-point box |
| Isolate to subject | Weight of the subject |
| Show raw edge strength | Extra pass for fine detail |

When you add a setting, decide first which column it belongs to. Only the right column is part of the [saved signature]({{< relref "/docs/analysis/focusmask.md" >}}#when-is-a-saved-score-valid).

## Drawing the right mask

Making a mask takes a moment, and you may be at the next photo by then. Each screen has an owner that checks before it draws:

| Screen | Owner |
| --- | --- |
| Grid's loupe | `LoupeFocusPresentationModel` |
| Zoom | `ZoomOverlayAnalysisCoordinator` |
| Comparison | `ComparisonSessionModel` |

They compare the photo, source and image from *before* the calculation with those *after*. A mask from the wrong photo is worse than none, because it looks convincing.

The red overlay from Review is something else. It comes from a stored outline of the subject. See [AI in RawCull]({{< relref "/docs/ai/aiinrawcull.md" >}}).

## When a mask surprises you

1. Is the picture shown the one that was measured (JPG or RAW)?
2. Where is the focus point? Is isolation on?
3. Turn on **raw edge strength**. Is there detail at all, before the cutoff?
4. Compare the values with the cutoff. Was the folder calibrated?
5. A high score with little red is possible. The ratio compares two blur levels, the mask compares with a cutoff.

## Try it

Show the mask on a sharp and on a blurred frame of one burst. Turn isolation off on both. Where is the red now? Then lower the threshold until the blurred frame turns red, and look at what happened to the sharp one.

**Tests:** [FocusMaskAccuracyTests](https://github.com/rsyncOSX/PhotoAnalysisKit/blob/88c7fa67348607063d47d588b922b056195dc542/Tests/PhotoAnalysisKitTests/FocusMaskAccuracyTests.swift) checks that weak photos give an empty mask. [PhotoAnalyzerTests](https://github.com/rsyncOSX/PhotoAnalysisKit/blob/88c7fa67348607063d47d588b922b056195dc542/Tests/PhotoAnalysisKitTests/PhotoAnalyzerTests.swift) checks cancellation, and [FocusImageResolutionPolicyTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/FocusImageResolutionPolicyTests.swift) checks image sizes.

---

← Previous: [Detailed Sharpness Scoring]({{< relref "/docs/analysis/detailsharpnessscoring.md" >}}) · Next: [Subject Outline, Head and Focus Landing]({{< relref "/docs/analysis/subject-outline.md" >}}) →
