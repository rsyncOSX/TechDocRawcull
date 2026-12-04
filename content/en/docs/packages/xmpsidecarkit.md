+++
author = "Thomas Evensen"
title = "XMPSidecarKit Design"
linkTitle = "XMPSidecarKit Design"
date = "2026-12-04"
lastmod = "2026-12-04"
description = "Proposed package for exchanging RawCull ratings and rejects with editors through XMP sidecars, and the small set of app changes needed to adopt it."
tags = ["xmp", "swift-package", "architecture", "roadmap", "design"]
categories = ["technical details"]
mermaid = true
weight = 70
reviewed_commit = "542a346c99a8a66c66fd4ac59830b39a65688cbe"
reviewed_version = "3.5.2"
reviewed_build = 473
reviewed_on = "2026-12-04"
review_scope = "New design. App call sites checked against the version-3.5.2 branch. The package does not exist yet; nothing here is implemented."
+++

# XMPSidecarKit Design

> **Status: proposal.** This page designs rank 1 of the
> [prioritized plan]({{< relref "/docs/newfeatures.md" >}}#prioritized-plan),
> *XMP sidecar export and import of decisions*. The package is scaffolded
> (rating values, naming, state store and plan types); planning, merge and apply
> are not implemented, and RawCull has no XMP code yet. The screens in section 2
> are mockups. Editor behavior described here must be qualified before release.

## 1. Goal and approach

RawCull decisions should reach Lightroom Classic, Capture One and other editors
without being rebuilt by hand, and edits made there should be able to come back.
The first version exchanges **star ratings and reject state** through XMP
sidecar files beside the RAW originals. The full scope and deferred items are in
[Scope for item 1]({{< relref "/docs/newfeatures.md" >}}#scope-for-item-1-xmp-exchange).

The work is split so that almost all of it lives in a new Swift package,
**XMPSidecarKit**, and RawCull changes as little as possible:

- XMP is a file-format problem: parse, merge, detect conflicts, write safely.
  None of it needs RawCull's catalog, models or UI.
- The package can be tested with fixture sidecars from real editors, without
  launching the app.
- RawCull keeps owning ratings, persistence, sandbox access and presentation,
  as it already does for the other [packages]({{< relref "_index.md" >}}).

```mermaid
flowchart TD
    UI["RawCull menu commands + exchange sheet"] --> Adapter["RawCull XMPExchangeAdapter\nrating mapping, folder access"]
    Adapter --> Culling["CullingModel\nexisting rating store"]
    Adapter --> Kit["XMPSidecarKit\nplan, merge, write, conflicts"]
    Kit --> Store["Exchange state file\n(location given by host)"]
    Kit --> Files["Sidecars beside RAW files"]
    Copy["ExecuteCopyFiles"] -. "adds existing sidecar names" .-> Kit
```

## 2. How the photographer uses it

The mockups below follow one shoot, `owls_nov`, from culling to the editor and
back. They show the planned screens, not built ones. Star ratings, file names
and counts are illustrative. Select a mockup to open it at full size.

### Which data goes into the sidecar

RawCull writes **one value per photo**: the photographer's decision as
`xmp:Rating`. Stars stay stars, a reject becomes `-1`, and a keeper becomes one
star (proposed, see [section 7](#7-rawcull-rating-mapping)). Unrated photos get
no sidecar. In an existing sidecar, written by Lightroom for example, only that
one property changes; develop settings, keywords and labels stay as they are.
Analysis data such as sharpness scores, AF evidence, burst winners and AI
findings stays in RawCull.

[![What RawCull writes into an XMP sidecar: the rating store on the left maps to xmp:Rating in each sidecar on the right; unrated photos get no sidecar](/images/xmpsidecarkit/xmp-sidecar-content.svg)](/images/xmpsidecarkit/xmp-sidecar-content.svg)

### When the sidecar is created

Culling never touches sidecars: pressing **3** or **X** updates RawCull only, as
today. Sidecars are created or changed in two places only, and both start from
the same preview:

- **File › Export Ratings to XMP…** (⇧⌘E) for the catalog, or for the photos
  selected in the grid.
- The Copy sheet, when **Write changed ratings to sidecars before copying** is
  ticked (see [copying](#how-the-sidecar-travels-with-the-raw-file) below).

The preview lists every file with what will happen: create, update, unchanged,
conflict or skipped, with the reason. Nothing is written until **Export** is
pressed. A conflict asks the photographer to choose; a sidecar that changed in
the editor while RawCull did not is skipped with "import it first", so an export
can never overwrite an editor change.

[![Export Ratings to XMP: the File menu command and the preview sheet listing create, update, conflict and skipped files](/images/xmpsidecarkit/xmp-export-sheet.svg)](/images/xmpsidecarkit/xmp-export-sheet.svg)

### Reading the sidecars when RawCull reopens

When a catalog is opened, RawCull reads its sidecars in the background and
compares each one with the record of the last exchange. This step is read-only
and changes no ratings. If any sidecar has a different rating, a banner above
the grid says how many, and **Review Import…** opens the import preview. The
photographer can also ignore it and keep culling; the banner returns the next
time the catalog is opened. The same banner appears the first time RawCull opens
a folder that already has editor sidecars, so an existing Lightroom cull can be
continued in RawCull.

On **Import**, the chosen ratings are stored through the existing rating store,
the grid and filters update, and the exchange is recorded. Import never writes
to a sidecar.

[![Reopening a catalog: background sidecar check, banner above the grid, and the import preview with changed ratings and one conflict](/images/xmpsidecarkit/xmp-reopen-import.svg)](/images/xmpsidecarkit/xmp-reopen-import.svg)

### How the sidecar travels with the RAW file

The Copy sheet gets one new section with two options, both on by default:
**Copy XMP sidecars with the RAW files** and **Write changed ratings to sidecars
before copying**. On **Copy**, RawCull first runs the export plan (only create
and update entries; any conflict stops the copy and opens the export preview),
then adds the names of existing sidecars to today's `--files-from` list. The
single rsync run copies each RAW file and its sidecar together. Photos that the
copy filter leaves out, such as keepers and rejects with "Tagged files", are not
copied, and neither are their sidecars.

[![Copy sheet with the new XMP Sidecars section, and the source folder, rsync file list and destination folder showing RAW files paired with sidecars](/images/xmpsidecarkit/xmp-copy.svg)](/images/xmpsidecarkit/xmp-copy.svg)

## 3. Package shape

Follow the PhotoEvidenceKit conventions: Swift tools 6.2, Swift 6 language mode,
macOS 26, no external dependencies, MIT licence, exact-version pin in RawCull.

| Product | Responsibility | Imports |
| --- | --- | --- |
| `XMPSidecarKit` | Sidecar naming, XMP read and merge, exchange planning, conflict detection, atomic writes, exchange-state store | Foundation, CryptoKit |
| `XMPSidecarUI` (optional) | SwiftUI list of plan entries with per-file status, conflict choice and result rows | SwiftUI, `XMPSidecarKit` |

`XMPSidecarUI` exists only to keep the RawCull sheet thin. It shows what the
plan contains; the host decides where the sheet appears and what happens after
apply.

The package **does not** know about RawCull's `FileRecord`, `SavedFiles`,
"keeper", bursts, AI findings or security-scoped bookmarks. It works on plain
file names, folder URLs and XMP rating values.

## 4. Public API sketch

Names are provisional; the shape is what matters.

```swift
/// An XMP rating as editors write it: -1 reject, 0 unrated, 1...5 stars.
public struct XMPRating: Hashable, Sendable, Codable {
    public let value: Int           // validated to -1...5
}

public enum SidecarNaming: Sendable, Codable {
    case replaceExtension           // _DSC1234.xmp  (Lightroom Classic, Capture One)
    case appendExtension            // _DSC1234.ARW.xmp  (darktable)
}

/// One file the host wants to exchange, with its current app-side rating
/// already translated to XMP semantics. nil means "no decision in the app".
public struct XMPExchangeItem: Hashable, Sendable {
    public let fileName: String
    public let appRating: XMPRating?
}

public struct XMPPlanEntry: Identifiable, Sendable {
    public let fileName: String
    public let sidecarName: String
    public let appRating: XMPRating?
    public let sidecarRating: XMPRating?     // nil: no sidecar or no xmp:Rating
    public let action: Action

    public enum Action: Sendable {
        case createSidecar                   // export: new minimal sidecar
        case updateSidecar                   // export: merge xmp:Rating only
        case importRating(XMPRating?)        // import: value the host should apply
        case unchanged
        case conflict                        // both sides changed since last exchange
        case skipped(SkipReason)             // e.g. no app decision, unreadable sidecar
    }
}

public struct XMPExchangePlan: Sendable {
    public let folder: URL
    public let direction: Direction          // .export or .import
    public let entries: [XMPPlanEntry]
}

public enum ConflictResolution: Sendable { case keepApp, keepSidecar, skip }

public actor XMPExchangeEngine {
    public init(naming: SidecarNaming, store: any XMPExchangeStateStore)

    public func planExport(folder: URL, items: [XMPExchangeItem]) async -> XMPExchangePlan
    public func planImport(folder: URL, items: [XMPExchangeItem]) async -> XMPExchangePlan

    /// Export: writes sidecars and records state per successful file.
    /// Import: returns values for the host to apply; does not record yet.
    public func apply(_ plan: XMPExchangePlan,
                      resolutions: [String: ConflictResolution]) async -> [XMPApplyResult]

    /// Import only: record state after the host has stored the ratings.
    public func recordImported(_ results: [XMPApplyResult]) async

    /// For the rsync handoff: names of sidecars that exist for these files.
    public nonisolated func existingSidecarNames(for fileNames: [String], in folder: URL) -> [String]
}

public protocol XMPExchangeStateStore: Sendable { /* load / save per folder */ }
public struct JSONFileExchangeStateStore: XMPExchangeStateStore {
    public init(fileURL: URL)                // host chooses the location
}
```

The two-step import (`apply`, then `recordImported`) matters because
`CullingModel` can refuse a mutation (`canMutate`). State must only say
"in sync" once the rating is really stored in RawCull.

## 5. Reading and merging XMP

**Preserve everything that is not ours.** Lightroom and Capture One sidecars
carry develop settings (`crs:`), keywords, labels and history. The engine changes
exactly one property, `xmp:Rating`, and leaves every other node, namespace,
attribute and the `<?xpacket?>` wrapper intact.

- Parse with Foundation `XMLDocument` (macOS) and edit the DOM in place.
  `CGImageMetadata` from ImageIO is simpler but re-serializes the whole packet;
  use it only if round-trip tests show no loss.
- Accept both forms editors write: `xmp:Rating="3"` as an attribute on
  `rdf:Description`, and `<xmp:Rating>3</xmp:Rating>` as an element. Write back
  in the form that was found. For new sidecars use the attribute form.
- If several `rdf:Description` blocks exist, update the one that already holds
  `xmp:Rating`; otherwise the first one, adding the `xmp` namespace if missing.
- Ratings outside -1...5, or non-numeric, are read as `skipped(.invalidRating)`
  and never overwritten silently.
- A sidecar that does not parse is reported as an error and left untouched.

**Writes are atomic and checked.** Before writing, re-read and hash the sidecar.
If it differs from what the plan saw, the entry fails with `staleSidecar` and the
user re-plans. Otherwise write to a temporary file in the same folder and swap
it in with `FileManager.replaceItemAt`. A failed write stays in the result list
as retryable and is never recorded as exchanged.

No sidecar is created for a file without an app decision, and the engine never
writes into RAW files.

## 6. Change detection without timestamps

For each folder and file name the state store keeps the result of the last
successful exchange: the rating value exchanged and a SHA-256 of the sidecar
bytes after that exchange. Comparing both sides against that record decides the
action. File modification times are not used; editors and sync tools touch them
for unrelated reasons.

| App rating vs. last exchange | Sidecar hash vs. last exchange | Export | Import |
| --- | --- | --- | --- |
| same | same | `unchanged` | `unchanged` |
| changed | same | `updateSidecar` | `skipped(.appNewer)` |
| same | changed, rating differs | `skipped(.sidecarNewer)` | `importRating` |
| same | changed, rating same | `unchanged` (record new hash) | `unchanged` (record new hash) |
| changed | changed, ratings equal | `unchanged` (record) | `unchanged` (record) |
| changed | changed, ratings differ | `conflict` | `conflict` |
| no record, sidecar has no rating | – | `create` or `updateSidecar` | `skipped(.noSidecarRating)` |
| no record, both have ratings that differ | – | `conflict` | `conflict` |

A conflict is never resolved by "newest wins". The user picks keep app, keep
sidecar or skip per file (or for all conflicts at once) in the preview. An editor
can clear a rating (sidecar rating 0 after an exchanged 3). On import that comes
back as `importRating(nil)`, which the host applies as "unrated".

## 7. RawCull rating mapping

RawCull's stored values are not the same as XMP's, so the adapter in the app
translates them. Current app semantics (`RatingFilter`, `ImageReviewKeyboardPolicy`):
`nil` unrated, `-1` reject, `0` keeper (**P** key), `2...5` stars. Keys **1**
and **2** both give 2 stars, so the app never stores 1.

| RawCull | XMP `xmp:Rating` export | XMP import | RawCull |
| --- | --- | --- | --- |
| `nil` (unrated) | not written | `0` or missing | `nil` |
| `-1` reject | `-1` | `-1` | `-1` |
| `0` keeper | `1` | `1` | `0` |
| `2`...`5` | same | `2`...`5` | same |

**Decision needed:** mapping keeper to one star is the only choice that fits in
`xmp:Rating` and survives every editor. The alternative is a colour label
(`xmp:Label`), but label names differ between editors, so universal colour
labels are deferred. Lightroom Classic's Pick flag is not stored in XMP and
cannot be targeted.

The package works only in XMP values; the keeper rule lives in the RawCull
adapter, so another host can choose differently.

## 8. Changes in RawCull

| Change | Where | Size |
| --- | --- | --- |
| Add the package with an exact version pin | `RawCull.xcodeproj` | Project edit |
| Rating mapping, building `XMPExchangeItem`s from the catalog, applying import results with the existing `CullingModel.applyRatingStates(_:in:)` and rebuilding the rating cache | New `RawCull/Model/XMP/XMPExchangeAdapter.swift` | ~100 lines |
| Engine set-up with a state file in the app container | Same adapter, created alongside `RatingsModel` | Few lines |
| **Export Ratings to XMP…** (⇧⌘E) and **Import Ratings from XMP…** (⇧⌘I) in the File menu | `RawCull/Views/Tools/MenuCommands.swift` | Two commands |
| Preview, conflict choice and result sheet, shared by export and import | New view hosting `XMPSidecarUI`, or a small custom list | One view |
| Background check on catalog open and the banner above the grid | Catalog loading (`CatalogController+Loading.swift`) calls `planImport`; one banner view | Small |
| **XMP Sidecars** section with two toggles | `RawCull/Views/CopyFiles/CopyOptionsSection.swift` | ~20 lines |
| Write before copy, and copy sidecars with RAW files | `ExecuteCopyFiles.swift`: run the export plan first, then append `existingSidecarNames(for:in:)` after `filelist` is built | ~20 lines |

Nothing changes in `SavedFiles`, `DecodeSavedFiles` or the JSON format. The
exchange state is a separate file, so older builds read the catalog store
unchanged.

**Sandbox.** RawCull already has `ENABLE_USER_SELECTED_FILES = readwrite`. The
adapter takes the source folder's scoped access the same way the copy path does
(`CopyBookmarkStore.acquireSource`), holds it for plan and apply, and gives the
engine plain URLs. The package never resolves bookmarks.

**rsync handoff.** Only sidecars that exist are added to `--files-from`, because a
missing name makes rsync report a partial transfer. The copy runs with
`--update`, so a newer sidecar at the destination is kept and reported as
skipped. A dry run lists the sidecars too.

**What does not change.** AI recommendations, burst winners and Review findings
never become ratings because an exchange ran. Only ratings the photographer
stored are exported. The MCP helper does not read or write XMP in this version.

## 9. Testing

**Package tests** (no app, run in CI):

- Fixture sidecars from Lightroom Classic, Capture One and darktable, including
  develop settings, keywords and both rating forms. After a merge, every byte
  outside `xmp:Rating` must be the same, or the XML must compare equal
  node by node.
- Every row of the change-detection table, including the first exchange with no
  record.
- Malformed XML, invalid ratings, read-only folders, a sidecar changed between
  plan and apply, and both naming policies.
- Mapping tests for the RawCull adapter, kept in the app test target.

**Editor qualification** (manual, written down per editor and version):

| Editor | Export check | Import check |
| --- | --- | --- |
| Lightroom Classic | Import folder, or **Metadata › Read Metadata from Files** on existing photos; stars and reject appear; develop settings untouched | Change rating, **Save Metadata to File**, import into RawCull |
| Capture One | Sidecar sync preference set to load or full sync; stars appear; check what reject becomes | Change rating with sync on, import into RawCull |
| darktable | `appendExtension` naming; stars and reject appear | Change rating, import |

Record for each editor whether it re-reads a changed sidecar on its own. A
written sidecar does not mean an open catalog has picked it up.

## 10. Implementation order

1. Package skeleton, `XMPRating`, naming, read and merge with fixture tests.
2. State store and planning (export and import), with the change-detection
   tests.
3. Atomic apply, stale detection and results.
4. RawCull adapter, menu commands and a plain preview sheet; Copy sheet section,
   write-before-copy and rsync sidecar list; banner on catalog open.
5. `XMPSidecarUI` if the plain sheet proves too much app code.
6. Editor qualification and the user documentation for each editor's read step.

## 11. Open questions

- Keeper as one star (recommended) or a label, see section 7.
- Default naming policy: `replaceExtension` with a setting for darktable users,
  or detect an existing sidecar's naming first.
- Banner on catalog open (section 2): is a background check fast enough on
  large catalogs on external disks, or should it run only when the catalog
  was exported before?
- Should **Write changed ratings before copying** be on by default?
- Capture One's handling of `xmp:Rating="-1"` needs checking before reject is
  promised there.
