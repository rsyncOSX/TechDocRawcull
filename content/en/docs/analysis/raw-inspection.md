+++
aliases = ["/docs/raw-inspection/"]
weight = 10
author = "Thomas Evensen"
title = "RAW Formats and Exposure Inspection"
date = "2026-10-22"
lastmod = "2026-12-30"
description = "Distinguish extension admission, macOS decoding, embedded export, RAW development and display-referred exposure inspection."
mermaid = true
reviewed_commit = "de69823f0732a976e574f6198c9cd54f6dad11fb"
reviewed_version = "3.5.6"
reviewed_build = 499
reviewed_on = "2026-12-30"
review_scope = "Read in full against the source at 3.5.6 build 499 and rewritten as a learning chapter. Earlier reviews are in the review record."
+++

**You will learn** what "opening a RAW file" can mean, which picture RawCull uses where, and how the exposure tool works without changing anything.

**Read these files in order:** [RawFormatRegistry.swift](https://github.com/rsyncOSX/RawParserKit/blob/26df4abc2178d5c07d08f3883d84d0648f5141d3/Sources/RawParserKit/RawFormatRegistry.swift), [GenericRawFormat.swift](https://github.com/rsyncOSX/RawParserKit/blob/26df4abc2178d5c07d08f3883d84d0648f5141d3/Sources/RawParserKit/GenericRawFormat.swift), [ZoomPreviewHandler.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Model/Handlers/ZoomPreviewHandler.swift), [RAWPreviewRenderer.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Model/Handlers/RAWPreviewRenderer.swift), [ZoomSessionModel.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Model/ViewModels/ZoomSessionModel.swift).

## A RAW file contains several pictures

`DSC0419.ARW` is a container, a bit like a folder:

| Part | What it is | Time to show |
| --- | --- | --- |
| Small thumbnail | A tiny JPEG for the camera's own display | Very short |
| Embedded preview | A large JPEG with the camera's colours and sharpening | Short |
| Sensor data | One brightness value per pixel, no colours yet | Long: it must be *developed* |
| Metadata | Time, exposure, lens, focus point | Very short |

Most of the time RawCull shows the embedded JPEG. It is quick, and it looks as the camera intended. Developing is for when you want to see what the sensor really recorded.

## From extension to decoder

`RawFormatRegistry` finds the right handler from the file's extension:

| Handler | Extensions | Knows |
| --- | --- | --- |
| `SonyRawFormat` | `arw` | Sony's private tags and previews |
| `NikonRawFormat` | `nef` | Nikon's private tags and previews |
| `DNGRawFormat` | `dng` | Adobe's open format |
| `GenericRawFormat` | `cr2`, `cr3`, `raf`, `orf`, `rw2` and about 20 more | Only what macOS can tell |

**An extension is an invitation, not a guarantee.** RawCull lists a `.cr3`, and then asks macOS to decode it. A camera newer than your macOS version can fail. The list says what RawCull will *try*.

The generic handler has no focus point of its own. RawCull can still find one if the camera wrote the standard EXIF field for it. See [the next page]({{< relref "/docs/analysis/sonymakernoteparser.md" >}}).

## Which picture is used where?

| Where | Picture |
| --- | --- |
| Grid | Thumbnail |
| Zoom, comparison and burst, **JPG** | A JPG file beside the RAW, or the embedded preview |
| The same views, **RAW** | Developed by macOS |
| Sharpness scoring | A reduced preview, or RAW if you choose it |
| Soft-frame check | The full-size embedded preview |
| JPG export | The camera's JPEG data |

Export reads the JPEG bytes directly and supports only ARW, NEF and DNG. That RawCull can *show* a file does not mean it can export its JPG.

## Developing in just the right size

A Sony photo of 9984 × 6656 pixels takes several seconds to develop. A window 1500 points wide on a Retina display shows 3000 pixels, so most of the work is wasted.

`RAWPreviewSizing` finds the size from the window, rounded *up* to a step of 256:

```swift
let pixels = ceil(max(viewport.width, viewport.height) * displayScale / 256) * 256
```

**Example.** 1500 × 1000 points at 2× is 3000 pixels, rounded up to 3072. The scale is 3072 / 9984 = 0.31, so RawCull develops about a tenth of the pixels.

Why steps? If you resize the window slightly, the same step is used, and the finished picture can be found in the cache.

When you zoom in, that is not enough. RawCull then develops in full size, and keeps showing the smaller picture until the new one is ready. The label tells you which one you see: *RAW Preview* or *RAW Full detail*. The time beside it is how long you waited for the picture, including reading it from a cache.

`RAWPreviewRenderer` is an actor, so only one RAW is developed at a time. It asks macOS for version 9 of its RAW engine if the camera is supported, or else uses the standard one. [Performance]({{< relref "/docs/speed/performance.md" >}}#case-study-1-a-raw-preview-in-the-right-size) has the measurements.

## Exposure inspection

A bird against a bright sky is nearly black. Is there detail in the feathers? The exposure tool answers without starting an editor.

1. `ZoomSessionModel` remembers how things are: JPG or RAW, exposure, warnings.
2. It switches to RAW, since a JPEG has already thrown the dark tones away.
3. You drag the slider between −5 and +5 EV. While you drag only the number changes. The picture is developed when you let go.
4. Close it or press **Escape**, and everything is as before.

Nothing is saved. No sidecar is written, and export is not affected. While the tool is open, keys for rating and next photo are blocked. You might otherwise rate a photo by how it looks at +3 EV.

The renderer adds a little help for judging: lifted shadows, restored highlights where macOS supports it, and slightly reduced highlights. So this is an *inspection picture*, not how the photo will look in your editor.

## What do the warnings tell?

| Tool | Marks a pixel as too bright when | Too dark when |
| --- | --- | --- |
| Overlay in the photo | **All** three channels are 254 or more | All three are 1 or less |
| Histogram's percentage | **Any** channel is 254 or more | Any is 1 or less |

**Example.** A deep red flower has the values (255, 30, 20). Red is full. The histogram counts it, because detail in the red channel may be lost. The overlay doesn't mark it, since it isn't white. Both are right; they answer different questions.

Both look at the picture *on screen*, after developing. They can't prove that the sensor itself was overexposed. Move the slider down, and see if detail appears.

## Rules to keep

- Say which picture you mean: thumbnail, embedded, developed or inspection.
- Don't measure on one picture and draw the conclusion about another.
- An inspection picture must never reach the export or the disk cache.
- Ask the size of the *window* before you develop.
- A new extension in the list is no proof that the camera works.

## Try it

Open a photo in zoom, choose RAW and read the label. Zoom in, wait for *RAW Full detail*, then zoom out again. Is the time shorter now? Find the two cache keys in `RAWPreviewCache.Key` that explain it.

**Tests:** [RAWPreviewRendererTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/RAWPreviewRendererTests.swift), [ZoomSessionModelTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/ZoomSessionModelTests.swift), [ZoomKeyboardControllerTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/ZoomKeyboardControllerTests.swift), [RawImageLoadingIntegrationTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/RawImageLoadingIntegrationTests.swift). They use artificial files, so they say nothing about a particular camera.

---

← Previous: [Performance Measurement]({{< relref "/docs/speed/performance.md" >}}) · Next: [Sony, Nikon, and DNG Metadata Parsers]({{< relref "/docs/analysis/sonymakernoteparser.md" >}}) →
