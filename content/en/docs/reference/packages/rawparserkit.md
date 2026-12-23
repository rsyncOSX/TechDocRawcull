+++
aliases = ["/docs/packages/rawparserkit/"]
author = "Thomas Evensen"
title = "How RawParserKit Is Constructed"
linkTitle = "RawParserKit Architecture"
date = "2026-08-21"
lastmod = "2026-11-25"
description = "A detailed guide to RawParserKit's vendor dispatch, TIFF and MakerNote parsing, embedded previews, structured capture and exposure metadata, orientation, decode limiting, cancellation, compatibility APIs, and tests."
tags = ["raw", "arw", "nef", "dng", "makernote", "imageio", "swift-package", "architecture"]
categories = ["technical details"]
mermaid = true
weight = 40
reviewed_commit = "d899e03620a101804e97788cdf5141a64b5f1d4d"
reviewed_version = "3.5.5"
reviewed_build = 495
reviewed_on = "2026-12-23"
review_scope = "Checked against 3.5.5 build 495 at d899e036: build 495 changes, names, source links and package versions, and moved into the new structure; not re-read claim by claim. Before that: Delta-verified against 3.5.4 build 492 at 09d7be69 (head-based soft frames, Z in the zoom view): nothing this page describes changed. Before that: Delta-verified against 3.5.4 build 491 at 074359db (next step, Burst checks, ranking by the soft-frame check): nothing this page describes changed. Before that: Delta-verified against 3.5.4 build 487 at 55f630d6 (code review fixes): nothing this page describes changed. Before that: Delta-verified against 3.5.4 build 486 at fff584d1 (soft-frame check, AI assessment card): nothing this page describes changed. Before that: Delta-verified against 3.5.4 build 485 at 61b8a2b9 (re-ranking after Re-score): nothing this page describes changed. Before that: Delta-verified against 3.5.4 build 484 at 562f4350 (optional outline sharpness): nothing this page describes changed. Before that: Delta-verified against 3.5.4 build 483 at ea6a14db (scoring size, review marks, one-click burst actions, burst labels): nothing this page describes changed. Before that: Delta-verified against 3.5.4 build 482 at 02d117d4 (People Ranking for groups): nothing this page describes changed. Before that: Delta-verified against 3.5.4 build 481 at aae5c498 (review fixes and the SimilarityScoringModel refactor): nothing this page describes changed. Before that: Delta-verified against 3.5.4 build 481: the 1.3.3 pin is unchanged and the package sources were not reread."
+++

# How RawParserKit Is Constructed

> **Revision audited:** RawParserKit **1.3.3** at
> `26df4abc2178d5c07d08f3883d84d0648f5141d3`, the version RawCull 3.5.1 resolves.
> The sections on 1.3.1 to 1.3.3 at the end explain why each later part exists.

RawParserKit is RawCull's camera-file boundary. It knows how Sony ARW, Nikon
NEF, and Adobe DNG files are structured, admits other RAW extensions through macOS
decoding, how to locate their embedded JPEGs and
AF metadata, and how to turn those sources into orientation-normalized images
and display-ready metadata.

The package stops at decoding. It does not score sharpness, generate embeddings,
group bursts, cache application results, or decide which photo should be kept.

## 1. Begin With The Package Boundary

RawParserKit owns:

- vendor-neutral RAW format dispatch;
- Sony ARW, Nikon NEF, and Adobe DNG format knowledge;
- TIFF IFD and vendor MakerNote traversal;
- focus-location and embedded-JPEG offset parsing;
- RAW and rendered-image thumbnails and previews;
- source-orientation normalization;
- display-ready and numeric EXIF/RAW metadata extraction, including a structured
  capture instant and time-zone offset;
- Sony full sensor development to JPEG;
- decode task deduplication, concurrency limiting, and cooperative cancellation;
- diagnostics and staged compatibility APIs.

The host application owns:

- security-scoped URL access and sandbox bookmarks;
- directory discovery, catalogs, and source selection;
- memory and disk cache locations and eviction policy;
- image-analysis inputs and result identity;
- observable loading state, placeholders, retries, and presentation;
- ratings, burst grouping, ranking, and saved-file behavior.

RawParserKit supplies inputs to higher layers without importing them:

```mermaid
flowchart LR
    File["ARW, NEF, DNG, JPEG, PNG, or TIFF"] --> Parser["RawParserKit"]
    Parser --> Image["CGImage or NSImage"]
    Parser --> Metadata["RawImageMetadata + RawFocusPoint"]
    Image --> Host["RawCull adapters"]
    Metadata --> Host
    Host --> Analysis["PhotoAnalysisKit / PhotoAIKit"]
    Host --> Core["RawCullCore"]
```

## 2. Package Shape And Framework Boundary

[Package.swift](https://github.com/rsyncOSX/RawParserKit/blob/26df4abc2178d5c07d08f3883d84d0648f5141d3/Package.swift) declares Swift tools 6.2, Swift 6 language mode, macOS 26, one
library product, and one test target. There are no third-party package
dependencies.

The implementation uses Apple frameworks appropriate to file decoding:
Foundation, AppKit, Core Graphics, ImageIO, Core Image, OSLog, and
synchronization primitives from `os`.

Like RawCullCore, the target enables main-actor default isolation plus
`InferIsolatedConformances` and `NonisolatedNonsendingByDefault`. Pure parsing
and static format APIs opt out with `nonisolated`; the stateful loader and
limiter use actors.

The source is arranged in layers:

```text
RawImageLoader                         high-level deduplicated facade
├── RawFormatRegistry + RawFormat      vendor-neutral dispatch
│   ├── SonyRawFormat
│   ├── NikonRawFormat
│   ├── DNGRawFormat
│   └── GenericRawFormat               macOS-backed, no vendor parser
├── thumbnail and preview extractors   ImageIO + binary fallback
├── MakerNote parsers                  TIFF byte traversal
├── OrientationNormalizedImageLoader   rendered/embedded image helpers
└── cancellation + decode limiter      concurrency control
```

Callers can use the facade for normal browser behavior or a lower layer when
they need explicit control.

## 3. `RawFormat` Makes Vendor Dispatch Explicit

[Sources/RawParserKit/RawFormat.swift](https://github.com/rsyncOSX/RawParserKit/blob/26df4abc2178d5c07d08f3883d84d0648f5141d3/Sources/RawParserKit/RawFormat.swift) describes the static capabilities every
camera format supplies:

- supported filename extensions and a display name;
- thumbnail extraction;
- embedded-preview extraction;
- AF focus-location parsing;
- a readable label for compression codes;
- camera-specific megapixel thresholds for S, M, and L size classes.

Conformers are stateless enums. `RawFormatRegistry.all` currently registers:

| Conformer        | Extension | Vendor responsibilities                                                                               |
| ---------------- | --------- | ----------------------------------------------------------------------------------------------------- |
| `SonyRawFormat`  | `.arw`    | Sony extractors, MakerNote parser, compression labels, body thresholds, and full sensor JPEG creation |
| `NikonRawFormat` | `.nef`    | Nikon extractors, MakerNote parser, compression labels, and body thresholds                           |
| `DNGRawFormat`   | `.dng`    | DNG TIFF/SubIFD parser, extractors, compression labels, and generic/camera-family thresholds          |
| `GenericRawFormat` | 23 further extensions | ImageIO thumbnails and previews, standardized compression labels, generic thresholds; no MakerNote parser |

`format(for:)` lowercases a URL's extension and returns a format metatype.
Callers invoke static protocol requirements on that value without switching on
brands.

The default `rawSizeClass` implementation converts dimensions to megapixels,
obtains body-specific L and M thresholds, and returns `L`, `M`, or `S`. Unknown
bodies use a generic fallback supplied by the conformer.

This is a simple plugin architecture inside the package. Adding a camera brand
means adding a conformer and registering it, not adding vendor switches
throughout the loader.

## 4. `RawImageLoader` Is The High-Level Facade

`RawImageLoader.shared` is an actor. It offers four current operations:

| API                                   | Result                                       |
| ------------------------------------- | -------------------------------------------- |
| `thumbnail(for:maxPixelSize:)`        | An `NSImage` suitable for grids and browsers |
| `thumbnailCGImage(for:maxPixelSize:)` | The same thumbnail as `CGImage`              |
| `previewImage(for:)`                  | A larger sidecar or embedded preview         |
| `metadata(for:)`                      | A neutral `RawImageMetadata` snapshot        |

### 4.1 Deduplicate Equivalent Work

The actor stores in-flight tasks:

- thumbnails keyed by URL and requested pixel size;
- previews keyed by URL;
- metadata keyed by URL.

If another caller requests the same work while it is running, both await the
existing task. The entry is removed after completion. This prevents rapid view
updates from decoding the same large image repeatedly.

### 4.2 Bound Expensive Decodes

The facade uses two `DecodeConcurrencyLimiter` actors:

- up to six concurrent thumbnail decodes;
- up to two concurrent full-size preview decodes.

These limits control memory as much as CPU. A few full-resolution bitmaps can
consume substantially more memory than the compressed RAW files that produced
them.

### 4.3 Follow The Thumbnail Strategy

For a rendered JPEG, PNG, or TIFF, the loader asks ImageIO for an
orientation-aware thumbnail. For RAW input, it tries an embedded ImageIO
thumbnail first and then dispatches to the registered vendor extractor. The
vendor result is orientation-normalized before it becomes an `NSImage`.

### 4.4 Follow The Preview Strategy

The preview path checks for a same-basename `.jpg` sidecar first. If absent, it
tries an orientation-aware embedded preview and then the registered format's
embedded-preview extractor. Vendor output is normalized using the source
orientation.

The sidecar-first decision is host-facing convenience, not RAW parsing. A caller
that requires only bytes physically embedded in the RAW can call the format or
extractor API directly.

## 5. Metadata Is Normalized Into A Neutral Snapshot

`RawImageMetadata` contains optional display and numeric values for camera,
lens, shutter speed, exposure time in seconds, aperture, focal length in
millimeters, ISO, exposure compensation in EV, capture time, dimensions, focus
point, RAW compression label, size class, and pixel dimensions.

`RawImageLoader.metadata(for:)` combines several sources:

1. ImageIO properties from the source or a sidecar fallback;
2. TIFF make, model, compression, and display-date fields;
3. EXIF exposure time, aperture, focal length, ISO, exposure bias, lens, and
   dimensions;
4. EXIF `DateTimeOriginal`, `SubsecTimeOriginal`, and `OffsetTimeOriginal`;
5. the registered vendor MakerNote parser for an AF point;
6. EXIF subject-area coordinates when vendor focus data is unavailable;
7. vendor-specific compression labels and size-class thresholds.

`captureDate` parses the original capture timestamp as a real `Date`, preserving
variable-length fractional seconds. `OffsetTimeOriginal` accepts `Z`, `+HH:MM`,
`-HH:MM`, and compact `+HHMM`/`-HHMM` forms; the parsed offset is also retained
as `captureTimeZoneOffsetSeconds`. When the EXIF offset is missing, parsing uses
the current time zone. A missing or invalid `DateTimeOriginal` leaves
`captureDate` nil rather than substituting the TIFF display date.

`capturedAt` remains a display string and can fall back to TIFF `DateTime`.
Keeping it separate from `captureDate` prevents formatted UI text from becoming
burst-ordering evidence.

`rows` returns non-empty display label/value pairs, while `isEmpty` lets the
facade omit an empty metadata object. Numeric exposure time, aperture, focal
length, ISO, exposure compensation, width, and height remain available so hosts
do not have to parse formatted strings for analysis or domain rules.

`RawFocusPoint` stores normalized X and Y coordinates in the camera's own frame. The package
does not rotate them; the host applies EXIF orientation. Its failable focus-string
initializer accepts the common `"width height x y"` shape, checks positive
dimensions, and rejects coordinates outside `0...1`.

RawCull's `RawParserKitImageLoader` maps this parser-owned snapshot into its own
`ExifMetadata` and `RawCullFileItem` values. `ScanFiles` carries the parsed
capture instant and offset into the catalog; RawCullCore can then prefer camera
time and explicitly detect a modification-date fallback. The similar types exist
on purpose: each package owns the vocabulary at its boundary and neither must
depend on the other.

## 6. Thumbnail Extraction Prefers Embedded Work

Thumbnails should not require full RAW development when a camera already stored
a usable JPEG.

### 6.1 Sony

`SonyThumbnailExtractor` first asks `SonyMakerNoteParser` for embedded JPEG
locations and decodes a selected JPEG directly. This bypasses macOS RAW decoder
failures seen with newer ARW layouts. If the binary path cannot locate a JPEG,
it falls back to ImageIO's embedded-thumbnail behavior.

### 6.2 Nikon

`NikonThumbnailExtractor` asks ImageIO for a transformed embedded thumbnail.
Both vendor extractors then redraw into an 8-bit premultiplied sRGB bitmap using
interpolation quality derived from `qualityCost`.

### 6.3 DNG

`DNGThumbnailExtractor` follows the same cancellation-aware contract. Its
binary fallback uses `DNGMakerNoteParser` and TIFF IFD/SubIFD classification to
avoid treating JPEG-compressed raw image data as a display preview.

Both APIs run their synchronous ImageIO work through `CancellableImageIOWork`
and throw `ThumbnailError` for an invalid source, failed generation, or failed
bitmap context.

`ThumbnailSharpener` is an optional lower-level Core Image helper for producing
a sharpened preview at a requested maximum dimension. The high-level boundary
does not force sharpening on every caller.

## 7. Embedded Preview Extraction Has Two Paths

The three formats use the same building blocks in a different order.
`SonyEmbeddedJPEGExtractor` prefers the binary TIFF locator, avoiding RAW
decoder initialization on affected ARW files, then falls back to ImageIO.
`NikonEmbeddedJPEGExtractor` inspects ImageIO sub-images first and uses the
binary locator when the preview is not exposed there.

```mermaid
flowchart TD
    Source["RAW URL"] --> ImageIO["Inspect ImageIO image indexes"]
    Source --> Parser["Vendor TIFF parser"]
    ImageIO -->|usable JPEG| Decode["Decode or downsample"]
    Parser --> Offset["Absolute JPEG offset + length"]
    Offset --> Bytes["Read JPEG bytes"]
    Bytes --> Decode
    Decode --> Result["CGImage"]
```

`fullSize: true` permits a longest edge up to 8640 pixels. The normal preview
path limits large images to 4320 pixels.

The Nikon fallback prefers the full-resolution SubIFD preview for full-size
requests and IFD1 for smaller requests. Sony chooses the largest available JPEG
first, with preview and thumbnail fallbacks.

DNG prefers standards-classified preview IFDs using `NewSubFileType` and
`Compression`; files that omit `NewSubFileType` retain the positional fallback
needed by older or nonconforming writers.

Extractor-level limiters default to two concurrent operations, and a caller can
inject a shared limiter. This allows a host facade to enforce one budget across
several decode paths instead of accidentally stacking independent limits.

## 8. Sony Full-Size JPEG Creation Is Different From Extraction

`SonyRawFormat.createFullSizeJPEG(from:quality:)` does not return a
camera-embedded preview. `SonyRAWJPEGCreator` develops the ARW sensor data
through macOS `CIRAWFilter`, renders it into sRGB, and encodes JPEG data.

Quality must be in `0...1`. The operation can fail with:

- `invalidQuality`;
- `unsupportedOrInvalidRAW` when the installed macOS RAW decoder cannot develop
  that file;
- `encodingFailed`.

This distinction matters in UI and caching. An embedded preview and a developed
sensor image have different cost, pixels, appearance, and invalidation semantics
even if both are JPEG-encoded at the end.

## 9. Sony MakerNote And TIFF Parsing

Sony ARW is TIFF-based. Focus parsing follows this structure:

```text
TIFF IFD0
└── ExifIFD tag 0x8769
    └── MakerNote tag 0x927C
        └── Sony MakerNote IFD
            └── FocusLocation tag 0x2027
                (fallback: 0x204A)
```

The focus tag contains four unsigned 16-bit values: image width, image height,
X, and Y. Sony MakerNote IFD offsets are interpreted as absolute file offsets.

The production parser uses a fast path and a fallback:

- focus location reads the first 4 MB, then retries with the full file when
  necessary;
- embedded-JPEG discovery reads the first 512 KB, then retries the full file
  when no locations were found.

The embedded locator walks TIFF IFDs and returns optional absolute locations for
a small thumbnail, preview, and full JPEG. `readEmbeddedJPEGData` seeks directly
to a validated location and reads its byte range.

The fast path keeps normal scans inexpensive; the full-file fallback supports
bodies that place relevant TIFF structures near the end of the file.

## 10. Nikon MakerNote And TIFF Parsing

Nikon NEF is also TIFF-based, but modern Nikon Type-3 MakerNotes contain their
own TIFF header:

```text
TIFF IFD0
└── ExifIFD tag 0x8769
    └── MakerNote tag 0x927C
        ├── "Nikon\0" signature + version
        └── inner TIFF header
            └── Nikon IFD
                └── AFInfo2 tag 0x00B7
```

Offsets in the inner TIFF are relative to the MakerNote TIFF-header base, not
the start of the NEF file. Keeping this offset rule inside the Nikon parser
prevents a generic loader from acquiring vendor-specific exceptions.

For supported modern AFInfo2 layouts, the parser reads AF image dimensions, area
position, and area size, and returns the same `"width height x y"` shape as
Sony. The public shape lets all downstream code use one focus-point adapter.

Nikon embedded preview discovery examines Compression=6 SubIFDs referenced from
IFD0 and the IFD1 JPEG interchange fields. It returns optional locations for the
largest preview and IFD1 JPEG.

As on Sony, focus parsing starts with 4 MB and falls back to the full file.
Embedded-location parsing uses a 1 MB fast path followed by a full-file retry
when required.

### 10.1 DNG TIFF And SubIFD Parsing

DNG uses the same neutral focus-location string but has no single camera-vendor
MakerNote layout. `DNGMakerNoteParser` walks TIFF IFD0 and SubIFDs, uses standard
EXIF focus evidence when present, and exposes `DNGEmbeddedJPEGLocations` with
thumbnail, preview, and full-JPEG candidates. Standards-classified previews are
selected from TIFF `NewSubFileType` and `Compression` values; positional rules
are used only when the classification tag is absent.

`DNGRawFormat` reports container-appropriate compression names for uncompressed,
JPEG, Deflate, PackBits, Lossy DNG, and JPEG XL values. Its size-class policy is
megapixel-based with small camera-family overrides because DNG is a cross-vendor
container rather than a single body line.

## 11. Diagnostics Report The Failed Stage

The ordinary parser APIs return optionals because missing or unsupported
MakerNote data is expected during normal browsing.

For troubleshooting, each vendor also exposes diagnostic forms for focus and
embedded-JPEG lookup. `RawParserDiagnostics<Value>` contains:

- the optional parsed value;
- an ordered trace of stages and offsets checked;
- an optional final failure explanation.

This keeps logging policy outside the binary parser while allowing RawCull's
diagnostics UI to show whether failure occurred at file access, TIFF validation,
IFD lookup, MakerNote traversal, tag interpretation, or fallback.

## 12. Orientation Helpers Normalize Visual Coordinates

`OrientationNormalizedImageLoader` provides lower-level operations for rendered
URLs, encoded JPEG data, source thumbnails, embedded thumbnails, and embedded
previews.

ImageIO's transform option is used when available. The loader also implements
the eight EXIF orientation transforms, including mirrored and transposed cases,
and can read orientation from the RAW source when decoding separately extracted
JPEG data.

`SupportedFileType` enumerates `.arw`, `.nef`, `.jpeg`, `.jpg`, `.png`, `.tif`,
and `.tiff`. Its rendered-image set distinguishes sources that can be loaded
directly from formats that need RAW dispatch.

Orientation is part of the parser boundary because AF coordinates and subject
analysis must refer to the same visual image the user sees.

## 13. Cancellation And Decode Limiting Solve Different Problems

`CancellableImageIOWork` bridges a synchronous ImageIO closure to async code on
a global dispatch queue. It creates an `ImageIOCancellationToken` and uses a
locked state machine to ensure the checked continuation is resumed exactly once,
even when cancellation races completion.

Cancellation is cooperative. The token is checked before and after synchronous
framework calls and between multi-stage loops. A framework function already
executing may not stop internally, but its result is discarded when cancellation
is observed.

`DecodeConcurrencyLimiter` is an actor that solves admission control. It:

1. grants work immediately while slots are available;
2. queues additional continuations;
3. removes and resumes a cancelled waiter;
4. transfers a released slot directly to the next waiter;
5. releases the slot with `defer` when work completes.

Cancellation prevents obsolete work; limiting prevents too much valid work from
running simultaneously. The loader needs both.

## 14. RawCull Adapter And Image Ownership

RawCull depends on its own `RawImageLoading: Sendable` protocol. The
`RawParserKitImageLoader` value forwards to `RawImageLoader.shared` and performs
the package-to-app translation:

| RawCull request                       | Package facade call                   | Boundary result                                                                                                   |
| ------------------------------------- | ------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| `fileMetadata(for:)`                  | `metadata(for:)`                      | `RawImageMetadata` becomes app `ExifMetadata`, capture date/offset, EXIF orientation, and an AF point and focus string rotated to the upright image |
| `thumbnailCGImage(for:maxPixelSize:)` | `thumbnailCGImage(for:maxPixelSize:)` | `CGImage` for cache and analysis paths                                                                            |
| `thumbnailImage(for:maxPixelSize:)`   | `thumbnail(for:maxPixelSize:)`        | `NSImage` consumed by app/UI-isolated code                                                                        |
| `previewCGImage(for:)`                | `previewImage(for:)`                  | `CGImage` for the preview and analysis pipeline                                                                   |
| `embeddedPreviewJPEGData(for:matchingPixelWidth:height:)` | format-specific embedded locations | Original JPEG bytes whose pixel size matches the request                                              |

App code should enter through this facade or the vendor-neutral registry. Sony
and Nikon conformers remain implementation details except in diagnostics and
package tests.

`NSImage` and `CGImage` are framework reference objects rather than ordinary
`Sendable` values. RawCull therefore keeps their lifetime inside the actor or UI
operation that needs them. `RequestThumbnail` converts a `CGImage` to JPEG
`Data` inside its actor before starting the detached disk save; the value
crossing that task boundary is `Data`, not the image object. Prefer the
`CGImage` facade methods for background analysis and convert to presentation
objects at the presentation boundary.

## 15. Compatibility APIs Support Staged Migration

The package retains deprecated names such as:

- `BrowserExifInfo` and `BrowserFocusPoint`;
- `thumbnail200px`, `extractembeddedJPG`, and `exifInfo`;
- `JPGSonyARWExtractor` and `JPGNikonNEFExtractor`;
- `extractFullJPEG` on `RawFormat`.

Each shim forwards to a current neutral name. This lets RawCull migrate call
sites without forcing an all-at-once source break, while deprecation warnings
make the intended direction visible.

New code should use `RawImageMetadata`, `RawFocusPoint`, `thumbnail`,
`previewImage`, `metadata`, the embedded-JPEG extractors, and
`extractEmbeddedPreview`.

## 16. Test Binary Rules Without Shipping Camera Files

`Tests/RawParserKitTests/` uses Swift Testing and mostly synthetic TIFF-like
byte buffers. The suite covers:

- registry extension matching and dispatch;
- Sony focus tags, offset rules, invalid byte-order markers, fallback tags,
  embedded JPEG locations, and diagnostics;
- Nikon Type-3 MakerNote and AFInfo2 layouts, SubIFDs, IFD1 JPEGs, offset rules,
  and diagnostics;
- DNG TIFF/SubIFD classification, focus and embedded-JPEG locations,
  compression labels, size classes, and malformed-data behavior;
- direct reading of embedded JPEG bytes;
- cancellation before decode and cancellation behavior in vendor extractors;
- decode-limiter capacity;
- Sony full-size JPEG quality validation and generated JPEG properties;
- numeric exposure-time, focal-length, aperture, ISO, and exposure-compensation
  metadata;
- capture-date offsets, subsecond precision, invalid-date behavior, and offset
  parsing;
- current public naming and format-helper behavior.

Synthetic binary fixtures make edge cases reproducible and avoid committing
large proprietary ARW, NEF, and DNG samples. Framework integration is tested with
small generated images where needed.

## 17. How To Add Another Camera Vendor

Use the existing extension points:

1. Add a stateless `RawFormat` conformer with its extension and display name.
2. Implement vendor-specific thumbnail, preview, focus, compression, and
   size-class behavior.
3. Put TIFF or MakerNote byte rules in a dedicated parser, including explicit
   offset bases and bounds checks.
4. Return the common normalized focus-location string at the public boundary.
5. Add ImageIO behavior first and a binary embedded-JPEG fallback when the
   framework does not expose the preview reliably.
6. Make blocking decode stages cooperative with `CancellableImageIOWork`.
7. Register the conformer in `RawFormatRegistry.all`.
8. Add synthetic binary tests for endian, offsets, missing tags, corrupt
   lengths, and diagnostics.
9. Leave analysis, cache placement, and UI policy in their owning layers.

## Source Map

| Topic                                     | RawParserKit source                                                                  |
| ----------------------------------------- | ------------------------------------------------------------------------------------ |
| Product and concurrency settings          | [Package.swift](https://github.com/rsyncOSX/RawParserKit/blob/26df4abc2178d5c07d08f3883d84d0648f5141d3/Package.swift)                                                                      |
| Format contract and dispatch              | [Sources/RawParserKit/RawFormat.swift](https://github.com/rsyncOSX/RawParserKit/blob/26df4abc2178d5c07d08f3883d84d0648f5141d3/Sources/RawParserKit/RawFormat.swift), [RawFormatRegistry.swift](https://github.com/rsyncOSX/RawParserKit/blob/26df4abc2178d5c07d08f3883d84d0648f5141d3/Sources/RawParserKit/RawFormatRegistry.swift)                    |
| Format conformers                         | [Sources/RawParserKit/SonyRawFormat.swift](https://github.com/rsyncOSX/RawParserKit/blob/26df4abc2178d5c07d08f3883d84d0648f5141d3/Sources/RawParserKit/SonyRawFormat.swift), [NikonRawFormat.swift](https://github.com/rsyncOSX/RawParserKit/blob/26df4abc2178d5c07d08f3883d84d0648f5141d3/Sources/RawParserKit/NikonRawFormat.swift), [DNGRawFormat.swift](https://github.com/rsyncOSX/RawParserKit/blob/26df4abc2178d5c07d08f3883d84d0648f5141d3/Sources/RawParserKit/DNGRawFormat.swift) |
| High-level facade                         | [Sources/RawParserKit/RawImageLoader.swift](https://github.com/rsyncOSX/RawParserKit/blob/26df4abc2178d5c07d08f3883d84d0648f5141d3/Sources/RawParserKit/RawImageLoader.swift)                                          |
| Metadata and focus values                 | [Sources/RawParserKit/BrowserExifInfo.swift](https://github.com/rsyncOSX/RawParserKit/blob/26df4abc2178d5c07d08f3883d84d0648f5141d3/Sources/RawParserKit/BrowserExifInfo.swift), [BrowserFocusPoint.swift](https://github.com/rsyncOSX/RawParserKit/blob/26df4abc2178d5c07d08f3883d84d0648f5141d3/Sources/RawParserKit/BrowserFocusPoint.swift)              |
| Sony TIFF and MakerNote parsing           | [Sources/RawParserKit/SonyMakerNoteParser.swift](https://github.com/rsyncOSX/RawParserKit/blob/26df4abc2178d5c07d08f3883d84d0648f5141d3/Sources/RawParserKit/SonyMakerNoteParser.swift)                                     |
| Nikon TIFF and MakerNote parsing          | [Sources/RawParserKit/NikonMakerNoteParser.swift](https://github.com/rsyncOSX/RawParserKit/blob/26df4abc2178d5c07d08f3883d84d0648f5141d3/Sources/RawParserKit/NikonMakerNoteParser.swift)                                    |
| DNG TIFF and preview parsing               | [Sources/RawParserKit/DNGMakerNoteParser.swift](https://github.com/rsyncOSX/RawParserKit/blob/26df4abc2178d5c07d08f3883d84d0648f5141d3/Sources/RawParserKit/DNGMakerNoteParser.swift)                                      |
| Embedded preview extraction               | [JPGSonyARWExtractor.swift](https://github.com/rsyncOSX/RawParserKit/blob/26df4abc2178d5c07d08f3883d84d0648f5141d3/Sources/RawParserKit/JPGSonyARWExtractor.swift), [JPGNikonNEFExtractor.swift](https://github.com/rsyncOSX/RawParserKit/blob/26df4abc2178d5c07d08f3883d84d0648f5141d3/Sources/RawParserKit/JPGNikonNEFExtractor.swift), [DNEmbeddedJPEGExtractor.swift](https://github.com/rsyncOSX/RawParserKit/blob/26df4abc2178d5c07d08f3883d84d0648f5141d3/Sources/RawParserKit/DNEmbeddedJPEGExtractor.swift) |
| Thumbnail extraction                      | [SonyThumbnailExtractor.swift](https://github.com/rsyncOSX/RawParserKit/blob/26df4abc2178d5c07d08f3883d84d0648f5141d3/Sources/RawParserKit/SonyThumbnailExtractor.swift), [NikonThumbnailExtractor.swift](https://github.com/rsyncOSX/RawParserKit/blob/26df4abc2178d5c07d08f3883d84d0648f5141d3/Sources/RawParserKit/NikonThumbnailExtractor.swift), [DNGThumbnailExtractor.swift](https://github.com/rsyncOSX/RawParserKit/blob/26df4abc2178d5c07d08f3883d84d0648f5141d3/Sources/RawParserKit/DNGThumbnailExtractor.swift) |
| Full Sony sensor development              | [Sources/RawParserKit/SonyRAWJPEGCreator.swift](https://github.com/rsyncOSX/RawParserKit/blob/26df4abc2178d5c07d08f3883d84d0648f5141d3/Sources/RawParserKit/SonyRAWJPEGCreator.swift)                                      |
| Orientation and rendered files            | [Sources/RawParserKit/OrientationNormalizedImageLoader.swift](https://github.com/rsyncOSX/RawParserKit/blob/26df4abc2178d5c07d08f3883d84d0648f5141d3/Sources/RawParserKit/OrientationNormalizedImageLoader.swift)                        |
| Cancellation bridge                       | [Sources/RawParserKit/CancellableImageIOWork.swift](https://github.com/rsyncOSX/RawParserKit/blob/26df4abc2178d5c07d08f3883d84d0648f5141d3/Sources/RawParserKit/CancellableImageIOWork.swift)                                  |
| Decode admission control                  | [Sources/RawParserKit/DecodeConcurrencyLimiter.swift](https://github.com/rsyncOSX/RawParserKit/blob/26df4abc2178d5c07d08f3883d84d0648f5141d3/Sources/RawParserKit/DecodeConcurrencyLimiter.swift)                                |
| Parser diagnostics                        | [Sources/RawParserKit/RawParserDiagnostics.swift](https://github.com/rsyncOSX/RawParserKit/blob/26df4abc2178d5c07d08f3883d84d0648f5141d3/Sources/RawParserKit/RawParserDiagnostics.swift)                                    |
| Behavior and binary-fixture tests         | `Tests/RawParserKitTests/`                                                           |
| RawCull metadata adapter and catalog scan | [RawCull/Model/RawImageLoading.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Model/RawImageLoading.swift), [RawCull/Actors/ScanFiles.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Actors/ScanFiles.swift)              |

Continue from decoded images into
[How PhotoAnalysisKit Is Constructed]({{< relref "/docs/reference/packages/photoanalysiskit.md" >}}), or return to the
[package overview]({{< relref "/docs/reference/packages/_index.md" >}}).

## Version 1.3.1: explicit RAW 9 development

`RawImageLoader.thumbnail(for:maxPixelSize:useRAW9:)`, `thumbnailCGImage` and
`previewImage(for:useRAW9:)` accept an opt-in boolean, defaulting to false.
The in-flight image key includes that flag, so an embedded-preview request does
not coalesce with a RAW 9 request. [Internal/RAWDecoder.swift](https://github.com/rsyncOSX/RawParserKit/blob/26df4abc2178d5c07d08f3883d84d0648f5141d3/Sources/RawParserKit/Internal/RAWDecoder.swift) selects version9,
then version9DNG when available, and returns nil when neither can develop the
file; callers preserve their existing embedded/sidecar fallback.

The renderer caps scale to the requested longest edge without upscaling and
renders RGBA8 sRGB. `CIRAWFilter` applies source orientation. Its detached render
checks cancellation before and after work; cancellation does not interrupt a
framework call already executing. See [Tests/RawParserKitTests/RAWDecoderTests.swift](https://github.com/rsyncOSX/RawParserKit/blob/26df4abc2178d5c07d08f3883d84d0648f5141d3/Tests/RawParserKitTests/RAWDecoderTests.swift).
In RawCull, [Model/RawImageLoading.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Model/RawImageLoading.swift) adapts these APIs and retains catalog
access. Embedded export deliberately uses [EmbeddedJPGExportLoader.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Model/EmbeddedJPGExportLoader.swift) rather
than this display-oriented facade.

## Version 1.3.2: generic macOS-backed RAW formats

The delta from 1.3.1 adds `GenericRawFormat`, `GenericRawThumbnailExtractor`
and `GenericEmbeddedPreviewExtractor`, registers the generic conformer and adds
registry/preview tests. It does not replace the dedicated Sony, Nikon or DNG
parsers explained above. The current manifest is
[Package.swift](https://github.com/rsyncOSX/RawParserKit/blob/26df4abc2178d5c07d08f3883d84d0648f5141d3/Package.swift).

`GenericRawFormat` admits the explicit extension set in
[GenericRawFormat.swift](https://github.com/rsyncOSX/RawParserKit/blob/26df4abc2178d5c07d08f3883d84d0648f5141d3/Sources/RawParserKit/GenericRawFormat.swift).
Metadata can fall back to EXIF SubjectArea, but no new vendor MakerNote parser
is provided. Thumbnail work uses the existing cancellation-aware ImageIO bridge;
preview work has a two-operation limiter and selects ImageIO-exposed JPEG
candidates without a binary vendor fallback. Orientation is applied at the
facade boundary after generic preview extraction.

Read [RAW Formats and Exposure Inspection]({{< relref "/docs/analysis/raw-inspection.md" >}})
for the full call sequence, pixel limits, extension list and display/export
distinction. Current tests are
[RawFormatRegistryTests.swift](https://github.com/rsyncOSX/RawParserKit/blob/26df4abc2178d5c07d08f3883d84d0648f5141d3/Tests/RawParserKitTests/RawFormatRegistryTests.swift)
and [GenericEmbeddedPreviewExtractorTests.swift](https://github.com/rsyncOSX/RawParserKit/blob/26df4abc2178d5c07d08f3883d84d0648f5141d3/Tests/RawParserKitTests/GenericEmbeddedPreviewExtractorTests.swift).
Adding an extension is not sufficient evidence for a camera-support promise;
qualify a real file on the intended macOS decoder.

## Current preload-save boundary is app-owned

RawCull preload returns encoded JPEG data to its bounded worker, which releases
the file's grid gate, awaits saving, then returns its slot. Each preload group
bounds pending saves and retains its catalog grant through completion.
Interactive saving is unchanged. RawParserKit's decode limiter, coalescing and
public thumbnail APIs are independent of this host-side rule.

## Version 1.3.3: bounded concurrent thumbnail execution

The app now pins `26df4abc2178d5c07d08f3883d84d0648f5141d3` (1.3.3).
`RawImageLoader.thumbnail` calls a private static `@concurrent decodeThumbnail`
inside the existing six-slot limiter. Admission alone did not move synchronous
ImageIO work onto the concurrent executor under the package isolation settings.
The slot stays held until decode returns. Request coalescing, priority,
cancellation checks, fallback order, orientation and public APIs are preserved;
full-size preview loading is unchanged. Synchronous decode remains non-preemptive
between cancellation checks.

The [package evaluation](https://github.com/rsyncOSX/RawParserKit/blob/26df4abc2178d5c07d08f3883d84d0648f5141d3/Docs/ThumbnailExecutorEvaluation.md)
records 105 passing tests in each Debug/Release package suite and ARW throughput
experiments. Paired host-application empty-cache cohorts improved; warm disk cohorts
showed no established benefit. Those are separate package-evaluation observations, not a
fresh RawCull whole-catalog speed or UI smoothness measurement.

## Close-up source delivery

[PhotoEvidenceKit]({{< relref "/docs/reference/packages/photoevidencekit.md" >}}) does not make the parser
depend on a UI package. RawCull implements `CloseUpRendering` and supplies decoded
pixels to the evidence engine.

### Follow The Actual Host Renderer

`BurstCloseUpRenderer` in RawCull's
`RawCull/Views/ComparisonGridView/BurstCloseUpsView.swift` is the adapter:

1. Retain catalog access for the requested file.
2. Check the file revision and render-source descriptor before decoding.
3. For developed RAW, call `ZoomPreviewHandler.loadDevelopedRAWPreview`; for a
   preview, call `FullSizePreviewLoader.shared.loadEmbeddedPreview`.
4. Label the returned source as developed RAW/full-size JPEG, sidecar JPG preview,
   or embedded preview as appropriate.
5. Check cancellation and both identities again before rasterizing the crop.

These are host pipelines, not new `RawImageLoader` public methods. A developed
image may be labeled RAW 9 only when the decoder reports RAW 9 support. A sidecar
preview's modification changes the preview render descriptor independently of
the RAW file revision. The adapter does not silently replace unavailable preview
pixels with a different source class.

### Separate Decode Limits From Raster Limits

The package's `DecodeConcurrencyLimiter` queues work and transfers a released slot
to the next waiter. Cancellation while waiting removes that waiter; native work
already running remains subject to cooperative cancellation behavior. In 1.3.3,
thumbnail work runs on the concurrent executor under its existing bounded policy.

RawCull's close-up renderer additionally serializes its own render tasks across
actor suspension. PhotoEvidenceKit bounds returned crop/overview buffers, but it
does not cap the memory needed to decode the full source. Audit thumbnail,
full-preview and close-up concurrency together when assessing peak image memory.

### Map AF Coordinates Once At The Host Boundary

The host reads EXIF orientation once per file, in `RawParserKitImageLoader.fileMetadata`,
and maps sensor-normalized AF positions through all eight orientation cases into
canonical top-left, x-right, y-down coordinates. A missing orientation counts as 1.
`FileItem.afFocusNormalized` is therefore upright everywhere in the app. Invalid or
out-of-range points produce unavailable AF assistance.
Do not pass sensor coordinates directly to a close-up whose pixels are already
orientation-corrected, or apply orientation normalization a second time.

A close-up source change invalidates displayed pixels; a file-revision change also
invalidates saved source-bound regions and stale AF targets. This distinction
allows preview/development toggles to preserve a photographer's manual region.
