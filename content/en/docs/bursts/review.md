+++
weight = 20
description = "The burst list, the burst screen, its shortcuts and saved review state."
author = "Thomas Evensen"
title = "Reviewing Bursts"
date = "2026-07-15"
lastmod = "2026-12-23"
tags = ["burst", "similarity", "grouping", "vision", "sharpness"]
categories = ["technical details"]
mermaid = true

reviewed_commit = "d899e03620a101804e97788cdf5141a64b5f1d4d"
reviewed_version = "3.5.5"
reviewed_build = 495
reviewed_on = "2026-12-23"
review_scope = "Checked against 3.5.5 build 495 at d899e036: build 495 changes, names, source links and package versions, and moved into the new structure; not re-read claim by claim. Before that: Checked against 3.5.5 build 495 at 280a79b9: the burst shortcuts only (B, L, K and 2). The rest of the page was not checked again. Before that: Checked against 3.5.4 build 492 at 09d7be69: labels from the head, No subject and the saved record. Before that: Checked against 3.5.4 build 491 at 074359db: next-step bar, Burst checks, saved AI comments and the ranking of checked bursts. Before that: Checked against 3.5.4 build 487 at 55f630d6: states kept when rating, and the chosen winner in Keep Top Two. Before that: Checked against 3.5.4 build 486 at fff584d1: the soft-frame check and the AI assessment card's closing message. Before that: Checked against 3.5.4 build 485 at 61b8a2b9: re-ranking after Re-score and the Possibly soft comparison. Before that: Checked against 3.5.4 build 484 at 562f4350: outline scores in the ranking, the Possibly soft badge and the snapshot signature. Before that: Checked against 3.5.4 build 483 at ea6a14db: burst labels; review marks and one-click ratings. Before that: Checked against 3.5.4 build 482 at 02d117d4: People Ranking for groups. Before that, build 481 at aae5c498: grouping state now in SimilarityBurstGroupingModel, and stale eye states from an older face detector skipped; the rest as reviewed at 2c0c483b."
+++

# Reviewing Bursts

The burst list, the burst screen, its shortcuts and saved review state.

**You will learn** how you move through bursts, what each key does, and how the decisions are kept.

**Read these files in order:**
[BurstGroupsHomeView.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Views/SimilarityGridView/BurstGroupsHomeView.swift),
[BurstCullingWorkspaceView.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Views/ComparisonGridView/BurstCullingWorkspaceView.swift),
[BurstKeyboardController.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Views/ComparisonGridView/BurstKeyboardController.swift),
[BurstWorkflowController+Grouping.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Model/ViewModels/BurstWorkflowController+Grouping.swift).

```mermaid
flowchart LR
    H["Burst list"] -->|Return| W["Burst screen"]
    W -->|R or Escape| H
    W --> C["Comparison grid"]
    W -->|Next Burst, Save for Later| W
```

A decision goes from a key or button to `BurstWorkflowController`, which changes ratings through the
[culling controller]({{< relref "/docs/basics/rating-and-saving.md" >}}), records the review state and keeps an undo
step.

## Home Dashboard And Review Queues

After analysis, [BurstGroupsHomeView](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Views/SimilarityGridView/BurstGroupsHomeView.swift) composes `BurstGroupsHomeHeader`, `BurstChecksPanel`,
the **Review data** card and `BurstGroupsSidebar`. `BurstNextUpCard` shows only while the
[next-step bar](#the-next-step-bar) is hidden, because both say the same. Build 491 removed the queue and
recent-groups cards; the sidebar leads to the bursts, with **Saved for later** among them. The queue
categories are:

| Category        | Selection rule                                                                            |
| --------------- | ----------------------------------------------------------------------------------------- |
| All             | Every computed group, including singleton groups                                          |
| Single Images   | Groups containing exactly one file                                                        |
| Needs Review    | Multi-frame groups the photographer has not finished or deferred, whatever the confidence |
| Deferred        | Multi-frame groups explicitly deferred                                                    |
| Marked Reviewed | Multi-frame groups explicitly marked `.reviewed`                                          |
| Reviewed        | Marked reviewed, one-click decision applied, or a stored manual winner. The dashboard calls this **Completed**. |

The grouped culling grid can collapse a burst to its top three ranked frames. A
group header opens the dedicated workspace and toggles Reviewed or Deferred
state.

The grid can also derive batch selectors from visible burst-rank, saliency, and
sharpness badges. A normal badge action replaces the selection with every
visible match, Command toggles the matching set, and Shift extends/replaces
according to the coordinator's modifier policy. Batch rating applies one rating
to the resulting selected files. The coordinator is a pure value transformation
so these semantics are testable without SwiftUI.

`BurstCullingWorkspaceView` displays one large selected frame plus a bounded
three-frame image window around the current selection and a filmstrip of ranked
candidates. It reuses `ComparisonImagePaneView`,
`ComparisonViewportInteractionState`, `ImageSourceSelectionState`, and
`ZoomMetadataPanel` rather than creating a second image-inspection
implementation. The cache key combines file identity and selected image source.

`P`/`N` and the arrow keys move between frames, and `R` returns to the burst
list. Since 3.5.3 there is no key for the next group: **Previous Burst** and
**Next Burst** replace the removed `G` shortcut (see below). In the loupe and
zoom overlay `R` toggles developed RAW instead. Here the local key monitor claims
it first. For the same reason `P` means *previous frame* here and *keeper* in the
loupe. Use `0` to pick a keeper. The workspace
also exposes zoom, source selection (thumbnail, embedded JPEG with `J`, developed
RAW from the picker), focus evidence, rating, pick/reject, reviewed state, and the
detailed comparison grid. A separate toggle sorts the filmstrip by sharpness,
the focus ratio compared within the burst (since 3.5.2), or the
[soft-frame check]({{< relref "/docs/bursts/checks.md" >}}#check-a-burst-for-soft-frames) in a checked burst. It is a display order only. Escape
returns to the active burst list.

After build 495, **B** rates the top frame as **Keep best** does,
when the result is safe for a one-click action, and **L** saves the burst for later.
Holding either key down acts only once. **2** rates the selected frame two stars.
The shortcut guide on the photo lists these keys.

In the burst list, **Return** opens the burst, **B** keeps the best frame, **K** keeps
the top two and **U** undoes the last of these actions. **2** rates the selected photo
two stars there too; before, it kept the top two.

Focus check and Full can produce a subject outline. Press **S** on a reviewed frame to show it. RawCull looks up a retained mask in the displayed Review results by standardized file URL and checks the fingerprint before loading it. [Review presets and subject masks]({{< relref "/docs/ai/aiinrawcull.md" >}})

## Browse open bursts and the burst map

3.5.3 makes Burst review and AI Assessment one workflow.

**Open bursts.** A burst is open for review when it has two or more frames and
its state is `.none`, `.needsReview` or `.algorithmReviewed`. Reviewed,
decision-applied, manual-override and deferred bursts are closed.
`BurstWorkflowController.adjacentOpenBurstGroupID(from:by:)` walks the active
scope from the current burst in either direction and returns the nearest open
burst. `openAdjacentOpenBurstGroup(from:by:)` activates it.
`openBurstGroupIDs` lists the open bursts in order, and
`isBurstClosedForReview(files:)` answers for a set of files that is exactly
one burst in the active scope. Files that are not one burst count as open.

| Control | Where | Effect |
| --- | --- | --- |
| **Previous Burst** / **Next Burst** | Burst review toolbar (`BurstGroupBrowser`) | Open the nearest open burst; disabled when there is none. The review state is not changed |
| **Mark Reviewed** (Command-Return) | [Next-step bar](#the-next-step-bar); the burst header while the bar is hidden | Marks the burst reviewed, then opens the next open burst. After the last one it starts over from the first open burst, so skipped bursts are not missed |
| **Save for Later** (`L`) | [Next-step bar](#the-next-step-bar); `L` in Burst review, also while the bar is hidden | Defers the burst, then opens the next open burst. After the last one it goes back to the burst list |
| **Previous Assessment** / **Next Assessment** (`P`/`N`) | AI Assessment | Skip assessments whose burst is closed. Assessments from a catalog that is not open are never skipped |

The removed `G` shortcut (`advanceToNextBurstGroup(after:)`) deferred the
current burst without asking when none of its frames had a rating. The new
buttons leave the review state alone, so a burst is deferred only by an explicit
action.

**Shared title.** `ReviewTitleBlock` draws the title of both views: the burst
number above one line with the catalog folder and short facts.
`ReviewTitleBlock.burstTitle(position:)` formats the burst's position in the
burst list as "Burst 02", so both views give a burst the same number. Burst
review's line shows the frame count, the confidence and the position among open
bursts, for example "3 of 12 open". The review button reads **Mark Reviewed** or
**Undo Reviewed** after the burst's state, in Burst review, AI Assessment,
Combined Review and on the burst cards.

**Burst map.** `BurstMapModel.items` builds one `BurstMapItem` per burst with
two or more frames in the active scope, in burst-list order: its number, a state
(open, reviewed or deferred) and the first AI assessment whose frames match the
burst. `BurstMapBar` shows `BurstMapBar.windowSize` (60) bursts around the
current one, with counts for the rest at either end. The grid button opens
`BurstMapOverview`, a tile per burst over the image. In AI Assessment the map is
drawn in `.assessments` mode, where bursts without an assessment are greyed out
and cannot be picked. **View > Show Burst Map** (`Shift-Command-B`) stores the
setting under `BurstMapSettings.showsMapKey` and is on by default.

Matching an assessment to a burst looks each frame up with
`CatalogWorkspace.file(atStandardizedURL:)` and requires the same size and
modification date. An edited frame at the same location drops the link.

In narrow windows **Apply People Ranking** and the JPG/RAW source move into a
**More** menu.

[BurstWorkflowController+Grouping](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Model/ViewModels/BurstWorkflowController+Grouping.swift) · [BurstGroupBrowser](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Views/ComparisonGridView/BurstGroupBrowser.swift) · [ReviewTitleBlock](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Views/ComparisonGridView/ReviewTitleBlock.swift) · [BurstMap](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Views/ComparisonGridView/BurstMap.swift) · [BurstWorkspaceHeader](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Views/ComparisonGridView/BurstWorkspaceHeader.swift) · [CullingGridCoordinatorTests](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCullTests/CullingGridCoordinatorTests.swift)

## The next-step bar

Since build 488 ([805cf178](https://github.com/rsyncOSX/RawCull/commit/805cf1785ac02d05aaedf278d2ace21421481af7)) a bar above every main view names the next thing to do, with one main
button (Command-Return). [NextStep](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Model/NextStep.swift) decides the step from a plain `NextStepState`:

| Stage | Steps |
| --- | --- |
| Prepare | Add a catalog, find or load burst groups, wait for preparation (with **Cancel**) |
| Review | Open bursts, then bursts saved for later, then single images. The last two can be skipped |
| Finish | **Copy Keepers**, then finished |

Finished copies and skips are saved with the ratings as `NextStepRecord` ([f649b9cf](https://github.com/rsyncOSX/RawCull/commit/f649b9cfc163922e1c3e167d03029dd01bf5157b)). The bar asks again
when there are more deferred bursts or single images than when they were skipped, or new keepers that are
not copied. A copy made with bursts left to review does not finish the catalog. Clearing a catalog's
ratings forgets the record too. The bar is hidden with its close button or **View > Show Next Step**.

**Cancel preparation.** `cancelBurstPreparation()` ([04035f34](https://github.com/rsyncOSX/RawCull/commit/04035f342f324eeb9b88d660762ce4122f933a00)) keeps ratings, review marks and the photos already
compared. Cancelling a re-index puts the replaced groups back. **Find Burst Groups** compares only photos
without a valid artifact ([286352fd](https://github.com/rsyncOSX/RawCull/commit/286352fda0ed33f3054a98ed962b5c929f1d25d0)), so it continues close to where it stopped; sharpness scoring starts
over. Protected by [NextStepTests](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCullTests/NextStepTests.swift) and [BurstPreparationCancelTests](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCullTests/BurstPreparationCancelTests.swift).

## Review States

`RawCullCore.BurstReviewState` currently defines:

- `.none`
- `.needsReview`
- `.reviewed`
- `.deferred`
- `.algorithmReviewed`
- `.manualWinnerOverride`
- `.decisionApplied`

The app and package enum are now aligned. `algorithmReviewed` remains for cache
compatibility.

`BurstReviewQueuePolicy.effectiveState(for:)` reduces these seven states to three:

| Stored state | Effective state |
| --- | --- |
| `.reviewed`, `.decisionApplied`, `.manualWinnerOverride` | Reviewed |
| `.deferred` | Deferred |
| `.none`, `.algorithmReviewed`, `.needsReview` | Needs review |

Ranking confidence does not change this. A high-confidence recommendation is
still waiting for a person to apply or accept it, so it stays in Needs Review
until they act. A burst without a ranked result also counts as needing review.
The group list is authoritative, and a missing result must not make a burst
disappear from the counts.

Toggling Reviewed or Deferred a second time resets the result to `.none` and
removes that group from the explicit state dictionary. Review states are
persisted using a catalog-and-membership `BurstGroupSignature`, so they can be
restored after a threshold change even if numeric group IDs change. Unsaved
marks in memory win over states read from disk, including an unsaved *un*-mark.

Since build 483 the marks are saved with the ratings, not only in the burst snapshot;
see [Review Marks](#review-marks).

Rating a frame in an open burst marks it reviewed. Rating one of the Single Images does not (build 488), because
they share one group. Since build 487 a state that the
photographer chose is kept: an applied decision, a manual winner or a deferral
(`markBurstGroupReviewedIfOpen`).

## Manual Winner Overrides

This is a compatibility path. At this revision no screen creates a manual
winner: the command that did was removed, and
`CullingModel.upsertBurstWinnerOverride` has no caller in the app target. Saved
overrides from earlier versions are still read, applied and pruned, so the
invariants below still matter.

A manual winner is stored in `savedfiles.json` as `BurstWinnerOverride`:

| Field             | Meaning                   |
| ----------------- | ------------------------- |
| `winnerFileName`  | User-selected winner      |
| `memberFileNames` | Group membership snapshot |

Overrides use filenames because saved-file persistence is filename-based.
`CullingModel` canonicalizes member names so lookup is order-independent and
prunes overrides whose files no longer exist. Applying an override promotes the
selected file, recalculates second place, and sets `.manualWinnerOverride`.

## User Actions

| Action                   | Method                                                 | Effect                                                                                |
| ------------------------ | ------------------------------------------------------ | ------------------------------------------------------------------------------------- |
| Keep best (`B`)          | `keepBestInGroup`                                      | On a safe result, rate the stored manual winner or the recommendation 3 stars; every other rating is left unchanged |
| Keep top two (`K`)       | `keepTopTwoInGroup`                                    | In the burst list. On a safe result, rate first ranked candidate 3 stars and second 2 stars; a stored manual winner takes first place (build 487). Every other rating is left unchanged |
| Open group               | `compareBurstGroup`                                    | Open the workspace with up to four ranked comparison IDs                              |
| Previous/next open burst | `openAdjacentOpenBurstGroup(from:by:)`                 | Open the nearest burst in the active scope that is not reviewed or deferred; review state unchanged |
| Toggle reviewed/deferred | `toggleBurstGroupReviewed`, `toggleBurstGroupDeferred` | Persist or clear the explicit review state                                            |
| Undo last burst action   | `undoLastBurstAction`                                  | Restore the previous ratings captured for the last one-click action                   |
| Reindex                  | `reindexBurstAnalysis`                                 | Clear loaded analysis, delete the catalog cache, and recompute; review marks are kept |

One-click rating actions capture a `BurstUndoEntry` before writing ratings. Only
the most recent burst action is retained for undo.

## Review Marks

Reviewed, deferred and decision-applied marks are decisions, so since build 483 ([5fe2e055](https://github.com/rsyncOSX/RawCull/commit/5fe2e055175885cb57bd5b0ca54bdf229540ce48)) they are
stored with the ratings in `savedfiles.json`, not only in the burst snapshot.
`SavedFiles.burstReviewStates` holds one `BurstReviewStateSnapshot` per marked
burst, keyed by the burst's member paths.

- [CullingModel](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Model/ViewModels/CullingModel.swift) owns them. `updateBurstReviewStates(_:in:)` sets or removes marks
  for the given bursts and keeps the others, so marks return when a changed
  grouping sensitivity is changed back.
- A failed save uses the ratings' error, retry and quit handling.
- Saved marks win over the snapshot's copy, including a mark that was removed.
- `nil` means that nothing was saved yet. Marks from earlier versions are then read
  from the snapshot and saved when the analysis is restored or run, before a reindex
  deletes the snapshot, and for every catalog before **Delete Cache** clears the cache.
- **Delete Saved Files** removes the saved marks, but a remaining snapshot can
  restore its copy. Use **Delete Cache** as well to remove both.

Protected by [BurstReviewMarkPersistenceTests](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCullTests/BurstReviewMarkPersistenceTests.swift).

## Grid projection and keyboard ownership

[CullingGridProjection.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Model/ViewModels/CullingGridProjection.swift) memoizes visible files, burst ordering, selection
IDs and badge data. Its key combines content/similarity/saliency mutation
revisions, source URL, rating and review filters, grouped mode and score
availability. Cache hits avoid rebuilding membership sets during view updates.
The cache itself is observation-ignored; mutation sites must advance the
corresponding revision. [RawCullTests/CullingGridProjectionTests.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCullTests/CullingGridProjectionTests.swift) checks
reuse and invalidation.

`ReviewKeyboardScope` restricts local event monitors to the anchored key window,
with no sheet/modal and no focused native text/control. Command, Control and
Option combinations are left to their owners. In grouped grid mode,
`ThumbnailKeyboardRouting` consumes Return, Escape, B, K and U as burst commands
before ordinary rating dispatch, including reserved commands that cannot act.
This prevents an unavailable burst command from becoming a rating edit. See
[RawCullTests/ReviewKeyboardScopeTests.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCullTests/ReviewKeyboardScopeTests.swift) and
[RawCullTests/ThumbnailKeyboardRoutingTests.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCullTests/ThumbnailKeyboardRoutingTests.swift).

## Single Images is a synthetic review workspace

Singletons remain real one-file groups in the analysis result. In the Single
Images grid projection, [CullingGridProjection.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Model/ViewModels/CullingGridProjection.swift)
flattens visible singleton files into one presentation group with ID **−1**.
`compareBurstGroup` uses that ID when opening this queue. The workspace obtains
`singleImageReviewFiles` from singleton membership in active catalog order,
so it can traverse all single images rather than opening a separate workspace
for each. That workspace scope can be broader than the visible rating-filtered
grid projection.

ID −1 has no ranking or winner. `burstGroupReviewState(groupID:)` returns a
shared explicit state only when all active singleton groups agree; a mixed set
returns `.none`. Setting Reviewed or Deferred fans out to the constituent
singleton groups with per-group persistence suppressed, then saves once.
Persistence therefore uses real group signatures; −1 is not a stored domain
group and must not become input to the ranking engine.

Read [BurstWorkflowController+Grouping.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Model/ViewModels/BurstWorkflowController+Grouping.swift),
[BurstCullingWorkspaceView.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Views/ComparisonGridView/BurstCullingWorkspaceView.swift)
and [CullingGridCoordinatorTests.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCullTests/CullingGridCoordinatorTests.swift) together. The
tests cover the combined singleton workspace and review-state behavior.

## Workspace components and work ownership

The burst screen now composes `BurstWorkspaceHeader`, `BurstImageStage`,
`BurstWorkspaceFilmstrip` and `BurstEvidenceShelf`. Image-window decoding lives
in `BurstWorkspaceImageCoordinator`, keyboard actions in
`BurstKeyboardController`, and cleanup in `BurstWorkspaceSessionModel`.
[Viewer Architecture]({{< relref "/docs/basics/viewer-architecture.md" >}}) explains
the three-frame cache, source identity, focus invalidation and monitor lifetime.
These presentation extractions do not change RawCullCore's ranking formula.

## Review session and membership-based persistence

[BurstReviewSessionModel.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Model/ViewModels/BurstReviewSessionModel.swift) owns results,
explicit states, queue filter, comparison group and undo entry. `BurstWorkflowController`
keeps its facade and coordinates ratings, navigation, persistence and admission.
Reset clears the same session object rather than replacing it.

Results/states are externally read-only. Commands apply analysis, replace
rankings, restore states, set manual winners and synchronize result state after
undo. Explicit restored workflow state may differ from a ranking's embedded
state. Manual overrides retain precedence when decisions are applied, without
redundant persistence. Rating undo consumes its entry without reverting the
established workflow state. `contentRevision` is in the grid-projection cache key.

[BurstReviewStateMapping.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Intelligence/BurstAnalysis/BurstReviewStateMapping.swift)
shares snapshot/restore rules across the coordinator and live review. Membership
signatures map decisions onto current group IDs; `.none` and invalid signatures
are omitted. Missing file references are filtered. The persisted schema is
unchanged. Read [CullingGridCoordinatorTests.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCullTests/CullingGridCoordinatorTests.swift) and
[BurstAnalysisCoordinatorTests.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCullTests/BurstAnalysisCoordinatorTests.swift) for the contracts.

## Manual Close-ups in the current workspace

The [Close Up guide]({{< relref "/docs/bursts/closeups.md" >}}) walks through frame
selection, pinned references, pixel sources and the automatic detection strip.

The Close-ups button opens a right-side manual comparison panel in the same
workspace used by bursts and Single Images. Comparison membership is a separate
URL set: plain click selects one frame, Command-click toggles, Shift-click selects
a displayed-order range, and Command-Shift-click adds a range. Filmstrip clicks
also activate the clicked frame; inclusion checkboxes only change membership.
With no explicit members, the current frame is inspected.

Each frame has an independent region. A pinned reference survives selection
changes, while changing groups creates a new inspection session. Regions persist
in source-revision-bound UserDefaults records. Linked pan/zoom works around each
frame's own region and does not track the same subject across photos.

JPG/RAW selection is shared with the main stage; RAW 9 wording requires support
across the relevant frames. AF assistance is synchronized with the stage's AF
preference and uses the upright AF point stored at scan time. A recorded location is not evidence of
sharpness. Pinning, region editing and comparison membership do not write a
rating, override a winner, rerank a burst or submit Combined Review automatically.

Since 3.5.2 each manual card also shows the ranking evidence for its frame.
`BurstCullingWorkspaceView.closeUpEvidence` collects the compared frames and the
pinned reference, and `BurstCloseUpEvidencePresenter.cards` turns them into
PhotoEvidenceKit's `CloseUpFrameEvidence`:

| Step | Type | What it does |
| --- | --- | --- |
| Build | `BurstFrameEvidenceBuilder` | Reads the frame's `BurstCandidateScore`, the stored and current `SharpnessScoringSignature`, and `BurstAnalysisProgress`. Marks values loading (scoring or ranking running), stale (the signature fields that differ are named), or missing (not scored, no AF point, burst not analysed) |
| Compare | `BurstEvidenceComparability` | Withholds sharpness, burst-relative sharpness, the ranking score and the rank when the selected frames span bursts, when a pinned reference is outside the burst (that card only), or when frames were scored under different signatures. A `changedFileIDs` rule exists, but no per-file scoring revision is recorded yet, so the workspace passes none |
| Explain | `BurstRecommendationExplanation` | Lead over the runner-up, one result caution with the confidence, and the region limit on the recommended card; a one-line contrast on the second-ranked card; *Your pick* and *Ranked first* lines under a manual winner override |
| Present | `BurstCloseUpEvidencePresenter` | Badge, four rows, provenance and Why; full reasons and the measured region go in help text |

The wording follows the scorer: sharpness is measured around the AF point when
one exists, else on the main subject, and never on the Close-up region.
`focusPointComponent` only records that an AF point exists. `failed` is defined
but unused, because the coordinator does not report per-burst failures. The
evidence reads existing results only; it never changes ratings, rankings,
caches or XMP. Tests: `BurstFrameEvidenceTests`,
`BurstEvidenceComparabilityTests` and `BurstRecommendationExplanationTests`.

A separate automatic
strip shows face crops and preview detail for the compared frames where available, plus
animal head and eye crops when Vision returns usable landmarks. Double-clicking
a burst card thumbnail opens the workspace at that frame. Navigation follows
the active frame for single-frame inspection and preserves explicit multi-frame
membership. See
[viewer ownership]({{< relref "/docs/basics/viewer-architecture.md" >}}) and
[remaining unified evidence work]({{< relref "/docs/reference/newfeatures.md" >}}#explained-burst-evidence)
(subject region proposals and a Close Up shortlist to Review).

## People Ranking in the comparison workspace

**Apply People Ranking** checks a group of at least two frames using face
evidence. Use it with a consistent subject. It changes the comparison order
while the candidate order matches the current group and its source frames.
**Restore Ranked Order** clears that order. A successful check also marks the
frame with most face detail. If the faces differ too much in size, no order is
applied and the filmstrip says that face detail is unavailable. Persisted burst
recommendations and ratings remain independent.

**Groups.** After build 481, People Ranking also ranks frames with several faces.
Every frame must show the same number of faces, and each face is matched to the
face it overlaps most in the previous frame. Each face's detail is taken relative
to that face's best frame, and a frame scores by its least detailed face, so one
soft face spoils a group frame. The frame marked with most face detail is the one
whose weakest face holds up best. If the face count changes, a face cannot be
matched, or any face differs too much in size, no order is applied and the alert
names the frame. The matching tolerance is experimental and not yet evaluated on
labelled group bursts.

Since 3.5.4 build 481 People Ranking also uses
[eye state]({{< relref "/docs/bursts/closeups.md" >}}#eye-state-on-human-faces). Frames
where any face has closed eyes move after every other frame; each group keeps
its face-detail order. Nothing moves when every frame, or no frame, has closed
eyes. A frame without an eye state for each of its faces stays where face
detail puts it. The button's help says how many frames moved. The ranking loads
eye states cache-first, so a burst whose close-ups were already open ranks
without asking Qwen again. A cached eye state from an older face detector
revision is skipped. [EyeAwarePeopleRanking.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Intelligence/EyeState/EyeAwarePeopleRanking.swift) [BurstCullingWorkspaceView.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Views/ComparisonGridView/BurstCullingWorkspaceView.swift)

---

← Previous: [Similarity, Grouping and Ranking]({{< relref "/docs/bursts/grouping.md" >}}) · Next: [Burst Checks and Soft Frames]({{< relref "/docs/bursts/checks.md" >}}) →
