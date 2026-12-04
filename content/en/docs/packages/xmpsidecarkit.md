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
> *XMP sidecar export and import of decisions*. The package's core (steps 1–3
> of the [implementation order](#10-implementation-order)) is implemented and
> tested with synthetic fixtures. RawCull has no XMP code yet; it is integrated
> only once the package is complete. The screens in section 2 are mockups.
> Editor behavior described here must be qualified before release.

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
no sidecar. In an existing sidecar, written by Lightroom for example, only the
rating changes, together with `xmp:MetadataDate`, which records when metadata
last changed. Develop settings, keywords and labels stay as they are. Sidecars
are written for proprietary RAW files only; DNG and JPEG files carry their XMP
inside the file, so they are skipped (see [section 5](#5-reading-and-merging-xmp)).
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
| `XMPSidecarKit` | Sidecar naming and format rules, XMP read and merge, exchange planning, conflict detection, atomic writes, exchange-state store | Foundation, ImageIO (reading and verification), CryptoKit |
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

/// Which originals get a sidecar. Formats whose editors read embedded XMP
/// (DNG, JPEG, TIFF, HEIC) are skipped rather than given a sidecar no one reads.
public struct SidecarFormatPolicy: Sendable {
    public static let proprietaryRAW: SidecarFormatPolicy   // ARW, NEF, CR2, CR3, RAF, ORF, RW2, PEF, ...
    public func usesSidecar(fileName: String) -> Bool
}

public enum XMPSkipReason: Hashable, Sendable {
    case noAppDecision, noSidecarRating, sidecarNewer, appNewer
    case unsupportedRating(String)  // e.g. "2.5" or "7": valid or invalid XMP, but not a RawCull value
    case embeddedXMPFormat          // DNG, JPEG, ...: the editor reads XMP inside the file
    case sidecarSharedWith(String)  // _DSC1.JPG skipped: _DSC1.xmp belongs to _DSC1.ARW
    case unsupportedXMPForm         // rating stored in a form the text patch does not handle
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
    public init(naming: SidecarNaming, formats: SidecarFormatPolicy = .proprietaryRAW,
                store: any XMPExchangeStateStore,
                now: @escaping @Sendable () -> Date = { Date() },   // xmp:MetadataDate
                timeZone: TimeZone = .current)

    /// Read sidecars and state; write nothing. Throw only if the state cannot be loaded.
    public func planExport(folder: URL, items: [XMPExchangeItem]) async throws -> XMPExchangePlan
    public func planImport(folder: URL, items: [XMPExchangeItem]) async throws -> XMPExchangePlan

    /// Export: writes sidecars and records state per successful file.
    /// Import: returns values for the host to apply; does not record yet.
    /// Per-file failures are results; throws only if the state cannot be saved.
    public func apply(_ plan: XMPExchangePlan,
                      resolutions: [String: ConflictResolution] = [:]) async throws -> [XMPApplyResult]

    /// Record `importValue` results after the host has stored the ratings.
    public func recordImported(_ results: [XMPApplyResult], in plan: XMPExchangePlan) async throws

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

**Find the rating by namespace, not by prefix.** The rating is the `Rating`
property in the XMP basic namespace `http://ns.adobe.com/xap/1.0/`. The `xmp:`
prefix is only a convention: older Adobe files bind the same namespace to
`xap:`, and any tool may choose another prefix. Matching on the text
`xmp:Rating` would miss those ratings and could add a second one. This is how
the Adobe XMP Toolkit identifies properties too (see [section 11](#11-comparison-with-the-adobe-xmp-toolkit-sdk)).

**Read with ImageIO.** `CGImageMetadataCreateFromXMPData` parses the sidecar into
a namespace-aware model, handles the attribute and element forms and the
`<?xpacket?>` wrapper, and returns the rating by namespace and name. Planning
uses only this read.

**Write with a minimal text patch.** Lightroom and Capture One sidecars carry
develop settings (`crs:`), keywords, labels and history. Re-serializing the
whole document, whether with ImageIO, `XMLDocument` or the Adobe toolkit, can
change whitespace, quoting, namespace order and escaping. To keep every byte
outside the change:

- Locate the rating's value text in the original bytes (the attribute value, or
  the element's text) under the prefix the file binds to the XMP namespace, and
  replace only that value. Do the same for `xmp:MetadataDate`.
- If the file has no rating yet, insert one attribute on the `rdf:Description`
  that already declares the XMP namespace; if none does, add the namespace
  declaration and the attribute to the first `rdf:Description`.
- If the rating occurs more than once, or in a form the patch does not handle
  (for example `rdf:parseType="Resource"`), skip the file with
  `unsupportedXMPForm`. Do not fall back to re-serializing.
- **Verify before swapping in:** parse the patched bytes with ImageIO and check
  that the rating is the new value and every other property is unchanged.
  Otherwise the write fails and the original stays untouched.

**Update `xmp:MetadataDate` with the rating.** The XMP specification uses it to
record when metadata last changed, and Adobe applications maintain it. When
RawCull changes a rating it sets `xmp:MetadataDate` to the current time (ISO
8601 with time zone). It does not touch `xmp:ModifyDate`, which describes the
image. Whether Lightroom uses this date to detect external changes is part of
editor qualification.

**Other values in the file:**

- `xmp:Rating` is a real number in the XMP specification. RawCull reads whole
  numbers from -1 to 5 (`"3"` or `"3.0"`); anything else, such as `"2.5"`, is
  `unsupportedRating` and is never overwritten silently.
- Some Windows tools also write `MicrosoftPhoto:Rating` on a 0–99 scale. If it is
  present, the preview flags it, because after a RawCull change the two ratings
  disagree. The first version does not rewrite it.
- A sidecar that does not parse is reported as an error and left untouched.

**New sidecars** contain only the `x:xmpmeta` and `rdf:RDF` elements, one
`rdf:Description` with `xmp:Rating` and `xmp:MetadataDate`, and an `x:xmptk`
attribute naming XMPSidecarKit. They have no `<?xpacket?>` wrapper and no
padding, like Camera Raw sidecars (to confirm in qualification). An existing
wrapper is always kept.

**Which files get a sidecar.** Lightroom Classic and Camera Raw read XMP embedded
in DNG, JPEG, TIFF and HEIC files and, as far as this design knows, ignore a
`.xmp` beside them. The first version therefore writes sidecars for proprietary
RAW formats only and skips the others with `embeddedXMPFormat`. Writing into DNG
files stays out of scope. Editor qualification confirms the rule per editor.

**RAW+JPEG pairs.** With `replaceExtension`, `_DSC1.ARW` and `_DSC1.JPG` share
`_DSC1.xmp`. The sidecar belongs to the RAW file; the JPEG is skipped with
`sidecarSharedWith("_DSC1.ARW")`. Planning checks every sidecar name for more
than one original before anything is written.

**Name matching.** An existing sidecar is found regardless of case
(`_DSC1.XMP`), so case-sensitive volumes behave like the default ones. A new
sidecar uses a lower-case `.xmp`.

**Writes are atomic and checked.** Before writing, re-read and hash the sidecar.
If it differs from what the plan saw, the entry fails with `staleSidecar` and the
user re-plans. Otherwise write to a temporary file in the same folder and swap
it in with `FileManager.replaceItemAt`. A failed write stays in the result list
as retryable and is never recorded as exchanged.

No sidecar is created for a file without an app decision, and the engine never
writes into RAW, DNG or JPEG files. This matches the Adobe toolkit's safe save
(`kXMPFiles_UpdateSafely`: write a temporary file, then swap). The stale check
goes further: Adobe has no equivalent of failing when the file changed after
it was read.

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
| changed to unrated in RawCull | same | `skipped(.noAppDecision)` | `skipped(.appNewer)` |
| no record, sidecar has no rating | – | `updateSidecar` | `skipped(.noSidecarRating)` |
| no record, rating only in the sidecar | – | `skipped(.noAppDecision)` | `importRating` |
| no record, ratings equal | – | `unchanged` | `unchanged` |
| no record, both have ratings that differ | – | `conflict` | `conflict` |
| no sidecar file (never written, or deleted) | – | `createSidecar` (or `skipped(.noAppDecision)`) | `skipped(.noSidecarRating)` |

Rules that apply to every row, settled while implementing planning (step 2):

- **0 means unrated.** A sidecar rating of `0` and a missing rating are the same
  value in every comparison.
- **A deleted sidecar never clears a rating.** If the sidecar is gone, import
  skips the file and export writes a new one.
- **Clearing a rating in RawCull does not reach the sidecar.** An unrated photo
  gets no sidecar write, so the editor keeps its last exported rating.
- **Sidecars the package must not change are skipped in both directions:** an
  unsupported rating value (`unsupportedRating`) or form (`unsupportedXMPForm`).
  A malformed or unreadable sidecar is reported as failed with the reason.
- **The Windows rating notice** appears only on entries where RawCull would
  write the sidecar (create, update or conflict).
- **Planning writes nothing**, neither sidecars nor exchange state.

A conflict is never resolved by "newest wins". The user picks keep app, keep
sidecar or skip per file (or for all conflicts at once) in the preview. An editor
can clear a rating (sidecar rating 0 after an exchanged 3). On import that comes
back as `importRating(nil)`, which the host applies as "unrated".

How `apply` (step 3) carries out each resolution:

| Resolution | Export plan | Import plan |
| --- | --- | --- |
| none given, or skip | skipped | skipped |
| keep sidecar | `importValue`: the host stores the sidecar's rating, then calls `recordImported` | same |
| keep app | the app's rating is written; an unrated app value is written as `0`, because it is an explicit choice | skipped: import never writes sidecars, so the conflict stays until an export |

Before a sidecar is written or a value imported, its bytes are compared with
the plan's digest. A file that changed since planning fails with `staleSidecar`
and is left as it is; the photographer plans again. State is saved once per
`apply`, only for files that were written or agree; a failed save leaves
written sidecars that the next plan finds in step and records.

The state is keyed by the folder path. If a catalog folder is moved, or an
external drive mounts under another name, the history is not found and every
file is treated as a first exchange; differing ratings then show as conflicts.
Keying by a folder identity that survives a move is an open question.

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
  outside the `xmp:Rating` and `xmp:MetadataDate` values must be the same.
- The XMP namespace bound to another prefix (`xap:`), a sidecar without an XMP
  namespace declaration, a rating in `rdf:parseType="Resource"` form, a
  duplicated rating, decimal ratings (`"3.0"`, `"2.5"`), `MicrosoftPhoto:Rating`,
  UTF-8 with a byte-order mark, and an upper-case `.XMP` name.
- RAW+JPEG pairs sharing one sidecar name, and DNG and JPEG originals.
- A patch that would fail ImageIO verification leaves the original untouched.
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
written sidecar does not mean an open catalog has picked it up. Also confirm
per editor: whether it ignores sidecars for DNG and JPEG, whether it uses
`xmp:MetadataDate`, and that a new sidecar without a packet wrapper is read.

As an independent check during testing, the sidecars RawCull writes can also be
parsed with a second tool such as ExifTool or the Adobe toolkit's samples. This
is a test aid, not a dependency.

## 10. Implementation order

1. Package skeleton, `XMPRating`, naming (done in the scaffold). Format policy,
   pair detection, ImageIO read, text patch with verification and
   `xmp:MetadataDate`, with fixture tests. **Done.**
2. State store and planning (export and import), with the change-detection
   tests. **Done.**
3. Atomic apply, stale detection and results. **Done.**
4. RawCull adapter, menu commands and a plain preview sheet; Copy sheet section,
   write-before-copy and rsync sidecar list; banner on catalog open.
5. `XMPSidecarUI` if the plain sheet proves too much app code.
6. Editor qualification and the user documentation for each editor's read step.

## 11. Comparison with the Adobe XMP Toolkit SDK

The [Adobe XMP Toolkit SDK](https://github.com/adobe/XMP-Toolkit-SDK) is the
reference implementation of XMP: XMPCore (the data model, parsing and
serialization) and XMPFiles (finding and updating XMP in files), in C++, BSD
licensed. XMPSidecarKit is not a replacement for it. It covers the one property
RawCull exchanges, plus the workflow around it, which the toolkit does not
have. The overlapping functions were compared to make sure they behave the same
way where it matters.

| Function | Adobe XMP Toolkit | XMPSidecarKit | Result |
| --- | --- | --- | --- |
| Parse | `TXMPMeta::ParseFromBuffer` into a full data model | ImageIO `CGImageMetadataCreateFromXMPData` | Same idea, platform parser; no C++ dependency |
| Identify a property | Namespace URI plus name (`GetProperty`, `SetProperty`) | Namespace URI plus name | Adopted from Adobe (section 5) |
| Rating value | `GetProperty_Float`; the spec defines a real number | Whole numbers -1…5, other values reported | Narrower on purpose; nothing is overwritten silently |
| Serialize | `SerializeToBuffer` rewrites the whole model; options for wrapper, padding and format | Text patch of the changed values, verified by re-parsing | Keeps editor files byte-identical outside the change |
| Metadata date | Maintained by Adobe applications | Set with every rating change | Adopted |
| Packet wrapper and padding | Optional wrapper (`kXMP_OmitPacketWrapper`), padding for in-place updates | Existing wrapper kept; new sidecars without wrapper or padding | Sidecars are rewritten whole, so padding has no use |
| Safe save | `CloseFile(kXMPFiles_UpdateSafely)`: temporary file, then swap | Temporary file and `replaceItemAt` | Same |
| Concurrent change | Not handled | Hash check before write (`staleSidecar`) | Beyond the toolkit |
| Sidecar location | `GetAssociatedResources` for formats with sidecar handlers; RAW not documented | Naming, format policy, pair detection | Needed; not offered for RAW |
| Exchange state, plans, conflicts | None | State store, plans, resolutions | RawCull-specific |

**Not taken from the toolkit:** arrays, structures, qualifiers, language
alternatives, aliases, the namespace registry, merge helpers (`ApplyTemplate`,
`AppendProperties`), embedding XMP in files, and the plug-in architecture.

**Why not depend on it:** it is a C++ library that needs a process-wide
`Initialize` and `Terminate`, reports errors as C++ exceptions that Swift cannot
catch, would need an Objective-C++ wrapper and its own build, and still leaves
every RawCull-specific part to be written. ImageIO gives the namespace-aware
reading XMPSidecarKit needs without any of that.

This comparison is based on the toolkit's README and public headers
(`TXMPMeta.hpp`, `TXMPFiles.hpp`, `XMP_Const.h`). The editor behaviours it relies
on (sidecars ignored for DNG and JPEG, `xmp:MetadataDate`, sidecars without a
packet wrapper) are listed for confirmation in section 9.

## 12. Open questions

- Keeper as one star (recommended) or a label, see section 7.
- Default naming policy: `replaceExtension` with a setting for darktable users,
  or detect an existing sidecar's naming first.
- Banner on catalog open (section 2): is a background check fast enough on
  large catalogs on external disks, or should it run only when the catalog
  was exported before?
- Should **Write changed ratings before copying** be on by default?
- Capture One's handling of `xmp:Rating="-1"` needs checking before reject is
  promised there.
- Should the preview offer to update `MicrosoftPhoto:Rating` as well, or only
  flag it?
- A folder identity for the exchange state that survives moving the catalog or
  remounting a drive (section 6).
- Writing ratings into DNG files, if editors are confirmed to ignore sidecars
  for them.
