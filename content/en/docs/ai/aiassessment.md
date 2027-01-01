+++
weight = 60
author = "Thomas Evensen"
title = "AI Assessment"
linkTitle = "AI Assessment"
date = "2026-12-18"
lastmod = "2026-12-30"
description = "How AI Assessment of bursts works, which options exist and where they are set, and how to run it from the app, an MCP client or the Python scripts."
tags = ["ai", "qwen", "sam3", "burst", "soft frames", "mcp", "python"]
categories = ["technical details"]
mermaid = true
reviewed_commit = "de69823f0732a976e574f6198c9cd54f6dad11fb"
reviewed_version = "3.5.6"
reviewed_build = 499
reviewed_on = "2026-12-30"
review_scope = "Read in full against the source at 3.5.6 build 499 and rewritten as a learning chapter. Earlier reviews are in the review record."
+++

**You will learn** what an assessment of a burst contains, and the three ways to start one: in the app, from an AI client, and from Terminal.

**Read these files in order:** [BurstBatchAssessment.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Model/ViewModels/BurstBatchAssessment.swift), [QwenPhotoAssessment.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Intelligence/Qwen/QwenPhotoAssessment.swift), [MCPAnalysisController+FollowUp.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Main/MCPAnalysisController+FollowUp.swift), [MCPAnalysisController+SoftFrames.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Main/MCPAnalysisController+SoftFrames.swift), [AssessBursts.py](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/Scripts/AssessBursts.py).

## Two kinds of evidence

| | Model | Looks at | Tells |
| --- | --- | --- | --- |
| **Soft-frame check** | SAM 3 | *Every* frame in the burst | Which may be soft, and which is sharpest |
| **Assessment** | Qwen | The *two best* frames | Composition, exposure, how well the subject is seen |

The order matters: the check ranks the burst again, so Qwen gets the right two.

SAM 3 takes about 4 seconds per photo on an M3 Pro, once; the result is saved. Qwen needs 16 GB of memory and takes a few seconds per photo.

## What Qwen is asked

For each photo it must fill in a fixed form. It gets a score from 1 to 5 and a short reason for each of three things. `QwenPhotoAssessment.validated()` checks the form:

```swift
func supported(_ score: Int?, by evidence: String?) -> Bool {
    guard let score else { return evidence == nil }
    guard let evidence else { return false }
    return (1 ... 5).contains(score) && validText(evidence, limit: 240)
}
```

In words: **no score without a reason, and no reason without a score.** An invalid answer is asked for once more, and then given up.

One rule looks odd: `eyesOpen` must be empty. The model sees the whole photo, where eyes are a few pixels. An answer would be a guess, so it isn't accepted. [Eye state]({{< relref "/docs/ai/eye-state.md" >}}) uses crops for this.

## Three ways to start

| | Soft frames | Assessment | Which bursts | Result |
| --- | --- | --- | --- | --- |
| **App**, *Burst checks* | If chosen | If chosen | All, or close calls. Not those you finished | **View Results** |
| **AI client** through MCP | Yes, can be turned off | Yes | The one it asks for | The chat |
| **`AssessBursts.py`** | Yes, can be turned off | Yes | Every one | A JSON file |

They use the same code in the app. A photo checked in one way is not measured again in another.

Only one runs at a time. While one works, the others say *Another AI task is running*.

## In the app

1. Find burst groups.
2. In **Burst checks**, turn on **Soft frames**, **AI comments** or both.
3. Choose **All bursts** or **Only close calls**.
4. Press the button. It says exactly what it will do.

[Burst checks]({{< relref "/docs/bursts/checks.md" >}}) explains the rules, and how a stopped run continues.

## From an AI client

[MCP Server]({{< relref "/docs/mcp/_index.md" >}}) explains the connection. In short:

```mermaid
sequenceDiagram
    participant C as AI client
    participant A as RawCull
    C->>A: request_catalog_setup (folder)
    A-->>C: you approve, and it gets a job ID
    C->>A: get_analysis_status, until completed
    C->>A: list_bursts
    C->>A: start_photo_assessment (one burst)
    A->>A: soft frames, then Qwen
    C->>A: get_photo_assessment_result
```

A prompt that does it all:

> Use RawCull to analyze `/Users/you/Pictures/Saturday Shoot` for bursts. Then assess the low-confidence bursts one at a time. Tell me the recommended and alternate frame, what was found, and which frames may be soft.

### The arguments of `start_photo_assessment`

| Argument | Meaning |
| --- | --- |
| `requestId` | A new UUID. Use the same only to repeat the *same* question |
| `catalogId`, `sourceJobId` | From the analysis |
| `rubric` | One to three of `composition`, `exposure`, `subjectVisibility` |
| `burstId` *or* `photoIds` | A burst, or up to four photos |
| `checkSoftFrames` | `false` skips the check |

The `requestId` solves a common problem. If the connection breaks after you asked, did the question arrive? Send it again with the same ID. If RawCull has seen it, you get the first job, not a second.

### What the result contains

```json
{
  "assessedCount": 2,
  "burstFrameCount": 3,
  "photos": [
    {"photoId": "…:2", "sourceRank": 1, "burstRelativeSharpness": 1,
     "findings": {"exposure": {"score": 4, "evidence": "…"}}},
    {"photoId": "…:1", "sourceRank": 2, "burstRelativeSharpness": 0.83,
     "findings": {"exposure": {"score": 3, "evidence": "…"}}}
  ],
  "softFrameCheck": {
    "status": "checked",
    "checkedFrames": 3,
    "sharpestPhotoId": "…:2",
    "possiblySoftCount": 1,
    "possiblySoft": [{"photoId": "…:3", "burstRelativeSharpness": 0.31}]
  }
}
```

(Shortened.) How to read it:

- `possiblySoft` has the softest first, at most 40. `possiblySoftCount` is the real number.
- A frame can be listed with a *high* `burstRelativeSharpness`, even 1. It is the sharpest of a burst that is soft throughout.
- `status` can be `skipped`, with a `reason`, for example that SAM 3 isn't installed. The findings are still there.
- With `photoIds` or `checkSoftFrames: false` there is no `softFrameCheck`.
- Results are kept for 24 hours.

The rankings that `list_bursts` gave don't change afterwards, even if the check finds another best frame. The client has perhaps already told you about them. In the app you see the new order.

### Time limit

A request has 180 seconds. If frames must be measured, it gets 30 seconds more for loading SAM 3 and 5 per frame.

**Example.** A burst of 60 frames gets 180 + 30 + 300 = 510 seconds, 8½ minutes. The second time everything is saved, and 180 is enough.

## From Terminal

Two Python scripts in `Scripts` do the same without an AI client. They need Python 3.9 and nothing else, and talk to the same helper.

| Script | Does |
| --- | --- |
| `PrepareBursts.py` | Finds and ranks the bursts, and writes them to JSON |
| `AssessBursts.py` | Checks and assesses every burst, one at a time |

Prepare the bursts:

```sh
python3 Scripts/PrepareBursts.py --catalog "/Users/you/Pictures/Saturday Shoot" --output ~/sat-bursts.json
```

Then assess them. The script asks for the result file, the folder, and the `catalogId` and `sourceJobId` that are in the file from the first script:

```sh
python3 Scripts/AssessBursts.py
```

Continue after a stop:

```sh
python3 Scripts/AssessBursts.py --continue ~/RawCullBurstResults.json
```

| Option | Meaning |
| --- | --- |
| `--minutes N` | Stop after N minutes |
| `--max-bursts N` | At most N bursts this time (`AssessBursts.py`) |
| `--no-soft-check` | Only Qwen, for a new file (`AssessBursts.py`) |
| `--helper PATH` | Another copy of RawCull |

A file is saved after each burst. That makes a night's work safe against a stop in the middle. Run only one client at a time: a new analysis replaces the shared result.

## Questions

**Why is the suggested frame marked *Possibly soft*?** The ranking finds the best *in the burst*. The mark tells if it is sharp *at all*. [More]({{< relref "/docs/bursts/checks.md" >}}#ranking-a-checked-burst).

**Why are some bursts not checked?** In the app, those you finished are skipped. A burst that was checked before is read from disk. Without SAM 3 nothing is measured.

**Can it rate or reject photos?** No.

**Is the text always right?** No. Look at the photo.

## Rules to keep

- Check first, then ask Qwen.
- No score without a reason.
- A repeated `requestId` must not start a second job.
- Never change a result that a client has already read.

## Try it

Calculate the time limit for a burst of 12 frames where 4 were measured yesterday. (180 + 30 + 8 × 5 = 250 seconds.)

**Tests:** [BurstBatchAssessmentTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/BurstBatchAssessmentTests.swift), [QwenFeatureTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/QwenFeatureTests.swift), [MCPAnalysisControllerTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/MCPAnalysisControllerTests.swift), [TestAssessBursts.py](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/Scripts/TestAssessBursts.py).

---

← Previous: [Full Review Execution]({{< relref "/docs/ai/full-review.md" >}}) · Next: [RawCull AI models]({{< relref "/docs/ai/rawcullai.md" >}}) →
