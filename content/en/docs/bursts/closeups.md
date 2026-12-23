+++
aliases = ["/docs/closeups/"]
weight = 40
title = "Close Up"
linkTitle = "Close Up"
description = "Compare detail across frames using manual regions, pinned references, recorded autofocus points and detected crops."
reviewed_commit = "d899e03620a101804e97788cdf5141a64b5f1d4d"
reviewed_version = "3.5.5"
reviewed_build = 495
reviewed_on = "2026-12-23"
review_scope = "Checked against 3.5.5 build 495 at d899e036: build 495 changes, names, source links and package versions, and moved into the new structure; not re-read claim by claim. Before that: Checked against 3.5.4 build 492 at 09d7be69: what the card shows of the soft-frame check. Before that: Checked against 3.5.4 build 491 at 074359db: evidence of a checked burst. Before that: Checked against 3.5.4 build 487 at 55f630d6: the side of a single eye. Before that: Delta-verified against 3.5.4 build 486 at fff584d1 (soft-frame check, AI assessment card): nothing this page describes changed. Before that: Delta-verified against 3.5.4 build 485 at 61b8a2b9 (re-ranking after Re-score): nothing this page describes changed. Before that: Checked against 3.5.4 build 484 at 562f4350: card wording for outline scores. Before that: Checked against 3.5.4 build 483 at ea6a14db: burst badge and ranking-score labels. Before that: Delta-verified against 3.5.4 build 482 at 02d117d4 (People Ranking for groups): nothing this page describes changed. Before that: Checked against 3.5.4 build 481 at aae5c498: eye-state cache tied to the face detector revision; the rest as reviewed at 2c0c483b."
lastmod = "2026-12-19"
+++

Close Up is the inspection panel in the burst and Single Images workspace.
Use it to compare the same part of a subject across frames before choosing
a keeper. The manual cards give you control over the region and pixel source.
A strip above them shows automatic detections for the frames you compare.

## Compare two or more frames

1. Click a filmstrip frame to make it current. Command-click to toggle other
   frames into the comparison. Shift-click selects a displayed range, and
   Command-Shift-click adds a range to the selection. The inclusion checkboxes
   change comparison membership without activating another frame.
2. Open **Close-ups** in the workspace toolbar. With no explicit selection,
   the panel inspects the current frame.
3. Click the overview in each card to choose the region to inspect. Set the
   crop extent with **Region size**. Drag the crop or focus it and use the
   arrow keys to pan. Use **Zoom** to inspect the result more closely.
4. Click **Pin reference** on a strong frame. It stays visible while you
   change the comparison selection in that inspection session. Use
   **Replace reference** to switch baselines or **Unpin reference** to clear
   it. **Show image** activates the frame and opens the zoom overlay with
   group navigation and the current source.

Double-click a thumbnail on a burst card to open the workspace at that frame.
When comparing at most one frame, workspace navigation makes Close Up follow
the active frame. An explicit multi-frame comparison keeps its membership.

A new group starts a new inspection session. Manual regions are saved for
their source revisions, so revisiting a frame can restore its region.
**Reset region** resets that frame's chosen area. **Reset view** and
**Reset views** reset inspection pan and zoom.

## Read the burst evidence on each card

In a burst, each card shows the measurements behind the burst
recommendation under the file name. Single Images shows none, because there
is no burst to compare against. Nothing on the card changes a rating or the
ranking.

- **Badge** beside *Current*: **★ Recommended** with **Clearly sharpest**,
  **Medium confidence** or **Low confidence** (a clear leader that did not
  measure sharpest reads **Clear lead**), **Ranked second**, **Your pick** after a manual winner override (the frame the
  ranking put first then reads **Ranked first**), or **Other burst** for a
  pinned reference from another burst.
- **Sharpness**: the frame's focus ratio as a percentage of the sharpest frame
  in this burst. *AF area* means it was measured around the recorded AF point;
  *subject area* means there was no AF point, so the main subject was measured,
  or the frame centre if no subject was found.
- **Burst-relative**: where the frame sits between the softest (0 %) and
  sharpest (100 %) scored frames, with its sharpness rank, for example
  `#1 of 3`. When fewer than two frames are scored, or the scores are too
  close to spread, the row says so instead.
- **Ranking score**: the weighted burst score, its place in the ranked order
  and the lead over the runner-up (`#1 · +9 pts`) or the gap to the leader
  (`#2 · −9 pts`).
- **AF point**: *Recorded · scored around it* or *Not recorded*. A recorded
  point says where the camera focused. Whether it sits on the subject is not
  checked.
- **Provenance**: the source, size and algorithm version the scores came from,
  for example *Scored on Embedded preview · 1024 px · sharpness v8*. When the
  card shows a different render than the one scored, it says so: *Scored on
  embedded preview; shown as developed RAW*.

In a burst that was [checked for soft frames]({{< relref "/docs/bursts/checks.md" >}}#check-a-burst-for-soft-frames) the
sharpness row says *outline* (the head score decides only the frame's label and is not shown on the card), the AF point row says *Recorded · not used*, and the provenance reads
*Scored on Full-size embedded preview · subject outline v1*. These values do not depend on the scoring
settings, so changing those never shows them as *Out of date*. A pinned reference from a burst ranked
the other way is withheld as a frame from outside the burst; the cards of the burst keep their values.

Hover over a row for the measured region, the source and the full reason
behind a missing value. None of the values is measured on the card's manual
region. A sharp crop and a high score can disagree, so check the crop itself.

### Why

The recommended and second-best cards add a short **Why**:

- the lead, for example *Sharpest frame; ranking score 9 points ahead of
  DSC07119.ARW*, or the frame that measures sharper when the leader is not the
  sharpest;
- one caution with the burst confidence, for example *Review recommended: top
  two are close*;
- the limit: *Sharpness is measured around the AF point, not on this Close-up
  region*, or *inside the subject's outline* in a checked burst.

The second-best card gives a one-line contrast instead of a lead. After a
manual winner override, your pick says which frame the ranking put first and
by how much. Other cards have no Why.

### When values are not shown

| Row shows | Meaning |
| --- | --- |
| *Measuring…* | Sharpness scoring or burst ranking is running |
| *Out of date* | The scores were made with different scoring settings (source, size, algorithm or input pipeline) than the current ones. Rescore to refresh them |
| *Not scored* | This frame has no sharpness score. Its ranking score is still shown, ranked on the other evidence |
| *Burst not analysed* | The frame is not in an analysed burst |
| *Not comparable* | The value cannot be compared with the other cards shown. The card states the reason under **Why** |

Values are withheld as *Not comparable* when the selected frames come from
different bursts, when a pinned reference comes from another burst (only the
reference's values are withheld), or when the frames were scored with
different settings. Every sharpness value is relative to its own burst's
sharpest frame, so none of them compares across bursts.

## Choose a scale and pixel source

- **Fit region** fits each chosen area inside its card. Use it to compare
  framing, expression or the placement of detail.
- **Source pixels** uses one source pixel per physical display pixel at 1×, including on Retina displays.
  Check the source label and dimensions under the crop when judging fine
  detail across frames.
- **JPG** uses the preview path. The source label identifies which preview
  supplied the pixels, such as a sidecar JPG or an embedded preview.
- **RAW** uses a developed RAW render, with RAW 9 where supported and the
  system decoder otherwise. The picker displays **RAW 9** when all
  relevant frames support it. This picker controls the main stage and
  manual cards together. The automatic strip uses the embedded preview.
  If the main stage cannot show a JPG preview, **Try RAW** switches sources.

Turn on **Link pan/zoom** to move and zoom the cards together around their
independent regions. First place each region on the part you want to compare.
If a bird shifts between frames, center each region on its head before
linking the views.

## Inspect the recorded autofocus point

**Use AF point** uses the recorded autofocus location where supported.
RawCull converts the camera's sensor coordinates to the upright image once,
while scanning the catalog. Every screen then uses the same point. The setting is
shared with the main stage. The recorded point tells you where the camera
reported focusing. Check the crop itself for sharpness. If the point is
unavailable or on a different part of the subject, select a manual region
in the overview.

## Read the automatic detection strip

**Detected faces and animal landmarks** uses the upright embedded preview of
each compared frame, capped at 1,600 pixels on its longest side. With no explicit
selection that is the current frame. With several frames the strip scrolls and
**Jump to image** moves to one of them. It pauses during similarity indexing and
resumes afterwards. Detection and manual comparison use separate regions.

| Tile | What you see | How to use it |
| --- | --- | --- |
| Human face | A face crop, an eye badge (**Eyes open**, **Eyes closed** or **Eyes unclear**) and, when available, a local preview detail value | Compare similar captures of the same face at comparable preview scales, and check the badge for blinks. |
| Animal head | A crop around usable head landmarks | Check head framing and visible detail. |
| Animal eye | A tighter crop around each usable eye landmark | Inspect the visible eye and use a manual RAW crop when more source detail is needed. |

RawCull calls PhotoAnalysisKit's animal body pose adapter. A head crop
needs enough landmarks to establish a crop size. Eyes below the confidence
threshold are omitted, so a profile may show a single eye, and a head may
appear without eye tiles. Apple documents cat and dog support. Coverage
for birds, deer and other wildlife needs validation. Use the manual
overview for distant subjects, occlusions or missed detections.
[Apple Vision animal pose](https://developer.apple.com/videos/play/wwdc2023/10045/)

Animal tiles are for visual inspection. The human tile's detail value
measures local luminance gradients and is separate from ratings and burst
ranking. If the strip reports that detection is unavailable, use **Retry**.
A manual card with a render failure offers **Retry image**.

The automatic strip awaits PhotoAnalysisKit’s face and animal requests. Those requests use the same serial Vision queue as sharpness and feature-print indexing. RawCull also bounds work in the detected-evidence loader with `BurstEvidenceWorkLimiter`, which hands a finished slot straight to the next waiter. Face results are cached on disk for 30 days. Animal regions are cached in memory for 64 previews. A manual crop uses PhotoEvidenceKit’s renderer and can be inspected independently of detection. [BurstDetectedFacesView](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Views/ComparisonGridView/BurstDetectedFacesView.swift)

### Eye state on human faces

Since 3.5.4 build 481 each human face crop carries an eye badge. It loads after
the crops appear, so it first reads **Eyes…**. A green **Eyes open**, a red
**Eyes closed** or a grey **Eyes unclear** follows. Hover the badge to see how
each eye was measured. If eye state could not be loaded, the badge is hidden.

RawCull measures each face in two ways:

1. **Eye contours.** Vision's face landmarks give a contour per eye. The
   aperture is the eyelid opening divided by the eye width, so it does not
   depend on head roll or face size. Below 0.13 the eye is closed; at 0.17 or
   above it is open; in between it is unclear. An eye narrower than 8 preview
   pixels, or a head turned more than 0.6 radians, is unclear rather than
   guessed. These thresholds (version 2) were calibrated on 150 labelled eyes
   in 62 ARW files.
2. **Qwen, when installed.** RawCull sends a square crop around the eye line of
   the face to Qwen3-VL and asks for one word, open or closed. A clear answer
   decides the face; anything else falls back to the contours. Qwen takes
   about 0.8 s per face. On 75 labelled faces it caught 10 of 19 closed faces
   and called no open face closed, against 9 and 1 for the contours alone.

A face counts as closed when either eye is closed, so a wink or half blink is a
reject. Otherwise it is open when either eye is open, since a turned face may
show only one eye. Since build 487 a single eye is labelled by the side of the face it
is in; before, it was always labelled as the left eye of the pair.

Qwen is asked only when **Settings › AI › Check eyes with Qwen** is on (the
default), the model is installed and validated, and no Review, burst AI
assessment or MCP assessment holds the [shared lease]({{< relref "/docs/ai/airuntime.md" >}}#shared-inference-the-lease-and-the-generation-gate).
Eye states are cached on disk in `Caches/RawCull/EyeState`, next to the face
evidence, and pruned after 30 days. A cache record is tied to the file, the
thresholds, the Vision landmarks revision, the macOS version and the model, so
switching Qwen on or off measures again. A record made by an older face
detector revision is never used, also not by the cache-only lookups of People
Ranking. A badge loaded while Qwen was paused
or failed uses the contours alone and is not cached, so a later load asks Qwen. [EyeState sources](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Intelligence/EyeState)

## Example workflow for a wildlife burst

Start with the best-looking pose and pin it. Select two nearby frames.
Use any animal tiles as a quick check, then choose each subject's eye or
head in the manual overviews. Switch to **RAW** and **Source pixels** to
judge fine detail from the developed render. Link pan and zoom after
aligning the regions. Use the workspace's rating controls to record
your decision.

For implementation details, see [PhotoEvidenceKit]({{< relref "/docs/reference/packages/photoevidencekit.md" >}}),
[PhotoAnalysisKit]({{< relref "/docs/reference/packages/photoanalysiskit.md" >}}), and
[burst review]({{< relref "/docs/bursts/grouping.md" >}}).

---

← Previous: [Burst Checks and Soft Frames]({{< relref "/docs/bursts/checks.md" >}}) · Next: [AI Models in RawCull]({{< relref "/docs/ai/aiinrawcull.md" >}}) →
