+++
aliases = ["/docs/packages/xmpsidecarkit/"]
author = "Thomas Evensen"
title = "How XMPSidecarKit Is Constructed"
linkTitle = "XMPSidecarKit Architecture"
date = "2026-12-04"
lastmod = "2026-12-30"
description = "A detailed guide to XMPSidecarKit's rating values, sidecar naming and format policy, namespace-aware reading, minimal text patching, change detection, atomic apply, exchange state and RawCull integration."
tags = ["xmp", "ratings", "sidecar", "swift-package", "architecture"]
categories = ["technical details"]
mermaid = true
weight = 60
reviewed_commit = "de69823f0732a976e574f6198c9cd54f6dad11fb"
reviewed_version = "3.5.6"
reviewed_on = "2026-12-30"
review_scope = "Read in full against XMPSidecarKit 1.0.0 and its use in RawCull 3.5.6 build 499, and rewritten as a learning chapter. Earlier reviews are in the review record."
reviewed_build = 499
+++

# How XMPSidecarKit Is Constructed

**You will learn** how two programs can share a small text file without destroying each other's work.

**Read these files in order:** [XMPRating.swift](https://github.com/rsyncOSX/XMPSidecarKit/blob/11c3cb0d0ffb1e855def9fe8e5bdb541f5fd7eb3/Sources/XMPSidecarKit/XMPRating.swift), [XMPSidecarReader.swift](https://github.com/rsyncOSX/XMPSidecarKit/blob/11c3cb0d0ffb1e855def9fe8e5bdb541f5fd7eb3/Sources/XMPSidecarKit/XMPSidecarReader.swift), [XMPSidecarPatcher.swift](https://github.com/rsyncOSX/XMPSidecarKit/blob/11c3cb0d0ffb1e855def9fe8e5bdb541f5fd7eb3/Sources/XMPSidecarKit/XMPSidecarPatcher.swift), [XMPExchangePlanner.swift](https://github.com/rsyncOSX/XMPSidecarKit/blob/11c3cb0d0ffb1e855def9fe8e5bdb541f5fd7eb3/Sources/XMPSidecarKit/XMPExchangePlanner.swift), [XMPExchangeEngine.swift](https://github.com/rsyncOSX/XMPSidecarKit/blob/11c3cb0d0ffb1e855def9fe8e5bdb541f5fd7eb3/Sources/XMPSidecarKit/XMPExchangeEngine.swift). Then the app side: [XMPExchangeAdapter.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Model/XMP/XMPExchangeAdapter.swift) and [XMPExchangeController.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Model/XMP/XMPExchangeController.swift).

This page describes version `1.0.0`, commit `11c3cb0d0ffb1e855def9fe8e5bdb541f5fd7eb3`, which RawCull 3.5.6 build 499 uses.

[XMPSidecarKit](https://github.com/rsyncOSX/XMPSidecarKit) exchanges stars and rejects between a photo app and editors such as Lightroom Classic, Capture One, DxO PhotoLab and darktable. The values are in a small `.xmp` file beside each RAW file.

**The problem.** You rate `DSC0419` three stars in RawCull and export. In Lightroom you develop the photo and change the rating to four. Later you export from RawCull again. A simple program would write three and perhaps lose the develop settings. This package must notice that *the editor* changed the rating, change only a few characters when it does write, and never guess who is right.

It needs Swift tools 6.2, Swift 6 language mode and macOS 26 or newer. It has no other package dependencies and uses ImageIO, `XMLParser` and CryptoKit. See the [README](https://github.com/rsyncOSX/XMPSidecarKit/blob/11c3cb0d0ffb1e855def9fe8e5bdb541f5fd7eb3/README.md), [changelog](https://github.com/rsyncOSX/XMPSidecarKit/blob/11c3cb0d0ffb1e855def9fe8e5bdb541f5fd7eb3/CHANGELOG.md), [manifest](https://github.com/rsyncOSX/XMPSidecarKit/blob/11c3cb0d0ffb1e855def9fe8e5bdb541f5fd7eb3/Package.swift) and [license](https://github.com/rsyncOSX/XMPSidecarKit/blob/11c3cb0d0ffb1e855def9fe8e5bdb541f5fd7eb3/LICENSE).

## 1. Products And Dependency Direction

| Product | Responsibility |
| --- | --- |
| `XMPSidecarKit` | Rating values, sidecar naming and format policy, exchange planning, ImageIO read, text patch and verification, atomic writes, exchange-state store |
| `XMPSidecarUI` | Optional SwiftUI `Table` of plan entries with a per-file conflict choice and notices |

```mermaid
flowchart TD
    Host["Host app adapter\n(rating mapping, folder access)"] --> UI["XMPSidecarUI\nXMPExchangePlanList"]
    Host --> Kit["XMPSidecarKit\nXMPExchangeEngine"]
    UI --> Kit
    Kit --> ImageIO["ImageIO\nCGImageMetadataCreateFromXMPData"]
    Kit --> FS["Sidecar files\nbeside the originals"]
    Kit --> Store["XMPExchangeStateStore\n(host chooses the location)"]
```

Both targets enable `InferIsolatedConformances` and
`NonisolatedNonsendingByDefault`. The test target depends only on
`XMPSidecarKit` and copies a `Fixtures` folder of real and reconstructed editor
sidecars.

The host owns:

- the rating store and the meaning of its values (the package speaks only XMP
  values);
- file access: it passes plain folder URLs it can already read and write, and the
  package never resolves security-scoped bookmarks;
- where the exchange state is stored;
- presentation: the sheet, the Apply button and what happens after it.

The package is deliberately not a general XMP library. It does not read or write
arrays, structures, qualifiers, language alternatives or aliases, never embeds
XMP into image files, and never touches labels, keywords or develop settings.

## 2. Values: `XMPRating`

`XMPRating` is a validated `-1...5` value: `-1` reject, `0` unrated, `1...5`
stars. `init?(_:)` refuses anything outside the range, and `init?(xmpText:)`
parses the text found in a sidecar. Editors may write `"3.0"`, so a whole-number
decimal is accepted; `"2.5"`, `"7"`, `"0x3"` and `"3e0"` are refused. A rating
the package cannot represent is reported, never overwritten (section 6).

The `Codable` form is `{"value": 3}`, and decoding refuses out-of-range values,
so a damaged state file cannot inject a rating of 99.

Ratings are **normalised** before every comparison: `0` and "no rating" mean the
same thing (`XMPExchangePlanner.normalised`). Host meanings such as RawCull's
keeper state are translated by the host before and after an exchange.

## 3. Which File Owns Which Sidecar

### Naming

`SidecarNaming` has two policies:

| Policy | Example | Used by |
| --- | --- | --- |
| `replaceExtension` | `_DSC1234.ARW` → `_DSC1234.xmp` | Lightroom Classic, Adobe Bridge, Camera Raw, Capture One, DxO PhotoLab |
| `appendExtension` | `_DSC1234.ARW` → `_DSC1234.ARW.xmp` | darktable |

`sidecarURL(for:in:)` returns `nil` for a name that is not a single path
component (`../x/IMG.ARW`, `.`, `..`), so nothing is ever read or written outside
the folder.

### Format policy

`SidecarFormatPolicy.proprietaryRAW` lists the proprietary RAW extensions that
get a sidecar (`arw`, `nef`, `cr2`, `cr3`, `raf`, `orf`, `rw2`, `pef`, `iiq` and
others). DNG, JPEG, TIFF and HEIC are deliberately absent: editors read the XMP
embedded in those files and ignore a `.xmp` beside them, so a sidecar there would
never be read.

### RAW+JPEG pairs

`SidecarAssigner.assign` decides ownership before any file is read. With
`replaceExtension`, `_DSC1.ARW` and `_DSC1.JPG` map to the same `_DSC1.xmp`. The
first original that uses a sidecar owns it (`.owns(sidecarName:)`); the other is
`.sharedWith(owner:)`. Originals that use no sidecar are `.embeddedXMPFormat`.
Names are compared case-insensitively, as on default macOS volumes.

### Finding sidecars on disk

`SidecarLocator` scans the folder once and matches `.xmp` names
case-insensitively, returning the name on disk, so `_DSC1.XMP` is found for
`_DSC1.ARW`. `existingSidecarNames(for:in:naming:formats:)` returns only sidecars
that exist, in input order and without duplicates. This list is meant for the
rsync `--files-from` handoff, where a missing name would turn a copy into a
partial transfer.

## 4. Reading A Sidecar

`XMPSidecarReader.read` produces an internal `XMPSidecarSnapshot`: the bytes,
their SHA-256 digest, the parsed rating or the unsupported rating text,
`xmp:MetadataDate`, any `MicrosoftPhoto:Rating`, and a form issue if the patcher
could not change the file.

```mermaid
flowchart TD
    Bytes["Sidecar bytes"] --> XML{"XMLParser:\ncomplete, well-formed?"}
    XML -- no --> Malformed["malformedXMP\n(line N / file is empty)"]
    XML -- yes --> IIO{"ImageIO parse"}
    IIO -- nil --> Quotes{"Single-quoted\nnamespaces?"}
    Quotes -- yes --> Retry["Retry on a copy with\ndouble-quoted declarations"]
    Quotes -- no --> Empty{"Has rdf:RDF?"}
    Empty -- yes --> NoProps["Empty sidecar\n(no properties)"]
    Empty -- no --> Malformed
    IIO -- metadata --> Props["Properties by namespace URI"]
    Retry --> Props
    Props --> Snapshot["XMPSidecarSnapshot"]
    Bytes --> Layout["XMPTextLayout scan\n→ formIssue"]
    Layout --> Snapshot
```

Four details matter:

- **Namespace, not prefix.** Properties are found by namespace URI
  (`http://ns.adobe.com/xap/1.0/`) and name, so older Adobe files that bind the
  namespace to `xap:` read the same as `xmp:`. ImageIO is namespace-aware and
  accepts both the attribute and element forms, the packet wrapper and a UTF-8
  byte-order mark.
- **Strict XML first.** ImageIO is lenient: a file cut off inside
  `rdf:Description` still parses, with the properties after the cut missing. A
  missing rating would then import as "unrated" and clear the app's rating. The
  reader therefore parses the bytes with `XMLParser` before ImageIO and fails
  incomplete files with `malformedXMP`.
- **ExifTool quoting.** ImageIO returns nothing when namespaces are declared in
  single quotes, as ExifTool writes them. The reader retries on an in-memory copy
  with those declarations in double quotes. The file itself is not changed.
- **Empty is not broken.** ImageIO also returns `nil` for well-formed XMP with
  no properties. If an `rdf:RDF` element exists, the sidecar is treated as empty.

## 5. Writing: Patch, Never Re-Serialize

Editors store develop settings, keywords, labels and history in the same
sidecar. Rewriting the whole XMP model, as a general toolkit does, would reorder
and reformat that content. XMPSidecarKit instead changes only the text of
`xmp:Rating` and `xmp:MetadataDate`; every other byte stays the same.

### `XMPTextLayout`

`XMPTextLayout` scans the text, outside comments, for the prefixes bound to the
XMP namespace and finds the rating and metadata date in either form:

- attribute: `xmp:Rating="3"`, keeping the whitespace before it;
- simple element: `<xmp:Rating>3</xmp:Rating>`, keeping the line's indentation.

Anything else throws `unsupportedXMPForm` and the file is left alone: the XMP
namespace as the default namespace, a non-UTF-8 file, a rating that appears
more than once, an empty element, an `rdf:parseType="Resource"` or nested
element, or an element that is not closed.

### `XMPSidecarPatcher`

`updatedSidecar(from:rating:metadataDate:timeZone:)` has three cases:

| Existing sidecar | Edit |
| --- | --- |
| Rating and date present | Replace both values in place |
| Rating present, no date | Replace the rating; insert the date right after it in the same form, prefix and layout |
| No rating | Insert the rating (and the date, if missing) as attributes of the `rdf:Description` that declares the XMP prefix itself; otherwise the first `Description` when an ancestor declares it; otherwise add a declaration under a free prefix (`xmp`, `xmp1`, …) |
| No sidecar | A minimal sidecar without packet wrapper or padding, with `x:xmptk="XMPSidecarKit 1.0.0"` |

A declaration counts only when it binds the prefix itself, so `xmlns:xmpMM` is
not taken for `xmlns:xmp`. Inserted line breaks follow the file's own (CRLF in
CRLF files), and a byte-order mark is preserved. `xmp:MetadataDate` is written
as ISO 8601 with seconds and offset, for example `2026-12-04T10:12:03+01:00`.

### Verification

`XMPSidecarVerifier` reads every result back before it is returned. The rating
and date must read back exactly, the file must still be patchable, and, when
there was an original, the set of all other properties (namespace, path and
value) must be identical before and after. Any difference fails with
`verificationFailed` and nothing is written.

## 6. Planning: Change Detection Without Timestamps

`XMPExchangeEngine` is an actor. `planExport` and `planImport` load the folder's
exchange state, then let the internal `XMPExchangePlanner` decide one
`XMPPlanEntry.Action` per file. Planning reads sidecars and writes nothing.

Input is a list of `XMPExchangeItem` (file name plus the app rating already in
XMP values, `nil` for none). A file name given twice is planned once; the first
item wins and the entry carries `Notice.repeatedItemsIgnored`. Names that are not
a single path component fail at planning.

### Before the rules apply

| Situation | Action |
| --- | --- |
| Format reads embedded XMP | `skipped(.embeddedXMPFormat)` |
| Another original owns the sidecar | `skipped(.sidecarSharedWith(owner))` |
| A symbolic link or folder has the sidecar's name (export) | `failed(.unreadableSidecar)`; import reads through a link to a regular file |
| Unreadable or malformed sidecar | `failed(...)` with the reason |
| Rating not a whole number in `-1...5` | `skipped(.unsupportedRating(text))` |
| Rating in a form the patch does not change | `skipped(.unsupportedXMPForm)` |
| No sidecar on disk | Export: `createSidecar`, or `skipped(.noAppDecision)` without an app rating. Import: `skipped(.noSidecarRating)` |

A deleted sidecar never clears a rating in the app.

### The change-detection table

"Changed" means different from the `XMPExchangeRecord` saved after the last
successful exchange: the agreed rating and the SHA-256 of the sidecar bytes. File
modification times are never used; they change on copies, restores and syncs. A
sidecar counts as changed only when its digest differs **and** its rating
differs from the record, so a sidecar edited elsewhere without touching the
rating stays `unchanged`.

| App changed | Sidecar rating changed | Export | Import |
| --- | --- | --- | --- |
| no | no | `unchanged` | `unchanged` |
| yes | no | `updateSidecar`, or `clearSidecarRating` when the app rating was cleared | `skipped(.appNewer)` |
| no | yes | `skipped(.sidecarNewer)` | `importRating(sidecar)` |
| yes | yes | `unchanged` if they now agree, otherwise `conflict` | same |

Without a record (first exchange), the two sides are compared directly: equal
ratings are `unchanged`, different ones a `conflict`, an app rating with an
unrated sidecar is `updateSidecar` on export, and a sidecar rating with an
unrated app is `importRating` on import. An unrated app value on a first
export is `skipped(.noAppDecision)`: no decision is not a decision to clear.

`clearSidecarRating` is the one case where an unrated app value is written: a
record shows the sides last agreed on a rating, and the photographer has since
cleared it, so the sidecar gets `0`.

### Worked example: who changed it?

The record after the last exchange says `DSC0419` = 3. `DSC0420` was never exchanged.

| Photo | RawCull now | Sidecar now | Record | Export does | Import does |
| --- | --- | --- | --- | --- | --- |
| 0419 | 3 | 3, but new develop settings | 3 | `unchanged`: only the digest differs | `unchanged` |
| 0419 | 5 | 3 | 3 | `updateSidecar` to 5 | `skipped(.appNewer)` |
| 0419 | 3 | 4 | 3 | `skipped(.sidecarNewer)` | `importRating(4)` |
| 0419 | 5 | 4 | 3 | `conflict`: you choose | `conflict` |
| 0419 | none | 3 | 3 | `clearSidecarRating`: writes 0 | `skipped(.appNewer)` |
| 0420 | none | 4 | none | `skipped(.noAppDecision)` | `importRating(4)` |

Compare the last two rows. RawCull has no rating in either. In one you *removed* a rating, in the other you never decided. Only the record can tell them apart, and that is why it exists.

### Notices

Notices inform without changing the action. `microsoftPhotoRatingPresent` is
shown only when RawCull would write the sidecar, because Windows tools read the
0–99 `MicrosoftPhoto:Rating`, which the package does not change and which will
then disagree.

### Progress and cancellation

Both plan functions take an optional `XMPProgressHandler`, called on the
engine's actor with an `XMPExchangeProgress` after each file; hosts hop to the
main actor before touching UI. Planning checks for cancellation before each
file and throws `CancellationError`. Nothing has been written, so nothing needs
undoing.

## 7. Applying A Plan

`apply(_:resolutions:progress:)` runs the internal `XMPExchangeApplier` and
returns `XMPApplyOutcome`. It never throws.

| Action | Export result | Import result |
| --- | --- | --- |
| `createSidecar`, `updateSidecar` | `written` | — |
| `clearSidecarRating` | `written` with `xmp:Rating="0"` | — |
| `importRating(r)` | — | `importValue(r)` |
| `unchanged` | `unchanged`, record refreshed to the current digest | same |
| `conflict` + `keepApp` | `written` (an unrated app value as `0`) | `skipped`; import never writes |
| `conflict` + `keepSidecar` | `importValue(sidecar)` | `importValue(sidecar)` |
| `conflict` without a resolution, or `skip` | `skipped` | `skipped` |
| `skipped`, `failed` | passed through | passed through |

### Safety checks per file

- **Plans are public values.** A plan entry's sidecar name must be a single path
  component with the `.xmp` extension, or the entry fails with
  `invalidSidecarName`. A forged plan cannot target an original or a path
  outside the folder.
- **Stale sidecars.** Before writing, the current bytes must hash to the
  digest the plan saw, or the file must still be absent for a new sidecar.
  Otherwise the result is `failed(.staleSidecar)` and the file is untouched.
  Import values are checked the same way.
- **Atomic swap.** `AtomicFileWriter` writes `.<name>.<UUID>.tmp` in the same
  folder, then uses `replaceItemAt` for an existing sidecar or `moveItem` for a
  new one, which fails if a file appeared meanwhile. A failed write removes the
  temporary file. Readers see the old bytes or the new ones, never a partial
  file.

### State and cancellation

Written and agreed (`unchanged`) files produce records, saved once per apply
through `store.merge`. A failed file is never recorded and can be retried. If
the save fails, the outcome still carries every result plus `stateError`; the
sidecars already written are found in step by the next plan.

Cancellation is checked between files, never inside one. Files not reached are
reported as `cancelled` (`XMPApplyOutcome.wasCancelled`), and files handled
before are recorded as usual.

### Import is two-phase

Import never writes sidecars and records nothing during `apply`. The host stores
each `importValue` in its own rating store, even when `stateError` is set, and
then calls `recordImported(_:in:)` with those results. A crash between the two
steps leaves the files planned as `importRating` again, never as a false
`unchanged`.

```mermaid
sequenceDiagram
    participant Host
    participant Engine as XMPExchangeEngine
    participant Disk as Sidecars
    participant Store as State store
    Host->>Engine: planImport(folder, items)
    Engine->>Store: load(folder)
    Engine->>Disk: read, hash, parse
    Engine-->>Host: XMPExchangePlan
    Host->>Engine: apply(plan, resolutions)
    Engine->>Disk: re-hash (stale check)
    Engine-->>Host: importValue results
    Host->>Host: store ratings
    Host->>Engine: recordImported(results, plan)
    Engine->>Store: merge(records)
```

## 8. Exchange State

`XMPExchangeStateStore` is a protocol with `load`, `save` and `merge`. The
engine saves only through `merge`, and the default implementation does
load-merge-save. Stores that can suspend between those steps should implement
`merge` themselves.

`JSONFileExchangeStateStore` keeps all folders in one JSON file, keyed by the
standardized folder path, then by original file name:

- the file is read again on every call, so another app instance, a restored
  backup or a manual edit is never overwritten with stale contents;
- every read and every read-merge-write holds an advisory `flock` on
  `<name>.lock`, so stores in different processes never lose each other's
  records;
- `merge` runs without suspending, so a concurrent `apply` and `recordImported`
  on one folder keep both sets of records;
- a record that cannot be decoded is dropped and counted in
  `droppedRecordCount`; the rest of the file is kept;
- a file that is not a state file is moved to
  `<name>.corrupt-<date>-<id>` (`quarantinedFileURL`) and the store starts empty;
- a missing `version` reads as 1; a newer version fails with
  `stateStoreFailed` and is left untouched.

Planning from an empty or partial state is always safe: without a record, the
two sides are compared directly.

## 9. RawCull Integration

RawCull pins XMPSidecarKit **1.0.0** exactly and links both products (`XMPSidecarKit`, `XMPSidecarUI`) into the app target. The workflow was tried first in **RawCullXMP**, a small local test app without a sandbox. The adapter and the sheets came to RawCull nearly unchanged. The real difference is the sandbox.

### Rating mapping

RawCull stores `nil` unrated, `-1` reject, `0` keeper and `2...5` stars (keys 1
and 2 both give two stars). The app adapter translates:

| RawCull | Exported `xmp:Rating` | Imported `xmp:Rating` | RawCull |
| --- | --- | --- | --- |
| `nil` | not written (or `0` via `clearSidecarRating`) | `0` or missing | `nil` |
| `-1` reject | `-1` | `-1` | `-1` |
| `0` keeper | `1` | `1` | `0` |
| `2...5` | same | `2...5` | same |

The keeper rule lives in the host, so another host can map differently.

### Where the code lives

| Change | Where |
| --- | --- |
| Exact version pin, both products on the app target | `RawCull.xcodeproj`, `Package.resolved` |
| Rating mapping, `XMPExchangeItem`s, import states, copy-blocking entries | [Model/XMP/XMPExchangeAdapter.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Model/XMP/XMPExchangeAdapter.swift) |
| Engine, state file, catalog access, storing imports, import check, copy preflight | [Model/XMP/XMPExchangeController.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Model/XMP/XMPExchangeController.swift) |
| Preview, conflict choice, progress, result sheet and the import banner | [Views/XMP/XMPExchangeSheet.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Views/XMP/XMPExchangeSheet.swift) |
| Banner placement above the main content, the two sheets | [Main/RawCullMainView.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Main/RawCullMainView.swift) |
| **Export Ratings to XMP…** (⇧⌘E) and **Import Ratings from XMP…** (⇧⌘I) | File menu, [MenuCommands.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Views/Tools/MenuCommands.swift) |
| Import check once a catalog's ratings are loaded | `CatalogController.onCatalogRatingsReady`, set in `RawCullViewModel` |
| Copy sidecars, write ratings before copying | [CopyFilesView.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Views/CopyFiles/CopyFilesView.swift), [ExecuteCopyFiles.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Model/ParametersRsync/ExecuteCopyFiles.swift) |
| Mapping tests and an export/import round trip | [RawCullTests/XMPExchangeAdapterTests.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/XMPExchangeAdapterTests.swift) |

`XMPExchangeController` is created by `RawCullViewModel` and injected into the
environment with the other workspace slices. The engine uses
`.replaceExtension` naming and the default `.proprietaryRAW` format policy.
RawCull catalogs list only RAW files, so RAW+JPEG pairs do not arise there.

### Sandbox and file access

RawCull is sandboxed with `ENABLE_USER_SELECTED_FILES = readwrite`, so a catalog
folder the user chose can be written as well as read. The package never
resolves bookmarks; the controller does the security-scoped work:

- Plan and apply ask `CatalogLifecycleCoordinator.retainSecurityScopedAccess(for:)`
  for a grant. It returns the grant the open catalog already holds, or starts a
  new one, and the controller keeps it alive until the engine call returns. A
  refused grant fails with "reopen the catalog", as copying does.
- The copy path already acquires the source through `CopyBookmarkStore`.
  `ExecuteCopyFiles` now acquires it before writing the file list, because
  listing sidecars reads the source folder.
- The exchange state is
  `~/Library/Containers/no.blogspot.RawCull/Data/Library/Application Support/RawCull/xmp-exchange.json`,
  a separate file from the saved culling data. The package's lock file sits
  beside it.

### Storing imported ratings

Imported values (and **Keep sidecar** choices on export) reach the culling
store before the exchange state records them:

```mermaid
sequenceDiagram
    participant Sheet as XMPExchangeSheet
    participant C as XMPExchangeController
    participant E as XMPExchangeEngine
    participant M as CullingModel
    Sheet->>C: apply(plan, resolutions)
    C->>E: apply (catalog grant held)
    E-->>C: results with importValue
    C->>M: applyRatingStates(states, in: catalog)
    C->>M: flushPersistence()
    alt saved
        C->>E: recordImported(results, in: plan)
    else not saved
        C-->>Sheet: ratingsNotSaved (nothing recorded)
    end
    Sheet->>C: checkSidecars(in: catalog)
```

If the culling store could not be read, nothing is applied to it
(`ratingsNotWritable`). If it cannot be saved, the values are not recorded, so
the next import offers them again instead of treating them as done. After
storing, the rating cache and the filtered grid are rebuilt through
`CullingController.refreshCullingDerivedState()`.

### Import check on catalog open

When a catalog has loaded and its ratings are in the rating cache (before
thumbnail creation starts), `onCatalogRatingsReady` starts a background
`planImport`. Nothing is applied. If sidecars hold ratings to import or in
conflict, a banner offers **Review Import…** or **Not Now**. The message counts
the photos (one photo reads "1 photo has a new rating in its XMP sidecar"), and
the detail line splits them into ratings that can be imported and conflicts with
changes made in RawCull.

The banner is the first row of `RawCullMainView`'s body: a `VStack` holds the
banner and a divider above the main content, so the sidebar, the grid and the
photo start below it, and it has an opaque bar background. An overlay would cover
the sidebar and the photo. **Not Now** hides it until the next check, and it is not shown while
an AI assessment fills the window.

A new check cancels the previous one, and the banner is shown only while its
folder is the selected catalog. The check runs again after every apply.

### Copy with sidecars

The Copy sheet has an **XMP Sidecars** section with two options, both on by
default and remembered (`copyXMPSidecars`, `writeXMPSidecarsBeforeCopy`):

- **Copy XMP sidecars with the RAW files** appends
  `existingSidecarNames(for:in:)` for the selected RAW files to the rsync
  `--files-from` list, so one rsync run copies both.
- **Write changed ratings to sidecars before copying** plans an export for the
  selected files only. Creates and updates are applied without asking. A
  conflict or a newer sidecar stops before anything is written, and the sheet
  offers **Open Export Ratings to XMP…**, which opens Export once the Copy
  sheet has closed. A dry run never writes sidecars.

  A sidecar that cannot be read or written also stops the copy. The sheet
  names up to five files and the first error, and **Copy Anyway** copies the photos with the
  sidecars as they are. The other sidecars were already written.

### What stays the same

Nothing changes in RawCull's saved-file JSON. AI recommendations, burst winners
and Review findings never become ratings because an exchange ran; only
explicit ratings are exported, and only imported ratings are written back.

## 10. Tests And Qualification

The package has 141 Swift Testing `@Test` functions, several of them
parameterized, in nine files:

| File | Covers |
| --- | --- |
| `XMPSidecarKitTests` | Rating values, naming, state-store basics |
| `SidecarFormatTests` | Format policy, RAW+JPEG assignment, case-insensitive lookup |
| `SidecarReadPatchTests` | ImageIO read, `xap:` prefix, BOM, decimal and duplicated ratings, resource form, minimal patches, verification |
| `PlanningTests` | Every row of the change-detection table, first exchange, missing and malformed sidecars |
| `ApplyTests` | Create, patch, clear, conflicts, stale sidecars, state saving, two-phase import |
| `ProgressCancellationTests` | Progress reporting, cancellation during plan and apply |
| `ReviewFixTests`, `SecondReviewFixTests` | Pre-release review fixes: path components, links, forged plans, lock and quarantine behavior, concurrent merges, CRLF |
| `EditorFixtureTests` | Real and reconstructed editor sidecars |

Editor fixtures:

| Editor | Naming | Rating form | Fixture |
| --- | --- | --- | --- |
| DxO PhotoLab | `replaceExtension` | Element | Real, plus the same file after an in-place edit by the kit, and a truncated copy |
| Lightroom Classic, Adobe Bridge, Camera Raw | `replaceExtension` | Attribute | Real, from Adobe Bridge (Adobe XMP Core 7.0) |
| ExifTool | Either | Element, single-quoted namespaces | Real (ExifTool 13.65) |
| Capture One | `replaceExtension` | Element | Reconstructed |
| darktable | `appendExtension` | Attribute | Reconstructed |

For each, the tests read the rating and date and check that a patch changes only
those values; the real fixtures are also rejected, cleared and taken through a
round trip. `XMPSidecarUI` has no automated tests; it is exercised by
RawCullXMP.

The tests cannot show what an editor does with a written sidecar: whether an
open catalog re-reads it, how Capture One treats `-1`, or whether a
wrapper-less sidecar is accepted. That is recorded per editor and version in
RawCullXMP's manual test plan.

## 11. Comparison With The Adobe XMP Toolkit

The [Adobe XMP Toolkit SDK](https://github.com/adobe/XMP-Toolkit-SDK) is the
reference XMP implementation. XMPSidecarKit covers one property plus the
exchange workflow around it, and follows the toolkit where they overlap:

| Function | Adobe XMP Toolkit | XMPSidecarKit |
| --- | --- | --- |
| Parse | Full data model (`ParseFromBuffer`) | ImageIO, namespace-aware |
| Identify a property | Namespace URI plus name | Same |
| Serialize | Rewrites the whole model | Text patch of two values, verified by re-parsing |
| Safe save | Temporary file, then swap | Same, plus a digest check against concurrent change |
| Sidecar location for RAW | Not documented | Naming, format policy and pair assignment |
| Exchange state, plans, conflicts | None | State store, plans, resolutions |

The toolkit is not a dependency: it is C++, needs process-wide initialization,
reports errors as C++ exceptions Swift cannot catch, and would still leave every
exchange-specific part to be written.

## Rules to keep

1. **Patch, do not rewrite.** The other bytes in the file are someone else's work.
2. **Compare content, not dates.** A copy, a restore or a sync changes the date and nothing else.
3. **No decision is not a decision to clear.**
4. **Write a new file, then swap.** A reader must see the old file or the new one, never half of one.
5. **Record an import only after the host has saved it.** A crash in between then repeats the import, and loses nothing.
6. **A damaged file is not an empty file.** Reading a cut-off sidecar as *unrated* would delete a rating.

## Try it

Make a folder with copies of two RAW files. Rate one and choose **File › Export Ratings to XMP…**. Open the `.xmp` in a text editor, change the rating, and export again. Predict the row of the table before you look at the sheet.

## Source Map

Paths below belong to the XMPSidecarKit repository at the reviewed revision:

| Topic | XMPSidecarKit source |
| --- | --- |
| Products, platform and settings | [Package.swift](https://github.com/rsyncOSX/XMPSidecarKit/blob/11c3cb0d0ffb1e855def9fe8e5bdb541f5fd7eb3/Package.swift) |
| Rating values | [Sources/XMPSidecarKit/XMPRating.swift](https://github.com/rsyncOSX/XMPSidecarKit/blob/11c3cb0d0ffb1e855def9fe8e5bdb541f5fd7eb3/Sources/XMPSidecarKit/XMPRating.swift) |
| Naming and on-disk lookup | [Sources/XMPSidecarKit/SidecarNaming.swift](https://github.com/rsyncOSX/XMPSidecarKit/blob/11c3cb0d0ffb1e855def9fe8e5bdb541f5fd7eb3/Sources/XMPSidecarKit/SidecarNaming.swift) |
| Format policy and pair assignment | [Sources/XMPSidecarKit/SidecarFormatPolicy.swift](https://github.com/rsyncOSX/XMPSidecarKit/blob/11c3cb0d0ffb1e855def9fe8e5bdb541f5fd7eb3/Sources/XMPSidecarKit/SidecarFormatPolicy.swift) |
| Namespaces and XMP dates | [Sources/XMPSidecarKit/XMPSidecarIO.swift](https://github.com/rsyncOSX/XMPSidecarKit/blob/11c3cb0d0ffb1e855def9fe8e5bdb541f5fd7eb3/Sources/XMPSidecarKit/XMPSidecarIO.swift) |
| Strict XML check and ImageIO read | [Sources/XMPSidecarKit/XMPSidecarReader.swift](https://github.com/rsyncOSX/XMPSidecarKit/blob/11c3cb0d0ffb1e855def9fe8e5bdb541f5fd7eb3/Sources/XMPSidecarKit/XMPSidecarReader.swift) |
| Text scan and insertion point | [Sources/XMPSidecarKit/XMPTextLayout.swift](https://github.com/rsyncOSX/XMPSidecarKit/blob/11c3cb0d0ffb1e855def9fe8e5bdb541f5fd7eb3/Sources/XMPSidecarKit/XMPTextLayout.swift) |
| Patch, new sidecar and verification | [Sources/XMPSidecarKit/XMPSidecarPatcher.swift](https://github.com/rsyncOSX/XMPSidecarKit/blob/11c3cb0d0ffb1e855def9fe8e5bdb541f5fd7eb3/Sources/XMPSidecarKit/XMPSidecarPatcher.swift) |
| Plan, entry, result and progress types | [Sources/XMPSidecarKit/XMPExchangePlan.swift](https://github.com/rsyncOSX/XMPSidecarKit/blob/11c3cb0d0ffb1e855def9fe8e5bdb541f5fd7eb3/Sources/XMPSidecarKit/XMPExchangePlan.swift) |
| Change-detection rules | [Sources/XMPSidecarKit/XMPExchangePlanner.swift](https://github.com/rsyncOSX/XMPSidecarKit/blob/11c3cb0d0ffb1e855def9fe8e5bdb541f5fd7eb3/Sources/XMPSidecarKit/XMPExchangePlanner.swift) |
| Apply, stale check and atomic writer | [Sources/XMPSidecarKit/XMPExchangeApplier.swift](https://github.com/rsyncOSX/XMPSidecarKit/blob/11c3cb0d0ffb1e855def9fe8e5bdb541f5fd7eb3/Sources/XMPSidecarKit/XMPExchangeApplier.swift) |
| Public engine | [Sources/XMPSidecarKit/XMPExchangeEngine.swift](https://github.com/rsyncOSX/XMPSidecarKit/blob/11c3cb0d0ffb1e855def9fe8e5bdb541f5fd7eb3/Sources/XMPSidecarKit/XMPExchangeEngine.swift) |
| State store, locking and quarantine | [Sources/XMPSidecarKit/XMPExchangeStateStore.swift](https://github.com/rsyncOSX/XMPSidecarKit/blob/11c3cb0d0ffb1e855def9fe8e5bdb541f5fd7eb3/Sources/XMPSidecarKit/XMPExchangeStateStore.swift) |
| Errors | [Sources/XMPSidecarKit/XMPExchangeError.swift](https://github.com/rsyncOSX/XMPSidecarKit/blob/11c3cb0d0ffb1e855def9fe8e5bdb541f5fd7eb3/Sources/XMPSidecarKit/XMPExchangeError.swift) |
| Plan list view | [Sources/XMPSidecarUI/XMPExchangePlanList.swift](https://github.com/rsyncOSX/XMPSidecarKit/blob/11c3cb0d0ffb1e855def9fe8e5bdb541f5fd7eb3/Sources/XMPSidecarUI/XMPExchangePlanList.swift) |
| Tests and fixtures | [Tests/XMPSidecarKitTests/](https://github.com/rsyncOSX/XMPSidecarKit/tree/11c3cb0d0ffb1e855def9fe8e5bdb541f5fd7eb3/Tests/XMPSidecarKitTests/) |

Continue with [RawCullCore]({{< relref "/docs/reference/packages/rawcullcore.md" >}}) for how ratings and
recommendations are kept apart, and
[PhotoEvidenceKit]({{< relref "/docs/reference/packages/photoevidencekit.md" >}}) for manual inspection
before a rating is set.

