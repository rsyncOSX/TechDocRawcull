---
aliases: ["/docs/performance/"]
weight: 60
title: Performance Measurement
linkTitle: Performance
description: RAW ZoomView preview measurements, historical catalog findings, benchmark semantics, and validation limits.
lastmod: 2026-12-30
reviewed_commit: "de69823f0732a976e574f6198c9cd54f6dad11fb"
reviewed_version: "3.5.6"
reviewed_build: 499
reviewed_on: "2026-12-30"
review_scope: "Read in full against the source at 3.5.6 build 499 and rewritten as a learning chapter. Earlier reviews are in the review record."
---

**You will learn** how to find out whether a change makes RawCull faster, which mistakes make measurements worthless, and what has actually been measured.

## Why this is difficult

"It feels faster" is not a measurement, and a number alone isn't either. *8.2 seconds* says nothing until you know: which photos, which Mac, which preview size, and were the caches empty? The second run of the same test is nearly always faster, because macOS has kept the files in memory.

Four different things are easily mixed up:

| Question | Unit | Example |
| --- | --- | --- |
| How long does the job take? | Seconds, elapsed | Loading 809 photos |
| How much work does it cost? | CPU time | Encoding JPEG |
| How long until something is ready? | Milliseconds | A cached image in memory |
| How smooth is it? | Dropped frames, hangs | Scrolling the grid |

A change can improve one and leave the others alone. The third is not the fourth: an image that is *ready* isn't yet *drawn*.

## A measurement others can repeat

1. Write down **one** question. "Is loading with an empty cache faster with 4 workers than with 3?"
2. Keep all else equal: photos, Mac, power, settings, order of steps.
3. Decide the state of the caches, and create it before *each* run.
4. Use an optimized Release build. Debug builds can be many times slower, and not equally so everywhere.
5. Run several times. Look at the median *and* the worst.
6. Save the raw data and the exact commit.
7. Write down what you did **not** measure.

## Case study 1: a RAW preview in the right size

**Question:** opening a developed RAW in the zoom view took over four seconds. Is it faster to develop only as many pixels as fit in the window?

Six Sony photos of 9984 × 6656 pixels, three runs each:

| Method | Median until the image was delivered | Highest memory use |
| --- | ---: | ---: |
| Full size, stored as JPEG (earlier) | 4,382 ms | 919 MiB |
| Fit to window, 3,072 px | **1,418 ms** | **391 MiB** |
| Fit to window, already cached | 0.04 ms | 499 MiB |

About three times faster with less than half the memory, so it was adopted. See [RAW formats and exposure inspection]({{< relref "/docs/analysis/raw-inspection.md" >}}).

Now the honest part. The two methods deliver *different numbers of pixels*, so this is no faster decoder; it is less work. When you zoom to 100 %, the full image is still needed and takes as long as before. A third idea, to develop directly at full size without the JPEG step, was measured too. It took 4,807 ms and 1,394 MiB, and was rejected. **A rejected idea with numbers is also a result.** It saves the next person from trying again.

Details: [report](https://github.com/rsyncOSX/RawCull/blob/dc048db4ded7b324bbf8cfe4e3f0275302f4f298/Docs/RAW9PreviewPerformance.md) and [raw data](https://github.com/rsyncOSX/RawCull/blob/dc048db4ded7b324bbf8cfe4e3f0275302f4f298/Docs/RAW9PreviewPerformanceResults.json).

## Case study 2: a 71 % that is not 71 %

Progress reports from loading a folder made SwiftUI update hundreds of times. They were combined to one update every 100 ms. Two numbers from the same comparison:

| | Before | After |
| --- | ---: | ---: |
| Work seen on the main thread | 4.575 s | **1.325 s** (−71 %) |
| Time to load the folder | 20.577 s | 20.254 s (−2 %) |

"71 % faster" would be a lie. Loading takes as long as before, because the disk and the decoder set the pace. What changed is that the main thread is free to react to *you*. That is a good reason to keep the change, for what it is.

Details: [phase 2](https://github.com/rsyncOSX/RawCull/blob/dc048db4ded7b324bbf8cfe4e3f0275302f4f298/Docs/PerformancePhase2.md) and [final findings](https://github.com/rsyncOSX/RawCull/blob/dc048db4ded7b324bbf8cfe4e3f0275302f4f298/Docs/PerformancePhase7.md).

## Case study 3: a gate that cost nothing

All Vision requests were made to run one at a time to prevent a deadlock ([why]({{< relref "/docs/speed/concurrency.md" >}}#one-vision-request-at-a-time)). Six workers sharing one queue sounds slow. On 275 Sony photos, scoring took 22.8 s before and 21.6 s after. The difference is within normal variation: no measurable cost. All results were identical, byte by byte. 

Details: [Vision measurements](https://github.com/rsyncOSX/RawCull/blob/0513a30e4567b4b5e3093e10791d49c86ecfe7e6/Docs/visionupdate.md).

## Reference numbers

From October 2026: RawCull 3.3.5, 809 Sony ARW files (50 GB), 1,616 px previews, Release build, median of three runs.

| Step | Median |
| --- | ---: |
| Preload with an empty thumbnail cache | 8.4 s |
| Preload with a warm cache | 3.6 s |
| Encode one thumbnail as JPEG | 5.0 ms |
| Scale one image for the grid | 4.3 ms |
| Get a prepared image from disk | 0.3 ms |

Use these for orders of magnitude, not as a promise for your Mac or this version. They explain several designs: reading a prepared image is more than ten times faster than scaling one, so the preload is worth its time.

Some questions from that work are still open: a few source loads took unusually long, and nobody has explained why.

### Memory over a session

With 1,198 photos, one session of browsing, switching sources and zooming peaked at 4.8 GB and ended at 0.7 GB. A new process that only loaded the same folder peaked at 1.0 GB and stayed there. The first peak came with full-size images. A high peak that falls again is no leak, and a stable value after one load doesn't prove there is none.

Details: [October 23 report](https://github.com/rsyncOSX/RawCull/blob/677c4960d4d36d6fae1c8cbae32dd5f1b39a3c7d/Docs/Performance/2026-10-23/report.md).

## Finding work by reading

Not everything needs a profiler. Three improvements in 3.5.3 were found by reading code that runs in a view's body:

| Found | Changed to |
| --- | --- |
| The zoom overlay was rebuilt for each frame of a pinch | It reads `isZoomedIn`, which changes once |
| Each grid cell searched all Review results | One lookup table, built when results change |
| Review looked through the whole folder for a URL | An index, built once per change of files |

**Rough calculation.** `URL.standardizedFileURL` took about 1.8 µs per call in a small test. 60 visible cells × 300 results × 1.8 µs ≈ 32 ms. At 60 frames per second there are 16 ms for each frame, so two are lost. This is an *estimate* from one measured number. It was good enough to fix the code, but is not a claim about how much faster the app became.

One known repetition remains: the burst screen builds a lookup of the whole folder each time it needs its files. See [open findings]({{< relref "/docs/reference/update.md" >}}#open-source-findings).

## Run the catalog benchmark

The benchmark is in its own repository, [RawCull-test](https://github.com/rsyncOSX/RawCull-test). From there:

```bash
python3 -B Scripts/RunCatalogPerformance.py "/Volumes/Photos/My ARW Catalog" --output /tmp/rawcull-reference --runs 3 --steps 100 --pixels 1616
```

- The folder is only read. Subfolders are ignored.
- Use a new output folder outside the repository.
- Give the preview size you use in the app. The script's default is 1,600.
- Each run starts with an empty thumbnail cache, then repeats with a warm one. The file cache of macOS is *not* emptied.

Add `--baseline /path/to/previous-output` to compare two runs. The script refuses if the photos, Mac, Xcode, settings or the benchmark itself differ. Don't work around that: it is the difference between a comparison and two unrelated numbers.

## See it in Instruments

The app marks its phases with signposts: subsystem `no.blogspot.RawCull`, category `CatalogPerformance`, intervals `CatalogOpen`, `CatalogMetadataScan` and `CatalogThumbnailPreload`. In Instruments they appear as bars above the samples, so you can see *which* phase the work belongs to.

- **Hangs** shows when the main thread didn't answer.
- **Time Profiler** shows where the CPU was. Its percentages overlap: a function's time includes everything it calls, so don't add them.
- Opening the same folder twice in one session doesn't repeat the preload, since the folder is in `processedURLs`. Start the app again.

## What has not been measured

Close-ups, the Review magnifier, eye-state detection and the soft-frame check have no benchmark for time or memory. No measurement here says how good the *photographic* judgment is. That is another kind of question; see [Sharpness scoring]({{< relref "/docs/analysis/detailsharpnessscoring.md" >}}#what-was-measured).

## Rules to keep

- Never compare numbers from different photos, settings or cache states.
- Say what was measured: ready, drawn, elapsed or CPU.
- Report the worst case beside the median.
- A limit on parallel work is a *safety* rule. It doesn't prove speed.
- Keep the raw data, and keep rejected ideas.

## Try it

Load a folder, quit, and load it again. Write down three reasons why the second is faster, and how you would remove each to measure a true first load.

---

← Previous: [Synchronous Code]({{< relref "/docs/speed/heavy.md" >}}) · Next: [RAW Formats and Exposure Inspection]({{< relref "/docs/analysis/raw-inspection.md" >}}) →
