+++
aliases = ["/docs/security/"]
weight = 80
author = "Thomas Evensen"
title = "Security-Scoped URLs"
date = "2026-02-05"
lastmod = "2026-12-30"
tags = ["security", "sandbox", "bookmarks"]
categories = ["technical details"]
mermaid = true
reviewed_commit = "de69823f0732a976e574f6198c9cd54f6dad11fb"
reviewed_version = "3.5.6"
reviewed_build = 499
reviewed_on = "2026-12-30"
review_scope = "Read in full against the source at 3.5.6 build 499 and rewritten as a learning chapter. Earlier reviews are in the review record."
+++

**You will learn** how a sandboxed app gets, keeps and gives back permission to your folders, and why the *lifetime* of that permission is the difficult part.

**Read these files in order:** [CatalogLifecycleCoordinator.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Model/ViewModels/CatalogLifecycleCoordinator.swift), [RawImageLoading.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Model/RawImageLoading.swift) (`RawCullCatalogGrant` and `RawCullCatalogAccess`), [CopyBookmarkStore.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Model/ParametersRsync/CopyBookmarkStore.swift).

## The problem

RawCull runs in the macOS sandbox. It can use its own container freely, and nothing else. When you choose a folder in a file picker, macOS gives the app a URL that carries permission. Three things follow:

1. The permission must be switched **on** before use and **off** afterwards.
2. It is gone when the app quits, unless it is saved as a **bookmark**.
3. A plain path carries **no** permission. `/Users/me/Pictures` as text opens nothing.

```swift
let ok = url.startAccessingSecurityScopedResource()
...
url.stopAccessingSecurityScopedResource()
```

Each successful start needs exactly one stop. Without the stop, a system resource leaks. With one stop too many, another part of the app can lose access in the middle of its work.

## Why "start, work, stop" isn't enough

In a short function `defer` solves it, and `ScanFiles` does just that:

```swift
let didStartSecurityScope = url.startAccessingSecurityScopedResource()
defer {
    if didStartSecurityScope {
        url.stopAccessingSecurityScopedResource()
    }
}
```

Note the `if`: only a successful start may be stopped.

An open folder is different. Thumbnails, zoom, scoring, indexing and Review all read from it, for hours, and overlap. Now you open another folder while a RAW decode is running. The decode can't be stopped halfway. If access ends now, it fails, or worse. If access never ends, it leaks.

Nobody can say *when* the last reader is done. But Swift can.

## Let an object hold the permission

```mermaid
flowchart LR
    C["CatalogLifecycleCoordinator"] --> G["RawCullCatalogGrant"]
    T["Thumbnail preload"] --> G
    D["RAW decode"] --> G
    G -->|"last reference gone: deinit"| S["stopAccessing"]
```

`RawCullCatalogGrant` represents one successful start. Its `deinit` does the stop. Everyone who reads holds a reference, so access ends when the last one lets go. This pattern has a name, *resource acquisition is initialization* (RAII): the lifetime of the object *is* the lifetime of the resource.

A worker gets its reference like this:

```swift
let access = await RawCullCatalogAccess.shared.retainAccess(for: [url])
defer { withExtendedLifetime(access) {} }
```

Two details are easy to miss:

- **`withExtendedLifetime` is necessary.** Swift may release an object after its last *use*, not at the end of the scope. `access` is never used again, so without this line it could disappear before the decode has begun.
- **`RawCullCatalogAccess` only keeps weak references.** It helps workers find an active grant. It must not keep one alive, or access would never end.

It compares path *components*. With a plain text comparison, a grant for `/Photos` would seem to cover `/PhotosOther`.

### Worked example: changing folder during a decode

| Time | Event | Who holds Saturday's grant |
| --- | --- | --- |
| 0.0 s | Zoom starts to develop `DSC0419.ARW` | Coordinator, decode |
| 0.2 s | You select *Sunday Shoot*. Ratings are saved. | Coordinator, decode |
| 0.2 s | `cancelLoad()`: the coordinator lets go | Decode |
| 0.2 s | The decode's task is cancelled, but the native decoder is still running | Decode |
| 0.9 s | The decoder returns. The result is dropped. | Nobody: `deinit` stops access |

Cancelling a task is a request. It is not proof that the work has ended.

## Three kinds of permission

| Kind | Lives | Used for |
| --- | --- | --- |
| Active grant | While the folder is open and has readers | Browsing, analysis, XMP, source of a copy |
| Destination bookmark | Across launches, in UserDefaults | rsync destination |
| Read-only bookmark | While the authorization exists | A folder you approved for MCP |

## Who starts and who stops

The component that starts access must stop it. Everybody else *borrows*, and may not stop it.

| Operation | Owner | Ends |
| --- | --- | --- |
| Open catalog | `CatalogLifecycleCoordinator`, through the grant | When the coordinator and all workers have let go |
| Directory scan | `ScanFiles`, its own short scope | `defer` |
| Thumbnails, zoom, close-ups, indexing, scoring | Borrow the grant | When their work returns |
| XMP plan and apply | `XMPExchangeController` holds the grant | When the engine returns |
| JPG export | `FileOperationsModel` starts the *destination* | After the whole batch, including failures |
| rsync copy | `ExecuteCopyFiles` holds source and destination | `cleanup()`, once rsync has ended |
| MCP job | `MCPAnalysisController`, from the bookmark | When the job has finished |

**Search needs no permission.** Indexing opens photos and saves *embeddings*, lists of numbers, in RawCull's own container. A text search compares numbers and opens no photo. See [Semantic search]({{< relref "/docs/ai/semantic-search.md" >}}).

## Bookmarks: permission that survives a restart

A bookmark is data that macOS can turn back into a URL with permission. [CopyBookmarkStore](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Model/ParametersRsync/CopyBookmarkStore.swift) saves one for the copy destination:

```mermaid
flowchart TD
    A["You pick a destination"] --> B["start, make bookmark, stop"]
    B --> C["UserDefaults: destBookmark"]
    C --> D["Later: resolve the bookmark"]
    D --> E["start: CopyScopedAccess"]
    E --> F["rsync runs"]
    F --> G["release"]
```

- A bookmark can be *stale*, for example because the folder was renamed. It still works once, and is saved again while access is active.
- If it can't be resolved, you are asked to choose again. RawCull does not try the path, which carries no permission.
- `CopyScopedAccess.release()` is safe to call twice, and `deinit` calls it if nobody else did.

If the source opens but the destination doesn't, `cleanup()` gives the source back before the error is shown. This halfway state is the one that is easiest to forget.

The store takes its four system calls as closures in `CopyBookmarkOperations`. A test can count starts and stops, and check that they are equal, without a sandbox.

## MCP: permission for a helper

An outside AI client talks to RawCull through a small helper program. When you approve a folder, `authorizeMCPCatalog`:

1. requires that the folder is open with active access;
2. makes a **read-only** bookmark, and stores it in the app's own preferences with a fingerprint of the files;
3. writes a shared grant that the helper can read. It holds names and metadata, never the bookmark.

If step 3 fails, step 2 is undone, so the two records can't disagree. The helper itself never gets access to a photo. See [MCP Server]({{< relref "/docs/mcp/_index.md" >}}).

## Quitting

`applicationShouldTerminate` saves the ratings *before* it releases access. If the save fails and you choose **Cancel Quit**, the folder is still open and nothing is lost. [App launch]({{< relref "/docs/basics/app-launch.md" >}}#step-6-quitting) has the diagram.

## The privacy manifest

[PrivacyInfo.xcprivacy](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/PrivacyInfo.xcprivacy) tells Apple which sensitive system functions the app uses, here file dates and UserDefaults, and that it does not track. It is a declaration. It gives no permission. [ReleaseMetadataTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/ReleaseMetadataTests.swift) checks that it stays correct.

## Rules to keep

- One owner per permission. The one who starts, stops.
- Hold the grant for the whole operation, including native calls that ignore cancellation.
- Don't start access for every file. The folder's grant covers its files.
- Save before you release.
- Never replace a failed bookmark with a plain path.
- Test the halfway cases: source open but destination refused, cancelled during a decode, app closed during a copy.

## Try it

In a copy of the project, remove `withExtendedLifetime` from one worker. Would the tests notice? Read [CatalogLifecycleCoordinatorTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/CatalogLifecycleCoordinatorTests.swift) to see how a worker's lifetime is tested, and why this mistake often seems to work in a debug build.

**Tests:** [CatalogLifecycleCoordinatorTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/CatalogLifecycleCoordinatorTests.swift), [CopyBookmarkStoreTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/CopyBookmarkStoreTests.swift) and [ExecuteCopyFilesStartupTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/ExecuteCopyFilesStartupTests.swift).

---

← Previous: [File Read and Write Reference]({{< relref "/docs/basics/filereadandwrite.md" >}}) · Next: [Concurrency]({{< relref "/docs/speed/concurrency.md" >}}) →
