+++
title = "One Photograph's Journey"
linkTitle = "A Photo's Journey"
weight = 10
reviewed_commit = "d899e03620a101804e97788cdf5141a64b5f1d4d"
reviewed_version = "3.5.5"
reviewed_build = 495
reviewed_on = "2026-12-23"
+++

This page follows one RAW file from a folder on disk to a copied keeper. It is the map for the rest
of the book: each step names the main type and the chapter that explains it.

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

## The steps

| Step | What happens | Main function | Chapter |
| --- | --- | --- | --- |
| 1 | The folder picker adds a source. Selecting it starts a catalog load. | `startCatalogLoad(for:)` | [Opening a catalog]({{< relref "/docs/basics/opening-a-catalog.md" >}}) |
| 2 | Each RAW file becomes a `FileItem` with size, date, EXIF and AF point. | `ScanFiles.scanFiles(url:onProgress:)` | [Opening a catalog]({{< relref "/docs/basics/opening-a-catalog.md" >}}) |
| 3 | Saved ratings and scores are matched to the files by filename. | `rebuildRatingCache()`, `loadPersistedScoringandSaliency()` | [Ratings and saving]({{< relref "/docs/basics/rating-and-saving.md" >}}) |
| 4 | Embedded previews are decoded once and cached in memory and on disk. | `preloadCatalog(at:targetSize:)` | [Thumbnails]({{< relref "/docs/basics/thumbnail.md" >}}) |
| 5 | The loupe, grid and zoom overlay ask for images as they appear. | `thumbnailLoader(file:targetSize:)` | [Viewers]({{< relref "/docs/basics/viewer-architecture.md" >}}) |
| 6 | PhotoAnalysisKit measures detail where the subject or AF point is. | `calibrateAndScoreCurrentCatalog()` | [Sharpness]({{< relref "/docs/analysis/focusmask.md" >}}) |
| 7 | Similar frames taken close together form a burst, and one is suggested. | `startBurstAnalysis()` | [Bursts]({{< relref "/docs/bursts/grouping.md" >}}) |
| 8 | A key press stores a rating and moves to the next photo. | `updateRatingAndAdvance(for:rating:in:)` | [Ratings and saving]({{< relref "/docs/basics/rating-and-saving.md" >}}) |
| 9 | Kept files are copied with rsync, previews are exported, or ratings go to XMP. | `ExecuteCopyFiles.startCopyFiles()` | [Copy, export and XMP]({{< relref "/docs/basics/copy-and-export.md" >}}) |

## Three facts that explain much of the code

- **Originals are not edited.** Ratings live in RawCull's own JSON file. XMP sidecars are written
  only when you ask.
- **Every slow result can arrive too late.** You may have opened another folder while a task ran, so
  code checks that its input is still current before it publishes.
- **A folder is reachable only while RawCull holds access to it.** The access is a security-scoped
  grant that must outlive every worker that reads the folder.

---

Next: [Swift and SwiftUI Patterns in RawCull]({{< relref "/docs/start/swift-patterns.md" >}}) →
