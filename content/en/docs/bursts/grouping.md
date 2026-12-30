+++
weight = 10
description = "How RawCull decides which frames belong together and which to suggest."
aliases = ["/docs/burstgroup/"]
author = "Thomas Evensen"
title = "Similarity, Grouping and Ranking"
date = "2026-07-15"
lastmod = "2026-12-30"
tags = ["burst", "similarity", "grouping", "vision", "sharpness"]
categories = ["technical details"]
mermaid = true

reviewed_commit = "de69823f0732a976e574f6198c9cd54f6dad11fb"
reviewed_version = "3.5.6"
reviewed_build = 499
reviewed_on = "2026-12-30"
review_scope = "Read in full against the source at 3.5.6 build 499 and rewritten as a learning chapter. Earlier reviews are in the review record."
+++

**You will learn** how a flat folder becomes bursts, how the suggested frame is found, and how sure RawCull is about it.

**Read these files in order:** [BurstWorkflowController+Grouping.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Model/ViewModels/BurstWorkflowController+Grouping.swift), [BurstAnalysisCoordinator.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Intelligence/BurstAnalysis/BurstAnalysisCoordinator.swift), [BurstGroupingEngine.swift](https://github.com/rsyncOSX/RawCullCore/blob/ea8ac2fc6611949af2b55ec433456bfe502cf886/Sources/RawCullCore/BurstGroupingEngine.swift), [BurstRankingEngine.swift](https://github.com/rsyncOSX/RawCullCore/blob/ea8ac2fc6611949af2b55ec433456bfe502cf886/Sources/RawCullCore/BurstRankingEngine.swift).

## The whole way

```mermaid
flowchart LR
    A["Photos in order of time"] --> B["Similarity: how alike are neighbours?"]
    B --> C["Grouping: where does a burst end?"]
    C --> D["Ranking: which is best?"]
    S["Sharpness"] --> D
    D --> E["Suggestion with a confidence"]
```

**Find Burst Groups** starts it. `BurstAnalysisCoordinator` runs the steps in this order:

| Step | Function | Skipped when |
| --- | --- | --- |
| Look for a saved result | `prepareCache` | |
| Measure sharpness | `prepareSharpness` | The scores are still valid |
| Compare photos | `prepareSimilarity` | Every photo has an embedding |
| Make groups | `groupBursts` | |
| Rank | `rankBursts` | |
| Show | `applyResult` | The run is outdated |
| Save | `cacheRepository.save` | Only part of the folder was analysed |

If a saved result [fits exactly]({{< relref "/docs/speed/cache.md" >}}#analysis-results-many-reasons-to-be-outdated), all the rest is skipped. Between the steps the coordinator asks `isCurrent()`: is this still the same folder and the latest run?

The two engines are in the package RawCullCore. They get numbers and return groups. They don't know about files or screens, so they can be tested in milliseconds.

## Order comes first

The photos are sorted by capture time, and by filename when the time is the same. The clock is better than the name: after `DSC09999` the camera starts again at `DSC00001`.

Order matters because the engine only compares **neighbours**. With 2,000 photos that is 1,999 comparisons, not two million.

## How alike are two photos?

A model turns each photo (512 px) into a list of numbers, an **embedding**. Similar photos get similar lists. The *distance* between two lists is one number: near 0 is almost the same.

| Model | When |
| --- | --- |
| Apple Vision | Always available, the default |
| CLIP | If you have installed and chosen it |

The distances of the two are not comparable. So every embedding is stored with a description of the model that made it, and a set never mixes them. If CLIP fails for some photos, those photos are left out. They are *not* filled in with Vision.

## Grouping rules

The engine walks through the photos once. A new group starts as soon as *one* of these is true:

| Reason | Limit |
| --- | --- |
| The picture changed | Distance 0.25 or more (the sensitivity slider) |
| Too long a pause | More than 2 seconds, or 10 when only the file's date is known |
| Another camera | |
| Another focal length | More than 3 mm |
| Another exposure | More than ½ step in time, aperture or ISO, or ⅓ in compensation |
| The comparison is missing | |

**Example.**

| Photo | Time | Distance to the one before | Result |
| --- | --- | ---: | --- |
| 0417 | 10:14:01.0 | | Group 1 |
| 0418 | 10:14:07.0 | 0.31 | 6 seconds and another picture → **group 2** |
| 0419 | 10:14:07.3 | 0.05 | Same group |
| 0420 | 10:14:07.6 | 0.08 | Same group |
| 0421 | 10:14:30.0 | 0.42 | **Group 3** |

A group with one photo becomes a *Single Image*.

The slider changes only the first limit. The embeddings are kept, so new groups take a moment, not minutes.

Because only neighbours are compared, a slow change can drift: A resembles B and B resembles C, but A no longer resembles C. In a burst that is usually right, since it follows a moving bird.

**Missing means split.** If a comparison is missing, it is safer to show two groups too many than to hide a different photo in a burst.

## Ranking formula

In each group with two or more photos, each frame gets a total:

```text
total = sharpness × 0.62 + focus point × 0.12 + subject × 0.10 + metadata × 0.16
```

| Part | Values |
| --- | --- |
| **Sharpness** | See below |
| **Focus point** | 0.70 if the camera recorded one, else 0.45 |
| **Subject** | 0.75 if Vision's name is the same as for most of the burst, 0.25 if not, 0.45–0.60 if unknown |
| **Metadata** | 0.70 if exposure, camera and lens are stable in the group, else 0.40. Plus for a tight group, wide aperture and fast shutter; minus for high ISO and slow shutter |

*Focus point* means only that there *is* one, not that it hit.

Sharpness is a mix of two:

```text
share    = score / best score in the burst
position = (share − lowest share) / (highest share − lowest share)
sharpness = 0.65 × share + 0.35 × position
```

`position` stretches the burst so that the softest gets 0 and the sharpest 1. It is left out when the shares differ by less than 0.03.

### Worked example

The scores are 0.45, 0.60 and 0.30. All three have a focus point, the same subject, f/5.6, ISO 1600, a fast shutter and tight similarity. The last three parts are therefore equal:

```text
0.70 × 0.12 + 0.75 × 0.10 + 0.95 × 0.16 = 0.311
```

| Frame | Share | Position | Sharpness | × 0.62 | Total |
| --- | ---: | ---: | ---: | ---: | ---: |
| 0418 | 0.75 | 0.50 | 0.663 | 0.411 | 0.722 |
| **0419** | 1.00 | 1.00 | 1.000 | 0.620 | **0.931** |
| 0420 | 0.50 | 0.00 | 0.325 | 0.202 | 0.513 |

`DSC0419` is suggested, 0.21 ahead of the next. With equal totals the first taken wins.

Since the parts other than sharpness are often equal within a burst, sharpness usually decides.

## Confidence and one-click safety

| Confidence | Needs | Shown as |
| --- | --- | --- |
| **High** | A lead of 0.12 or more, at least three frames, stable metadata, all distances below 0.22, real capture times | Clearly sharpest |
| **Medium** | A lead of 0.05 or more and stable metadata | Review recommended |
| **Low** | Everything else | Low confidence |

In the example the lead is 0.21, so confidence is high.

If the suggested frame is *not* the one that measured sharpest, high confidence reads *Clear lead*, and the badge says *Suggested* instead of *Sharpest*. The words should promise no more than was measured.

### A small lead can look large

**Example.** Scores 0.600, 0.585 and 0.575. The best leads by 2.5 %, which you can hardly see.

- Shares: 1.00, 0.975, 0.958. They differ by 0.042, so `position` is used.
- Positions: 1.00, 0.40, 0.00.
- Sharpness: 1.00, 0.774, 0.623.
- Lead: (1.00 − 0.774) × 0.62 = **0.14**. High confidence!

This is not only theory. In a measurement of 336 bursts, 18 of 29 results with high confidence led by less than 5 % in raw sharpness. See the [measurement guide](https://github.com/rsyncOSX/RawCull-test/blob/main/Docs/BurstMeasurements.md).

That is why the one-click actions only *give* stars. They never reject the other frames. A wrong suggestion costs you a glance, not a photo.

## When a burst is ranked again

| Event | What happens |
| --- | --- |
| You move the slider | New groups and ranking from the same embeddings |
| You score sharpness again | The same groups, ranked again; only bursts where all frames were in the run |
| A [soft-frame check]({{< relref "/docs/bursts/checks.md" >}}#ranking-a-checked-burst) finishes | That burst is ranked by the outline measurement |
| You **re-index** | Everything from the beginning. If you cancel, the old groups come back |

Your marks survive all of this. They belong to the *members* of a burst, not its number. If the slider makes another group of the same three photos later, the mark is there again.

A frame's `UUID` is new each time a folder is opened, so the saved result is translated by file path.

## Who owns what

| Type | Keeps |
| --- | --- |
| `BurstWorkflowController` | The actions: find, keep, mark, undo |
| `BurstAnalysisCoordinator` | The running analysis and its generation |
| `SimilarityScoringModel` | The embeddings |
| `SimilarityBurstGroupingModel` | The groups, the slider and the distances |
| `BurstReviewSessionModel` | Results, review states and the last undo |

## Rules to keep

- If grouping changes meaning, raise `BurstGroupingConfig.algorithmVersion`.
- If the input to the embeddings changes, raise the pipeline version.
- Never compare distances or scores from different methods.
- One-click actions need high confidence *and* scores.
- Save the standard ranking, never the one from the soft-frame check.

## Try it

1. Change 0418's score to 0.58 and calculate again. Is the confidence still high?
2. What happens to the burst if 0419 was taken at ISO 3200 and the others at ISO 1600? (One step is more than ½: the burst is split.)

**Tests:** [BurstGroupingEngineTests](https://github.com/rsyncOSX/RawCullCore/blob/ea8ac2fc6611949af2b55ec433456bfe502cf886/Tests/RawCullCoreTests/BurstGroupingEngineTests.swift), [BurstRankingEngineTests](https://github.com/rsyncOSX/RawCullCore/blob/ea8ac2fc6611949af2b55ec433456bfe502cf886/Tests/RawCullCoreTests/BurstRankingEngineTests.swift), [BurstAnalysisCoordinatorTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/BurstAnalysisCoordinatorTests.swift), [BurstRankingRefreshTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/BurstRankingRefreshTests.swift).

---

← Previous: [Subject Outline, Head and Focus Landing]({{< relref "/docs/analysis/subject-outline.md" >}}) · Next: [Reviewing Bursts]({{< relref "/docs/bursts/review.md" >}}) →
