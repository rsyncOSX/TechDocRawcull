+++
aliases = ["/docs/focusmask/"]
weight = 30
author = "Thomas Evensen"
title = "Focus Mask and Sharpness"
date = "2026-08-21"
lastmod = "2026-12-30"
tags = ["sharpness", "focus", "vision", "metal"]
categories = ["technical details"]
mermaid = true
reviewed_commit = "de69823f0732a976e574f6198c9cd54f6dad11fb"
reviewed_version = "3.5.6"
reviewed_build = 499
reviewed_on = "2026-12-30"
review_scope = "Read in full against the source at 3.5.6 build 499 and rewritten as a learning chapter. Earlier reviews are in the review record."
+++

**You will learn** the difference between the four focus measurements, how a scoring run goes from a click to a saved number, and when a saved number is no longer valid.

**Read these files in order:** [CatalogController+Sharpness.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Model/ViewModels/CatalogController+Sharpness.swift), [SharpnessScoringModel.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Model/ViewModels/FocusandSharpness/SharpnessScoringModel.swift), [RawCullPhotoAnalysisAdapter.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Model/ViewModels/FocusandSharpness/RawCullPhotoAnalysisAdapter.swift), [PhotoAnalyzer.swift](https://github.com/rsyncOSX/PhotoAnalysisKit/blob/88c7fa67348607063d47d588b922b056195dc542/Sources/PhotoAnalysisKit/PhotoAnalyzer.swift).

## Four things that are not the same

| Name | Answers | Looks like |
| --- | --- | --- |
| **Focus point** | Where did the camera *try* to focus? | A marker |
| **Sharpness score** | How much fine detail is there? | A number, a label |
| **Focus mask** | *Where* is there fine detail? | Red overlay |
| **Focus landing** | Did the focus point hit the animal? | A line of text, after a soft-frame check |

**Example.** The focus point is on the bird's eye. The bird moved, so it is blurred, and the reeds behind it are sharp.

- The marker is on the eye. The camera did as told.
- The score is low, because it is measured around the focus point.
- The mask is red on the reeds, if they are in the area it searches.
- Focus landing says "On subject, but soft".

None is wrong. If you use one in place of another, you draw the wrong conclusion.

## Who does what?

```mermaid
flowchart TD
    A["Score Sharpness"] --> B["CatalogController: which photos?"]
    B --> C["SharpnessScoringModel: one run, progress, cancel"]
    C --> D["Adapter: decode the photo"]
    D --> E["PhotoAnalysisKit: measure"]
    E --> C
    C --> F["CullingModel: save"]
```

- **RawCull** knows about folders, files, settings, saving and bursts.
- **PhotoAnalysisKit** knows about pixels. It gets an image, ISO, aperture and focus point, and returns numbers. It never sees a filename.

That division means that the formulas can be tested with an artificial image, without a folder or an app.

## One run, step by step

**1. Which photos?** Selected ones first. Otherwise those with the active star filter. Otherwise all shown.

**2. Which settings?** Photo type (automatic, birds, portrait, landscape, action), quality, source and image size are combined into one configuration. It is copied when the run starts, so changing a slider during a run doesn't mix two methods.

**3. Calibration.** The mask's cutoff is adjusted to this folder. More about this below. It does *not* change the scores.

**4. Measure.** 6, 4 or 3 photos at a time, by quality; 2 when RAW is developed. The default is a 1024 px embedded preview.

**5. Publish.** All results are collected and shown together, and only if this is still the current run.

**6. Save.** The scores go to `savedfiles.json` with the ratings.

If you press the button twice, the second waits for the first when everything is the same. With changed settings, the first run is cancelled. Cancelling throws away the partial results: half a folder measured with one method and half with another could not be compared.

## Why 1024 pixels?

Smaller is faster, and does it matter? It was tested on 336 bursts with 2,123 photos. The best frame of each burst was found at 512, 1024 and 2048 px:

| Size | Time for all | Same winner as at 2048 px |
| --- | ---: | ---: |
| 512 px | 88 s | 49 % |
| 1024 px | 109 s | 97 % |
| 2048 px | 155 s | (reference) |

At 512 px half of the winners changed, to save 21 seconds. That is why 1024 is now the *lowest* size. Note what the test does not show: 2048 px isn't proven to be right, only more detailed. (The percentages are for the clear winners only.)

## When is a saved score valid?

A score belongs to a file *and a method*. `SharpnessScoringSignature` describes the method:

| Part | Example of a change |
| --- | --- |
| The package's version of the algorithm | A formula was improved |
| Settings that change the number | You choose Portrait instead of Birds |
| Source and image size | RAW instead of preview |
| The app's input version | Focus points are now rotated |

The file's size and date must match too. If anything differs, the photo counts as not scored.

Settings that change only the *mask* are not part of it. Otherwise every move of the mask slider would throw away all scores.

## From number to label

The number RawCull uses is the **focus ratio**, between 0 and 1. It is only compared within a burst:

```text
share = this frame's ratio / the burst's highest ratio
```

| Share | Label |
| --- | --- |
| 0.85 or more | Sharp |
| 0.65 or more | Good |
| 0.35 or more | Check |
| Below | Soft |

**Example.** In our kingfisher burst 0418 has 0.45, 0419 has 0.60 and 0420 has 0.30. The shares are 0.75, 1.00 and 0.50, so the labels are Good, Sharp and Check.

**The weakness is built in.** The best frame always has share 1.00 and is called Sharp, also when all three are blurred. The [soft-frame check]({{< relref "/docs/bursts/checks.md" >}}#check-a-burst-for-soft-frames) was made for that. It measures the animal's head on a *fixed* scale and can say that every frame is soft.

## Calibration belongs to the mask

A fixed cutoff decides what the mask paints red. A folder of birds against a clear sky has other values than one of a forest. Before scoring, RawCull measures detail in previews of 1616 px, and sets the cutoff where 90 % of the values lie below. At least five photos must succeed.

Calibration sees the *folder*, the score sees *one photo*. If calibration changed the scores, a photo would get another score because you added others beside it.

## Rules to keep

- Never show a score as a percentage of quality.
- Never compare scores between bursts.
- Anything that changes a number belongs in the signature. Anything that doesn't must stay out.
- PhotoAnalysisKit gets images, never files.
- No measurement rejects a photo. You do.

## Try it

Score a folder. Change only the mask's threshold: the scores stay. Change photo type from Automatic to Portrait: they become outdated. Find the lines in `SharpnessAnalysisDescriptor` that make the difference.

**Tests:** [SharpnessScoringTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/SharpnessScoringTests.swift), [PhotoAnalysisKitIntegrationTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/PhotoAnalysisKitIntegrationTests.swift), and in the package [SharpnessAnalysisDescriptorTests](https://github.com/rsyncOSX/PhotoAnalysisKit/blob/88c7fa67348607063d47d588b922b056195dc542/Tests/PhotoAnalysisKitTests/SharpnessAnalysisDescriptorTests.swift) and [PhotoAnalysisBatchTests](https://github.com/rsyncOSX/PhotoAnalysisKit/blob/88c7fa67348607063d47d588b922b056195dc542/Tests/PhotoAnalysisKitTests/PhotoAnalysisBatchTests.swift).

---

← Previous: [Sony, Nikon, and DNG Metadata Parsers]({{< relref "/docs/analysis/sonymakernoteparser.md" >}}) · Next: [Detailed Sharpness Scoring]({{< relref "/docs/analysis/detailsharpnessscoring.md" >}}) →
