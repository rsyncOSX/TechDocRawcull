---
aliases: ["/docs/memorypressure/"]
weight: 40
title: Memory Pressure
description: How RawCull measures memory and reacts to macOS pressure events
mermaid: true
lastmod: 2026-12-30
reviewed_commit: "de69823f0732a976e574f6198c9cd54f6dad11fb"
reviewed_version: "3.5.6"
reviewed_build: 499
reviewed_on: "2026-12-30"
review_scope: "Read in full against the source at 3.5.6 build 499 and rewritten as a learning chapter. Earlier reviews are in the review record."
---

**You will learn** how RawCull notices that the Mac is short of memory, what it gives up, and how it recovers.

**Read these files in order:** [SharedMemoryCache.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Actors/SharedMemoryCache.swift), [CacheConfig.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Model/Cache/CacheConfig.swift), [MemoryViewModel.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Model/ViewModels/MemoryViewModel.swift), [MemoryTab.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Views/Settings/MemoryTab.swift).

## Why it matters

Memory on a Mac does not simply run out. macOS compresses it, and then moves it to disk. Everything becomes slow, in *all* apps, including the RAW decoder you are waiting for. An app that keeps 8 GB of thumbnails can make itself slower.

A cache is the right thing to give up, since everything in it can be made again.

## Listening to the system

An app can't judge this alone: 10 GB used is fine on one Mac and a crisis on another. macOS knows, and sends events. `SharedMemoryCache` starts listening in `ensureReady()`, which runs before the first thumbnail.

```mermaid
stateDiagram-v2
    Normal --> Warning: memory is short
    Warning --> Critical: very short
    Warning --> Normal: recovered
    Critical --> Normal: recovered
```

| Event | Memory limits | What is kept |
| --- | --- | --- |
| **Warning** | 60 % of the *current* limits | `NSCache` removes entries until it fits |
| **Critical** | 50 MiB preview, 16 MiB grid | Both caches are emptied |
| **Normal** | Calculated again from settings and free memory | What is left; the rest returns when needed |

Warning and critical also empty the cache of finished RAW previews and release the RAW render engine. The disk caches are never touched: they use no memory, and make recovery fast. The sidebar shows a warning until things are normal again.

## Worked example: warnings in a row

A Mac with 16 GB has limits of 3,584 MB and 1,024 MB. Each warning takes 60 % of what is there *now*:

| Event | Preview limit | Grid limit |
| --- | ---: | ---: |
| Start | 3,584 MB | 1,024 MB |
| Warning 1 | 2,150 MB | 614 MB |
| Warning 2 | 1,290 MB | 368 MB |
| Warning 3 | 774 MB | 221 MB |
| ... | | |
| After many | **50 MiB** | **16 MiB** |
| Normal | Calculated from scratch | Calculated from scratch |

Two details matter:

**There is a floor.** Without it, repeated rounding could reach 0, and for `NSCache` a limit of 0 means *no limit*. Under the heaviest pressure the cache would suddenly grow freely.

```swift
memoryCache.totalCostLimit = max(Self.pressureFloorBytes, Int(Double(memoryCache.totalCostLimit) * 0.6))
```

**Recovery calculates again.** Dividing by 0.6 would have to know how many warnings there were. A new calculation can't drift.

`CacheRecommendationPolicy` has its own rule for a Mac under pressure, used if settings are read again at such a moment: 60 % of the *basic* limit for the Mac's size. [Cache system]({{< relref "/docs/speed/cache.md" >}}#adaptive-limits) shows the normal calculation.

## What Settings shows

`MemoryTab` updates once a second while it is open.

| Number | How it is measured |
| --- | --- |
| Used memory | Wired + active + compressed pages, never more than the Mac has |
| RawCull | `phys_footprint`: what macOS counts for the app |
| Threshold | 85 % of physical memory |
| Pressure | The last event from macOS |

**The 85 % line is only a drawing.** Nothing happens when it is crossed. The caches react to the event from macOS, which knows more than one percentage.

**The cache's cost is not the app's footprint.** The cost is an estimate of the pixels in two caches. The footprint also holds images on screen, decoders, AI models and the app itself. With a 3 GB cache and a 5 GB footprint, nothing is wrong.

## Reading without waiting

`currentPressureLevel` is needed by views, which can't `await` while drawing. The value sits behind an `OSAllocatedUnfairLock`, a very fast lock, and can be read from anywhere. That is right for one small value which stands alone. The caches need more, because several values must agree. See [Cache accounting]({{< relref "/docs/speed/cache-accounting.md" >}}).

Asking the system for numbers happens in a detached task, so that the main actor doesn't wait for it.

## What isn't covered

Under pressure RawCull empties caches. It does not stop a scoring run, unload the images of an open burst, or close the close-ups panel. Their memory is limited in other ways: few parallel jobs, three frames in a burst, crops instead of whole photos.

## Changing a limit

A larger limit is not automatically better. Measure with the same folder and the same steps before and after:

1. Note memory at rest, during the first load, during long scrolling, and during zoom.
2. Create a warning and a critical event, and watch both limits.
3. Check that they recover after "normal".
4. Keep the larger limit only if fewer images are decoded again. Reject a smaller one if you see images disappear and return while scrolling.

## Rules to keep

- Give up what can be made again, never the user's work.
- Never set an `NSCache` limit to 0 to mean "nothing".
- React to the system's event, not to a percentage.
- Calculate the recovered limit, don't reverse the reduction.

## Try it

How many warnings does it take for a preview limit of 3,584 MB to reach the floor? (3584 × 0.6ⁿ ≤ 50 gives *n* = 9.) What would happen after further warnings without the floor?

**Tests:** [ThumbnailProviderTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/ThumbnailProviderTests.swift) covers the calculation of limits, [MemoryViewModelTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/MemoryViewModelTests.swift) the displayed numbers, and [RawCullVerifyTestsDataRaceDetectionTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/RawCullVerifyTestsDataRaceDetectionTests.swift) reads the pressure level from many tasks at once.

---

← Previous: [Synchronizing Cache Storage and Accounting]({{< relref "/docs/speed/cache-accounting.md" >}}) · Next: [Synchronous Code]({{< relref "/docs/speed/heavy.md" >}}) →
