+++
weight = 30
description = "Checks that run over one burst or many: soft frames and AI comments."
author = "Thomas Evensen"
title = "Burst Checks and Soft Frames"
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

**You will learn** how the two optional checks run over many bursts, how they can be stopped and continued, and what they may change.

**Read these files in order:** [BurstChecks.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Intelligence/SoftFrameCheck/BurstChecks.swift), [SoftFrameCheck.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Intelligence/SoftFrameCheck/SoftFrameCheck.swift), [BurstBatchAssessment.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Model/ViewModels/BurstBatchAssessment.swift), [BurstFrameMarks.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Views/ComparisonGridView/BurstFrameMarks.swift).

## Burst checks

The burst list has a panel with three rows:

| Row | Uses | Time | Changes |
| --- | --- | --- | --- |
| **Sharpness ranking** | The quick measurement | Already done | The suggestion |
| **Soft frames** | SAM 3 | Seconds per photo | Marks, and the suggestion for checked bursts |
| **AI comments** | Qwen | Seconds per photo | Comments only |

**None of them changes a rating.** Both checks skip the bursts you have finished.

Choose **All bursts** or **Only close calls**: bursts where the ranking hesitated between two frames. That is where a second look is worth the time. The bursts with the lowest confidence come first, so if you stop halfway, the most useful half is done.

If both checks are on, soft frames go first. The AI then gets the two best frames of the *new* ranking.

`BurstChecks` is a plain value with all the rules: what the button is called, which label a row has, whether it can start. `BurstChecksPanel` only draws it. The rules can be tested for every combination without opening a window.

## Check a burst for soft frames

The quick score can't tell that a whole burst is soft, and small birds drown in the background. The soft-frame check measures on the animal itself. [Subject outline, head and focus landing]({{< relref "/docs/analysis/subject-outline.md" >}}) explains the measurement.

Press **C** in a burst, or run it for many from the panel. SAM 3 must be installed. Expect about four seconds per frame on an M3 Pro.

### What you get

| Mark | Meaning |
| --- | --- |
| **Possibly soft** | The head has little fine detail. Without a clear head: below half of the burst's sharpest |
| **No subject** | The model answered, and found no animal |
| **Off subject** | The focus point landed beside every animal |

A thumbnail has room for one mark. If a frame has several, the first in this list is shown. In **Display → Highlight Marks** you can choose another; it is then shown in yellow on every frame that has it.

**V** goes to the next possibly soft frame, and starts again after the last.

Read results with care when the text says that the frame was measured *around the focus point* or *over the whole frame*. Then no outline was found.

### Rules of a check

- A burst gets marks only when **every** readable frame is measured, and there are at least two. With half of a burst measured, "the sharpest" could be wrong.
- A check started *in* a burst belongs to that burst. If you leave, it stops after the current frame. What was measured is kept.
- A check started in the *panel* continues while you work in other bursts.
- It doesn't start while scoring, grouping or another AI job runs.

### Where the focus point landed

The same model output tells whether the camera's focus point was on an animal. The text beside the photo is for example *Focus landed off the subject* or *On subject, but soft*. This explains a soft frame. It never changes the ranking.

## Ranking a checked burst

When all frames of a burst are checked, the outline measurement replaces the quick one in the [ranking formula]({{< relref "/docs/bursts/grouping.md" >}}#ranking-formula). The formula itself is the same.

```mermaid
flowchart LR
    A["A result changes"] --> B["applySoftFrameResults"]
    B --> C{"All frames measured?"}
    C -->|yes| D["Rank by outline"]
    C -->|no| E["Standard ranking"]
```

`BurstReviewSessionModel` keeps the standard ranking *underneath*. When the check no longer applies, it comes back:

| Event | The checked burst |
| --- | --- |
| You score sharpness again | The standard ranking below is renewed; the check still decides |
| A photo changes on disk | Gets its standard ranking until it is checked again |
| Another SAM 3 model, or a new version of the method | The same |
| **Delete Cache** | The same |
| You open the folder again | The standard ranking first, then the check's results are read and used |

Only the *standard* ranking is saved with the burst analysis. If the check's ranking were saved there, and its results were later cleaned away after 30 days, the burst would have a ranking that nobody could explain.

**The suggested frame can be marked *Possibly soft*.** The ranking compares the frames, and the mark looks at the head on a fixed scale. In a burst that is soft throughout, one is still the best. Both facts are useful.

If you had applied People Ranking, it is removed when the order changes under it.

## Assess the ranked pair in each burst

**AI comments** asks the local model Qwen to look at the suggested frame and the runner-up. It judges composition, exposure and how well the subject is seen, not sharpness. [Assessing photos with Qwen]({{< relref "/docs/ai/aiassessment.md" >}}) describes the question and the answer.

**Why only two?** Qwen takes seconds per photo. With 300 bursts of eight frames there is a choice between 600 and 2,400 photos, and the last frames of a burst are seldom of interest.

The plan is made at the start: which bursts, which frames, which folder, and which generation of the analysis. Between bursts the job checks that this still holds. If you make new groups, it stops, because the plan speaks about bursts that no longer exist.

Comments are saved per folder. **A new run first deletes all earlier comments of the folder**, also when you choose only close calls. The panel says how many, and the button reads *Delete and Run Again*.

### Continue a cancelled run

A run of 300 bursts can take an hour, so it can be stopped and continued:

- **Cancel** lets the current photo finish. The bursts done so far are kept.
- **Continue** goes on with the rest. A burst that was tried and failed is not tried again.
- If the groups changed since, it can't continue. You are told why.
- The plan is in memory only. After quitting you can start a new run, not continue the old.

Soft frames continue in a simpler way: what is measured is on disk, so a new run just skips it.

## Three opinions on the best frame

After all checks a burst may have three favourites:

| Mark | Comes from | Compares |
| --- | --- | --- |
| **Suggested** | The ranking formula | All frames |
| **Sharpest** | The highest measurement | All frames |
| **AI top** | Qwen's average, 1–5 | Usually only two |

RawCull shows them side by side, and **does not combine them**. An average of "sharpness 0.8" and "composition 4 of 5" would be a number without meaning, and hide the interesting part: that they disagree.

They share one rule:

```swift
static func leader<ID>(_ values: [(id: ID, value: Double)]) -> ID? {
    guard values.count > 1, let best = values.max(by: { $0.value < $1.value }),
          values.count(where: { $0.value == best.value }) == 1 else { return nil }
    return best.id
}
```

One candidate is not a winner, and a tie has none.

**Example.** Qwen gives 0419 the score 4.0 and 0418 the score 4.0. There is no *AI top*, and no star that only depends on which was asked first.

A bar appears when AI and the measurements point at different frames. Click a name to see that frame. It changes nothing.

**View AI Comments** in the burst's **Checks** menu opens the comments, if they still fit. Path, size and date of *every* frame must be the same. A comment on a photo that has been replaced would be misleading.

## Sharing the machine

SAM 3 and Qwen both need much memory, so only one large AI job runs at a time. They share a [lease]({{< relref "/docs/ai/airuntime.md" >}}#shared-inference-the-lease-and-the-generation-gate): the job that holds it works, and the others are disabled with an explanation.

## Rules to keep

- A check may mark and suggest. It never rates, hides or rejects.
- Compare within a burst only when every frame is measured in the same way.
- Keep what is measured when somebody cancels.
- Keep opinions apart; show when they differ.
- Save what can be explained later.

## Try it

A burst has four frames, and one can't be read. Does it get marks when the other three are measured? (Yes: every *readable* frame, and at least two.) Find the test that shows it.

**Tests:** [BurstChecksTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/BurstChecksTests.swift), [SoftFrameCheckTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/SoftFrameCheckTests.swift), [BurstBatchAssessmentTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/BurstBatchAssessmentTests.swift), [BurstFrameMarksTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/BurstFrameMarksTests.swift).

---

← Previous: [Reviewing Bursts]({{< relref "/docs/bursts/review.md" >}}) · Next: [Close Up]({{< relref "/docs/bursts/closeups.md" >}}) →
