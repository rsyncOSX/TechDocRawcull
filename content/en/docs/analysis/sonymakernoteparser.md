+++
aliases = ["/docs/sonymakernoteparser/"]
weight = 20
author = "Thomas Evensen"
title = "Sony, Nikon, and DNG Metadata Parsers"
date = "2026-08-21"
lastmod = "2026-11-25"
tags = ["focus points", "sony", "nikon", "dng", "arw", "nef", "parser"]
categories = ["technical details"]
mermaid = true
reviewed_commit = "d899e03620a101804e97788cdf5141a64b5f1d4d"
reviewed_version = "3.5.5"
reviewed_build = 495
reviewed_on = "2026-12-23"
review_scope = "Checked against 3.5.5 build 495 at d899e036: build 495 changes, names, source links and package versions, and moved into the new structure; not re-read claim by claim. Before that: Delta-verified against 3.5.4 build 492 at 09d7be69 (head-based soft frames, Z in the zoom view): nothing this page describes changed. Before that: Delta-verified against 3.5.4 build 491 at 074359db (next step, Burst checks, ranking by the soft-frame check): nothing this page describes changed. Before that: Delta-verified against 3.5.4 build 487 at 55f630d6 (code review fixes): nothing this page describes changed. Before that: Delta-verified against 3.5.4 build 486 at fff584d1 (soft-frame check, AI assessment card): nothing this page describes changed. Before that: Delta-verified against 3.5.4 build 485 at 61b8a2b9 (re-ranking after Re-score): nothing this page describes changed. Before that: Delta-verified against 3.5.4 build 484 at 562f4350 (optional outline sharpness): nothing this page describes changed. Before that: Delta-verified against 3.5.4 build 483 at ea6a14db (scoring size, review marks, one-click burst actions, burst labels): nothing this page describes changed. Before that: Delta-verified against 3.5.4 build 482 at 02d117d4 (People Ranking for groups): nothing this page describes changed. Before that: Delta-verified against 3.5.4 build 481 at aae5c498 (review fixes and the SimilarityScoringModel refactor): nothing this page describes changed. Before that: Delta-verified against 3.5.4 build 481: RawParserKit 1.3.3 is still pinned."
+++

# Sony, Nikon, and DNG Metadata Parsers

RawParserKit `1.3.3`, revision
`26df4abc2178d5c07d08f3883d84d0648f5141d3`, provides one neutral result
shape for Sony ARW, Nikon NEF, and Adobe DNG autofocus metadata. RawCull enters
through `RawImageLoader.metadata(for:)` or `RawFormatRegistry`; diagnostics and
package tests may call a format parser directly.

## Current Source Map

| Area | RawParserKit file |
|---|---|
| Neutral format contract and registration | [Sources/RawParserKit/RawFormat.swift](https://github.com/rsyncOSX/RawParserKit/blob/26df4abc2178d5c07d08f3883d84d0648f5141d3/Sources/RawParserKit/RawFormat.swift), [RawFormatRegistry.swift](https://github.com/rsyncOSX/RawParserKit/blob/26df4abc2178d5c07d08f3883d84d0648f5141d3/Sources/RawParserKit/RawFormatRegistry.swift) |
| Normalized focus value and metadata snapshot | [Sources/RawParserKit/BrowserFocusPoint.swift](https://github.com/rsyncOSX/RawParserKit/blob/26df4abc2178d5c07d08f3883d84d0648f5141d3/Sources/RawParserKit/BrowserFocusPoint.swift), [BrowserExifInfo.swift](https://github.com/rsyncOSX/RawParserKit/blob/26df4abc2178d5c07d08f3883d84d0648f5141d3/Sources/RawParserKit/BrowserExifInfo.swift) |
| Facade and EXIF fallback | [Sources/RawParserKit/RawImageLoader.swift](https://github.com/rsyncOSX/RawParserKit/blob/26df4abc2178d5c07d08f3883d84d0648f5141d3/Sources/RawParserKit/RawImageLoader.swift) |
| Sony | [SonyMakerNoteParser.swift](https://github.com/rsyncOSX/RawParserKit/blob/26df4abc2178d5c07d08f3883d84d0648f5141d3/Sources/RawParserKit/SonyMakerNoteParser.swift), [SonyRawFormat.swift](https://github.com/rsyncOSX/RawParserKit/blob/26df4abc2178d5c07d08f3883d84d0648f5141d3/Sources/RawParserKit/SonyRawFormat.swift), [SonyThumbnailExtractor.swift](https://github.com/rsyncOSX/RawParserKit/blob/26df4abc2178d5c07d08f3883d84d0648f5141d3/Sources/RawParserKit/SonyThumbnailExtractor.swift), `SonyEmbeddedJPEGExtractor` |
| Nikon | [NikonMakerNoteParser.swift](https://github.com/rsyncOSX/RawParserKit/blob/26df4abc2178d5c07d08f3883d84d0648f5141d3/Sources/RawParserKit/NikonMakerNoteParser.swift), [NikonRawFormat.swift](https://github.com/rsyncOSX/RawParserKit/blob/26df4abc2178d5c07d08f3883d84d0648f5141d3/Sources/RawParserKit/NikonRawFormat.swift), [NikonThumbnailExtractor.swift](https://github.com/rsyncOSX/RawParserKit/blob/26df4abc2178d5c07d08f3883d84d0648f5141d3/Sources/RawParserKit/NikonThumbnailExtractor.swift), `NikonEmbeddedJPEGExtractor` |
| DNG | [DNGMakerNoteParser.swift](https://github.com/rsyncOSX/RawParserKit/blob/26df4abc2178d5c07d08f3883d84d0648f5141d3/Sources/RawParserKit/DNGMakerNoteParser.swift), [DNGRawFormat.swift](https://github.com/rsyncOSX/RawParserKit/blob/26df4abc2178d5c07d08f3883d84d0648f5141d3/Sources/RawParserKit/DNGRawFormat.swift), [DNGThumbnailExtractor.swift](https://github.com/rsyncOSX/RawParserKit/blob/26df4abc2178d5c07d08f3883d84d0648f5141d3/Sources/RawParserKit/DNGThumbnailExtractor.swift), [DNEmbeddedJPEGExtractor.swift](https://github.com/rsyncOSX/RawParserKit/blob/26df4abc2178d5c07d08f3883d84d0648f5141d3/Sources/RawParserKit/DNEmbeddedJPEGExtractor.swift) |
| RawCull consumer | [RawCull/Model/RawImageLoading.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Model/RawImageLoading.swift), [RawCull/Actors/ScanFiles.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Actors/ScanFiles.swift) |

`RawFormatRegistry.all` registers `SonyRawFormat` for `.arw`, `NikonRawFormat`
for `.nef`, `DNGRawFormat` for `.dng`, and `GenericRawFormat` for the remaining
extensions. Each conformer supplies focus-point
parsing, thumbnail and embedded-preview extraction, compression labels, and RAW
size thresholds.

## Shared Focus Contract

All three parser paths return:

```text
imageWidth imageHeight focusX focusY
```

`RawFocusPoint` validates four numbers, positive dimensions, and normalized
coordinates in `0...1`. The RawCull adapter converts that value to `CGPoint` for
`FileItem.afFocusNormalized` while retaining the four-number compatibility
string for the focus overlay.

There is one coordinate rule to remember. Cameras record the AF point in **sensor**
coordinates, as if the photo were always landscape. RawCull decodes every image
**upright**. The adapter reads the EXIF orientation and applies
`AFPointOrientation.oriented(_:orientation:)` to the point, and swaps width and
height in the string for orientations 5–8. A portrait frame with orientation 6 and a
sensor point of `(0.25, 0.40)` becomes `(0.60, 0.25)`:

```swift
case 6: CGPoint(x: 1 - y, y: x)   // (1 - 0.40, 0.25)
```

The parser package stays out of this. It reports what the camera wrote. Rotating at
one boundary, the adapter, means no view or analysis step has to remember to do it,
and none can do it twice.

```mermaid
flowchart LR
    Parser["ARW / NEF / DNG parser"] --> Format["RawFormat.focusLocation"]
    Format --> Meta["RawImageLoader metadata + RawFocusPoint"]
    Meta --> Adapter["RawParserKitImageLoader"]
    Adapter --> Item["FileItem.afFocusNormalized"]
    Adapter --> Overlay["FocusPointsModel and overlay"]
    Item --> Analysis["focus evidence and ranking"]
```

For example, `"6000 4000 3000 2000"` normalizes to `(0.5, 0.5)`. A Nikon
AFInfo2 value such as `"8256 5504 2064 1376"` normalizes to `(0.25, 0.25)`.
The examples describe the contract; package tests use synthetic TIFF/MakerNote
structures rather than camera files.

## Fallback Order

`RawImageLoader.metadata(for:)` asks the registered format for a focus location
first. If none is produced, it reads `kCGImagePropertyExifSubjectArea`, treats
the first two numbers as pixel X/Y, and normalizes them against image width and
height. Invalid dimensions or out-of-range values produce no point.

RawCull then has a catalog-wide compatibility fallback: `ScanFiles` reads
`focuspoints.json` only when the entire native-point collection is empty. If
even one file has a native MakerNote or EXIF point, JSON is not merged into the
partly populated result. JSON supplies overlay compatibility data; it does not
retroactively populate every `FileItem.afFocusNormalized`.

## Format-Specific Parsing

- Sony follows TIFF IFD0 to EXIF and the Sony MakerNote IFD, including
  FocusLocation `0x2027`, and reports embedded JPEG candidates.
- Nikon validates the Type-3 MakerNote and reads supported AFInfo2 `0x00B7`
  layouts. Unsupported layouts return `nil`.
- DNG walks TIFF IFD0 and SubIFDs. Standards-classified files use
  `NewSubFileType` plus `Compression` to distinguish thumbnails/previews from
  JPEG-compressed raw strips. Files without `NewSubFileType` retain a positional
  fallback. DNG compression labels include uncompressed, JPEG, Deflate,
  PackBits, Lossy DNG, and JPEG XL.

The DNG container is camera-neutral, so its size classes use generic megapixel
thresholds with overrides for known high-resolution, full-frame, and smaller
sensor camera families.

## Tests At The Pinned Revision

| Test | Contract |
|---|---|
| [SonyMakerNoteParserTests.swift](https://github.com/rsyncOSX/RawParserKit/blob/26df4abc2178d5c07d08f3883d84d0648f5141d3/Tests/RawParserKitTests/SonyMakerNoteParserTests.swift) | Sony focus tags, offsets, malformed input, and embedded JPEG discovery |
| [NikonMakerNoteParserTests.swift](https://github.com/rsyncOSX/RawParserKit/blob/26df4abc2178d5c07d08f3883d84d0648f5141d3/Tests/RawParserKitTests/NikonMakerNoteParserTests.swift) | Nikon Type-3/AFInfo2 layouts, byte order, and embedded JPEG discovery |
| [DNGMakerNoteParserTests.swift](https://github.com/rsyncOSX/RawParserKit/blob/26df4abc2178d5c07d08f3883d84d0648f5141d3/Tests/RawParserKitTests/DNGMakerNoteParserTests.swift) | DNG TIFF/SubIFD focus and preview discovery, including malformed data |
| [DNGRawFormatTests.swift](https://github.com/rsyncOSX/RawParserKit/blob/26df4abc2178d5c07d08f3883d84d0648f5141d3/Tests/RawParserKitTests/DNGRawFormatTests.swift) | DNG compression labels, size classes, and format behavior |
| [RawFormatRegistryTests.swift](https://github.com/rsyncOSX/RawParserKit/blob/26df4abc2178d5c07d08f3883d84d0648f5141d3/Tests/RawParserKitTests/RawFormatRegistryTests.swift) | Case-insensitive ARW/NEF/DNG dispatch and unregistered formats |

## Checklist For Another RAW Format

1. Add a stateless `RawFormat` conformer with extensions, display name,
   extraction, focus location, compression labels, and size thresholds.
2. Register it in `RawFormatRegistry.all`; keep app code on the registry and
   `RawImageLoader` facade.
3. Normalize autofocus output to `"width height x y"` and prove bounds,
   endianness, truncation, missing tags, and unsupported versions are safe.
4. Add synthetic parser, registry, metadata-fallback, preview, orientation,
   cancellation, and diagnostics tests.
5. Verify the RawCull adapter maps the result into the same visual coordinate
   system and preserves the catalog-wide JSON fallback rule.

## Generic RAW metadata does not add a vendor parser

The registry also includes
[GenericRawFormat.swift](https://github.com/rsyncOSX/RawParserKit/blob/26df4abc2178d5c07d08f3883d84d0648f5141d3/Sources/RawParserKit/GenericRawFormat.swift).
Its `focusLocation` returns nil; standard EXIF SubjectArea may still supply a
normalized point through the facade. The three dedicated binary parser paths
above remain separate. Before writing another vendor parser, decide whether
ImageIO-only support is enough or whether AF locations, container offsets and
body-specific metadata require a dedicated conformer. See
[RAW Formats and Exposure Inspection]({{< relref "/docs/analysis/raw-inspection.md" >}}).

---

← Previous: [RAW Formats and Exposure Inspection]({{< relref "/docs/analysis/raw-inspection.md" >}}) · Next: [Focus Mask and Sharpness]({{< relref "/docs/analysis/focusmask.md" >}}) →
