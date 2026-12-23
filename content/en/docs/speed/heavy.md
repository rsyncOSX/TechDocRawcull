+++
aliases = ["/docs/heavy/"]
weight = 50
author = "Thomas Evensen"
title = "Synchronous Code"
date = "2026-05-19"
lastmod = "2026-12-10"
tags = ["concurrency", "imageio", "blocking"]
categories = ["technical details"]
mermaid = true
reviewed_commit = "d899e03620a101804e97788cdf5141a64b5f1d4d"
reviewed_version = "3.5.5"
reviewed_build = 495
reviewed_on = "2026-12-23"
review_scope = "Checked against 3.5.5 build 495 at d899e036: build 495 changes, names, source links and package versions, and moved into the new structure; not re-read claim by claim. Before that: Delta-verified against 3.5.4 build 492 at 09d7be69 (head-based soft frames, Z in the zoom view): nothing this page describes changed. Before that: Delta-verified against 3.5.4 build 491 at 074359db (next step, Burst checks, ranking by the soft-frame check): nothing this page describes changed. Before that: Delta-verified against 3.5.4 build 487 at 55f630d6 (code review fixes): nothing this page describes changed. Before that: Delta-verified against 3.5.4 build 486 at fff584d1 (soft-frame check, AI assessment card): nothing this page describes changed. Before that: Delta-verified against 3.5.4 build 485 at 61b8a2b9 (re-ranking after Re-score): nothing this page describes changed. Before that: Delta-verified against 3.5.4 build 484 at 562f4350 (optional outline sharpness): nothing this page describes changed. Before that: Delta-verified against 3.5.4 build 483 at ea6a14db (scoring size, review marks, one-click burst actions, burst labels): nothing this page describes changed. Before that: Delta-verified against 3.5.4 build 482 at 02d117d4 (People Ranking for groups): nothing this page describes changed. Before that: Delta-verified against 3.5.4 build 481 at aae5c498 (review fixes and the SimilarityScoringModel refactor): nothing this page describes changed. Before that: Delta-verified against 3.5.4 build 481: the moved scripts were not referenced; the eye-state Vision pass uses the same serial Vision gate; content as reviewed at build 478."
+++

# Synchronous Code

Most RawCull code uses async/await, actors, and task groups. Some framework and system APIs are still synchronous: ImageIO decode, Core Image RAW rendering, JPEG encoding, filesystem calls, binary MakerNote parsing, and process launch. `async` on a caller does not make one of those calls nonblocking. This page records where the blocking work lives and which execution strategy each path uses.

## Source Map

| Area | Files |
|---|---|
| Cancellation-aware blocking bridge | [RawParserKit/Sources/RawParserKit/CancellableImageIOWork.swift](https://github.com/rsyncOSX/RawParserKit/blob/26df4abc2178d5c07d08f3883d84d0648f5141d3/Sources/RawParserKit/CancellableImageIOWork.swift) |
| RAW thumbnail and embedded JPEG extraction | [SonyThumbnailExtractor.swift](https://github.com/rsyncOSX/RawParserKit/blob/26df4abc2178d5c07d08f3883d84d0648f5141d3/Sources/RawParserKit/SonyThumbnailExtractor.swift), [NikonThumbnailExtractor.swift](https://github.com/rsyncOSX/RawParserKit/blob/26df4abc2178d5c07d08f3883d84d0648f5141d3/Sources/RawParserKit/NikonThumbnailExtractor.swift), [DNGThumbnailExtractor.swift](https://github.com/rsyncOSX/RawParserKit/blob/26df4abc2178d5c07d08f3883d84d0648f5141d3/Sources/RawParserKit/DNGThumbnailExtractor.swift), [JPGSonyARWExtractor.swift](https://github.com/rsyncOSX/RawParserKit/blob/26df4abc2178d5c07d08f3883d84d0648f5141d3/Sources/RawParserKit/JPGSonyARWExtractor.swift), [JPGNikonNEFExtractor.swift](https://github.com/rsyncOSX/RawParserKit/blob/26df4abc2178d5c07d08f3883d84d0648f5141d3/Sources/RawParserKit/JPGNikonNEFExtractor.swift), [DNEmbeddedJPEGExtractor.swift](https://github.com/rsyncOSX/RawParserKit/blob/26df4abc2178d5c07d08f3883d84d0648f5141d3/Sources/RawParserKit/DNEmbeddedJPEGExtractor.swift) |
| RAW development and orientation | [SonyRAWJPEGCreator.swift](https://github.com/rsyncOSX/RawParserKit/blob/26df4abc2178d5c07d08f3883d84d0648f5141d3/Sources/RawParserKit/SonyRAWJPEGCreator.swift), [ThumbnailSharpener.swift](https://github.com/rsyncOSX/RawParserKit/blob/26df4abc2178d5c07d08f3883d84d0648f5141d3/Sources/RawParserKit/ThumbnailSharpener.swift), [OrientationNormalizedImageLoader.swift](https://github.com/rsyncOSX/RawParserKit/blob/26df4abc2178d5c07d08f3883d84d0648f5141d3/Sources/RawParserKit/OrientationNormalizedImageLoader.swift) |
| Binary RAW parsing | Sony, Nikon, and DNG MakerNote/format files in `RawParserKit/Sources/RawParserKit/` |
| Thumbnail and preview callers | [RequestThumbnail.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Actors/RequestThumbnail.swift), [ScanAndCreateThumbnails.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Actors/ScanAndCreateThumbnails.swift), [ScanAndExtractJPGs.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Actors/ScanAndExtractJPGs.swift), [FullSizePreviewLoader.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Model/FullSizePreviewLoader.swift), [ZoomPreviewHandler.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Model/Handlers/ZoomPreviewHandler.swift), [ComparisonImageLoader.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Views/ComparisonGridView/ComparisonImageLoader.swift) |
| Export and JPEG encoding | [ExtractAndSaveJPGs.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Actors/ExtractAndSaveJPGs.swift), [SaveJPGImage.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Actors/SaveJPGImage.swift), [DiskCacheManager.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Actors/DiskCacheManager.swift), [FullSizeJPGDiskCache.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Actors/FullSizeJPGDiskCache.swift) |
| Filesystem and persistence | [ScanFiles.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Actors/ScanFiles.swift), [DiscoverFiles.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Actors/DiscoverFiles.swift), [PerFileAnalysisArtifactStore.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Intelligence/Persistence/PerFileAnalysisArtifactStore.swift), [SettingsViewModel.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Model/ViewModels/SettingsViewModel.swift), [ReadSavedFilesJSON.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Model/JSON/ReadSavedFilesJSON.swift), [WriteSavedFilesJSON.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Model/JSON/WriteSavedFilesJSON.swift) |
| Image analysis | [RawCullPhotoAnalysisAdapter](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Model/ViewModels/FocusandSharpness/RawCullPhotoAnalysisAdapter.swift) · [ReviewImageSource](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Intelligence/CombinedReview/Imaging/ReviewImageSource.swift) · [SubjectMaskOutlineRenderer](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Intelligence/SubjectMasks/SubjectMaskOutlineRenderer.swift) |
| External process | [ExecuteCopyFiles.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Model/ParametersRsync/ExecuteCopyFiles.swift), `RsyncProcessStreaming.RsyncProcess` |

## Why Blocking Work Matters

Swift's cooperative thread pool expects async tasks to suspend instead of occupying threads for long periods. ImageIO and CoreImage calls often do not suspend; they block until decode/render work is done.

If RawCull runs those calls directly inside many task-group children, the calls can occupy the cooperative pool together. The UI may remain on the main actor, but unrelated async work can stop making progress and cancellation can appear late. Actor isolation prevents data races; it does not prevent a synchronous call from monopolizing the thread executing that actor.

## The Bridge

`CancellableImageIOWork.run(qos:_:)` wraps blocking work like this:

```mermaid
flowchart LR
    A["Swift async caller"] --> B["withTaskCancellationHandler"]
    B --> C["withCheckedThrowingContinuation"]
    C --> D["DispatchQueue.global(qos).async"]
    D --> E["Synchronous ImageIO/CoreImage operation"]
    E --> F["Resume continuation once"]
```

The operation receives an `ImageIOCancellationToken`. The token checks its own lock-backed cancellation flag and `Task.isCancelled`. Cancellation resumes the awaiting continuation promptly, but it cannot forcibly interrupt an ImageIO or Core Image call already executing. The worker must reach a checkpoint before it observes cancellation.

`WorkState` protects the continuation with a lock so cancellation and completion races resume exactly once.

## Current RAW Extractor Pattern

The parser package uses stateless enum extractors. A typical extractor exposes an async public API and a private synchronous implementation:

```text
public async extractThumbnail(...)
    -> CancellableImageIOWork.run(...)
        -> private extractSync(...)
```

That shape appears in the Sony, Nikon, and DNG thumbnail/embedded-preview
extractors. The compatibility enums `JPGSonyARWExtractor` and
`JPGNikonNEFExtractor` remain deprecated public shims.

`SonyRAWJPEGCreator.createFullSizeJPEG` uses the same bridge at utility QoS for `CIRAWFilter`, render probing, and JPEG representation. `DecodeConcurrencyLimiter` separately bounds how many expensive decodes are admitted; limiting concurrency and moving blocking work off the cooperative executor solve different problems and both protections should remain.

## Blocking-Work Audit

| Synchronous operation | Current execution boundary | Why |
|---|---|---|
| ARW/NEF/DNG thumbnail and embedded-preview ImageIO decode | `CancellableImageIOWork` on a global GCD queue, with cancellation checkpoints and decode limiting where supplied | Decode duration is input- and OS-decoder-dependent and may be repeated across a catalog. |
| Sony developed RAW via `CIRAWFilter` and JPEG representation | `CancellableImageIOWork` at utility QoS | Full RAW development and encoding are long, nonsuspending framework calls. |
| Sharpened RAW preview | `detachedCancellable` in `ZoomPreviewHandler`; concurrent task in `ComparisonImageLoader` | `ThumbnailSharpener` performs synchronous `CIRAWFilter` and `CIContext` rendering. Both routes still use Swift's cooperative executor, so they must stay bounded. The helper adds cancellation that follows the caller. |
| Orientation-normalized ImageIO load | `detachedCancellable` in disk-cache, full-size-cache and sidecar callers; otherwise kept inside an already isolated worker | File decode can block. The synchronous loader is a leaf API, so the caller owns the execution boundary. |
| Thumbnail/full-size cache writes, size scans, and pruning | `Task.detached` with background or utility priority according to latency | `Data.write`, directory enumeration, resource-value reads, ImageIO cache decode, and deletion are filesystem-bound and nonsuspending. |
| JPG export writes | Encode `CGImage` to Sendable `Data` in the owning actor, then atomic `Data.write` in a detached background task | Avoids sending a non-Sendable image across isolation and keeps file writes off the actor/cooperative executor. |
| Catalog enumeration | Synchronous `contentsOfDirectory` at the start of the `ScanFiles` actor operation | One bounded directory listing precedes parallel per-file work. Revisit this boundary if catalogs or remote volumes make enumeration measurably slow. |
| `focuspoints.json` and settings reads | Detached utility task | Whole-file `Data(contentsOf:)` can block even for normally small JSON files. |
| ARW/NEF/DNG TIFF, MakerNote, and embedded-JPEG parsing | Runs within RAW-loader, extractor, scan, or package-test worker context | `FileHandle` and mapped/full-file fallback reads are synchronous. They must not be called directly from the main actor; full-file fallbacks make duration input-dependent. |
| Sorting, filtering, histogram math, and small result transforms | `@concurrent` | CPU work is bounded, does not wait on blocking APIs, and benefits from leaving the caller's actor without requiring a dedicated blocking thread. |
| rsync startup | Synchronous argument/include-list preparation and `executeProcess()` on `ExecuteCopyFiles`' main-actor method; output and completion are streamed asynchronously by `RsyncProcessStreaming`. Since 3.5.2, with **Copy XMP sidecars** on, the same synchronous step also checks for an existing sidecar beside each selected RAW file (`XMPExchangeController.existingSidecarNames`) and appends those names to the include list | `executeProcess()` launches and returns; it does not synchronously wait for rsync to finish. Include-list size, the per-file sidecar existence checks and launch latency must stay bounded or be moved off the main actor. |

App-owned artifact and culling persistence actors also perform atomic reads/writes and directory maintenance. Serialization protects their state, but it does not make filesystem APIs suspend. Keep batches bounded and move any measured long operation to detached I/O while passing only Sendable values back to the owner.

## `@concurrent`, Detached Tasks, And The GCD Bridge

These mechanisms are not interchangeable:

| Mechanism | Use it for | Do not use it as |
|---|---|---|
| `@concurrent` | Bounded CPU work such as sorting, filtering, small transformations, or a short diagnostic calculation that should not inherit actor isolation | A general wrapper for ImageIO, full-file reads, RAW rendering, JPEG encoding, or other calls that may block for an unbounded time |
| `Task.detached` | A contained filesystem or rendering operation where the caller passes immutable/Sendable inputs and awaits the result | A way to escape ownership, priority, cancellation, or Sendable rules; cancellation must still be checked and structured lifetime retained by awaiting `.value` where required |
| `CancellableImageIOWork` | Reusable, cancellation-aware package APIs around nonsuspending ImageIO/Core Image work | Proof that the underlying call itself is cancellable; it only controls the waiter and checkpoints around the call |
| Dedicated process API | A long-running external command whose output, cancellation, and termination have their own lifecycle | Work to wait for synchronously on an actor or Swift task thread |

## Quality Of Service

The chosen GCD QoS communicates user impact:

| Work | Typical QoS | Reason |
|---|---|---|
| On-demand thumbnails | userInitiated | User is scrolling or selecting images |
| Bulk cache warming | utility/background | Useful but should yield to direct UI work |
| JPEG export/cache warming | utility | Batch work that can run behind UI interaction |
| Memory diagnostics sampling | utility/detached | Should not block UI rendering |

The exact QoS is set in the package extractor or caller. When adding a new path, choose based on whether the user is waiting for the result right now.

## Image Analysis

Sharpness scoring uses `RawCullPhotoAnalysisAdapter`. Scoring renders, Review source renders and subject-outline renders each reuse a static Core Image context. Creating a context initializes expensive rendering resources. Reusing it reduces repeated setup while preserving each renderer’s options. Decode and synchronous render work still need bounded admission. [RawCullPhotoAnalysisAdapter](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Model/ViewModels/FocusandSharpness/RawCullPhotoAnalysisAdapter.swift) · [ReviewImageSource](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Intelligence/CombinedReview/Imaging/ReviewImageSource.swift) · [SubjectMaskOutlineRenderer](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Intelligence/SubjectMasks/SubjectMaskOutlineRenderer.swift)

The scoring image can come from:

| Source | Meaning |
|---|---|
| `embeddedPreview` | Prefer embedded JPEG or ImageIO thumbnail for speed |
| `rawDemosaic` | Use `CIRAWFilter` for a slower but more precise demosaiced thumbnail |

The code normalizes decoded images to 8-bit sRGB RGBA before the focus pipeline. That makes scoring less sensitive to source color space or bit depth and provides a clear Sendable/value boundary where possible.

## Direct Binary Parsing

Sony, Nikon, and DNG parsers use `FileHandle` to read bounded leading regions
first, but some fallbacks read the full file to find later TIFF/MakerNote
structures or JPEG ranges. They locate focus-point data and embedded JPEG
offsets, then may read the selected JPEG byte range directly. These synchronous
operations must remain inside scan/parser/extractor worker contexts.

The parsers are written as stateless enums, so they do not need actor isolation.

## Safe Rules For New Blocking Work

- Keep blocking APIs out of SwiftUI view bodies and `@MainActor` methods. The narrow rsync launch path is an explicit exception only while launch remains short and non-waiting.
- Put reusable blocking ImageIO/Core Image work in `RawParserKit` behind an async API and the GCD continuation bridge.
- Use detached I/O for isolated app-owned filesystem work, capture only Sendable values, and await the result when subsequent ownership or security-scope cleanup depends on completion.
- Use `@concurrent` for bounded CPU work, not merely because a function is synchronous.
- Bound catalog-wide decode/render fan-out with a limiter; executor choice does not impose backpressure.
- Add cancellation checkpoints before and after expensive framework calls.
- Convert non-Sendable image objects before crossing actor/task boundaries when needed.
- Put pure parsing or calculation logic in package code with fixtures and tests.

## When A Synchronous Call Is Acceptable

A synchronous call is safe inside an actor only when all of these are true:

- it is small and bounded,
- it does not perform network/removable-volume I/O or decode/render a full image,
- it cannot expand from a small header/record into an unbounded full-file or directory operation,
- it does not capture mutable UI state,
- cancellation delay would not be visible to the user,
- multiplying it by the maximum actor/task-group concurrency still leaves cooperative threads available.

Examples include formatting values, cache-key construction, parsing a fixed-size in-memory record, or calculating display data. Move the work to detached I/O or `CancellableImageIOWork` when duration depends on file size, decoder behavior, volume latency, catalog size, or external-process completion. When uncertain, measure with a representative large RAW file and catalog; an actor is an ownership boundary, not a blocking-work queue.

## Review Checklist

- Search for `CGImageSource`, `CGImageDestination`, `CIRAWFilter`, `CIContext`, `Data(contentsOf:)`, `Data.write`, `FileHandle`, directory enumeration, and process launch when auditing a new release.
- Verify package extractors still go through `CancellableImageIOWork` and catalog callers still apply decode limits.
- Verify detached closures capture `Data`, `URL`, scalar configuration, or other Sendable values rather than actor-owned `CGImage`/`NSImage` state.
- Verify cancellation and completion races resume continuations exactly once; [CancellableImageIOWorkTests.swift](https://github.com/rsyncOSX/RawParserKit/blob/26df4abc2178d5c07d08f3883d84d0648f5141d3/Tests/RawParserKitTests/CancellableImageIOWorkTests.swift) covers this bridge.
- Verify export/security-scope owners await detached writes before stopping access.
- Remove deprecated compatibility names from call sites and documentation as migrations complete.

## Export and RAW 9 worker boundaries

[EmbeddedJPGExportLoader.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Model/EmbeddedJPGExportLoader.swift) is an explicit concurrent app helper that reads
embedded byte ranges and may normalize/encode orientation synchronously. It is
bounded by `ExtractAndSaveJPGs` batch admission and retains source access through
the operation. `@concurrent` moves it off inherited main-actor isolation; it does
not turn those framework calls into suspension points. Profile this path before
increasing batch extraction concurrency.

RawParserKit also has [Internal/RAWDecoder.swift](https://github.com/rsyncOSX/RawParserKit/blob/26df4abc2178d5c07d08f3883d84d0648f5141d3/Sources/RawParserKit/Internal/RAWDecoder.swift): optional RAW 9 rendering
uses a detached utility task. Its post-render cancellation check discards a late
image but cannot preempt an executing `CIRAWFilter`/`CIContext` call. The
[package guide]({{< relref "/docs/reference/packages/rawparserkit.md" >}}) explains the opt-in
flag and fallback. These paths are distinct from the GCD continuation bridge
used by the established embedded ImageIO extractors.

## Generic extractors and temporary exposure renders

RawParserKit's `GenericRawThumbnailExtractor` and
`GenericEmbeddedPreviewExtractor` use the established GCD ImageIO bridge.
The generic preview extractor adds a two-operation default limiter; no
vendor-specific binary fallback runs on that route.

The app's `RAWPreviewRenderer` actor is different: it serializes
inspection requests, retains source access and performs synchronous Core Image
rendering on that actor. Cancellation is checked around the render, not inside
the native call. Histogram and clipping calculations use explicit concurrent
functions with bounded sampling. The exact adjustment and display-pixel
contracts are in [RAW Formats and Exposure Inspection]({{< relref "/docs/analysis/raw-inspection.md" >}}).
Do not infer that every rendering path uses the same blocking bridge.

## Detached writing does not bound pending writes

Preload now awaits `DiskCacheManager.save` before releasing its task-group slot,
with file-gate release preceding that await. This bounds each preload group's
pending saves and encoded data while keeping the background atomic writer.
JPEG encoding still runs synchronously in the image-owning actor; this change
did not move encoding to another executor. See
[Performance Measurement]({{< relref "/docs/speed/performance.md" >}}) before assigning a
throughput or responsiveness benefit to this ownership change.

## October 24–25 investigation outcome

Progress publication and ring animation were simplified to reduce sampled
main-thread presentation work. JPEG encoding, grid resizing, source loading and
picker/UI paths were investigated without retaining further speculative
optimizations in Phases 3–6. Immutable encoder-option reuse showed no useful
repeatable benefit. Source-load wrapper latency includes parser waits, I/O and
scheduling; it is not a decode-CPU measurement. The final reference retains
unresolved source-load and resource signals. See
[Performance Measurement]({{< relref "/docs/speed/performance.md" >}}) before assigning a
speedup or claiming all expensive paths run away from the main thread.

## October 31 integration

The renderer uses a half-float working context with intermediate caching disabled and eagerly completes sRGB display pixels. Fit rendering scales the RAW filter; inspection stays native. Closing releases the active graph. See [RAW preview policy]({{< relref "/docs/analysis/raw-inspection.md" >}}); serialized native work can still be expensive.

## Close-up decode serialization

The close-up host renderer uses an explicit task chain plus an `@concurrent`
worker for file access, preview/developed loading and synchronous rasterization.
A renderer actor's reentrant methods alone would not serialize all awaited work.
Cancellation is checked before and after native loading; a synchronous decoder
already running can finish before cancellation is observed.

Owned bounded crop/overview buffers limit retained results, not the temporary
cost of full-size decoding. The main burst stage uses a separate loader and cache.
Read [Concurrency]({{< relref "/docs/speed/concurrency.md" >}}) for the task chain and
[Viewer Architecture]({{< relref "/docs/basics/viewer-architecture.md" >}}) for session lifetime.

## Cancellation for image workers

The helper named `detachedCancellable` runs its closure as a child task in a
task group. Cancellation propagates to the child, including when the caller
is already cancelled. The helper runs the closure off the caller's actor.
Synchronous decoding or rendering that has entered a system call still
depends on the next cancellation checkpoint.
[extension+Task+Detached.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Extensions/extension+Task+Detached.swift)

---

← Previous: [Memory Pressure]({{< relref "/docs/speed/memorypressure.md" >}}) · Next: [Performance Measurement]({{< relref "/docs/speed/performance.md" >}}) →
