+++
weight = 50
author = "Thomas Evensen"
title = "Full Review Execution"
linkTitle = "Full Review Execution"
date = "2026-11-24"
lastmod = "2026-12-30"
description = "A source-level trace from the Full preset through installed model URLs, prompts, local inference, and saved evidence."
tags = ["ai", "review", "photoaikit", "qwen", "sam3", "clip"]
categories = ["technical details"]
mermaid = true
reviewed_commit = "de69823f0732a976e574f6198c9cd54f6dad11fb"
reviewed_version = "3.5.6"
reviewed_build = 499
reviewed_on = "2026-12-30"
review_scope = "Read in full against the source at 3.5.6 build 499 and rewritten as a learning chapter. Earlier reviews are in the review record."
+++

**You will learn** what happens from the click on **Run Full Review** to a saved report, and how several models work together without inventing anything.

**Read these files in order:** [CombinedReviewFeature.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Intelligence/CombinedReview/CombinedReviewFeature.swift), [CombinedReviewExecution.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Intelligence/CombinedReview/Execution/CombinedReviewExecution.swift), [CombinedReviewResponse.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Intelligence/CombinedReview/CombinedReviewResponse.swift), [CombinedReviewLiveBackend.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Intelligence/Composition/CombinedReviewLiveBackend.swift), [ReviewArtifactStore.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Intelligence/CombinedReview/Storage/ReviewArtifactStore.swift).

## The idea: one question at a time

You could ask a model "Is this a good photo?" and get a nice paragraph. But you couldn't check it. A Full Review asks *small* questions, where each answer can be checked and leads to the next:

```mermaid
flowchart LR
    A["Overview<br/>Qwen: what is here?"] --> B["Outline<br/>SAM 3: where is it?"]
    B --> C["Measure<br/>detail inside it"]
    B --> D["Crops<br/>Qwen: what do you see?"]
    C --> E["Report<br/>Qwen: which observation counts?"]
    D --> E
```

We follow one photo, `DSC0419.ARW`, with the criteria *judge how clearly the bird stands out*.

## 1. Before anything runs

`CombinedReviewFeature.analyze` checks and freezes:

1. One to eight photos? Is there a text, not longer than 512 bytes? Enough memory?
2. Take the [lease]({{< relref "/docs/ai/airuntime.md" >}}#shared-inference-the-lease-and-the-generation-gate).
3. Build the backend from the models installed *now*, and check Qwen's fingerprint.
4. Write a **snapshot**: files with fingerprints, models, text, depth, versions.
5. Save the first **manifest**, the list of work, and begin.

The snapshot never changes. Everything later belongs to it by its ID. The manifest is saved *before* the first model is started, so that a crash leaves a trace.

## 2. Overview: what is here?

The photo is loaded at up to 2,048 px, and Qwen gets it with a fixed instruction: answer in JSON with observations, what you are unsure of, and up to three objects.

```json
{
  "observations": ["A small bird sits on a branch"],
  "uncertainty": null,
  "concepts": [{"query": "bird", "displayName": "Bird", "reason": "Main subject"}]
}
```

(Shortened. The parser also checks lengths and counts.)

Note that your text is *not* in this question. If you ask about a bird, a model easily sees one. First it must tell what is there.

## 3. Outline: where is it?

The word `bird` goes to SAM 3, which returns masks. RawCull then:

- brings the mask to the photo's coordinates;
- removes doubles, when two words found the same object;
- chooses the most important subject;
- looks for a head inside it;
- plans crops, within the [depth]({{< relref "/docs/ai/aiinrawcull.md" >}}#depth).

If no mask is found, the run continues without. The limitation is written down.

## 4. Measure and inspect

Three independent things happen for each subject:

| | Who | Result |
| --- | --- | --- |
| Detail inside the mask | RawCull, no model | A number |
| How well it fits your text | CLIP | A number |
| What the crop shows | Qwen | Text on composition, exposure, visibility, detail |

Here your text is used for the first time, by CLIP.

With the crop follows an ID, such as `region-1`, and Qwen must repeat it in the answer. If it names another, the answer is refused: it might be about something else. Qwen may also answer `null`, and that is recorded as *no answer*.

## 5. The report: choose, don't write

This is the cleverest part. The final question gives Qwen your text as the goal, and a numbered list of the observations so far:

```text
o1  whole photo   A small bird sits on a branch
o2  crop, bird    exposure: lit from the left | detail: fine feathers are visible
```

The rows also say what each may be used for. An observation of the whole photo can support *composition* and *visibility*, but not exposure or detail: a bird that is 40 pixels wide on the overview tells nothing about feathers.

Qwen is asked to **choose one row for each criterion**, not to write:

```json
{"composition": null, "exposure": "o2", "visibility": "o1", "detail": "o2"}
```

RawCull then copies the text of the chosen rows. So the report can't contain a sentence that nobody observed. `ReviewSynthesisGrounding` checks that each row exists, and is allowed for that criterion.

The missing one becomes a line under *Coverage & limits*. If the answer can't be used at all, the report is marked incomplete, and the observations are shown as they are.

## 6. Several photos

With two or more photos, a labelled board of up to 2,048 × 2,048 px is made from the overviews, and Qwen compares them, again by referring to existing evidence. If two are close, *Deep* and *Exhaustive* can compare pairs of crops, but only crops of the same kind of subject, from the same source and at nearly the same scale.

If the comparison fails, the reports for each photo remain.

## Talking to a model that makes mistakes

### Is there room for the question?

Qwen can hold 4,096 *tokens*, counting the photo, question and answer. How many tokens is a text? To be safe, RawCull counts one per byte:

```text
question + 196 (photo) + 768 (answer) + 256 (spare) ≤ 4,096
question ≤ 2,876 bytes
```

It is always more than the real number, so the question surely fits. If there are too many observations, the least important are left out.

### Is the answer usable?

`validatedResponse` checks the answer against the rules of that step. If it fails, RawCull asks *once more* and says what was wrong.

**Example.** Qwen liked to answer with the whole list, `"detail": "o2,o3"`. Asked again with "invalid answer", it made the same mistake. Now the instruction says *one* number, twice, with an example. A repair must name the error.

There is also a limit to how many repairs a run may use. Without it, a confused model could go on for ever.

## 7. Save each step

`perform` is the function every step goes through. It checks for cancellation, counts the budget, looks for a saved result, runs the step, and saves:

| Folder in `CombinedReview/` | Contains |
| --- | --- |
| `runs/` | The manifest: which steps, their state, what they depend on |
| `stages/` | The result of each step |
| `inputs/` | Masks, and the exact pictures if you chose to keep them |

It is under *Application Support*, not *Caches*: a review took minutes to make, and macOS must not clean it away.

**Resume** goes through the steps again. A step with a valid saved result is skipped. Valid means: the same file, model, versions and dependencies. If a mask is gone, its step is done again.

## Look for yourself

Set breakpoints here, and run one photo in *Standard* depth with **Retain exact inputs** on:

| Function | Look at |
| --- | --- |
| `CombinedReviewFeature.analyze` | The chosen preset and files |
| `CombinedReviewLiveBackend.models(for:)` | Which models are used |
| `CoreAISAM3Provider.infer` | The word and the masks |
| `CombinedReviewFeature.validatedResponse` | Question, answer, and why one was refused |
| `CombinedReviewFeature.synthesize` | The numbered list |
| `ReviewArtifactStore.saveManifest` | The state of each step |

Then open the **Review Record** and go backwards: from a sentence in the report, to the observation, to the crop.

Without models installed you can use `CombinedReviewFeatureTests`. There `ReviewFakeBackend` answers as you decide, also with errors.

For Qwen alone, the environment variable `RAWCULL_AI_CAPTURE_DIR` saves each picture and answer in a folder. It must be readable by you only, since it contains your photos.

## Rules to keep

- Ask what is there before you ask about what you hope for.
- Let the model choose among evidence; don't let it write new.
- Check each answer. Repair with a precise message, and with a limit.
- An error in one step must not destroy the steps before.
- Freeze the inputs, and compare them before you reuse a result.

## Try it

Give `ReviewFakeBackend` a report that refers to `o9`, which doesn't exist. Follow the answer through `validatedResponse`. What does the user see in the end?

**Tests:** [CombinedReviewFeatureTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/CombinedReviewFeatureTests.swift), [CombinedReviewSelectionRepairTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/CombinedReviewSelectionRepairTests.swift), [ReviewMaskRegistrationTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/ReviewMaskRegistrationTests.swift), [ReviewPersistenceTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/ReviewPersistenceTests.swift).

---

← Previous: [Eye State]({{< relref "/docs/ai/eye-state.md" >}}) · Next: [AI Assessment]({{< relref "/docs/ai/aiassessment.md" >}}) →
