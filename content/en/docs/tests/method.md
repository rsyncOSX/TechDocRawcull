+++
title = "How the Tests Are Done"
linkTitle = "Method"
weight = 10
description = "The photos, cameras and models, what a pass requires, and how to repeat the run."
lastmod = "2026-12-31"
reviewed_commit = "5c146b08e1091b50aaac123b4088b50f95f86855"
reviewed_version = "3.5.6"
reviewed_build = 500
reviewed_on = "2026-12-31"
review_scope = "Written from the saved results of the full test run of 31 December 2026, not from the source."
+++

The tests are in their own repository, [RawCull-test](https://github.com/rsyncOSX/RawCull-test). It contains copies of the RawCull files it tests. Before the other tests, a check compares every copy and package version with RawCull. In this run, **100 were identical and 0 differed**.

## Photos

514 different RAW photos in four sets. All 24 in the sharpness set and 3 in the mixed set are also in the wildlife set, so the sets hold 541 files. The tests only read them.

| Set | Photos | Cameras | Used for |
| --- | ---: | --- | --- |
| Mixed | 6 | Sony α1 II (3), α7R VI (2), α7 III (1) | Combined Review, soft frames |
| Wildlife | 375 | Sony α1 II (285), α7R VI (90) | Speed and memory, soft frames |
| People | 136 | Canon (99, six models), Fujifilm (25, three models), Sony (12, two models) | Eye state |
| Sharpness | 24 | Sony α1 II (18), α7R VI (6) | Sharpness score, focus point |

The 541 files are ARW (417), CR2 (99) and RAF (25). No Nikon files or DNG files are in the catalog, so nothing here says how those work.

### Photos with a known answer

| For | Photos | Who decided |
| --- | ---: | --- |
| Focus | 10 | The photographer. 112 photos were tagged, and 10 of them are in this catalog |
| Focus | 21 | One burst where the bird is plainly blurred or missing, chosen by an AI assistant (Claude) |
| Eye state | 6 (14 faces) | Labeled by hand. 41 photos were labeled, and 6 of them are in this catalog |

## Models

| Model | Used for |
| --- | --- |
| Qwen3-VL 2B | Describing photos, eye state, Combined Review |
| SAM 3 | Outlining animals and their heads |
| CLIP-DataComp and CLIP-OpenAI | Similarity |

All four were installed, and run on the Mac itself. A separate test checks what Qwen and the two CLIP models receive: the size, orientation and format of the image, and that the same image gives the same result twice. It passed.

Qwen was also asked about one photo of a musk ox. Its answer: *"A large, shaggy brown and white musk ox stands in a sunlit, rocky, and grassy alpine landscape."*

## What a pass requires

| Test | Passes when | Result | Time |
| --- | --- | --- | ---: |
| `models` | All four models are installed | Passed | 0 s |
| `check-drift` | Every copied file and package version is identical to RawCull's | Passed | 0 s |
| `test-scripts` | All tests of the scripts pass | Passed | 0 s |
| `test` | All fast tests pass | Passed | 5 s |
| `combinedinputstest` | The models get correct images and give repeatable results | Passed | 2 min 20 s |
| `qwentest` | Qwen answers a question about a photo | Passed | 34 s |
| `eyestatetest` | Faces are found, every photo is read, and Qwen gives no errors | Passed | 5 min 7 s |
| `eyestatecheck` | As many closed faces are caught as in the saved run, and no open face is called closed | Passed | 0 s |
| `releasesharpnesstest` | Every photo gets a valid score with all 11 settings | Passed | 2 min 21 s |
| `releaseafcomparison` | Every photo gives a crop around the focus point, and a score for it | Passed | 10 s |
| `soft-frames` | At least as many soft frames are found as in the saved run, no more frames in focus are marked, and the head scores are within 2 % | Passed | 3 min 1 s |
| `burst-agreement` | Never passes, only measured | Measured | 11 s |
| `catalog-performance` | Loading, browsing, zooming and cancelling give correct results. No time limit is set | Passed | 1 min 6 s |
| `combinedreviewtest` | One photo gives a report with statements and a usable close-up | Passed | 3 min 59 s |
| `combinedselectiontest` | Six photos finish, and no winner is picked without SAM 3 and CLIP | Passed | 3 min 2 s |
| `combined-review` | Every step completes, and each report covers four subjects or says what is missing | Passed | 18 min 24 s |

A test counts as passed only when Xcode recorded it as run *and* passed. Xcode also reports success when a test was skipped, so that message alone is not enough.

Two of these tests, `eyestatecheck` and `soft-frames`, compare with an earlier run. They show that RawCull **has not become worse**. They don't set a level for what is good enough.

## Code tests

| Test | Result |
| --- | --- |
| Fast tests in RawCull-test | 68 run, all passed. The 10 that need photos or models run as separate tests |
| Tests of the scripts | 120 run: 119 passed, and 1 was skipped because it needs OpenCV |
| RawCull's own test suite, same day | 971 passed |

RawCull's own suite was run separately, on the change that became commit 5c146b08. It is not one of the 16 tests above.

## Repeat the run

You need the models and your own photos: the photos used here are not published.

```bash
make test-full
```

```bash
make quality-report
```

Each test can also be run alone. The [README](https://github.com/rsyncOSX/RawCull-test/blob/988c999be7633b8d4530bd8d57b3dbd01a259aea/README.md) in RawCull-test describes the commands and the folders.
