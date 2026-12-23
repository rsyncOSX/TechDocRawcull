+++
weight = 30
description = "Checks that run over one burst or many: soft frames and AI comments."
author = "Thomas Evensen"
title = "Burst Checks and Soft Frames"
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

# Burst Checks and Soft Frames

Checks that run over one burst or many: soft frames and AI comments.

**You will learn** what each check adds to a burst and which function runs it. Both are optional and
neither rates or rejects a photo.

| Check | Model | Main type | Stored in |
| --- | --- | --- | --- |
| Soft frames | SAM 3 | [SoftFrameCheck](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Intelligence/SoftFrameCheck/SoftFrameCheck.swift) | `SoftFrameCache`, one record per photo |
| AI comments | Qwen | [BurstBatchAssessment](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Model/ViewModels/BurstBatchAssessment.swift) | `AICommentStore`, per catalog |

The measurement behind the soft-frame check is described in
[Subject outline, head and focus landing]({{< relref "/docs/analysis/subject-outline.md" >}}).

## Burst checks

Since build 491 ([a895e57b](https://github.com/rsyncOSX/RawCull/commit/a895e57b4ede1d94707bb62f3f647381ecf8b6b2)) one panel in Burst Groups replaces the AI assessment, soft-frame and queue
cards. [BurstChecks](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Intelligence/SoftFrameCheck/BurstChecks.swift) holds its rules as a value without views, and [BurstChecksPanel](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Views/SimilarityGridView/BurstChecksPanel.swift) draws it.

| Row | What it does | What it changes |
| --- | --- | --- |
| **Sharpness ranking** | The standard score of the catalog. No toggle | The suggested frame, until the burst is checked for soft frames |
| **Soft frames** | [The soft-frame check](#check-a-burst-for-soft-frames) on the open, unchecked bursts | Marks, and the ranking of the checked bursts |
| **AI comments** | [Qwen on the ranked pair](#assess-the-ranked-pair-in-each-burst) | Comments only; deletes the catalog's earlier ones first |

- A tag says *Not run*, *Will run*, *Running · burst 3 of 20*, *Done · 13 of 13 bursts*, *Needs SAM 3* or
  *Replaces 26 comments*. One button names what it starts, for example **Run Soft Frames and AI Comments**.
- The scope is **All bursts** or **Only close calls**. Reviewed bursts are skipped by both checks.
- With both on, soft frames run first inside the AI run, and Qwen then gets the best two frames of the new ranking.
- A finished run offers **View Results** and **Run More Checks**; a stopped one offers **Continue**.
- The time estimates follow the measured speed. The time per AI photo is remembered between launches.

Protected by [BurstChecksTests](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCullTests/BurstChecksTests.swift).

## Assess the ranked pair in each burst

Turn on **AI comments** in [Burst checks](#burst-checks) and choose the scope:

| Scope | Bursts assessed | Order |
| --- | --- | --- |
| **Only close calls** | Low- and medium-confidence bursts whose recommendation and alternate are two different frames | Low confidence first, then medium; group order within each level |
| **All bursts** | Every ranked burst with two or more frames | Group order |

Both leave out bursts you have reviewed, rated with a one-click action or given a manual winner. A close call is a burst where the ranking was unsure between two distinct top frames, so high-confidence bursts are never close calls.

A run needs an open catalog, at least 16 GB of unified memory, an available Qwen model and a free AI lease. The button stays disabled during catalog preparation or competing AI work.

The plan snapshots the active catalog and burst-analysis generation. It skips Single Images, groups without matching analysis membership and groups with missing files. For each eligible group, it takes the recommendation and distinct alternate when available. If the run includes soft frames, `currentItems` gives the plan's bursts again after the check with their new ranking, in the same order ([fe0e264a](https://github.com/rsyncOSX/RawCull/commit/fe0e264a42f540982a2acf15dadcf86fcf28077b)). The worker reads previews up to 2048 pixels and asks Qwen about composition, exposure and subject visibility. It counts unreadable photos and failed assessments separately from successful findings. If Qwen is not ready yet, the batch refreshes the models itself before the first photo and keeps its AI lease while it does. A model change started elsewhere stops the run. Since build 480, opening the Cache or AI tab in Settings does not: a Settings refresh whose model locations are unchanged only rescans saved burst evidence while the run holds the lease.

**Cancel** stops further work after the current photo. Between bursts the worker checks that the catalog and analysis generation still match. A completed burst with at least one successful assessment gets an entry in **AI Assessments**. While the batch runs, the main toolbar, the catalog maintenance actions and the sidebar in Burst Groups are disabled. Without SAM 3 the run goes on, and its closing message says that soft frames were not checked.

**Comments are saved.** Since build 491 ([bd03c7ea](https://github.com/rsyncOSX/RawCull/commit/bd03c7eab6796d86287c72204c5127fdf6700ba3)) the entries are saved per catalog and come back when it is opened; see [Burst assessment storage]({{< relref "/docs/basics/filereadandwrite.md" >}}#burst-assessment-storage). A new run first deletes all earlier comments of the open catalog, also with **Only close calls**. The tag shows how many, and the confirming button reads **Delete and Run Again**.

### Continue a cancelled run

Since build 480 a run that was cancelled, or stopped because the Qwen model changed or became unavailable, keeps its plan and the bursts it had finished. The panel then offers **Continue**. A burst that was tried and failed counts as finished. Continue assesses only the remaining bursts, keeps the present results, and the progress counts on from where the run stopped. The plan is kept in memory, so an AI run can be continued until RawCull quits; the comments it wrote stay saved.

Continue is refused when the bursts changed since the run: the open catalog or the burst-analysis generation no longer matches the plan, or the burst analysis is not complete. The run that could be continued is then discarded and the status reads *The bursts changed since the run was cancelled. Start a new assessment.* A run that finishes, or that stops because the bursts changed during it, leaves nothing to continue.

**View AI Assessment** also appears for a burst whose saved entry matches its current files. Matching compares relative path, size and modification date for *every* frame, so a regrouped burst or an edited file no longer matches. Opened from the burst viewer, the assessment shows **Back to burst** and, separately, **Burst list**. Opened from the burst list, only **Burst list** is offered. Since build 490 ([3a5bcc87](https://github.com/rsyncOSX/RawCull/commit/3a5bcc8718e8e8aa1553893087b5e5bbd0ef256a)) it shows the **Possibly soft** marks and the sharpness line too, and since build 492 **No subject**.

[BurstBatchAssessment](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Model/ViewModels/BurstBatchAssessment.swift) · [AIAssessmentCatalog](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Views/AIAssessments/AIAssessmentCatalog.swift) · [BurstBatchAssessmentTests](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCullTests/BurstBatchAssessmentTests.swift)

### Three opinions on the best frame

A burst can have three different leading frames. RawCull shows all of them and merges none of them.

| Mark | Source | Shown when |
| --- | --- | --- |
| **Ranked first** | `BurstAnalysisResult.recommendedFileID`, the weighted ranking above | The group has a ranked result |
| **Sharpest** | Highest finite sharpness score; in a checked burst, the highest [soft-frame](#check-a-burst-for-soft-frames) measurement | At least two frames have scores and one is strictly highest |
| **AI top** | Highest mean of the AI rubric scores (1–5) | At least two frames were assessed and one is strictly highest |

`BurstFrameMarks.leader` holds the shared rule: fewer than two values, or a tie for first place, means *no leader*. A single assessed frame cannot be called the best of anything.

```swift
static func leader<ID>(_ values: [(id: ID, value: Double)]) -> ID? {
    guard values.count > 1, let best = values.max(by: { $0.value < $1.value }),
          values.count(where: { $0.value == best.value }) == 1 else { return nil }
    return best.id
}
```

The burst workspace and the AI Assessment window fill in the same `BurstFrameMarks` values, so each filmstrip shows what the other concluded. In the AI Assessment window the filmstrip keeps the frame shown in the left pane before the one in the right pane. Only those two frames swap places; the rest keep their order. The rank toggle still sorts the strip by rank. An assessed frame has an `AI 4.3` chip. `BurstFramePicksBar` shows the picks only when the AI has a clear leader *and* the methods name different files. Clicking a pick selects that frame. It changes no rating. Since 3.5.3 the bar also carries the burst map, so while **Show Burst Map** is on the bar is always shown, with or without picks.

Read the AI score with care. It is the mean of at most three rubric scores from one 2048-pixel preview. Only the ranked pair is normally assessed, so **AI top** usually compares two frames, while **Sharpest** compares the whole burst. [BurstFrameMarks](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Views/ComparisonGridView/BurstFrameMarks.swift) · [BurstFramePicksBar](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Views/ComparisonGridView/BurstFramePicksBar.swift) · [BurstFrameMarksTests](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCullTests/BurstFrameMarksTests.swift)

## Check a burst for soft frames

Since build 486 ([b18c154b](https://github.com/rsyncOSX/RawCull/commit/b18c154b)). It needs the SAM 3 model.

**Check for Soft Frames** in the burst toolbar, or **C**, measures every frame of the burst on
screen inside the subject's outline, with the
[outline measurement]({{< relref "/docs/analysis/detailsharpnessscoring.md" >}}#11-optional-outline-score), and,
since build 492 ([549a07e2](https://github.com/rsyncOSX/RawCull/commit/549a07e248d9d2cae9ee3bba8f62a5e77e47944d)), its [head]({{< relref "/docs/analysis/detailsharpnessscoring.md" >}}#the-head-measurement).
Expect about 4 seconds per frame on an M3 Pro. It marks frames and ranks the burst again. It never rates,
hides or rejects one.

| Where | What it shows |
| --- | --- |
| Button | Progress with cancel, then **Checked** and the number of possibly soft frames. Click it, or press **V**, to go to the next one; it starts over at the end |
| Filmstrip | **Possibly soft**, or **Soft?** when the frame also has an AI score; **No subject** when no animal was found; **Off subject** when the focus point landed beside every animal |
| Beside the image | The label, *little fine detail in the head* when the head decided, the share of the burst's sharpest, and where the frame was measured: on the subject, around the focus point, or over the whole frame |
| Burst list | The burst card says the burst is checked and counts possibly soft, no-subject and off-subject frames, over the whole burst even when a filter hides some |
| **Sharpest** and the **Sharpness** order | Use the check. In a burst that is soft throughout, the *Sharpest* frame is also *Possibly soft* |
| Grid, comparison view and info panel | The same label, from `softFrameLabel(for:groupID:)` |

**How a label is chosen**

1. No animal and no head: **No subject**.
2. A clear head decides by itself, on a fixed scale. A soft one is **Possibly soft**, also when every frame in the burst is soft.
3. Without a clear head, a frame below half of the burst's sharpest is **Possibly soft**.

When SAM 3 fails on a photo, step 1 does not apply, because nothing is known about the subject. **V** and the
counts include only possibly soft frames, not those without a subject.

Read a frame measured around the focus point or over the whole frame with care: no usable
outline was found, and it compares less well with the others.

**Rules**

- A burst has labels only when every readable frame is measured, and at least two are.
- A check started in a burst belongs to that burst. Going to another burst or back to the list stops
  it after the current frame. Measured frames are kept, and the next check continues with the rest.
- It does not start while scoring, indexing or grouping runs, or while Review or an AI
  assessment holds the shared AI lease.
- Without SAM 3 the button explains what is missing and links to Settings.

### Where the focus point landed

Since build 495 each checked frame also says where the camera's focus point landed.
[FocusLanding](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Model/ViewModels/FocusandSharpness/FocusLanding.swift) compares a small circle
around the point (radius 1.5 % of the longer side) with the masks:

| Value | Rule | Shown as |
| --- | --- | --- |
| `onSubject` | At least three quarters of the circle is on a subject | *Focus on subject*, or *On subject, but soft* |
| `offSubject` | None of the circle is on a subject | *Focus landed off the subject* |
| `unclear` | Anything between | *Focus at the subject’s edge, unclear* |
| `noFocusPoint` | No point, or Sony's placeholder in the middle of the frame | *No focus point recorded* |

It is computed twice. `landing` uses every clear animal and the head together, so focus on a second
bird in a flock counts as on the subject. `headLanding` uses the head alone, to count frames focused
on the body. For this, `SubjectOutlineFinding.outlines(in:fileID:url:)` now returns every clear
animal, the best first. When there is a focus point but no mask, there is no value.

It says where the camera focused, not that focus succeeded. It never rates, hides or ranks a photo.
The completion message of a run counts the frames off the subject and off the head.
`BurstSoftFrames.listSummary` builds the line on the burst card, and `CullingGridProjection.burstMembers`
supplies every photo of each burst for it.

**Many bursts.** **Soft frames** in [Burst checks](#burst-checks) runs the same check on **All bursts** or
**Only close calls** (low and medium confidence with two distinct top frames, low first).

- Bursts already checked are skipped, and so are those reviewed, rated with a one-click action or
  given a manual winner. Deferred bursts are included.
- After **Cancel**, **Continue** goes on with the same choice. When the run ends, the panel says
  how many frames may be soft and in how many bursts.
- Bursts can be opened and rated during the run, and finished ones show their labels and new ranking.
  Leaving a burst does not stop it. The main toolbar, **Re-score** and AI comments wait until it ends.

[SoftFrameBatchBursts](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Intelligence/SoftFrameCheck/SoftFrameBatchBursts.swift) chooses the bursts.

### Ranking a checked burst

Since [fe0e264a](https://github.com/rsyncOSX/RawCull/commit/fe0e264a42f540982a2acf15dadcf86fcf28077b) the check decides the ranking of the bursts it has finished. Before, it only added marks.
The ranking uses the outline measurement; the head decides labels only. The suggested frame can therefore be marked
**Possibly soft**: in a burst that is soft throughout, or when a soft head sits on the frame with the most detail in the body.

1. `SoftFrameCheck.resultsDidChange` calls `BurstWorkflowController.applySoftFrameResults()` after every change.
2. For each burst with every frame checked, `frames(in:)` gives the share of the sharpest. Those shares go
   through the same `rankBursts` and the [same formula]({{< relref "/docs/bursts/grouping.md" >}}#ranking-formula) as the standard scores. Only bursts whose
   shares changed are ranked.
3. `BurstReviewSessionModel.applyOutlineRankings` keeps the standard ranking it replaces, and the present
   review state. Manual winners are applied again afterwards.

| Event | Effect on a checked burst |
| --- | --- |
| **Re-score** in the grid | The standard ranking underneath is renewed; the check still decides |
| A frame changes on disk, the SAM 3 pack or the method changes | The burst is no longer fully checked and gets its standard ranking back |
| A saved result is older than 30 days | It is pruned when a check starts, so the burst has its standard ranking the next time the catalog is opened |
| **Delete Cache** | All results go; after finding the groups again, bursts have standard rankings |
| The catalog is opened again | The snapshot's standard rankings load first, then saved results are restored and applied |

The burst snapshot stores only standard rankings (`standardResults`), so it never depends on soft-frame
records that may be gone. `startBurstAnalysis` returns the final rankings, which is what MCP publishes
([074359db](https://github.com/rsyncOSX/RawCull/commit/074359db7dd3c30e26c347389a19f332a860d15e)). An active analysis replaces all rankings, so the check is applied when it finishes.

In the burst screen the **Ranking** order can change at the moment a check finishes, and an applied
People Ranking is then cleared, because its candidate order no longer matches.

**Storage.** [SoftFrameCheck](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Intelligence/SoftFrameCheck/SoftFrameCheck.swift) keeps its results beside the
catalog scores and the burst cache, which never hold them. [SoftFrameCache](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Intelligence/SoftFrameCheck/SoftFrameCache.swift)
saves one record per photo in the caches folder, with the score, the measured region, the
outline's box, the head score, whether a subject was found and the two focus-landing values. A record is stale when the photo's size or date,
`Signature.currentMethodVersion` (outline version × 10000 + head version × 100 + focus-landing version) or the
SAM 3 pack changes. Build 495 changed the number, so bursts checked before it have their standard ranking until
they are checked again. Records are removed after 30 days. Saved results return when the analysis is
restored or finishes, or when the burst is opened if SAM 3 was not yet identified then.

Protected by [SoftFrameCheckTests](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCullTests/SoftFrameCheckTests.swift). They cover the
ranking, its return to the standard one, the saved snapshot, manual winners and the returned result, and
the rule that leaving a burst stops only its own check, but not that the view applies it.

---

← Previous: [Reviewing Bursts]({{< relref "/docs/bursts/review.md" >}}) · Next: [Close Up]({{< relref "/docs/bursts/closeups.md" >}}) →
