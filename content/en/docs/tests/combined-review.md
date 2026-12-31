+++
title = "Combined Review"
linkTitle = "Combined Review"
weight = 40
description = "Steps, reports and comparison for six photos, known errors, and a defect that was found and corrected."
lastmod = "2026-12-31"
reviewed_commit = "5c146b08e1091b50aaac123b4088b50f95f86855"
reviewed_version = "3.5.6"
reviewed_build = 500
reviewed_on = "2026-12-31"
review_scope = "Written from the saved results of the full test run of 31 December 2026, not from the source."
+++

Combined Review uses Qwen, SAM 3 and CLIP to describe each photo and compare the selected ones. The app calls it a Full Review when all the models are used. The test ran it on six unrelated photos: two birds, a deer, a musk ox, a church, and one badly blurred frame.

## Result

| | |
| --- | --- |
| Steps completed | **126 of 126** |
| Photos with a report | 6 of 6 |
| Time | 18 min 24 s, about 3 minutes per photo |
| Comparison | *Unrelated*; no photo preferred |

Qwen's reason for the comparison: *"Different scenes; retain individual reports."* That is correct for these photos.

## What the reports contained

A report covers four subjects. When RawCull has no accepted observation for one, it must say so instead of guessing.

| Subject | Photos with a statement |
| --- | ---: |
| Composition | 6 of 6 |
| Exposure | 6 of 6 |
| Visibility | 6 of 6 |
| Detail | **1 of 6** |

For the other five, the report says that no supported statement about detail could be made. They were also the largest files, 50 and 66 megapixels. Those are above the memory limit for developing the RAW file, so they were read from the camera's embedded preview, reduced to 4,096 pixels wide. The church, from a 24-megapixel camera, was developed from its RAW file.

## Are the statements true?

The test doesn't check that. Somebody must read the reports beside the photos. Two examples from this run:

| Photo | Statement | |
| --- | --- | --- |
| Musk ox | "even lighting with a clear sky, suggesting midday conditions" | **Wrong:** no sky is visible in the photo |
| Blurred frame | Composition: "rock" | The report doesn't mention that the photo is blurred |

The other statements have not been checked one by one.

## Two smaller tests

| Test | Result |
| --- | --- |
| One photo | A report with 3 statements, from 7 observations |
| Six photos with Qwen only, without SAM 3 and CLIP | 6 of 6 reports, and no winner picked |

## A defect, found and corrected {#a-defect-found-and-corrected}

| Run on 31 December | Steps completed | Comparison |
| --- | ---: | --- |
| 11:21, before the correction | 125 of 126 | **Lost** |
| 12:04, after (only this test) | 126 of 126 | Completed |
| 12:28, after (the run on these pages) | 126 of 126 | Completed |

**What happened.** Qwen answered correctly that the photos could not be compared. It then wrote a statement about each photo, although at most three were allowed. The answer stopped before it was complete, most likely at the length limit, and could not be read. All six reports were kept, no photo was preferred, and RawCull said that the comparison had failed.

**The correction** ([228118f7](https://github.com/rsyncOSX/RawCull/commit/228118f7)):

- Qwen is told to write no statements about photos that can't be compared.
- If the answer can't be used, RawCull asks once more and says what was wrong. The other Qwen steps already did.

**What is shown.** The same six photos completed in both runs afterwards. Qwen answered correctly the first time in both, so the second question has only been tested with the saved, broken answer. With close to eight photos, the most a review takes, there may be no room for the second question.

How it works: [Full Review execution]({{< relref "/docs/ai/full-review.md" >}}).
