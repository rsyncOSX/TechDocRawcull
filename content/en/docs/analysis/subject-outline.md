+++
title = "Subject Outline, Head and Focus Landing"
linkTitle = "Outline and Head"
weight = 60
reviewed_commit = "de69823f0732a976e574f6198c9cd54f6dad11fb"
reviewed_version = "3.5.6"
reviewed_build = 499
reviewed_on = "2026-12-30"
review_scope = "Read in full against the source at 3.5.6 build 499 and rewritten as a learning chapter. Earlier reviews are in the review record."
+++

**You will learn** why RawCull has a second sharpness measurement for animals, what it measures, and how it can say that a whole burst is soft. It needs the SAM 3 model.

**Read these files in order:** [SubjectOutlineDetail.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Model/ViewModels/FocusandSharpness/SubjectOutlineDetail.swift), [SubjectHeadDetail.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Model/ViewModels/FocusandSharpness/SubjectHeadDetail.swift), [SubjectOutlineMeasurement.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Model/ViewModels/FocusandSharpness/SubjectOutlineMeasurement.swift), [FocusLanding.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Model/ViewModels/FocusandSharpness/FocusLanding.swift).

## Why measure again?

The [standard score]({{< relref "/docs/analysis/detailsharpnessscoring.md" >}}) measures in a box around the focus point, in a reduced image.

**Example.** The kingfisher is 600 pixels wide in a photo of 9984 pixels: 6 % of the width. The box is 15 % wide. Most of it is reeds. At 1024 px the bird is 62 pixels wide, and a blur of 3 pixels in the photo is a third of a pixel. It can't be seen.

The outline measurement does two things differently: it uses the **full-size** preview, and counts **only pixels on the animal**.

It costs seconds per photo instead of a fraction. So it runs only when you ask for it, and mostly for bursts.

## One photo, step by step

```mermaid
flowchart TD
    P["Full-size preview"] --> S["Copy of 2048 px"]
    S --> M["SAM 3 finds animals and a head"]
    M --> O["Detail inside the outline"]
    M --> H["Detail inside the head"]
    M --> F["Is the focus point on the animal?"]
    P --> O
    P --> H
```

1. Read the preview, and make a 2048 px copy for the model.
2. Ask SAM 3 for "bird", or else "animal", and for "head". Answers below 0.5 don't count.
3. Measure in the *full-size* image, inside the outline.
4. Measure the head.
5. Compare the focus point with the outlines.

The model says **where**. Ordinary arithmetic says **how sharp**. An AI model that gave a sharpness number directly would be hard to test or explain.

### Inside the outline

```text
detail = value at 99.5 % of the edge strength, after a blur of 2 px
score  = detail × (number of pixels)^(1/4)
```

The rim of the outline is left out. The blur would otherwise mix in the background.

**Why the fourth root?** When the bird comes closer, each feather covers more pixels, so detail *per pixel* falls although the photo is just as sharp.

**Example.** Two equally sharp frames:

| | Pixels | Detail | × ⁴√pixels | Score |
| --- | ---: | ---: | ---: | ---: |
| Far | 160,000 | 0.050 | 20 | 1.00 |
| Near | 810,000 | 0.033 | 30 | 1.00 |

Without the factor, the near frame would seem a third softer.

The image is read in strips of 512 rows, and values are counted in a histogram. A 60-megapixel photo as decimal numbers would need 240 MB for each copy.

### The head

The head has an eye, a bill and fine feathers in nearly every pose. It is measured with only 1 px of blur, and *without* the area factor. That gives a **fixed scale**, which works across bursts:

```text
head score < 0.042  →  possibly soft
```

## Two scales, two uses

| | Outline | Head |
| --- | --- | --- |
| Compare | Only within a burst | Across bursts |
| Used for | Ranking a checked burst | The label *Possibly soft* |
| Can say "all are soft" | No | **Yes** |

`OutlineSharpnessLabel` decides in this order:

1. The model found no animal and no head → **No subject**.
2. There is a head score → below 0.042 is **Possibly soft**.
3. No head score → below half of the burst's best is **Possibly soft**.
4. Otherwise → **Sharp** from 75 % of the burst's best, else **Good**.

**Example.** Outline scores 0.90, 1.20 and 0.50. Head scores 0.050, 0.061 and 0.030.

| Frame | Share | Head | Label |
| --- | ---: | ---: | --- |
| 0418 | 75 % | 0.050 | Sharp |
| 0419 | 100 % | 0.061 | Sharp |
| 0420 | 42 % | 0.030 | Possibly soft |

If all three heads were below 0.042, all three would be *Possibly soft*, also the one that ranks first. The labels are hints. Nothing is rejected.

## When there is no outline

| Situation | What is measured |
| --- | --- |
| No outline, but a focus point | A box of 15 % around the point |
| No focus point either | The frame, without the outer 4 % |
| The point is exactly in the middle | Treated as no point: Sony writes that without focus lock |
| The preview can't be read | Nothing |

This keeps such a frame comparable with the others. There is a known weakness: the whole frame has very many pixels, so the area factor can lift its score above frames measured on the animal.

## Where did the focus land?

`FocusLanding` draws a small circle around the focus point (1.5 % of the longer side) and looks at how much of it is on an animal:

| Share on the animal | Result |
| --- | --- |
| 75 % or more | Focus on subject; "On subject, but soft" if the photo is soft |
| Something in between | At the subject's edge, unclear |
| 0 % | Focus landed off the subject |
| No point | No focus point recorded |

*All* animals count, so focus on any bird of a flock is on the subject. The result explains a soft photo: did the camera miss, or did it hit and the bird moved? It never changes the ranking.

## "I don't know" is not "nothing there"

`subjectIsMissing` is set only when the model **answered** and found nothing. If the model *failed*, nothing is known. Then the fallback is measured, and the photo is not called *No subject*.

If the first three photos fail in a row, the run stops. The fault is then most likely the model, and 200 fallback results would be 200 wrong answers.

## Versions

Outline, head and focus landing each have a `version`, which is stored with the result. Raise it when a change alters the numbers, and old results are ignored.

[How good is it?]({{< relref "/docs/analysis/detailsharpnessscoring.md" >}}#what-was-measured) shows what was tested. [Burst checks]({{< relref "/docs/bursts/checks.md" >}}#check-a-burst-for-soft-frames) shows how the check is run.

## Try it

A burst has head scores 0.031, 0.036 and 0.029, and outline scores 0.8, 1.0 and 0.7. Which labels do the frames get here, and which would the standard score's shares give? Which answer helps you more?

**Tests:** [SubjectOutlineScoringTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/SubjectOutlineScoringTests.swift), [SubjectHeadDetailTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/SubjectHeadDetailTests.swift), [SoftFrameCheckTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/SoftFrameCheckTests.swift).

---

← Previous: [Detailed Focus Mask Computation]({{< relref "/docs/analysis/detailsfocusmask.md" >}}) · Next: [Similarity, Grouping and Ranking]({{< relref "/docs/bursts/grouping.md" >}}) →
