+++
aliases = ["/docs/sonymakernoteparser/"]
weight = 20
author = "Thomas Evensen"
title = "Sony, Nikon, and DNG Metadata Parsers"
date = "2026-08-21"
lastmod = "2026-12-30"
tags = ["focus points", "sony", "nikon", "dng", "arw", "nef", "parser"]
categories = ["technical details"]
mermaid = true
reviewed_commit = "de69823f0732a976e574f6198c9cd54f6dad11fb"
reviewed_version = "3.5.6"
reviewed_build = 499
reviewed_on = "2026-12-30"
review_scope = "Read in full against the source at 3.5.6 build 499 and rewritten as a learning chapter. Earlier reviews are in the review record."
+++

**You will learn** how RawCull finds the camera's focus point in a RAW file, why it has to be rotated, and how a parser reads a file it can't trust.

**Read these files in order:** [RawFormat.swift](https://github.com/rsyncOSX/RawParserKit/blob/26df4abc2178d5c07d08f3883d84d0648f5141d3/Sources/RawParserKit/RawFormat.swift), [SonyMakerNoteParser.swift](https://github.com/rsyncOSX/RawParserKit/blob/26df4abc2178d5c07d08f3883d84d0648f5141d3/Sources/RawParserKit/SonyMakerNoteParser.swift), [RawImageLoading.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Model/RawImageLoading.swift), [AFPointOrientation.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Model/AFPointOrientation.swift).

## Where is it hidden?

Time and exposure are stored in open, standardized fields (EXIF). The focus point usually isn't. Each maker keeps it in a private area, the **MakerNote**, in its own format and without public documentation.

A RAW file from these cameras is built like TIFF: a table with numbered entries, where an entry can point to another table. For Sony the path is:

```mermaid
flowchart LR
    A["File header"] --> B["IFD0: main table"]
    B --> C["EXIF table"]
    C --> D["Sony MakerNote"]
    D --> E["Tag 0x2027: FocusLocation"]
    E --> F["width height x y"]
```

| Format | What the parser looks for |
| --- | --- |
| Sony ARW | `FocusLocation`, tag `0x2027` |
| Nikon NEF | `AFInfo2`, tag `0x00B7`, in a known layout |
| Adobe DNG | The same information where the file carries it |
| Others | Nothing private |

## One simple answer

However complicated the way there is, every parser returns the same four numbers:

```text
imageWidth imageHeight focusX focusY
```

**Example.** `"6000 4000 3000 2000"` gives (3000 / 6000, 2000 / 4000) = (0.5, 0.5): the middle. As fractions, the point fits an image of any size, from a 200 px thumbnail to the full photo.

`RawFocusPoint` checks that there are four numbers, that width and height are above zero, and that the result is between 0 and 1. Anything else is *no point*. A missing point is normal and handled everywhere. A *wrong* point would make the scoring measure the background.

## Turn it once

The camera writes the point as if the photo were always landscape. RawCull shows portrait photos upright. If nobody rotates the point, it ends up in the wrong place.

**Example.** You turn the camera to portrait (EXIF orientation 6). The camera writes (0.25, 0.40):

```swift
case 6: CGPoint(x: 1 - y, y: x)
```

The point in the upright photo is (1 − 0.40, 0.25) = (0.60, 0.25).

This happens in exactly *one* place, in the adapter `RawParserKitImageLoader`, as the metadata is read. From there all code uses upright coordinates: overlay, scoring, close-ups, soft-frame check. If every view had to do it, one would forget, and another would do it twice.

The parser package does *not* rotate. It reports what the camera wrote. That makes it easy to test against a known file.

## When there is no private tag

RawCull tries, in this order:

1. The format's own tag.
2. The standard EXIF field `SubjectArea`, where the first two numbers are x and y.
3. A file `focuspoints.json` in the folder, but only if *no* file in the whole folder gave a point.

The third is for older setups, and is all or nothing. It gives points to draw in the overlay, but not `afFocusNormalized`, which the scoring uses. If just one photo has a point of its own, the JSON file is ignored.

### A point that isn't one

A Sony camera without focus lock records the exact middle of the frame. That looks like a real point. The soft-frame check recognizes it (within 0.003 of the middle) and treats it as missing. See [Subject outline]({{< relref "/docs/analysis/subject-outline.md" >}}).

## Reading a file you can't trust

The file may be damaged, half copied or made by an unknown camera. A table entry that says "the data is at position 4,000,000,000" must not crash the app. Good parser code follows these rules:

- **Check before each read** that position plus length is within the file.
- **Respect the byte order.** The header says whether the smallest byte comes first. `0x2027` read the wrong way is `0x2720`, another tag.
- **Limit the number of steps.** A table that points to itself would loop forever.
- **Read little first.** The parser reads the start of the file, and the rest only if needed.
- **Unknown means `nil`**, never a guess. A new version of Nikon's `AFInfo2` can have the numbers in other places.

The parsers have no state. They are plain functions from bytes to an answer, and any task can call them.

## The same tables, other uses

Finding the embedded JPEGs uses the same way through the file. In DNG, a table entry says whether an image is a preview or the photo itself. That matters, because the sensor data can *also* be compressed as JPEG. Without that check, the "largest JPEG" could be raw sensor data.

The parsers also give the readable name of the compression and the size class (L, M, S), which depends on the camera.

## Adding a format

1. Decide first if you need it. The generic handler already gives thumbnails and previews when macOS knows the camera. A dedicated one is worth it for the focus point or the maker's own previews.
2. Write a type that follows `RawFormat`, and register it in `RawFormatRegistry`.
3. Return the four numbers. Don't rotate.
4. Test with bytes that you build yourself: correct, cut off, wrong byte order, unknown version, missing tag.
5. Check in the app that the marker is in the right place, also in a *portrait* photo.

## Try it

A photo has orientation 8. The camera wrote (0.25, 0.40). Where is the point in the upright photo? (Look up `case 8`: the answer is (0.40, 0.75).)

**Tests:** [SonyMakerNoteParserTests](https://github.com/rsyncOSX/RawParserKit/blob/26df4abc2178d5c07d08f3883d84d0648f5141d3/Tests/RawParserKitTests/SonyMakerNoteParserTests.swift), [NikonMakerNoteParserTests](https://github.com/rsyncOSX/RawParserKit/blob/26df4abc2178d5c07d08f3883d84d0648f5141d3/Tests/RawParserKitTests/NikonMakerNoteParserTests.swift), [DNGMakerNoteParserTests](https://github.com/rsyncOSX/RawParserKit/blob/26df4abc2178d5c07d08f3883d84d0648f5141d3/Tests/RawParserKitTests/DNGMakerNoteParserTests.swift) and [AFPointOrientationTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/AFPointOrientationTests.swift).

---

← Previous: [RAW Formats and Exposure Inspection]({{< relref "/docs/analysis/raw-inspection.md" >}}) · Next: [Focus Mask and Sharpness]({{< relref "/docs/analysis/focusmask.md" >}}) →
