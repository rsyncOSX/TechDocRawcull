+++
title = "Speed and Memory"
linkTitle = "Speed and Memory"
weight = 50
description = "Times and memory for a folder of 375 RAW files."
lastmod = "2026-12-31"
reviewed_commit = "5c146b08e1091b50aaac123b4088b50f95f86855"
reviewed_version = "3.5.6"
reviewed_build = 500
reviewed_on = "2026-12-31"
review_scope = "Written from the saved results of the full test run of 31 December 2026, not from the source."
+++

A folder of 375 Sony RAW files, 25.2 GB, was opened three times in an optimized build on an Apple M4 with 16 GB memory. The previews were 1,600 pixels.

## Opening a folder

Three runs each:

| | Median | Slowest |
| --- | ---: | ---: |
| Without saved thumbnails | **5.44 s** | 5.49 s |
| With saved thumbnails | **1.33 s** | 1.39 s |
| With saved thumbnails, while browsing | 1.29 s | 1.31 s |
| Cancel, and wait until all work has stopped | 0.022 s | 0.022 s |

## Browsing and zooming

| Time until the image is ready | Times measured | Median | 95 % within | Slowest |
| --- | ---: | ---: | ---: | ---: |
| Next photo, from the disk cache | 300 | **0.31 ms** | 0.47 ms | 1.23 ms |
| Next photo, while the folder is loading | 300 | 0.22 ms | 0.24 ms | 0.42 ms |
| A photo already seen | 300 | 0.22 ms | 0.24 ms | 0.26 ms |
| Full-size preview for zooming | 30 | **3.36 ms** | 6.70 ms | 7.32 ms |

## Memory

| Run | Highest memory use |
| --- | ---: |
| 1 | 157 MiB |
| 2 | 168 MiB |
| 3 | 169 MiB |

Memory was read every 100 ms, so shorter peaks may be missed.

## Checks

The test passes when the results are correct, not when they are fast: every step gives a correct result, no more work runs at the same time than allowed, and the photos are unchanged. All checks passed.

## What the numbers don't show

- **When the photo is on the screen.** They stop when the image is ready to be drawn.
- **A cold start.** The app's own thumbnail cache was emptied, but macOS keeps recently read files in memory. That can make a run faster.
- **Other Macs, drives and cameras.** The photos were on the Mac's internal drive.
- **AI functions.** They take seconds or minutes. The times are in [Method]({{< relref "/docs/tests/method.md" >}}#what-a-pass-requires).

An earlier run the same day, on the same photos and Mac, took 4.8 s instead of 5.4 s to open the folder for the first time. Differences of that size between two runs are therefore not a sign of a change in RawCull.

How to measure, and earlier results: [Performance measurement]({{< relref "/docs/speed/performance.md" >}}).
