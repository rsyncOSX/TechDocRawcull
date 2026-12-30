+++
aliases = ["/docs/cache/"]
weight = 20
author = "Thomas Evensen"
title = "Memory Cache"
date = "2026-05-19"
lastmod = "2026-12-30"
tags = ["memory", "cache", "evictions", "thumbnails"]
categories = ["technical details"]
mermaid = true
reviewed_commit = "de69823f0732a976e574f6198c9cd54f6dad11fb"
reviewed_version = "3.5.6"
reviewed_build = 499
reviewed_on = "2026-12-30"
review_scope = "Read in full against the source at 3.5.6 build 499 and rewritten as a learning chapter. Earlier reviews are in the review record."
+++

**You will learn** which results RawCull keeps, how it knows that a kept result is out of date, and how caches are limited and cleaned.

**Read these files in order:** [ThumbnailCacheKey.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Model/Cache/ThumbnailCacheKey.swift), [SharedMemoryCache.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Actors/SharedMemoryCache.swift), [DiskCacheManager.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Actors/DiskCacheManager.swift), [FullSizeJPGDiskCache.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Actors/FullSizeJPGDiskCache.swift), [BurstAnalysisCache.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Intelligence/Persistence/BurstAnalysisCache.swift).

## A cache is a promise

Whoever reads from a cache trusts two things: the answer is the one I asked for, and it is still true. A cache that breaks the second promise is worse than none, because the error is invisible. For each cache in this chapter ask:

1. **Key:** what decides whether a stored result fits?
2. **Limit:** what stops it from growing?
3. **Loss:** what does it cost to lose it?

## The layers

```mermaid
flowchart TD
    A["A view asks for a thumbnail"] --> B{"In memory?"}
    B -->|yes| Z["Show it"]
    B -->|no| C{"On disk?"}
    C -->|yes, a small JPEG| D["Decode, keep in memory"] --> Z
    C -->|no| E["Read the RAW file"]
    E --> F["Keep in memory, save on disk"] --> Z
```

| Cache | Holds | Key | Limit | Losing it costs |
| --- | --- | --- | --- | --- |
| Grid, memory | 200 px images | `ThumbnailCacheKey` | Bytes | Milliseconds |
| Preview, memory | Preview-size images | `ThumbnailCacheKey` | Bytes | Milliseconds |
| Thumbnails, disk | JPEG, quality 0.7 | `ThumbnailCacheKey` | 30 days | One decode per photo |
| Full-size, disk | Camera JPG or developed RAW | Source and variant | 30 days | A slower first zoom |
| RAW previews, memory | Finished RAW renders for zoom | Source, size, exposure | 256 MiB | Another render |
| Similarity artifacts | Embeddings per photo | Source, model, pipeline | None | Indexing again: minutes |
| Burst analysis | Groups and ranking per folder | Everything it depends on | None | Analysis again: minutes |
| Faces, eye states, soft frames | Measurements per photo | Source, method, model | 30 days | Another check |

Some smaller sets are kept only while a screen is open, like [the three frames of a burst]({{< relref "/docs/basics/viewer-architecture.md" >}}#keep-three-frames-ready).

## The key: same file, same request?

[Thumbnails]({{< relref "/docs/basics/thumbnail.md" >}}#what-makes-a-cached-picture-valid) shows `ThumbnailCacheKey` in detail. It answers two questions at once: *are these the same bytes?* (path, size, date) and *is this the picture I asked for?* (purpose, pixels, orientation, version).

**Example.** Without *purpose* and *size* in the key, a 200 px grid image could be stored as `DSC0419` and later answer a request for 1616 px. You would see a blurry photo and might reject it.

If the size or date can't be read, the initializer returns `nil`. RawCull still decodes and shows the image, but stores nothing.

## Memory: cost in bytes, not in count

A thousand grid images take about 100 MB, a thousand previews several gigabytes. Counting items says nothing, so each entry has a cost:

```text
cost = width × height × 4 bytes × 1.1
```

**Example.** A 1616 × 1077 preview costs 1616 × 1077 × 4 × 1.1 ≈ 7.7 million bytes. A limit of 2,048 MB holds about 280 of them. A 200 × 133 grid image costs 0.12 MB, and 768 MB holds about 6,500 by cost.

`NSCache` decides *which* entries go when the limit is reached. Apple does not document the order, so no code and no test may assume that the oldest goes first.

`CachedThumbnail` is marked `@unchecked Sendable`. The compiler can't check `NSImage`, so the project makes a promise in its place: build the image completely, store it, and never change it afterwards.

`SharedMemoryCache` is an actor, but its two caches are `nonisolated let`. A cell can then look up an image without `await`, and avoid a flash of empty content. That is safe because each `TrackedThumbnailCache` has its own lock. [The next chapter]({{< relref "/docs/speed/cache-accounting.md" >}}) is about that lock.

### Adaptive limits

The limits depend on the Mac:

| Physical memory | Preview | Grid | Highest preview | Highest grid |
| --- | ---: | ---: | ---: | ---: |
| Under 32 GB | 2,048 MB | 768 MB | 4,096 MB | 1,024 MB |
| 32 GB to 64 GB | 4,096 MB | 1,024 MB | 8,000 MB | 2,000 MB |
| 64 GB or more | 8,000 MB | 2,000 MB | 8,000 MB | 2,000 MB |

Free memory adds to that. RawCull keeps 3 GB for others, takes half of the rest, and splits it 65/35 between preview and grid. Values are rounded up to steps of 256 MB, and never exceed the table or your own maximum in Settings.

**Worked example.** A Mac with 16 GB (16,384 MB), 9,000 MB used:

```text
free        = 16384 - 9000          = 7384
expandable  = 7384 - 3072           = 4312
extra       = 4312 × 0.5            = 2156
preview     = 2048 + 2156 × 0.65    = 3449  → rounded up 3584
grid        =  768 + 2156 × 0.35    = 1522  → rounded up 1536 → capped 1024
```

The result is 3,584 MB for previews and 1,024 MB for the grid. These are limits, not reservations: nothing is used until images are loaded.

## Disk caches

Thumbnails are stored as JPEG files named by an MD5 hash of the complete key. MD5 is no longer safe for security, but here it only makes a short, unique filename.

- **Writes are atomic**, so a reader never sees half a file.
- **A damaged file is a miss.** It is deleted, and the image is made again.
- **Files not used for 30 days are removed**, in the background, once per launch. Reading a file makes it "used" again. Its date is written at most once a day, because writing on each read would make reading slow.
- **Cleaning deletes only the cache's own files**: 32 hexadecimal characters and `.jpg`. If the folder ever pointed to the wrong place, your files would be safe.

Full-size images have their own cache. If they shared one with thumbnails, a few zoomed photos could push out hundreds of small ones.

### RAW previews for zoom

`RAWPreviewRenderer` keeps finished renders in memory, up to 256 MiB, least recently used first out. The exposure is part of the key: a photo at +1 EV is not the same picture. An image too large for the cache is shown, but not kept. Closing the zoom view releases the RAW file and the render engine, and keeps the finished pictures for a quick return.

## Analysis results: many reasons to be outdated

A thumbnail depends on one file. A burst analysis depends on almost everything. `BurstAnalysisCache` accepts a stored result only if *all* of these are the same: the folder, the number of files, the size and date of each, the thumbnail size, the scoring method, the grouping settings, the similarity model, and the versions of the format and algorithm.

**Example.** You move the grouping slider, close the folder and open it next week. The groups were made with another setting than the default, but the setting is stored with them. It matches, so they return. If you add one photo to the folder, the number of files differs, and the analysis runs again.

It would still be a waste to calculate the *embeddings* again, since only one photo is new. That is why there are two levels:

| Level | Reused when |
| --- | --- |
| `PerFileAnalysisArtifactStore` | *This file* and the model are the same |
| `BurstAnalysisCache` | The *whole* folder and all settings are the same |

With one new photo among 2,000, one embedding is computed, and then groups are made from all 2,000.

### Two safe failures

- **Damaged data must be a miss, not a crash.** Before any lookup table is built, `hasUniqueRestoreKeys` checks for duplicate IDs and paths. Swift's `Dictionary(uniqueKeysWithValues:)` stops the app if there are duplicates.
- **"I don't know" must not equal "I don't know".** If a digest of the artifacts can't be made, the code returns a *unique* text. With a fixed text like `"error"`, two failures would look equal, and a wrong result would be accepted.

### Soft frames, faces and eyes

These hold one small record per photo. The signature contains the file's size and date, the version of the method, and the model. When the method improves, its version is raised, and old records are ignored.

The burst analysis stores only the *standard* ranking. The ranking of a burst you have checked for soft frames is built again from the soft-frame records when the folder opens. See [Burst checks]({{< relref "/docs/bursts/checks.md" >}}#ranking-a-checked-burst).

## Deleting caches

**Delete Cache** in Settings removes more than files that can quickly be made again. [The file reference]({{< relref "/docs/basics/filereadandwrite.md" >}}#two-delete-buttons-in-settings) lists what goes and what stays. It first stops the open folder's analysis with `cancelAndResetBurstAnalysis()`. Otherwise the running analysis would write its result back a moment later.

Close-up regions are view preferences and are not deleted.

## What the limits do not cover

The two memory limits cover thumbnails. They do not limit the app's total memory. Full-size images on screen, a RAW decode in progress and AI models come in addition. Decoding a 50-megapixel photo needs 200 MB for a moment, whatever the limits say.

## Rules to keep

- Put everything a result depends on into its key.
- Raise the version when the meaning of stored data changes.
- No key, no caching.
- Keep only finished images that are never changed.
- Change memory caches only through `TrackedThumbnailCache`.
- Add a new cache to the size shown in Settings and to **Delete Cache**.

## Try it

RawCull gets a setting *Show thumbnails in black and white*. What goes wrong if you only change the drawing code before the image is cached? Which part of the key would you add?

**Tests:** [ThumbnailCacheIdentityTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/ThumbnailCacheIdentityTests.swift), [DiskCacheAndScanAdmissionTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/DiskCacheAndScanAdmissionTests.swift), [CacheKeyEncodingFailureTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/CacheKeyEncodingFailureTests.swift), [PerFileAnalysisArtifactStoreTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/PerFileAnalysisArtifactStoreTests.swift) and [RAWPreviewRendererTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/RAWPreviewRendererTests.swift).

---

← Previous: [Concurrency]({{< relref "/docs/speed/concurrency.md" >}}) · Next: [Synchronizing Cache Storage and Accounting]({{< relref "/docs/speed/cache-accounting.md" >}}) →
