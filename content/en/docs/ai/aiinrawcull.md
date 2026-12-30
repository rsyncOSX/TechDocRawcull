+++
weight = 10
author = "Thomas Evensen"
title = "AI Models in RawCull"
linkTitle = "AI Models in RawCull"
date = "2026-09-20"
lastmod = "2026-12-30"
description = "Review presets, model requirements, findings, saved evidence, decision controls and CLIP indexing in RawCull."
tags = ["ai", "clip", "sam3", "qwen", "review", "architecture", "core-ai"]
categories = ["technical details"]
mermaid = true
reviewed_commit = "de69823f0732a976e574f6198c9cd54f6dad11fb"
reviewed_version = "3.5.6"
reviewed_build = 499
reviewed_on = "2026-12-30"
review_scope = "Read in full against the source at 3.5.6 build 499 and rewritten as a learning chapter. Earlier reviews are in the review record."
+++

**You will learn** what each model does in RawCull, how the three review types use them, and how to read a result without trusting it too much.

**Read these files in order:** [ReviewRunContract.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Intelligence/CombinedReview/Execution/ReviewRunContract.swift), [CombinedReviewFeature.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Intelligence/CombinedReview/CombinedReviewFeature.swift), [RawCullSimilarityFeature.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Intelligence/Similarity/RawCullSimilarityFeature.swift), [RawCullAIModelDownloadCatalog.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Intelligence/ModelManagement/RawCullAIModelDownloadCatalog.swift).

## Where the models are used

| Feature | Vision | CLIP | SAM 3 | Qwen |
| --- | :---: | :---: | :---: | :---: |
| Burst groups | ● | or ● | | |
| Search by text | | ● | | |
| Soft-frame check | | | ● | |
| AI comments on bursts | | | | ● |
| Eye state | ● | | | optional |
| AI Review: Focus check | | optional | ● | |
| AI Review: Describe | | | | ● |
| AI Review: Full | | optional | optional | ● |

## Choose a review

Open **AI Review** (⌘4), choose **Selected** or **Tagged** photos, one to eight, and a type:

| Type | What it does | Use it when |
| --- | --- | --- |
| **Focus check** | SAM 3 finds the subject, and detail is measured inside it | You want to know if the subject is sharp |
| **Describe** | Qwen looks once at the whole photo | You want a quick impression |
| **Full** | All the steps, with crops, a report, and a comparison of several photos | You must choose between a few good ones |

Choosing a type starts nothing. Only the button does. *Describe* and *Full* need 16 GB of memory; *Focus check* runs on every Mac and is therefore the first choice.

You also write what you look for, up to 512 bytes. For example: *judge how clearly the bird stands out*.

### A preset is data

How does the code know what to do for each type? Not with `if` in twenty places:

```swift
var stages: Set<ReviewStage> {
    switch self {
    case .focusCheck: [.source, .segmentation, .identity, .measurement, .clip]
    case .describe: [.source, .overview]
    case .full: Set(ReviewStage.allCases)
    }
}
```

Everything else is derived from this list. `requiredModels` says what must be there to start. `usedModels` follows from the stages. So *Focus check* never touches the Qwen files, and a missing CLIP makes a run weaker, not impossible.

### Depth

For *Full* you also choose how many crops may be inspected:

| Depth | Crops per photo | Crops in all | Pairs compared |
| --- | ---: | ---: | ---: |
| Standard | 3 | 16 | 0 |
| Deep | 8 | 32 | 2 |
| Exhaustive | 16 | 64 | 4 |

These are upper limits. **Example:** eight photos in *Standard* could want 24 crops, but only 16 are allowed. The slots are dealt out one by one around the photos, so everyone gets two, not the first five three each.

## Read a result

Select a finding, and the photo shows the region it is about.

| Layer | Shows |
| --- | --- |
| Regions | Where the findings come from |
| Subject mask | SAM 3's outline |
| Focus point | Where the camera focused |
| Focus mask | What measures as sharp, made now for display |
| Magnifier | One photo pixel on one screen pixel |

Read **Coverage & limits** before you believe the report. It tells what the run could *not* find out:

- The mask touches the edge of the photo, so the subject may be cut off.
- A crop was skipped, because the limit was reached.
- The report failed. The single observations below are still valid.

### Three traps

1. **A high CLIP value doesn't mean sharp.** It says that the photo matches your text.
2. **The detail number has no fixed limit** between sharp and soft. Compare photos of the same kind.
3. **Fluent text can be wrong.** In a test with puffins, all 16 answers had the correct form. Yet in some the birds were swapped, and one count was wrong.

### Follow a finding to its pixels

Every finding knows which photo, region and source it came from. **Inspect exact crop** opens the very picture the model saw, if it was kept. This matters for small subjects: what you see on screen and what the model got can be different areas.

## Apply a decision

Reading a result changes nothing. These do:

| Button or key | Result |
| --- | --- |
| **Tag** / **Untag** | Two stars / removed. A photo with three or more stars is protected |
| **Mark Reviewed** | The burst that contains the photo |
| **X** | Rejected |
| **P** or **0** | Keeper |
| **1**, **2** | Two stars |
| **3**, **T** | Three stars |
| **4**, **5** | Four, five stars |

First the app checks that the photo is in the open folder and still the same file. A review may be from last week, and a rating must not hit another photo with the same name.

## The outline in other screens

After *Focus check* or *Full*, the subject's outline can be shown elsewhere with **S**. `ReviewSubjectMasks` finds the mask for a photo, and checks that the file is unchanged. *Describe* makes no masks.

## Saved runs and repeatability

A run is saved as it goes. At the start everything it depends on is frozen: the files with their fingerprints, the models, your text, the depth. If you quit halfway, **Resume** continues with these.

A finished step is used again only when *all* of its inputs are the same. If the photo was edited, or a model replaced, the old report can still be read, but not continued. Mixing old and new evidence would give a report about a photo that never existed.

## How CLIP works in RawCull

### Text and photos in the same space

CLIP was trained on millions of photos with captions. It has two halves: one turns a photo into a list of numbers, the other a text. They are trained so that a photo and a fitting caption get lists that point the **same way**.

**A small example with two numbers** instead of hundreds:

| | Numbers | Compared with "a bird" (0.8, 0.6) |
| --- | --- | --- |
| Photo of a kingfisher | (0.6, 0.8) | 0.6 × 0.8 + 0.8 × 0.6 = **0.96** |
| Photo of a car | (1.0, 0.0) | 1.0 × 0.8 + 0.0 × 0.6 = **0.80** |

The kingfisher fits better. The calculation is a multiplication and a sum, so thousands of photos take no time. The expensive part, making the numbers, is done once per photo and saved.

The result goes from −1 to 1. It is **not a percentage**. 0.28 may be an excellent match in one search and a poor one in another.

RawCull uses this in three ways:

| Compares | For |
| --- | --- |
| Photo with photo | [Burst groups]({{< relref "/docs/bursts/grouping.md" >}}) |
| Text with photo | [Semantic search]({{< relref "/docs/ai/semantic-search.md" >}}) |
| Your criteria with a photo or crop | AI Review |

### Numbers belong to their model

Lists from two models can't be compared, even when they have the same length. It would be like comparing house numbers from two streets. So each list is saved with a **descriptor**: the model's fingerprint, how the photo was prepared, and the version of everything that affects it. Lists with different descriptors are never compared.

### When a list is broken

Now and then a model gives numbers that aren't valid. `RawCullRecoveringCLIPArtifactProvider` then:

1. rejects the list;
2. tries once more with the same model;
3. loads the model fresh, checks that it is exactly the same, and tries a last time.

If that fails, the photo has no list. It does not get one from Vision instead, because the set must be of one kind.

## Model inventory

| Model | Download | Installed | Licence |
| --- | ---: | ---: | --- |
| Apple Vision | None | | |
| DataComp CLIP (ViT-B/32, 256 px) | 283 MB | 308 MB | |
| Meta SAM 3 | 1.54 GB | 1.67 GB | Must be accepted first |
| Qwen3-VL-2B-Instruct | 3.75 GB | 5.40 GB | |

`RawCullAIModelDownloadCatalog` is the list the app uses. After a download each file is compared with a known SHA-256 value. If one differs, the pack is removed. The app therefore accepts exactly the packs it was built for. [Building the model packs]({{< relref "/docs/ai/rawcullai.md" >}}) shows how they are made.

OpenAI's CLIP is in the code, but switched off with `includeOpenAICLIP`.

## The folders in `RawCull/Intelligence`

| Folder | Contains |
| --- | --- |
| `Composition` | Puts everything together at start |
| `Contracts` | Names and states of the models |
| `ModelManagement` | Download, licence, check, activate |
| `CombinedReview` | AI Review: steps, evidence, images, storage |
| `Qwen` | Runs Qwen, and the burst assessment |
| `Similarity` | Embeddings and burst groups |
| `SemanticSearch` | Search by text |
| `SoftFrameCheck` | Soft frames, and the rules for the burst checks |
| `EyeState` | Open or closed eyes |
| `SubjectMasks` | Measuring inside an outline and drawing it |
| `BurstAnalysis` | The steps from folder to ranked bursts |
| `Persistence` | What is saved on disk |
| `Presentation` | Turns results into sentences |
| `ObjectAnalysis` | Two helpers from an earlier feature |

They are sorted by *responsibility*, not by model. `Qwen` is used by three features, and `CombinedReview` uses three models.

## Rules to keep

- Never compare values from different models.
- A missing optional model gives a weaker result and a message.
- A result must be possible to trace to its photo, region and model.
- Reading a result must not change a rating.

## Try it

Calculate the similarity between the kingfisher (0.6, 0.8) and the car (1.0, 0.0) as in the table. (0.60: they are less alike than the bird and its caption.)

**Tests:** [ReviewRunContractTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/ReviewRunContractTests.swift), [CombinedReviewFeatureTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/CombinedReviewFeatureTests.swift), [ReviewDecisionActionsTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/ReviewDecisionActionsTests.swift), [RawCullSimilarityFeatureTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/RawCullSimilarityFeatureTests.swift).

---

← Previous: [Close Up]({{< relref "/docs/bursts/closeups.md" >}}) · Next: [The RawCull AI Runtime]({{< relref "/docs/ai/airuntime.md" >}}) →
