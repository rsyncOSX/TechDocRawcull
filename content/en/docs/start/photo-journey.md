+++
title = "One Photograph's Journey"
linkTitle = "A Photo's Journey"
weight = 10
reviewed_commit = "de69823f0732a976e574f6198c9cd54f6dad11fb"
reviewed_version = "3.5.6"
reviewed_build = 499
reviewed_on = "2026-12-30"
review_scope = "Read in full against the source at 3.5.6 build 499 and rewritten as a learning chapter. Earlier reviews are in the review record."
+++

This page follows `DSC0419.ARW`, the best frame of a diving kingfisher, from a folder on disk to a copied keeper. It is the map for the rest of the book: each step names the main type and the chapter that explains it.

```mermaid
flowchart TD
    A["1. Pick a folder"] --> B["2. Scan files and metadata<br/>ScanFiles"]
    B --> C["3. Restore ratings and scores<br/>CullingModel"]
    C --> D["4. Make thumbnails<br/>ScanAndCreateThumbnails"]
    D --> E["5. Look and zoom<br/>ThumbnailLoader, ZoomOverlayView"]
    E --> F["6. Score sharpness<br/>SharpnessScoringModel"]
    F --> G["7. Group and rank bursts<br/>BurstWorkflowController"]
    G --> H["8. Decide<br/>CullingController"]
    H --> I["9. Copy, export or write XMP"]
```

Steps 6 and 7 are optional. You can rate and copy photos without any analysis.

## What happens to our photo

**1. The folder is picked.** The user chooses *Saturday Shoot*. macOS now lets this sandboxed app read that folder, but only while RawCull holds on to the permission.

**2. The file becomes a value.** `ScanFiles` finds five RAW files. For each one it reads the size, dates, camera settings and the point the camera focused on, and builds a `FileItem`. For our photo, simplified:

```swift
FileItem(
    url: .../DSC0419.ARW,
    name: "DSC0419.ARW",
    size: 52_428_800,
    captureDate: 10:14:07.310,
    exifData: ExifMetadata(shutterSpeed: "1/3200", iso: "ISO 1600", ...),
    afFocusNormalized: CGPoint(x: 0.62, y: 0.41)   // 0...1, from the top left
)
```

A `FileItem` holds only facts about the file. It does not hold a rating or a score, because those change while the facts don't. Two different lookups, by name for ratings and by ID for scores, keep the changing data apart.

**3. Old work is matched.** If the folder was opened last week, its ratings are read from RawCull's own JSON file and matched by filename.

**4. A small picture is made.** The camera stored a JPG inside the RAW file. RawCull decodes it once, keeps a 200-pixel copy in memory for the grid, and writes a preview to a disk cache for next time.

**5. The user looks.** The grid, the loupe and the zoom overlay ask for the photo in different sizes. Each request checks memory first, then disk, then the RAW file.

**6. Sharpness is measured.** PhotoAnalysisKit looks for fine detail where the subject or the focus point is. Our photo gets a number that only means something next to the numbers of similar photos.

**7. The burst is found.** Frames 0418 to 0420 look alike and were taken close together, so they form one burst. RawCull suggests 0419 and says why.

**8. The user decides.** Pressing `3` stores three stars. The suggestion never becomes a decision by itself.

**9. The keeper leaves.** rsync copies the RAW file to another disk. The original is never changed.

## The same steps in the code

| Step | Main function | Chapter |
| --- | --- | --- |
| 1 | `startCatalogLoad(for:)` | [Opening a catalog]({{< relref "/docs/basics/opening-a-catalog.md" >}}) |
| 2 | `ScanFiles.scanFiles(url:onProgress:)` | [Opening a catalog]({{< relref "/docs/basics/opening-a-catalog.md" >}}) |
| 3 | `rebuildRatingCache()`, `loadPersistedScoringandSaliency()` | [Ratings and saving]({{< relref "/docs/basics/rating-and-saving.md" >}}) |
| 4 | `preloadCatalog(at:targetSize:)` | [Thumbnails]({{< relref "/docs/basics/thumbnail.md" >}}) |
| 5 | `thumbnailLoader(file:targetSize:)` | [Viewers]({{< relref "/docs/basics/viewer-architecture.md" >}}) |
| 6 | `calibrateAndScoreCurrentCatalog()` | [Sharpness]({{< relref "/docs/analysis/focusmask.md" >}}) |
| 7 | `startBurstAnalysis()` | [Bursts]({{< relref "/docs/bursts/grouping.md" >}}) |
| 8 | `updateRatingAndAdvance(for:rating:in:)` | [Ratings and saving]({{< relref "/docs/basics/rating-and-saving.md" >}}) |
| 9 | `ExecuteCopyFiles.startCopyFiles()` | [Copy, export and XMP]({{< relref "/docs/basics/copy-and-export.md" >}}) |

## Three facts that explain much of the code

**Originals are not edited.** Ratings live in RawCull's own JSON file. XMP sidecars, small text files beside the photos, are written only when you ask. This is why so much code is about caches and stores and so little about changing RAW files.

**Every slow result can arrive too late.** Suppose the scan of *Saturday Shoot* takes four seconds, and after one second you select *Sunday Shoot*. Three seconds later the first scan could still deliver five kingfisher photos, into the wrong folder. Code that waits must therefore check, after waiting, that its answer is still wanted.

**A folder is reachable only while RawCull holds access to it.** Access is a security-scoped grant. It must live longer than the last background task that reads the folder, even when the user has already moved on.

Look for these three facts as you read. Most checks that seem unnecessary at first come from one of them.

---

Next: [Swift and SwiftUI Patterns in RawCull]({{< relref "/docs/start/swift-patterns.md" >}}) →
