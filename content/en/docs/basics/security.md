+++
aliases = ["/docs/security/"]
weight = 80
author = "Thomas Evensen"
title = "Security-Scoped URLs"
date = "2026-02-05"
lastmod = "2026-12-19"
tags = ["security", "sandbox", "bookmarks"]
categories = ["technical details"]
mermaid = true
reviewed_commit = "d899e03620a101804e97788cdf5141a64b5f1d4d"
reviewed_version = "3.5.5"
reviewed_build = 495
reviewed_on = "2026-12-23"
review_scope = "Checked against 3.5.5 build 495 at d899e036: build 495 changes, names, source links and package versions, and moved into the new structure; not re-read claim by claim. Before that: Delta-verified against 3.5.4 build 492 at 09d7be69 (head-based soft frames, Z in the zoom view): nothing this page describes changed. Before that: Checked against 3.5.4 build 491 at 074359db: access for saved AI comments. Before that: Checked against 3.5.4 build 487 at 55f630d6: rsync cleanup after the process has ended. Before that: Delta-verified against 3.5.4 build 486 at fff584d1 (soft-frame check, AI assessment card): nothing this page describes changed. Before that: Delta-verified against 3.5.4 build 485 at 61b8a2b9 (re-ranking after Re-score): nothing this page describes changed. Before that: Delta-verified against 3.5.4 build 484 at 562f4350 (optional outline sharpness): nothing this page describes changed. Before that: Delta-verified against 3.5.4 build 483 at ea6a14db (scoring size, review marks, one-click burst actions, burst labels): nothing this page describes changed. Before that: Delta-verified against 3.5.4 build 482 at 02d117d4 (People Ranking for groups): nothing this page describes changed. Before that: Delta-verified against 3.5.4 build 481 at aae5c498 (review fixes and the SimilarityScoringModel refactor): nothing this page describes changed. Before that: Delta-verified against 3.5.4 build 481: eye state retains catalog access the same way as the face loader; content as reviewed at build 478."
+++

# Security-Scoped URLs

RawCull is a sandboxed macOS app. Any access outside the app container must come from user consent, usually a file/folder picker. RawCull uses three security-scope patterns:

1. active catalog access for browsing/culling and as the rsync source,
2. a persistent bookmark for the rsync destination,
3. a read-only bookmark for a catalog the user has approved for MCP analysis.

## Source Map

| Area | Files |
|---|---|
| Active catalog scope | [RawCullViewModel.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Model/ViewModels/RawCullViewModel.swift), [CatalogController+Loading.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Model/ViewModels/CatalogController+Loading.swift), [RawCullApp.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Main/RawCullApp.swift) |
| Catalog scan scope | [Actors/ScanFiles.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Actors/ScanFiles.swift) |
| CLIP indexing | [CatalogController+Similarity.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Model/ViewModels/CatalogController+Similarity.swift), [SimilarityScoringModel.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Intelligence/Similarity/SimilarityScoringModel.swift), [RawCullVisionSimilarityService.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Intelligence/Similarity/RawCullVisionSimilarityService.swift) |
| Semantic search | [CatalogController+Similarity.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Model/ViewModels/CatalogController+Similarity.swift), [SimilarityScoringModel.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Intelligence/Similarity/SimilarityScoringModel.swift), [RawCullSemanticSearchService.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Intelligence/SemanticSearch/RawCullSemanticSearchService.swift) |
| Similarity artifact cache | [Intelligence/Persistence/PerFileAnalysisArtifactStore.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Intelligence/Persistence/PerFileAnalysisArtifactStore.swift) |
| Copy-folder bookmarks | [Views/CopyFiles/OpencatalogView.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Views/CopyFiles/OpencatalogView.swift), [SourceAndDestinationSection.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Views/CopyFiles/SourceAndDestinationSection.swift) |
| rsync runtime scope | [Model/ParametersRsync/ExecuteCopyFiles.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Model/ParametersRsync/ExecuteCopyFiles.swift) |
| Selected JPG export | [ExtractJPGsSheetView.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Views/RawCullSidebarMainView/ExtractJPGsSheetView.swift), [FileOperationsModel.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Model/ViewModels/FileOperationsModel.swift), [ExtractAndSaveJPGs.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Actors/ExtractAndSaveJPGs.swift), [SaveJPGImage.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Actors/SaveJPGImage.swift) |
| App termination | [Main/RawCullApp.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Main/RawCullApp.swift), [CullingModel.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Model/ViewModels/CullingModel.swift) |

## API Basics

The core calls are:

```swift
let ok = url.startAccessingSecurityScopedResource()
url.stopAccessingSecurityScopedResource()
```

Persistent access is stored as bookmark data:

```swift
let data = try url.bookmarkData(options: .withSecurityScope, ...)
let url = try URL(resolvingBookmarkData: data, options: .withSecurityScope, ...)
```

Every successful `startAccessing...` must eventually be paired with `stopAccessing...`.

## Active Catalog Scope

`CatalogController` coordinates catalog loading. `CatalogLifecycleCoordinator`
owns transition and load tasks and the active catalog grant.

```mermaid
sequenceDiagram
    participant UI as Sidebar picker
    participant VM as CatalogController
    participant Work as Scan/thumbnail/export work
    UI->>VM: startCatalogLoad(source)
    VM->>VM: cancelCatalogLoad()
    VM->>VM: startSecurityScopedAccess(url)
    VM->>Work: scan and preload
    Work-->>VM: results/progress
    VM->>VM: release session grant on cancel/empty/cleanup
```

`startSecurityScopedAccess(for:)` is idempotent for the currently active URL. If a different catalog is selected, it releases the previous session grant before starting the new one. Existing
workers can retain the old grant until completion.

`cancelCatalogLoad()` cancels related work and releases the session grant. An
empty scan also releases the session reference. Worker-held references keep the
grant alive until their reads finish; the actual stop happens once, in
`RawCullCatalogGrant` deinitialization. Coordinator teardown cancels its tasks
and releases its reference. A cancellation request alone does not close access
under a synchronous decode that is still running.

Catalog changes are persistence boundaries: `startCatalogLoad(for:)` waits for `CullingModel.flushPersistence()` before it cancels the old catalog and its scope. If the flush fails, RawCull restores the previous selection and keeps the old catalog active.

## ScanFiles Scope

`ScanFiles.scanFiles(url:onProgress:)` also starts and stops access around directory scanning:

```swift
let didStartSecurityScope = url.startAccessingSecurityScopedResource()
defer {
    if didStartSecurityScope {
        url.stopAccessingSecurityScopedResource()
    }
}
```

This is a local defensive scope for the scan actor. It stops only when its own start succeeded. The broader catalog scope remains owned by `CatalogLifecycleCoordinator` so later preload, diagnostics, export, zoom, and AI work can still access files while the catalog is active.

## Scope Ownership Matrix

The owner is the component that records a successful start and is therefore responsible for the matching stop. A borrower may use URLs covered by a longer-lived owner, but must not stop that owner's scope.

| Operation | Scope owner | Start | Stop | Failure and cancellation cleanup |
|---|---|---|---|---|
| Active catalog | `CatalogLifecycleCoordinator` and retained `RawCullCatalogGrant` | `startSecurityScopedAccess(for:)` before catalog work | Final grant release after session and retained workers finish | A failed start is not recorded. Switching first flushes culling persistence; a failed flush retains the old catalog and scope. |
| Directory scan | `ScanFiles.scanFiles` | Local `startAccessingSecurityScopedResource()` | `defer`, but only when the local start returned `true` | `defer` covers success, thrown filesystem errors, cancellation, and early return. The view model's broader scope is not stopped. |
| Selected JPG export | `FileOperationsModel.startSelectedJPGExtraction` | Start the chosen destination immediately before creating `ExtractAndSaveJPGs` | On return from `extractAndSavejpgs()`, before publishing completion or failure UI | Failed destination start aborts without a stop. Per-file failures are collected; the operation-level stop still runs after the actor returns. Source reads retain catalog grants for the operation lifetime. |
| rsync copy | `ExecuteCopyFiles` | Start the selected catalog URL, then resolve and start `destBookmark` | Idempotent `cleanup()` after normal completion, close/cancel (since build 487 once rsync has ended), startup failure, launch failure, or deinit | There is no direct-path fallback. If destination setup fails, cleanup stops the already-started source. `didCleanUp` prevents duplicate stops and include-file removal. |
| AI indexing | Active catalog (`CatalogLifecycleCoordinator`) | No per-file start; indexing borrows the selected directory scope | No per-file stop | Index cancellation stops AI work. Catalog cancellation/change releases the session grant; workers release their retained grants when they exit. |
| Semantic query | None for ranking; active catalog remains open for follow-on actions | No start; ranking reads hydrated in-memory artifacts | No stop | Query cancellation discards query work. Any subsequent preview/export uses the appropriate catalog or export scope. |

## CLIP Indexing and Semantic Search

CLIP indexing and semantic search use the active catalog scope differently. Indexing reads source images, while a search query operates on cached embeddings.

```mermaid
flowchart LR
    A["Active security-scoped catalog"] --> B["FileItem URLs"]
    B --> C["Decode RAW thumbnail, max 512 px"]
    C --> D["CLIP image encoder"]
    D --> E["Validated similarity artifact"]
    E --> F["Application Support cache"]
    Q["Text query"] --> T["CLIP text encoder"]
    F --> S["Cosine similarity ranking"]
    T --> S
    S --> R["Ranked catalog selection"]
```

### CLIP indexing requires the catalog scope

`RawCullSimilarityFeature.indexCurrentCatalog(forceRefresh:)` first hydrates reusable artifacts and then asks `SimilarityScoringModel.indexFiles(_:)` to generate any missing or stale artifacts. Each `FileItem` becomes an `AIImageSource` containing the file URL.

For an artifact that must be generated, `RawCullSimilarityImageDecoder` reads the source URL. It first asks `RawParserKitImageLoader` for a thumbnail with a maximum dimension of 512 pixels and then tries ImageIO as a fallback. Because these URLs point into the user-selected catalog, decoding depends on the catalog directory's security-scoped access still being active.

RawCull does not start a new OS security scope for every image. The adapters
retain the existing directory grant through `RawCullCatalogAccess`, and batches
retain it across later files as well. Access was already started for the selected directory by `CatalogLifecycleCoordinator`, and that scope covers its files. The lifecycle coordinator keeps the directory scope open after the initial scan so indexing, thumbnail generation, previews, exports, and other catalog operations can read the same URLs.

The decoded image is passed to the selected local similarity backend. When the selected backend is CLIP, PhotoAIKit creates a normalized image embedding. Semantic-search coverage can only be populated when the active similarity backend produces artifacts compatible with the selected CLIP semantic-search backend. If Vision similarity is selected, the UI asks the user to enable **Use selected CLIP model for similarity** before building missing semantic-search artifacts.

Successfully validated artifacts are written one file at a time to:

```text
~/Library/Application Support/RawCull/AnalysisArtifacts/Similarity/
```

In the sandbox, that resolves inside RawCull's container. It is app-owned storage and does not need a security-scoped URL. Cache records are keyed and validated against the source fingerprint, artifact schema, model/backend descriptor, and RawCull's embedding pipeline signature. A moved, renamed, changed, incompatible, or corrupt source is therefore treated as a cache miss and must be indexed again while the catalog scope is active.

### Semantic search reuses cached CLIP artifacts

Opening a catalog hydrates compatible artifacts from the app-owned cache into
`RawCullSemanticSearchModel`'s private semantic-artifact store. A semantic query then:

1. applies the ordinary catalog admission rules, such as filename and rating filters,
2. keeps only files with an artifact compatible with the currently selected CLIP backend,
3. encodes the literal text query with the local CLIP text encoder,
4. computes cosine similarity between that temporary text embedding and the cached image embeddings,
5. sorts the matches and exposes the selected highest-ranked files as the active catalog working set.

`searchSemantically(for:)` and `rankSemantically(query:files:)` do not decode RAW files, generate image embeddings, or read image contents from the catalog. The text-query embedding exists only for that search call and is not persisted. Consequently, semantic ranking itself does not acquire a new security scope; it uses in-memory artifacts that were restored or created earlier.

The catalog scope nevertheless remains active during semantic search. Ranked files can immediately flow into preview, zoom, export, culling, burst, or Review operations that do need their source URLs. Clearing a search changes the working set, not the security-scope owner or lifetime.

### Scope lifetime for the AI workflow

```mermaid
sequenceDiagram
    participant User
    participant VM as CatalogController
    participant Index as CLIP indexing
    participant Cache as App-owned artifact cache
    participant Search as Semantic search
    User->>VM: Select catalog
    VM->>VM: startAccessing catalog URL
    VM->>Cache: Hydrate compatible artifacts
    User->>Index: Index Similarity
    Index->>VM: Read source URLs under active scope
    Index->>Cache: Persist validated image artifacts
    User->>Search: Submit text query
    Search->>Cache: Use hydrated CLIP artifacts
    Note over Search: No source decoding and no new scope
    User->>VM: Close, cancel, or select another catalog
    VM->>VM: release session grant; final worker release stops access
```

## Copy Workflow Bookmark

The copy workflow reuses the active catalog as its source and persists only the
destination. `OpencatalogView` creates `destBookmark` when the user picks that
folder.

```mermaid
flowchart TD
    A["User picks destination"] --> B["startAccessing"]
    B --> C["bookmarkData(.withSecurityScope)"]
    C --> D["UserDefaults destBookmark"]
    D --> E["stopAccessing"]
    E --> F["Later: ExecuteCopyFiles resolves bookmark"]
    F --> G["start destination scope during rsync"]
    S["Selected catalog URL"] --> H["start source scope during rsync"]
    G --> I["cleanup stops both scopes"]
    H --> I
```

If the selected catalog scope cannot be started, the user is asked to reopen the
catalog. If `destBookmark` is missing or cannot be resolved, the user must
reselect the destination. A stale bookmark is regenerated while its resolved
scope is active. If source access succeeds but destination access fails,
`cleanup()` releases the source before returning the startup error.

## rsync Runtime Cleanup

`ExecuteCopyFiles` holds two `CopyScopedAccess` values, `sourceAccess` and
`destinationAccess`, obtained from `CopyBookmarkStore`. Each value represents one
successful start. `release()` stops access once, and an isolated `deinit` releases
it if the owner forgot. This is the RAII idea: the resource lifetime is the object
lifetime, so early returns cannot leak a scope.

`CopyBookmarkStore` takes its bookmark and scope calls as injected closures
(`CopyBookmarkOperations`), which lets tests count starts and stops without a real
sandbox.

`cleanup()` finishes the progress stream, releases both access values, clears process references, and is guarded by `didCleanUp` so multiple termination paths are safe.

`close()` sets `isClosing` and cancels the process. Since build 487 cleanup then waits for the
process to end, and the object keeps itself and both scopes alive until it does. Without a running process,
cleanup runs at once. Normal
termination constructs a `CopyDataResult` containing the output, typed outcome,
and immutable `CopyOperation` source/destination snapshot, invokes completion,
and then cleans up. There is no timing-delay dependency in the completion path.

The include list is written under `Application Support/RawCull/CopyLists`, not the user-selected source or destination. Cleanup removes the per-operation list on every path after it has been created.

## MCP Catalog Bookmark

When the user approves a catalog for MCP analysis, `CatalogController.authorizeMCPCatalog`
creates a bookmark with `.withSecurityScope` and `.securityScopeAllowOnlyReadAccess`.
It requires an active scope for that catalog first. The bookmark is stored in the
app's own preferences together with a fingerprint of the catalog's files. The
helper process never receives it. The shared grant that the helper can read holds
names and metadata only. `MCPAnalysisController` resolves the bookmark when it has
to open photos for a job or a follow-up assessment. If writing the shared grant
fails, the previous authorization is restored, so the two records cannot disagree.

## Selected JPG Export Destination

The export sheet can use an existing catalog or a folder returned by its **Choose...** file importer. `extractJPGDestination` remembers that choice for the lifetime of `FileOperationsModel`; it is not a persistent rsync-style bookmark.

Pressing **Extract** starts a separate security scope for the destination immediately before `ExtractAndSaveJPGs` begins. The scope remains active for the entire batch, including detached atomic writes performed by `SaveJPGImage`, and is stopped when `extractAndSavejpgs()` returns. The active source catalog scope remains a different ownership unit and covers RAW/JPEG reads. If source and destination happen to be the same URL, each successful start still belongs to its own operation and must receive its own stop.

Destination access failure prevents actor creation and presents **Export Not Started**. Individual extraction or write failures do not shorten the destination lifetime: the actor returns an aggregate result, the view model stops the destination scope, and then it presents **Export Incomplete** if needed.

## App Termination And Persistence

`AppDelegate.applicationShouldTerminate(_:)` returns `.terminateLater` and starts one termination task. That task awaits `cullingModel.flushPersistence()` before releasing the active catalog scope. A second termination request while the task is running also returns `.terminateLater` rather than starting another flush.

If persistence succeeds, the app stops the active catalog scope and replies
`true` to AppKit. If persistence fails, a modal recovery choice offers retry,
cancel quitting, or **Quit Without Saving**. Retry repeats the flush; cancel
keeps the app and scope alive; discard releases the scope and terminates while
explicitly acknowledging unsaved culling changes. Only one termination task is
active. Export and rsync retain their own cleanup ownership.

## File Writes

Writes outside the app container require an active user-granted scope. The main examples are:

| Write | Scope source |
|---|---|
| Extracted JPEG sidecars next to RAW files | active catalog scope |
| XMP rating sidecars next to RAW files (3.5.2) | the open catalog's grant, retained through `CatalogLifecycleCoordinator.retainSecurityScopedAccess(for:)` until the write returns |
| Selected JPG export folder | operation-owned destination scope |
| rsync destination writes | `destBookmark` scope |
| rsync include file | app Application Support folder, no external scope required |

App-owned JSON/cache files under Application Support or Caches do not need security-scoped access.

## What To Check When Changing This Area

- Keep one clear owner for each long-lived scope.
- Pair every successful start with a stop on all exit paths.
- Keep catalog switching and app termination behind a successful culling-state persistence flush.
- Keep the selected JPG destination scope open until the whole export actor returns; do not stop it after scheduling detached writes.
- Keep the active catalog scope alive for CLIP indexing and for operations launched from semantic-search results.
- Do not add per-file security-scope calls inside the CLIP indexer; the selected catalog directory owns that access.
- Keep semantic ranking cache-only. If it begins decoding source images, its security assumptions and UI behavior must be revisited.
- Store similarity artifacts and query-independent embeddings in app-owned storage, not beside the RAW files.
- Use bookmarks for persistent copy-folder access, not for every temporary catalog scan.
- When adding a new file write, ask whether it targets the app container or a user folder.
- If copy closes early, verify `ExecuteCopyFiles.cleanup()` still runs exactly once.
- Test partial rsync startup (source succeeds, destination fails) and partial JPG export failures as ownership cases, not only as UI errors.

## Read the grant implementation before changing cancellation

Read [Model/ViewModels/CatalogLifecycleCoordinator.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Model/ViewModels/CatalogLifecycleCoordinator.swift) for flush-before-switch
and task ownership, then [Model/RawImageLoading.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Model/RawImageLoading.swift) for `RawCullCatalogGrant`
and `RawCullCatalogAccess`. The registry holds weak references; it cannot extend
a session by itself. `retainAccess(for:)` deduplicates covering roots and uses
path components, avoiding a string-prefix match such as `/Photos` covering
`/PhotosOther`. Retaining an existing grant does not call the OS start API again.

[FileOperationsModel.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Model/ViewModels/FileOperationsModel.swift) retains source access separately from the
operation-owned destination scope. [EmbeddedJPGExportLoader.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Model/EmbeddedJPGExportLoader.swift) and
[FullSizePreviewLoader.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Model/FullSizePreviewLoader.swift) retain access at the read boundary as well. Tests
in [CatalogLifecycleCoordinatorTests.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCullTests/CatalogLifecycleCoordinatorTests.swift) verify that worker lifetime, rather
than the selected URL alone, controls the final stop.

## Exposure inspection and current release metadata

The private exposure renderer in
[ZoomPreviewHandler.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Model/Handlers/ZoomPreviewHandler.swift) retains a grant from
`RawCullCatalogAccess` until its render operation returns, including cancellation
that occurs during synchronous rendering. Generic parser support does not
change catalog grant ownership or turn a plain filesystem URL into permission.

The checked-in privacy manifest is [PrivacyInfo.xcprivacy](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/PrivacyInfo.xcprivacy).
[ReleaseMetadataTests.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCullTests/ReleaseMetadataTests.swift) checks tracking is false and
asserts the file-timestamp and app-owned UserDefaults declarations. This is
release metadata, separate from security-scope access and from notarization.
This source review does not certify sandbox behavior or platform compliance.

## Preload saves retain their operation owner

A preload task retains its catalog grant until its worker group drains. Each
worker releases the file's grid gate before awaiting its disk save, but retains
its slot until saving returns. Cancellation prevents later work at checked
boundaries; an atomic write already underway is awaited. Releasing a UI waiter
or cancelling a catalog does not prove every native operation has stopped.

## October 31 integration

`ZoomPreviewHandler` retains catalog access around the awaited RAW overlay render. The renderer owns pixels and source state, while the handler owns this access lifetime. Cancellation is checked around expensive native calls; grant ownership must cover their completion.

## Close-ups retain the catalog grant through rendering

[BurstCloseUpsView.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Views/ComparisonGridView/BurstCloseUpsView.swift)
retains `RawCullCatalogAccess` while reading source revisions and again
for each render worker. `withExtendedLifetime` holds the worker's access reference
through preview/developed loading and rasterization, including failure paths.
Closing a panel or cancelling a task does not justify stopping a grant while a
native decoder still uses it. The host revalidates file/render identity after the
awaited load before returning pixels.

Saved manual regions are preference-sized UserDefaults records, not writes to
the photo catalog, XMP sidecars or the rating store. The renderer itself writes
no region file into the catalog; existing developed-JPEG loader persistence
continues to follow its own established policy.

## Photo access from AI Assessments

The assessment window can display findings from an in-app burst batch or an MCP request. For entries of the open catalog, saved or from this session, the app asks the workspace to retain access to that catalog. For MCP entries it delegates to the controller’s saved follow-up grant. The shared window chooses access from the selected request’s origin. [RawCullApp](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Main/RawCullApp.swift)

---

← Previous: [File Read and Write Reference]({{< relref "/docs/basics/filereadandwrite.md" >}}) · Next: [Concurrency]({{< relref "/docs/speed/concurrency.md" >}}) →
