+++
aliases = ["/docs/thumbnail/"]
weight = 30
author = "Thomas Evensen"
title = "Thumbnails and Scan Pipeline"
date = "2026-07-15"
lastmod = "2026-12-30"
tags = ["thumbnails", "scan", "ARW", "NEF", "extraction"]
categories = ["technical details"]
mermaid = true
reviewed_commit = "de69823f0732a976e574f6198c9cd54f6dad11fb"
reviewed_version = "3.5.6"
reviewed_build = 499
reviewed_on = "2026-12-30"
review_scope = "Read in full against the source at 3.5.6 build 499 and rewritten as a learning chapter. Earlier reviews are in the review record."
+++

**You will learn** how RawCull shows thousands of RAW photos quickly: which picture it decodes, where it keeps it, and how scrolling and background work share the machine.

**Read these files in order:** [ScanAndCreateThumbnails.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Actors/ScanAndCreateThumbnails.swift), [ThumbnailLoader.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Actors/ThumbnailLoader.swift), [ThumbnailPreloadGate.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Actors/ThumbnailPreloadGate.swift), [RequestThumbnail.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Actors/RequestThumbnail.swift), [ThumbnailCacheKey.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Model/Cache/ThumbnailCacheKey.swift).

## The problem in numbers

A 50-megapixel image in memory needs about 50,000,000 × 4 bytes = 200 MB. Ten of them fill 2 GB. A 200 × 133 pixel thumbnail needs about 0.1 MB, so two thousand of those fit in the same space as one full image.

RawCull therefore never keeps full images for browsing. It works with three sizes:

| Size | Used for | Kept in |
| --- | --- | --- |
| 200 px | The grid | Memory |
| Preview size from Settings | The large thumbnail view, analysis | Memory and disk |
| Full size | Zoom, comparison, close-ups | Disk, and memory only while shown |

It also avoids developing the RAW data. The camera has stored a finished JPG inside the file, and reading that is many times faster.

## Two paths to the same picture

```mermaid
flowchart TD
    subgraph Background
      P["ScanAndCreateThumbnails<br/>walks the whole folder"]
    end
    subgraph Demand
      G["Grid cell on screen"] --> L["ThumbnailLoader<br/>at most 6 at a time"]
      L --> R["RequestThumbnail"]
    end
    P --> GC["Grid cache, 200 px"]
    P --> DC["Disk cache, JPEG"]
    G --> GC
    R --> PC["Preview cache, memory"]
    R --> DC
    L -. "waits for a file the preload is about to read" .-> P
```

- The **preload** warms the caches for the entire folder.
- **Demand** loads exactly what a visible view asks for.

**One rule separates them: the preload never puts an image in the preview cache.** Suppose it did. It walks from the first file to the last, so while you study photo 40, the preload would be adding photos 800, 801 and 802, and pushing 40 out. Only what you look at may enter that cache.

## The preload, one file at a time

For each file the preload tries three sources, from cheap to expensive:

1. the preview cache in memory;
2. the disk cache;
3. the RAW file itself, through `RawImageLoading.thumbnailImage`.

Whichever answers, a 200 px copy goes to the grid cache. When the RAW file had to be read, the image is also encoded as JPEG and saved to disk.

At most `min(4, cores / 2)` files are in progress. A worker keeps its place until its disk write has finished. That matters on a slow disk: if workers handed over the write and moved on, finished images would pile up in memory faster than the disk could take them.

After a decode the cache key is computed again. If you saved over the file in the meantime, the key differs and the result is thrown away.

## The gate: don't do the same work twice

Imagine the preload is at file 200 when you scroll to file 1,500. The grid cell finds nothing in the cache. If it started its own decode, the preload would soon do the same work again.

`ThumbnailPreloadGate` settles this per file. The preload calls `begin(catalogURL:)`, then `finished(sourceURL:sessionID:)` for each file, and `end(_:)` at the end. A grid cell that misses asks the gate:

| Situation | The cell |
| --- | --- |
| The file is in the folder being preloaded, and not yet done | Waits for *that file* |
| The preload has finished that file | Continues, and finds it in the cache |
| The preload tried the file and failed | Continues, and tries again itself |
| The file is in another folder, or no preload is running | Continues at once |

Only grid cells use the gate. Zoom, AI indexing and search never wait here.

## Six slots, handed over

`ThumbnailLoader` lets six demand loads run at once. A seventh waits in a queue. When a load ends, the slot goes *directly* to the first waiter:

```swift
if let next = pendingContinuations.first {
    pendingContinuations.removeFirst()
    next.continuation.resume(returning: .granted)
    return
}
activeTasks = max(activeTasks - 1, 0)
```

The count is not lowered when somebody is waiting. If it were, a new caller could take the free slot before the waiter woke up. Then seven loads would run, and the waiter could wait forever while others passed it.

A cell that scrolls away cancels its task, and its place in the queue is removed.

## Which size is wanted?

A caller can pass `0`, which means "the preview size from Settings". `resolvedTargetSize(_:)` turns it into a real number **before** the grid cache is checked. Otherwise `0 <= 200` would be true, and a small grid image would answer a request for a large one.

## `RequestThumbnail`: many askers, one decode

If the list and the inspector ask for the same photo at the same time, only one decode should run. Requests with the same `ThumbnailCacheKey` share one producer. Each caller waits separately, so one can give up without stopping the others. The producer is cancelled only when nobody is waiting any more.

## What makes a cached picture valid?

The simplest key is the path. It is also wrong: edit a file, save it under the same name, and the cache shows the old picture.

```text
ThumbnailCacheKey
  source:       path + file size + modification date
  purpose:      grid or preview
  size:         requested pixels
  orientation:  how the image is turned upright
  schema:       version of the format
```

| You do this | Part that changes | Result |
| --- | --- | --- |
| Replace the file | Size or date | Decoded again |
| Change the preview size in Settings | Size | Decoded again |
| Update to a RawCull that turns images differently | Schema | All old entries are ignored |

If the size or date cannot be read, there is no key. The image is still shown, but not reused. A slow answer is better than a wrong one.

## The last check, in the view

A grid cell can be reused for another photo while it loads. `ThumbnailPresentationModel` clears the picture when the URL changes, and gives each load a `UUID`. A late result is dropped unless its `UUID` is still the current one. So there are three separate protections: the *key* keeps wrong files out of the cache, *sharing* avoids double work, and the *generation* keeps an old picture out of a new cell.

## Full-size images

Zoom and comparison need all pixels, and have their own path and disk cache.

```mermaid
flowchart TD
    A["Zoom or comparison"] --> B{"Which source?"}
    B -->|"Thumbnail"| C["RequestThumbnail"]
    B -->|"JPG"| D["FullSizePreviewLoader"]
    B -->|"RAW"| E["ZoomPreviewHandler"]
    D --> F{"DSC0419.jpg beside the RAW?"}
    F -->|yes| G["Use it"]
    F -->|no| H{"In the full-size disk cache?"}
    H -->|yes| I["Use it"]
    H -->|no| J["Extract the embedded JPG and cache it"]
    E --> L["Developed RAW, cached as its own variant"]
```

What is written to the full-size cache depends on the source:

- **Embedded JPG:** the camera's own bytes, when they have the same dimensions as the image shown. Copying them loses nothing. Only when no such bytes are found is the image encoded again, at quality 0.85.
- **Developed RAW:** a JPEG at quality 1.0, stored under a separate variant name.

[RAW formats and exposure inspection]({{< relref "/docs/analysis/raw-inspection.md" >}}) explains when RAW development uses a smaller preview.

## Which files count as RAW?

`RawFormatRegistry` in [RawParserKit]({{< relref "/docs/reference/packages/rawparserkit.md" >}}) decides. Sony ARW, Nikon NEF and Adobe DNG have their own readers. Canon, Fujifilm, Olympus, Panasonic and others are read by `GenericRawFormat`, as well as macOS can. Being on the list means RawCull will try. It does not promise that your macOS version knows a brand-new camera.

The app never calls these readers directly. It uses the `RawImageLoading` protocol, whose live version is `RawParserKitImageLoader`. Tests give a fake loader that answers immediately, or never, and need no RAW files.

That adapter also turns the camera's focus point upright, once. Cameras store it in sensor coordinates, so for a portrait photo it would otherwise be on the wrong side. Everything after the scan can use `FileItem.afFocusNormalized` as it is.

## Memory pressure

Both memory caches have a limit in bytes. When macOS warns about memory, the limits shrink to 60 %, but not below 50 MiB for previews and 16 MiB for the grid. When the situation is critical, both caches are emptied. See [Cache system]({{< relref "/docs/speed/cache.md" >}}).

## Rules to keep

- The preload must not fill the preview cache.
- Only grid misses in the folder being preloaded may wait at the gate.
- Use the complete `ThumbnailCacheKey` for memory, disk and sharing. Never fall back to the path.
- Raise the schema version when the meaning of a stored image changes.
- Turn images into `Data` before they leave their actor.
- Changing one limit does not change the others: the scan, the preload, demand loads and export each have their own.

## Try it

Follow a grid cell for a file the preload has not reached yet. Which function wakes it, and where does its picture then come from?

**Tests**

| Test file | What it protects |
| --- | --- |
| [ThumbnailLoaderConcurrencyTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/ThumbnailLoaderConcurrencyTests.swift) | Six slots, handover and cancellation |
| [ThumbnailPreloadGateTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/ThumbnailPreloadGateTests.swift) | Waiting per file |
| [ThumbnailPreloadSaveOwnershipTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/ThumbnailPreloadSaveOwnershipTests.swift) | A worker waits for its disk write |
| [ThumbnailCacheIdentityTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/ThumbnailCacheIdentityTests.swift) | A replaced file is a new file |
| [ThumbnailPresentationModelTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/ThumbnailPresentationModelTests.swift) | No late picture in a reused cell |
| [DiskCacheAndScanAdmissionTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/DiskCacheAndScanAdmissionTests.swift) | Damaged cache files, scan limits |

---

← Previous: [Opening a Catalog]({{< relref "/docs/basics/opening-a-catalog.md" >}}) · Next: [Viewer Architecture and Keyboard Ownership]({{< relref "/docs/basics/viewer-architecture.md" >}}) →
