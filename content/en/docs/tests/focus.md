+++
title = "Focus and Bursts"
linkTitle = "Focus and Bursts"
weight = 20
description = "Results for the sharpness score, the focus point, the soft-frame check and burst ranking."
lastmod = "2026-12-31"
reviewed_commit = "5c146b08e1091b50aaac123b4088b50f95f86855"
reviewed_version = "3.5.6"
reviewed_build = 500
reviewed_on = "2026-12-31"
review_scope = "Written from the saved results of the full test run of 31 December 2026, not from the source."
+++

## Sharpness score

24 photos were scored with 11 combinations of settings. **All 264 scores were valid numbers.**

There is no right answer for these photos, so the test can't say whether the order is right. It does show how much each setting changes the order. 24 photos make 276 pairs, and this is how many of them changed places compared with the baseline (Birds/Wildlife, Balanced, 1,024 px, embedded preview, with the camera's focus point):

| Change | Pairs that changed places |
| --- | ---: |
| High Precision instead of Balanced | 6 of 276 (2 %) |
| Fast instead of Balanced | 6 of 276 (2 %) |
| 2,048 px instead of 1,024 px | 5 of 276 (2 %) |
| Developed RAW instead of the preview | 5 of 276 (2 %) |
| Without the camera's focus point | **61 of 276 (22 %)** |

- **Quality, size and source change little** in the order of these photos.
- **The focus point changes much.** For one photo, the score rose by 764 % when the focus point was removed. That doesn't say which of the two scores is right.

How the score works: [Sharpness scoring]({{< relref "/docs/analysis/detailsharpnessscoring.md" >}}).

## Focus point

For each of the 24 photos, RawCull read the camera's focus point, cut out the area around it and scored it. **All 24 gave a usable crop.** All are from two Sony models. Whether each crop is on the animal was not judged.

## Soft-frame check

31 photos where the answer is known: 25 are soft or have no animal in them, and 6 are in focus.

| | Photos | Marked | Not marked |
| --- | ---: | ---: | ---: |
| Soft, or without an animal | 25 | **25** | 0 |
| In focus | 6 | **0** | 6 |

Of the 25, 18 were marked *Possibly soft* and 7 *No subject*.

| How they were decided | Photos |
| --- | ---: |
| By the head: scores 0.022 and 0.028, below the limit of 0.042 | 2 |
| By comparison with the burst, because no clear head was found | 16 |
| No animal was found | 7 |

The six photos in focus had head scores from 0.116 to 0.155, well above the limit.

**Limits of this result**

- 21 of the 25 are from one burst where the blur is obvious. These are easy cases.
- The limit of 0.042 was chosen on photos from the same tagged set as the other 10.
- A single blurred photo can go unmarked. `_DSC2734` got no mark when it was tested alone earlier the same day: no head was found, and there was no burst to compare with. In its burst, it was marked.

**Earlier and larger:** on 19 December 2026, the check was run on all 112 tagged photos. It found 31 of 35 soft frames and marked none of the 77 in focus. The limit was chosen on the same photos. The [tags and measurements](https://github.com/rsyncOSX/RawCull-test/blob/988c999be7633b8d4530bd8d57b3dbd01a259aea/Tests/Fixtures/soft-frame-tags-2026-12-19.csv) are published.

How the check works: [Subject outline]({{< relref "/docs/analysis/subject-outline.md" >}}).

## Burst grouping and ranking

The same 31 photos were grouped with CLIP and ranked.

| | |
| --- | --- |
| Bursts found | 3, with 5, 4 and 21 frames |
| Photos without a score | 0 |
| Photos outside a burst | 1 |

This test is *measured*, not passed, because it needs photos where the photographer's choice is known. Only one burst had one. There, RawCull suggested another frame, with low confidence and the note *Top two are close*. The two sharpness scores were 0.6328 and 0.6319. One burst says nothing about how often RawCull is right.

The run also shows that these scores can only be compared *within* a burst. The highest score in the blurred burst was 0.757, above every frame in the burst that was in focus (0.631 to 0.633).

How the ranking works: [Burst grouping]({{< relref "/docs/bursts/grouping.md" >}}).
