+++
title = "7. Test Results"
linkTitle = "7. Test Results"
weight = 65
description = "What the tests of RawCull on real photos and installed AI models have shown, and what they have not."
lastmod = "2026-12-31"
reviewed_commit = "5c146b08e1091b50aaac123b4088b50f95f86855"
reviewed_version = "3.5.6"
reviewed_build = 500
reviewed_on = "2026-12-31"
review_scope = "Written from the saved results of the full test run of 31 December 2026, not from the source."
+++

RawCull's core functions are tested on real RAW files, with the same AI models the app uses. These pages give the results of one complete run. Every number comes from the saved results of that run, unless an earlier date is given.

| | |
| --- | --- |
| **RawCull** | 3.5.6 build 500, commit [5c146b08](https://github.com/rsyncOSX/RawCull/commit/5c146b08e1091b50aaac123b4088b50f95f86855) |
| **Test code** | [RawCull-test](https://github.com/rsyncOSX/RawCull-test), commit [c4401e4](https://github.com/rsyncOSX/RawCull-test/commit/c4401e4) |
| **Run** | 31 December 2026, 12:28, 40 min 22 s |
| **Mac** | Apple M4, 16 GB memory, macOS 27.3.1 |
| **Photos** | 514 different RAW photos from 13 camera models |
| **Result** | **15 tests passed, 1 measured, 0 failed** |

*Passed* means that the checks of that test held. *Measured* means that it ran without errors, but there was no right answer to compare with.

## What the tests have demonstrated

| Function | Demonstrated | Not demonstrated |
| --- | --- | --- |
| [Sharpness score]({{< relref "/docs/tests/focus.md" >}}#sharpness-score) | 24 photos got a valid score with all 11 settings: 264 of 264 | That the order agrees with a photographer |
| [Focus point]({{< relref "/docs/tests/focus.md" >}}#focus-point) | All 24 photos gave a usable crop around the camera's focus point | That the crop is on the right part of the subject |
| [Soft-frame check]({{< relref "/docs/tests/focus.md" >}}#soft-frame-check) | All 25 soft or empty frames were marked, and none of 6 in focus | How it does on slightly soft frames, or on another shoot |
| [Burst ranking]({{< relref "/docs/tests/focus.md" >}}#burst-grouping-and-ranking) | 31 photos were grouped into 3 bursts and ranked without errors | How often it suggests the frame a photographer would choose |
| [Eye state]({{< relref "/docs/tests/eyes.md" >}}) | 371 faces were found in 135 of 136 photos, and Qwen answered for all. On labeled faces, 3 of 6 closed were caught and 0 of 8 open were called closed | Reliable detection of closed eyes: half were missed |
| [Combined Review]({{< relref "/docs/tests/combined-review.md" >}}) | All 126 steps completed for 6 photos. The comparison chose no winner among unrelated photos | That the written statements are true: one is known to be wrong |
| [AI models]({{< relref "/docs/tests/method.md" >}}#models) | Qwen and CLIP received images in the expected size, orientation and format, and gave repeatable results | How good the models are |
| [Speed and memory]({{< relref "/docs/tests/speed.md" >}}) | 375 photos (25.2 GB) loaded in a median of 5.4 s, or 1.3 s with saved thumbnails, using at most 169 MiB | Times on other Macs, or how smooth the screen is |
| [Code]({{< relref "/docs/tests/method.md" >}}#code-tests) | The tested files are identical to RawCull's | The app's windows and buttons |

In short: the functions **run to the end on real photos and give valid results**. For focus and eye state, there are also photos where the right answer is known. There, RawCull marked **no good frame as soft and no open face as closed**, but it missed half of the closed faces.

The sets with known answers are small: 31 photos for focus and 14 faces for eye state. They show that the functions work. They are too small to give a general accuracy.

## A defect the tests found

The first full run of the day failed: Combined Review lost its comparison of six photos. RawCull's own tests had not found it, because they use a stand-in for the AI model. It was corrected the same day, and the run on these pages includes the correction. See [the defect and the correction]({{< relref "/docs/tests/combined-review.md" >}}#a-defect-found-and-corrected).

## Pages

| Page | Contents |
| --- | --- |
| [Method]({{< relref "/docs/tests/method.md" >}}) | Photos, cameras, models, what a pass requires, and how to repeat the run |
| [Focus and bursts]({{< relref "/docs/tests/focus.md" >}}) | Sharpness score, focus point, soft frames and burst ranking |
| [Eye state]({{< relref "/docs/tests/eyes.md" >}}) | Faces found, and closed eyes on labeled photos |
| [Combined Review]({{< relref "/docs/tests/combined-review.md" >}}) | Steps, reports, comparison and known errors |
| [Speed and memory]({{< relref "/docs/tests/speed.md" >}}) | Times and memory for 375 photos |

The same results are in RawCull-test as [QualityReport.md](https://github.com/rsyncOSX/RawCull-test/blob/988c999be7633b8d4530bd8d57b3dbd01a259aea/Docs/QualityReport.md), which the test run writes itself.
