+++
title = "Subject Outline, Head and Focus Landing"
linkTitle = "Outline and Head"
weight = 60
reviewed_commit = "d899e03620a101804e97788cdf5141a64b5f1d4d"
reviewed_version = "3.5.5"
reviewed_build = 495
reviewed_on = "2026-12-23"
+++

**You will learn** why RawCull has a second sharpness measurement for animals, what it measures, and
how the soft-frame check uses it. It needs the SAM 3 model.

**Read these files in order:**
[SubjectOutlineDetail.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Model/ViewModels/FocusandSharpness/SubjectOutlineDetail.swift),
[SubjectHeadDetail.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Model/ViewModels/FocusandSharpness/SubjectHeadDetail.swift),
[SubjectOutlineMeasurement.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Model/ViewModels/FocusandSharpness/SubjectOutlineMeasurement.swift),
[FocusLanding.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Model/ViewModels/FocusandSharpness/FocusLanding.swift).

## Why a second measurement

The [standard score]({{< relref "/docs/analysis/detailsharpnessscoring.md" >}}) measures around the
focus point in a reduced preview. For a small or distant animal that area is mostly background, and
slight blur disappears in the reduction. The outline measurement works on the full-size preview and
counts only pixels on the animal.

## One frame

```mermaid
flowchart TD
    P["Full-size embedded preview"] --> S["2048 px copy"]
    S --> M["SAM 3: animals and head"]
    M --> O["Detail inside the outline"]
    M --> H["Detail inside the head"]
    M --> F["Where the focus point landed"]
    O --> R["SubjectOutlineMeasurement"]
    H --> R
    F --> R
```

1. `fullSizePreview(for:)` reads the upright preview; `outlineImage(from:)` reduces it for the model.
2. The finder returns every clear bird, or else every clear animal (score 0.5 or higher), and the
   clearest head.
3. `score(_:inside:)` measures the finest detail inside the best outline, multiplied by the fourth
   root of the area so that an animal coming closer does not look softer.
4. `SubjectHeadDetail.score` measures the head on a **fixed** scale, with less blur.
5. `FocusLanding` compares the AF point with the masks.

| `region` | Where the outline score was measured |
| --- | --- |
| `outline` | Inside the animal |
| `focusPoint` | No usable outline: a box around the AF point |
| `wholeFrame` | No outline and no AF point: most of the frame |

## Two scales, two uses

| Value | Comparable | Used for |
| --- | --- | --- |
| Outline score | Within one burst only | Ranking a checked burst, and the share of the burst's sharpest |
| Head score | Across bursts, limit `0.042` | The *possibly soft* label, even when the whole burst is soft |

The head limit comes from 106 tagged photos from two cameras, so treat it as calibrated on a small set.

## Failures are not "no subject"

`subjectIsMissing` is set only when the model **answered** and found neither animal nor head. A model
error gives a fallback measurement and says nothing about the subject. Three failures in a row before
any success stop the run, because then the model is the problem.

## Versions

Each measurement has a `version`. The saved record combines the outline, head and focus-landing
versions, so changing one makes old records stale. Bump the version when numbers change.

---

← Previous: [Detailed Focus Mask Computation]({{< relref "/docs/analysis/detailsfocusmask.md" >}}) · Next: [Similarity, Grouping and Ranking]({{< relref "/docs/bursts/grouping.md" >}}) →
