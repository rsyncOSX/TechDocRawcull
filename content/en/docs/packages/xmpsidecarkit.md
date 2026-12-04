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
> *XMP sidecar export and import of decisions*. No package or app code exists
> yet. Editor behavior described here must be qualified before release.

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

## 2. Package shape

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

## 3. Public API sketch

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

## 4. Reading and merging XMP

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

## 5. Change detection without timestamps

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

## 6. RawCull rating mapping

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

## 7. Changes in RawCull

| Change | Where | Size |
| --- | --- | --- |
| Add the package with an exact version pin | `RawCull.xcodeproj` | Project edit |
| Rating mapping, building `XMPExchangeItem`s from the catalog, applying import results with the existing `CullingModel.applyRatingStates(_:in:)` and rebuilding the rating cache | New `RawCull/Model/XMP/XMPExchangeAdapter.swift` | ~100 lines |
| Engine set-up with a state file in the app container | Same adapter, created alongside `RatingsModel` | Few lines |
| **Export to XMP…** and **Import from XMP…** | `RawCull/Views/Tools/MenuCommands.swift` | Two commands |
| Preview, conflict choice and result sheet | New view hosting `XMPSidecarUI`, or a small custom list | One view |
| Copy sidecars with RAW files | `ExecuteCopyFiles.swift`, after `filelist` is built: append `existingSidecarNames(for:in:)` | ~2 lines |

Nothing changes in `SavedFiles`, `DecodeSavedFiles` or the JSON format. The
exchange state is a separate file, so older builds read the catalog store
unchanged.

**Sandbox.** RawCull already has `ENABLE_USER_SELECTED_FILES = readwrite`. The
adapter takes the source folder's scoped access the same way the copy path does
(`CopyBookmarkStore.acquireSource`), holds it for plan and apply, and gives the
engine plain URLs. The package never resolves bookmarks.

**rsync handoff.** Only sidecars that exist are added to `--files-from`, because a
missing name makes rsync report a partial transfer. The copy runs with
`--update`, so a newer sidecar at the destination is kept. Document that in the
copy sheet.

**What does not change.** AI recommendations, burst winners and Review findings
never become ratings because an exchange ran. Only ratings the photographer
stored are exported. The MCP helper does not read or write XMP in this version.

## 8. Testing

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

## 9. Implementation order

1. Package skeleton, `XMPRating`, naming, read and merge with fixture tests.
2. State store and planning (export and import), with the change-detection
   tests.
3. Atomic apply, stale detection and results.
4. RawCull adapter, menu commands and a plain preview sheet; rsync sidecar list.
5. `XMPSidecarUI` if the plain sheet proves too much app code.
6. Editor qualification and the user documentation for each editor's read step.

## 10. Open questions

- Keeper as one star (recommended) or a label, see section 6.
- Default naming policy: `replaceExtension` with a setting for darktable users,
  or detect an existing sidecar's naming first.
- Should import detect changed sidecars when a catalog opens and only show a
  badge? The first version imports on request only.
- Capture One's handling of `xmp:Rating="-1"` needs checking before reject is
  promised there.
