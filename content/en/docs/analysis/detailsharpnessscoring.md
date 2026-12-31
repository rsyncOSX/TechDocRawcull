+++
aliases = ["/docs/detailsharpnessscoring/"]
weight = 40
author = "Thomas Evensen"
title = "Detailed Sharpness Scoring"
date = "2026-08-21"
lastmod = "2026-12-30"
tags = ["sharpness", "focus", "scoring", "vision", "metal", "saliency"]
categories = ["technical details"]
mermaid = true
reviewed_commit = "de69823f0732a976e574f6198c9cd54f6dad11fb"
reviewed_version = "3.5.6"
reviewed_build = 499
reviewed_on = "2026-12-30"
review_scope = "Read in full against the source at 3.5.6 build 499 and rewritten as a learning chapter. Earlier reviews are in the review record."
+++

**You will learn** how pixels become a sharpness number, why there are *two* numbers, and how much you can trust them. It describes PhotoAnalysisKit 1.4.3, algorithm version 8.

Read [the overview]({{< relref "/docs/analysis/focusmask.md" >}}) first.

**Read these files in order:** [FocusMaskEngine+Scoring.swift](https://github.com/rsyncOSX/PhotoAnalysisKit/blob/88c7fa67348607063d47d588b922b056195dc542/Sources/PhotoAnalysisKit/FocusMaskEngine+Scoring.swift), [SharpnessConfiguration.swift](https://github.com/rsyncOSX/PhotoAnalysisKit/blob/88c7fa67348607063d47d588b922b056195dc542/Sources/PhotoAnalysisKit/SharpnessConfiguration.swift), [SharpnessPresets.swift](https://github.com/rsyncOSX/PhotoAnalysisKit/blob/88c7fa67348607063d47d588b922b056195dc542/Sources/PhotoAnalysisKit/SharpnessPresets.swift), [SharpnessScoringModel.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Model/ViewModels/FocusandSharpness/SharpnessScoringModel.swift).

## The idea

In a sharp photo, neighbouring pixels at an edge differ much. In a blurred one the change is spread over many pixels, so neighbours are more alike. Measure how much each pixel differs from its neighbours, and you have a measure of sharpness.

Three things make it difficult:

- **Noise** also makes neighbours different.
- **The background** can be sharper than the subject.
- **Contrast**: a black and white bird gives larger differences than a grey one, with the same focus.

The steps below deal with one after the other.

## Two results

| Result | What it is | Used by RawCull for |
| --- | --- | --- |
| `focusRatio` | How quickly detail disappears with more blur | Ranking, order and labels |
| `finalScore` | Weighted amount of detail | Explanation, stored as evidence |

`finalScore` came first. It rises with exposure and contrast, so RawCull now ranks by the ratio. Both start in the same way.

## 1. Prepare the image

The photo is decoded to between 1024 and 2048 px and converted to 8-bit sRGB. If that conversion fails there is no score. A photo with other colour values would give numbers that look right, but can't be compared.

If RAW is the source, it is developed without added sharpening. Otherwise RawCull would measure the sharpening.

## 2. Find the subject

Apple's Vision marks areas that attract attention. Areas are kept if they cover more than 3 % of the frame or Vision is at least 90 % sure. With several candidates, one that contains the focus point wins, then the nearest to it, then the one Vision is most sure of.

Vision can also name the subject ("bird"). The name is only shown. It doesn't change the number.

## 3. Measure the edges

First a light blur removes noise. Its strength adapts:

```text
blur = preBlurRadius × ISO factor × size factor × aperture factor

ISO factor:   1.0 below ISO 800, rising to 1.6 at ISO 3200, at most 2.2
size factor:  √(longest side / 512), between 1 and 3
aperture:     0.8 at f/8 and narrower, else 1
```

**Example.** ISO 1600, 1024 px, f/5.6, default settings:

```text
ISO factor  = 1 + (1600 − 800) / 2400 × 0.6 = 1.2
size factor = √(1024 / 512)                 = 1.41
blur        = 1.92 × 1.2 × 1.41 × 1.0       = 3.3 pixels
```

Then comes the **Laplacian**: eight times the pixel, minus its eight neighbours.

```text
 Flat area          An edge
 5 5 5              5 5 9
 5 5 5              5 5 9
 5 5 5              5 5 9
 8×5 − 40 = 0       8×5 − (5+5+9+5+9+5+5+9) = −12 → 12
```

The sign is dropped, and red, green and blue are combined with the eye's sensitivity. The result is an image of edge strength. It runs on the graphics processor as a small Metal function, `focusLaplacian`.

At the border of the photo the outermost pixels are repeated outwards. If the photo were blurred against black, every photo would have a "sharp" frame.

## 4. From a million values to one

The mean is useless: most of any photo is flat. The highest value is useless too: one bright speck decides. The **robust tail score** takes the strong, but not the most extreme:

1. Sort the values.
2. Find the 20 %, 90 % and 97 % points.
3. Take the mean of the values between 90 % and 97 %, minus the 20 % value.

The lower point stands for the background level, for instance noise. The top 3 % are left out as possible errors.

**Example.** The 20 % point is 0.02, and the values between 90 % and 97 % have a mean of 0.32. The result is 0.30.

## 5. Measure in the right place

The same number is calculated for several areas:

| Area | Size |
| --- | --- |
| The whole photo, without the outer 4 % | |
| Around the focus point, wide | ±12 % of width and height (±6 % for birds) |
| Around the focus point, near | ±7.5 % |
| At the focus point | ±2.5 % |
| Vision's area | As found |
| The best small patches in these | 3.5–14 % |

If the wide box would go outside the frame, it is *moved*, not cut. A box cut to a quarter could not be compared with the next frame, where the bird is further in.

## 6. The focus ratio, RawCull's ranking key {#10-the-focus-ratio-rawculls-ranking-key}

Now the elegant part. Blur the area a little and measure, then blur it twice as much and measure again:

```text
fine   = tail score after blur s
coarse = tail score after blur 2s
focus ratio = 1 − coarse / fine      (between 0 and 1)
```

*s* is 0.58 of the normal blur, with the same ISO and size factors.

A sharp edge loses much from extra blur. An edge that was soft already loses little.

**Example.**

| Photo | Fine | Coarse | Ratio |
| --- | ---: | ---: | ---: |
| Sharp | 0.30 | 0.12 | 1 − 0.40 = **0.60** |
| Soft | 0.10 | 0.07 | 1 − 0.70 = **0.30** |
| Sharp, twice the contrast | 0.60 | 0.24 | 1 − 0.40 = **0.60** |

The third line shows why. Twice the contrast doubles both numbers, and it cancels in the division. `finalScore` would have doubled.

It is measured near the focus point (±7.5 %). Without a focus point Vision's area is used, and without that the whole frame. If there is no detail to measure, RawCull ranks the frame as 0.

In the app:

- `rankingScore(for:)` in the adapter chooses the ratio;
- `burstRelativeScore` divides by the burst's best, when at least two frames are scored;
- `sortedBySharpness` sorts *within* each burst and never moves a burst;
- `SharpnessLabel` turns the share into Sharp, Good, Check or Soft.

## 7. The final score, step by step

This is the older number, still shown in the evidence. A wildlife photo at f/5.6:

| Measured | Value |
| --- | ---: |
| Whole photo | 0.18 |
| Around the focus point | 0.30 |
| Vision's area | 0.24 |
| Best patch near the focus point | 0.34 |
| Best patch in Vision's area | 0.28 |
| Variation in the subject (σ) | 0.020 |

**Combine the subject.** The focus point counts most, and patches only refine:

```text
broad   = 0.6 × 0.30 + 0.4 × 0.24   = 0.276
patches = 0.6 × 0.34 + 0.4 × 0.28   = 0.316
subject = 0.75 × 0.276 + 0.25 × 0.316 = 0.286
```

**Combine with the whole photo.** For birds the subject has weight 0.85:

```text
base = 0.15 × 0.18 + 0.85 × 0.286 = 0.270
```

**Reduce when it looks blurred.** σ is the spread of the edge values. For f/5.6 the limits are 0.010 and 0.025:

```text
t      = (0.020 − 0.010) / (0.025 − 0.010) = 0.67
factor = 0.20 + 0.80 × 0.67                = 0.73
final  = 0.270 × 0.73                      = 0.198
```

Two corrections did not apply here. A **silhouette** (over 62 % of the strength lies along the rim of the area) is reduced, since the outline of a dark bird against the sky is sharp even when the bird isn't. A **large subject** gets a small bonus, but only without a focus point.

If no subject is found, the whole photo's value is used as it is. Missing evidence isn't proof of blur.

## Photo type and quality {#preset-and-quality}

| Photo type | Weight of the subject | Box around the focus point | Blur |
| --- | ---: | ---: | ---: |
| Birds and wildlife | 0.85 | ±6 % | 2.2 |
| Portrait | 0.80 | ±10 % | at most 1.7 |
| Action | 0.65 | ±9 % | 2.0 |
| Landscape | 0.35 | none | at most 1.55 |

*Automatic* uses the shared settings and does not guess from what is in the photo. In that mode, f/8 or narrower lowers the subject's weight to 0.55, since the whole scene is then likely meant to be sharp.

| Quality | Extra pass for fine detail | Photos at a time |
| --- | ---: | ---: |
| Fast | none | 6 |
| Balanced | 25 % | 4 |
| High Precision | 45 % | 3 |

The extra pass changes `finalScore`. The focus ratio always uses its own fine and coarse pass.

## A second opinion: outline and head {#11-optional-outline-score}

The box around the focus point is mostly background when the bird is small, and slight blur disappears at 1024 px. The soft-frame check therefore measures again, more slowly: in the full-size preview, and only on the animal. [Subject outline, head and focus landing]({{< relref "/docs/analysis/subject-outline.md" >}}) explains how.

A checked burst is ranked by the outline score, others by the focus ratio. The two are **never mixed in one burst**.

### The head measurement

It has a fixed scale, and is the only one that can say that a whole burst is soft. The limit is 0.042.

## How good is it? {#what-was-measured}

"Order" is how often a soft frame scores lower than a good one in the same burst. Guessing gives 50 %.

| Photos | Focus ratio | Outline |
| --- | ---: | ---: |
| One puffin shoot, marked by the photographer | 82 % | 98 % |
| 408 new photos of owl, puffin, grouse and others | 45 % | 98 % |

The second line is sobering: for these photos the focus ratio was no better than guessing. That is why the soft-frame check exists.

Read it with care:

- The first set was *also* used for choosing the settings.
- The second has only 12 soft frames that can be compared, and was marked by an AI assistant. 20 doubtful frames were left out. With them counted as good, the outline gives 87 %.

The head's limit was compared with 112 marked photos, 35 rejected as soft and 77 in focus:

| | Outline only | With the head |
| --- | ---: | ---: |
| Rejected frames found | 18 of 35 | 31 of 35 |
| Good frames wrongly marked | 1 of 77 | 0 of 77 |

The limit was chosen on these *same* photos, mostly puffins, from two cameras. It has not been tested on another shoot, on animals facing away, or on people. Details: [results in RawCull-test](https://github.com/rsyncOSX/RawCull-test/blob/3b9f62b96c66cf23040dc1e9c1ac817378816588/Docs/Results/2026-12-19-soft-frames-tagged.md). Newer results: [Focus and bursts]({{< relref "/docs/tests/focus.md" >}}).

A formula that is mathematically correct can still choose the wrong photo. The package's tests show that the formulas do what they say. Only photographs that somebody has judged can show whether that is useful.

## Changing the algorithm

1. Change the package and its tests first.
2. Raise `currentAlgorithmVersion` in `SharpnessAnalysisDescriptor` if any number changes. Old scores then count as outdated, and are calculated again.
3. Check that a new setting is in the descriptor if it changes the number.
4. Compare with judged photos that you did *not* use while adjusting.
5. Report how often the order is right, and the serious mistakes. Don't report only an average.

### What changed in earlier versions {#what-changed-since-algorithm-4}

| Version | Change | Reason |
| --- | --- | --- |
| 7 | A photo without a found subject keeps its value | It used to fall to almost zero |
| 7 | The box at the edge is moved, not cut | Frames could not be compared |
| 7 | The border is repeated before blurring | A false edge around the photo |
| 7 | Missing ISO or aperture isn't invented | Unknown was treated as known |
| 8 | `focusRatio` was added | Contrast and exposure disturbed the ranking |
| 8 | A factor for the number of strong pixels was removed | It never had any effect |

## Try it

1. Calculate the ratio for fine 0.20 and coarse 0.13. (0.35)
2. The burst's best has 0.50. Which label does the frame get? (Share 0.70: Good.)
3. All frames in a burst have ratios between 0.10 and 0.12. Which labels do you see, and what do they *not* tell you?

**Tests:** [SharpnessMetricsTests](https://github.com/rsyncOSX/PhotoAnalysisKit/blob/88c7fa67348607063d47d588b922b056195dc542/Tests/PhotoAnalysisKitTests/SharpnessMetricsTests.swift) checks the formulas. [SharpnessInvarianceTests](https://github.com/rsyncOSX/PhotoAnalysisKit/blob/88c7fa67348607063d47d588b922b056195dc542/Tests/PhotoAnalysisKitTests/SharpnessInvarianceTests.swift) checks that contrast and exposure don't change the ratio, and that more blur always lowers it. [SharpnessScoringTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/SharpnessScoringTests.swift) checks the app's part.

---

← Previous: [Focus Mask and Sharpness]({{< relref "/docs/analysis/focusmask.md" >}}) · Next: [Detailed Focus Mask Computation]({{< relref "/docs/analysis/detailsfocusmask.md" >}}) →
