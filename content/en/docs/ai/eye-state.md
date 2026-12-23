+++
title = "Eye State"
weight = 40
description = "Open, closed or unknown for every detected human face."
reviewed_commit = "d899e03620a101804e97788cdf5141a64b5f1d4d"
reviewed_version = "3.5.5"
reviewed_build = 495
reviewed_on = "2026-12-23"
+++

**You will learn** how RawCull decides whether the eyes of a detected face are open, when it refuses to
decide, and where the answer is used. It works on human faces, not on animals.

**Read these files in order:**
[EyeState.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Intelligence/EyeState/EyeState.swift),
[EyeStateThresholds.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Intelligence/EyeState/EyeStateThresholds.swift),
[EyeStateAnalyzer.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Intelligence/EyeState/EyeStateAnalyzer.swift),
[EyeStateLoader.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Intelligence/EyeState/EyeStateLoader.swift),
[EyeStateQwenSource.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Intelligence/EyeState/EyeStateQwenSource.swift).

```mermaid
flowchart LR
    F["Detected faces"] --> L["Vision landmarks"]
    L --> A["Aperture per eye"]
    A --> S["State per face"]
    Q["Qwen on an eye-line crop<br/>(optional)"] --> S
    S --> FR["State per frame"]
    FR --> R["People Ranking"]
```

## 1. Measure each eye

`EyeStateLoader.eyeStates(for:)` checks its cache, then asks for face evidence and the same upright
preview those faces were found on. `analyze` refuses a preview of another size
(`previewMismatch`).

For each eye, the **aperture** is the eyelid opening divided by the eye width, so it does not depend on
face size or head tilt. `EyeStateThresholds.initial` is version 2:

| Check, in this order | Result |
| --- | --- |
| No eye width | `unknown(.eyeNotFound)` |
| Head turned more than 0.6 radians | `unknown(.faceTurned)` |
| Eye narrower than 8 preview pixels | `unknown(.eyeTooSmall)` |
| Aperture below 0.13 | `closed` |
| Aperture 0.17 or higher | `open` |
| Between the two | `unknown(.ambiguousAperture)` |

The limits were set from 150 labelled eyes in 62 ARW files.

## 2. Ask the model, when there is one

With Qwen installed and **Settings → AI → Check eyes with Qwen** on, each face is also judged on a
crop of the eye line. An `open` or `closed` answer replaces the aperture result. `unknown`, or no
model, leaves the contours to decide.

`EyeStateQwenSource` hands out the model. AI Review pauses it while Review holds its lease, so the two
never compete for Qwen.

## 3. Combine

| Level | Rule |
| --- | --- |
| Face | `closed` if either eye is closed, else `open` if either is open, else `unknown` |
| Frame | `closed` if any face is closed, `open` if every face is open, else `unknown`. No faces gives no state. |

## 4. Cache

Records are in `Caches/RawCull/EyeState/`. A record is used only when the file revision, algorithm
version, thresholds, landmarks revision, operating system, model and face-detector revision all match.
If the model failed, the aperture result is returned but not saved, so the next load asks again.
Records older than 30 days are removed.

## 5. Where it is used

The detected-faces strip shows a badge per face, and People Ranking moves frames with closed eyes
after the others with `EyeAwarePeopleRanking.order`. It moves nothing when every frame or no frame is
closed. See [Close Up]({{< relref "/docs/bursts/closeups.md" >}}#eye-state-on-human-faces).

## Rules to keep

- `unknown` is an answer. Do not turn it into open or closed.
- Bump `EyeStateResult.algorithmVersion` or the threshold version when a result can change.

**Tests:** the eye-state tests in
[RawCullTests](https://github.com/rsyncOSX/RawCull/tree/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCullTests).

---

← Previous: [Semantic Search]({{< relref "/docs/ai/semantic-search.md" >}}) · Next: [Full Review Execution]({{< relref "/docs/ai/full-review.md" >}}) →
