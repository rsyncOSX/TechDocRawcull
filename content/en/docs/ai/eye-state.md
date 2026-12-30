+++
title = "Eye State"
weight = 40
description = "Open, closed or unknown for every detected human face."
reviewed_commit = "de69823f0732a976e574f6198c9cd54f6dad11fb"
reviewed_version = "3.5.6"
reviewed_build = 499
reviewed_on = "2026-12-30"
review_scope = "Read in full against the source at 3.5.6 build 499 and rewritten as a learning chapter. Earlier reviews are in the review record."
+++

**You will learn** how RawCull decides whether eyes are open, and why "I don't know" is one of the answers. It is for human faces, not animals.

**Read these files in order:** [EyeState.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Intelligence/EyeState/EyeState.swift), [EyeStateThresholds.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Intelligence/EyeState/EyeStateThresholds.swift), [EyeStateAnalyzer.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Intelligence/EyeState/EyeStateAnalyzer.swift), [EyeStateLoader.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Intelligence/EyeState/EyeStateLoader.swift), [EyeStateQwenSource.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Intelligence/EyeState/EyeStateQwenSource.swift).

```mermaid
flowchart LR
    F["Faces"] --> L["Outline of each eye"]
    L --> A["How open?"]
    Q["Qwen, if installed"] --> S["State per face"]
    A --> S --> R["State per photo"]
```

## 1. Measure each eye

Vision gives points along the eyelids. The **aperture** is the height of the opening divided by the width of the eye.

**Example.** An eye 24 pixels wide:

| Height | Aperture | Result |
| ---: | ---: | --- |
| 7 px | 0.29 | Open |
| 2 px | 0.08 | Closed |
| 3.6 px | 0.15 | Unclear |

Since it is a ratio, a face near the camera and one far away give the same number.

The checks come in this order:

| Check | Result |
| --- | --- |
| No eye found | Unknown: not found |
| Head turned more than 0.6 radians (34°) | Unknown: turned |
| Eye narrower than 8 pixels | Unknown: too small |
| Aperture below 0.13 | Closed |
| Aperture 0.17 or more | Open |
| Between | Unknown: unclear |

The order matters. First *can we measure at all?*, then *what does it say?* A turned eye looks narrow without being closed. The limits come from 150 marked eyes in 62 photos.

## 2. Ask a model, if there is one

With Qwen installed and **Check eyes with Qwen** on in **Settings → AI**, each face is also shown to the model as a crop of the eyes. *Open* or *closed* from Qwen replaces the measured result. *Unknown* does not.

If another AI job needs Qwen, eye state is [paused]({{< relref "/docs/ai/airuntime.md" >}}#eye-state-steps-aside) and uses the measurement.

## 3. Put it together

| Level | Closed if | Open if | Otherwise |
| --- | --- | --- | --- |
| **Face** | One eye is closed | One eye is open and none is closed | Unknown |
| **Photo** | One face has closed eyes | *Every* face is open | Unknown |

**Example.** A group of three: open, open, unknown. The photo is *unknown*, not open. You should take a look yourself.

## 4. Save it

Results are stored in `Caches/RawCull/EyeState` for up to 30 days. They are used only if the photo, the method, the limits, the model and the version of macOS are the same. macOS is in the list because Vision is a part of it, and an update can move the points.

If Qwen failed, the measured result is shown but **not saved**. Otherwise a short problem would decide the answer for a month.

## 5. Where it is used

- A badge on each face in [Close Up]({{< relref "/docs/bursts/closeups.md" >}}#eye-state-on-human-faces).
- [People Ranking]({{< relref "/docs/bursts/review.md" >}}#people-ranking-in-the-comparison-workspace) moves photos with closed eyes last. If all of them have closed eyes, nothing is moved.

About half of the closed eyes are found. [Close Up]({{< relref "/docs/bursts/closeups.md" >}}#eye-state-on-human-faces) shows the numbers.

## Rules to keep

- *Unknown* is an answer. Never turn it into open or closed.
- Raise the version when a result can change.
- Don't save an answer that came from a temporary fault.

## Try it

A face has one open eye and one that is too small to measure. What is the face? And the photo, if it is the only face? Check with `EyeStateTests`.

**Tests:** [EyeStateTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/EyeStateTests.swift), [EyeStateModelTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/EyeStateModelTests.swift), [EyeStateQwenSourceTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/EyeStateQwenSourceTests.swift), [EyeStateIntegrationTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/EyeStateIntegrationTests.swift).

---

← Previous: [Semantic Search]({{< relref "/docs/ai/semantic-search.md" >}}) · Next: [Full Review Execution]({{< relref "/docs/ai/full-review.md" >}}) →
