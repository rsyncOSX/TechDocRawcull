+++
author = "Thomas Evensen"
title = "RawCull Roadmap and Competition"
linkTitle = "Roadmap and Competition"
date = "2026-09-01"
lastmod = "2026-12-23"
description = "What to build next in RawCull and why, every open task, how RawCull compares with the five main culling applications, and everything that is completed."
tags = ["roadmap", "features", "tasks", "culling", "ai", "competition", "xmp", "faces", "mcp"]
categories = ["technical details"]
weight = 55
aliases = ["/docs/newfeatures/newfeatures/", "/docs/open-tasks/"]

reviewed_commit = "280a79b9f2bbc73ee49540b875e9d056c86ae6bf"
reviewed_version = "3.5.5"
reviewed_build = 495
reviewed_on = "2026-12-23"
review_scope = "Checked the Focus Landing commit 34a35f57 on the focus-landing branch: built, not merged, not yet tried on real bursts. Before that: Checked against 3.5.5 build 495 at 280a79b9: the burst shortcut changes moved to done. Before that: Checked against 3.5.5 build 495 at 0e146fc9: RC-05, RC-01, the small RC-04 fix and the missing-file copy fix moved to done. Other findings and the capability table were not checked again. Before that: Checked against 3.5.4 build 492 at 09d7be69: the head rule, its open tests and finished tasks. Before that: Checked against 3.5.4 build 491 at 074359db: two soft-frame decisions reversed, guided cull mostly built, finished tasks. Before that: Checked against 3.5.4 build 487 at 55f630d6: RC-03 and RC-07 moved to done, the other four RC findings checked again, a new SAM 3 pack now needs an app build, and the fixes from the 17 December code review added. Before that: Checked against 3.5.4 build 486 at fff584d1: the soft-frame check moved to done. Before that: Merged with Open Tasks and checked against 3.5.4 build 485 at 61b8a2b9: the six RC findings, the CI and Review follow-ups, and where outline scores, outlines and AF points appear in the burst screens. SAM 3 export, MCP and TestFlight items carried over; capability table as reviewed at builds 480 to 484."
+++

# RawCull Roadmap and Competition

This page merges the former *Features and Competition* and *Open Tasks* pages. It says what
to build next, lists every open task, compares RawCull with the five main culling
applications, and collects everything finished under [Completed](#completed).

**In short**

- **Next:** test the [soft-frame check](#next-soft-frame-check-in-burst-review) on another tagged
  shoot. Its limit for a soft head was chosen on the same 112 photos that show it working.
- **Latest build:** 495 (3.5.5). It fixes [three quick bugs](#fixes-in-build-495) and a copy that
  stopped at the first missing file.
- **Before that:** in build 492 the soft-frame check began judging the animal's head, so it can say that a whole
  burst is soft, and `Z` works in the zoom view. Builds 488 to 491 add a next-step bar, cancelling of burst preparation, one
  **Burst checks** panel, saved AI comments and in-app Help. Catalog scoring inside the outline is removed.
- **Then stand out:** [Focus Landing](#new-focus-landing) says whether the camera focused on
  the animal, beside it, or not at all. It is built on the `focus-landing` branch, not yet in a
  build, and not yet tried on real bursts. No such function was found on the competitor pages
  read for this review.
- **RawCull's position:** local, inspectable evidence for photographers who want to decide
  themselves. It should remove work around the decision, not choose the favourite: its
  burst picks matched the photographer's choice [no more often than chance](#measured-burst-pick-agreement).

## What to build next

These are recommendations, not release commitments. A feature qualifies in one of two ways:
it makes an **existing** function easier to use, or it is **new** and something the main
competitors do not offer. Matching a competitor's list is not a reason by itself. Effort
is relative and includes testing on real photos.

| Rank | Feature | Kind | Effort | Done when |
| --- | --- | --- | --- | --- |
| **1** | **[Soft-frame check in Burst Review](#next-soft-frame-check-in-burst-review)** | Existing function, easier to use | Small–medium | **Built in build 486, ranks bursts since build 491, judges the head since build 492.** Left: the labels and the new suggestions are judged helpful on another shoot |
| **2** | **[Guided burst cull](#guided-burst-cull)** | Existing functions, joined | Small, mostly built | A real shoot takes less total time than without it, and nothing is rejected without the photographer |
| **3** | **[Focus Landing](#new-focus-landing)** | New, stands out | Medium | **Built on the `focus-landing` branch.** Left: on real bursts, the photographer agrees with the *off the subject* label nearly every time it shows |
| **4** | **[Subject-locked comparison](#new-subject-locked-comparison)** | New, stands out | Medium | A bird burst is decided faster in a photographer trial than with linked pan and zoom |
| **5** | **[Finish eye state](#finish-eye-state)** | Existing function, better and wider | Small–medium | Closed-eye recall is reported per condition on a larger labelled set, and a closed face cautions the burst recommendation |

### Before new features

One small job comes first, because rank 1 to 3 build on it:
**try the soft-frame check and its ranking in the running app.** The
[TestFlight plan](https://github.com/rsyncOSX/RawCull-test/blob/main/Docs/OutlineTestPlan.md) covers
the check with the head measurement. Part 3, whether the labels are useful, matters most.
The quick bugs that were listed here are [fixed in build 495](#fixes-in-build-495).

A **real Capture One XMP round trip**, a check of the three Review presets on 20 real
photos, and [CI](#build-ci-and-code-quality) also stay open. They do not block rank 1.

### Next: soft-frame check in Burst Review

**Why this one.** Outline sharpness is RawCull's best measured function: it put soft frames
below good ones 98 % of the time on two sets, against 82 % and 45 % for the standard score
([numbers and limits](#measured-soft-frame-ranking); the second set has only 12 soft frames). But it was hard to reach:

| Before the check | Effect |
| --- | --- |
| It was only a switch in **Scoring Parameters**, marked experimental | Few would find it, and it must be combined with **Re-score** |
| It normally ran on the whole catalog at 2–3 seconds per photo | About 45 minutes per 1,000 photos, mostly on frames that were never in doubt |
| **Possibly soft** showed in the grid and the comparison view, not in the burst filmstrip or beside the main burst image | The hint was missing on the screen where the burst is decided |
| Scoring a selection clears all other scores | Checking one burst cost the scores of the rest |

**What is built.** Since build 486 there is a **Check for Soft Frames** button on the
burst screen ([b18c154b](https://github.com/rsyncOSX/RawCull/commit/b18c154b)), and a run over close calls or all bursts in **Burst Groups**
([d449e8ae](https://github.com/rsyncOSX/RawCull/commit/d449e8ae)), since build 491 in the **Burst checks** panel. Since [fe0e264a](https://github.com/rsyncOSX/RawCull/commit/fe0e264a42f540982a2acf15dadcf86fcf28077b) a checked burst is also
ranked again. Since [549a07e2](https://github.com/rsyncOSX/RawCull/commit/549a07e248d9d2cae9ee3bba8f62a5e77e47944d) the animal's head decides **Possibly soft**, and a frame without an
animal is marked **No subject**. What they do is described in
[Burst Groups]({{< relref "/docs/burstgroup.md" >}}#check-a-burst-for-soft-frames).

**Done when:** a burst is checked from its own screen without opening a settings sheet;
other bursts keep their scores and rankings; a relaunch keeps the result; and a
judgement on real photos finds the labels helpful. Only the judgement on more cards is open.

### Detailed plan: soft-frame check

Written 16 December 2026 against build 485. **Steps 1 to 3 are built.**
Step 4, judging the labels on real photos, has started.

**Decisions**

Two of these were changed on 19 December 2026 ([fe0e264a](https://github.com/rsyncOSX/RawCull/commit/fe0e264a42f540982a2acf15dadcf86fcf28077b)): the check now ranks the burst, and the
catalog setting is gone. The photographer wants a quick first scan of the catalog and the careful
measurement only in bursts, and a burst should not suggest a frame it marks as possibly soft. The reasons
for the first decisions still describe the risk.

| Question | Decision | Why |
| --- | --- | --- |
| Merge the new scores into the standard ones? | No, they have a separate store | Ranking, saved ratings and the burst cache assume one kind of score per catalog |
| Change the ranking or the recommended frame? | First no, **since 19 December yes**, for checked bursts only | First: the second test set had only 12 soft frames. Now: the suggestion and the marks must agree |
| Rate, hide or move frames? | Never | No single cutoff on the outline score worked on both test sets, and the head limit has been tried on one set only |
| Compare within the burst only? | First yes, **since 19 December the head decides** when it is clear | The burst comparison missed all 12 rejected frames in bursts where every frame was soft |
| Let the head rank the burst too? | No | The outline score orders frames well within a burst; the head was only tested as a limit |
| Remove the switch in **Scoring Parameters**? | First no, **since 19 December yes** | About 45 minutes per 1,000 photos, mostly on frames that were never in doubt |

#### Step 1: the check, without UI (done)

Built as planned: a measurement that says where it was made, a saved record per photo and a
model that runs one check at a time. Three things the plan had missed:

- **The check could stop itself.** Asking for SAM 3 before the first model check has finished
  refreshes the models, and a refresh stops whoever holds the AI lease. The check refreshes
  on its own behalf, as the burst AI assessment does.
- **A model error on one photo** gives a fallback measurement. It is saved only when SAM 3
  worked for another photo in the same run. If it never worked, no result is kept.
- **The smoke list has a second copy** in `SmokeManifestIntegrityTests`, besides
  `TestManifests/SmokeTests.txt` and `SMOKE_EXPECTED_TESTS` (413 after step 3).

#### Step 2: the burst screen (done)

Built as planned, with these choices:

- The button sits next to the header, where **Apply People Ranking** already is. Below about
  1,620 points the toolbar is compact and the button shows a symbol.
- The check belongs to the burst on screen. Leaving the burst stops it; measured frames are kept.
- While a check runs, the main toolbar, **Re-score** and the maintenance actions are disabled.
- The link for a missing SAM 3 opens **Settings**, but the **AI** tab must be chosen by hand.

#### Step 3: many bursts (done)

Built as planned ([d449e8ae](https://github.com/rsyncOSX/RawCull/commit/d449e8ae)), with these choices:

- Skipped bursts are those already checked and those with a decision: reviewed, rated with a
  one-click action, or with a winner chosen by hand. Deferred bursts are included.
- **Continue** needs no saved plan, because measured frames are saved as they finish. It starts the
  same scope again with the bursts that are left.
- Leaving a burst does not stop this run, so bursts can be culled while it goes on. The sidebar in
  Burst Groups is disabled while AI work or catalog preparation runs.
- The labels show when a burst is opened. The burst list does not yet say which bursts have them.

#### Step 4: try it on real photos

Status 16 December 2026: the photographer tried both parts in the running app on puffin photos.
9 of 11 frames were marked in one burst of a bird in flight, and the photographer judged all nine
to be soft. A later run over two bursts marked 17 frames, all in a burst of 29; those have not been
judged one by one. These are the same kind of photos by one photographer, so more cards are needed.

| Open | Why |
| --- | --- |
| Run the check on another tagged shoot | The head limit, 0.042, was chosen on the 112 photos it was measured on |
| Look at animals facing away, with a wing in front of the head, and at portraits of people | The head measurement has not been tested on them |
| Look at more flight bursts at 100 %, also for soft frames that were not marked | Without a clear head the 50 % limit still decides, and wing position and distance change the visible detail |
| Count bursts where one frame was measured over the whole frame | The score grows with the measured area, so such a frame can become the *sharpest*, make good frames look soft and, since the check ranks the burst, be suggested |
| Compare with `make soft-frames SOFT_ARGS=--outline` on the 112 tagged photos | The app's labels should match the [test plan's table](https://github.com/rsyncOSX/RawCull-test/blob/main/Docs/OutlineTestPlan.md#2-known-photos) |
| Time a burst of ten frames on an M4 | About 4 seconds per photo was measured on an M3 Pro; an M4 has not been timed with the head measurement |
| Judge a card that was not used for measuring, including portrait-orientation photos | Portrait orientation has not been tested |
| Try that leaving a burst stops its check, and that the sidebar lock and the completion message work | Changed after the trials above |

If the labels mislead more often than they help, improve the measurement before the next release.

### Guided burst cull

Walk a shoot from import to handoff with the functions that exist. Build 488 added the thread
between them: the [next-step bar]({{< relref "/docs/burstgroup.md" >}}#the-next-step-bar) leads from adding a
catalog to **Copy Keepers**, Command-Return marks a burst reviewed and goes on, **Save for Later** defers
it, and skipped bursts, saved bursts and single images come back at the end. The
[burst shortcuts](#burst-shortcuts-after-build-495) were completed after build 495. Still missing:

- **A starting view** that remembers the photographer's choice: Close Up open on the AF
  point, and the soft-frame check on or off.
- **A summary at the end.** The bar counts the keepers and offers **Copy Keepers…** and
  **Export Ratings to XMP…**, but does not show what was rejected and left unrated.

Watch two or three photographers cull a real card before building more of the flow. A
whole-shoot Keep / Review / Likely Reject summary or a target count comes later, and only if
the soft-frame numbers hold on more cards.

### New: Focus Landing

**Status 23 December 2026:** built in [34a35f57](https://github.com/rsyncOSX/RawCull/commit/34a35f57) on the `focus-landing` branch. Unit tests pass.
It is not merged, has not been tried in the running app and has not been measured on real bursts.

**What it says.** After a [soft-frame check](#next-soft-frame-check-in-burst-review), RawCull knows where the camera focused (Sony and Nikon), and with SAM 3 it
knows where the animal is. Put together, each frame gets one plain line:

| Focus point | Subject | RawCull says |
| --- | --- | --- |
| On the animal | Sharp | **Focus on subject** |
| On the animal | Soft compared with the burst | **On subject, but soft**: look for movement or late focus |
| Beside every animal | Any | **Focus landed off the subject**, and **Off subject** in the filmstrip |
| At the edge of the outline | Any | **Focus at the subject's edge, unclear** |
| None, or Sony's placeholder in the middle | Any | **No focus point recorded** |

**Why it stands out.** Competitors judge the picture. RawCull can also use what the camera
recorded, and explain *why* a frame is soft. The public Narrative and Photo Mechanic pages do
not mention AF points, and Lightroom users
[turn to plug-ins or other programs](https://www.lightroomqueen.com/community/threads/do-you-look-at-af-points-while-culling-curious-about-your-workflow.53983/)
for them. The same discussion names the limit: the point shows where the camera focused, not
that focus succeeded. That is why it must be shown together with measured sharpness.

**What is built.**

- The check keeps every clear animal, so focus on a second bird in a flock counts as on the subject.
- A circle around the point, with a radius of 1.5 % of the photo's long side, is compared with the
  outlines. *On* needs three quarters of it on an animal, *off* none of it.
- The **Burst checks** completion line counts the points off the subject, and those on the subject
  but off the head.
- Results saved by an earlier check are discarded and measured again, at about 4 seconds per photo.

The *Missed focus* and *Motion blur* labels that PhotoAnalysisKit computes are not part of this.
They appear only in the zoom metadata, and come from fixed thresholds that have not been checked
on labelled photos. The burst ranking still only rewards that an AF point exists, not where it is.

| Open | Why |
| --- | --- |
| Run the check on a tagged shoot and look at the **Off subject** frames at 100 % | The *done when* above depends on it |
| Adjust the 1.5 % margin and the three quarters if the labels are wrong | Both are first guesses, not tested on photos |
| Read the off-the-head count | It decides [bird-eye detection](#later) |
| Try it in the running app | Only the rule and the check have unit tests |

**Later:** a **shoot focus report** with the share of frames on the subject per lens and
shutter speed. It would help photographers improve their settings, not only sort files.

### New: subject-locked comparison

Linked pan and zoom copies the same position to every frame, so a bird that moves leaves the
view. With the saved outline, or the AF point where there is none, each Close Up can follow
the **same animal at the same scale** through the burst. Stepping through the frames then
shows only what changes: pose, head turn and sharpness.

Narrative offers close-ups that find the faces. The opening for RawCull is animals, and a
crop region that is visible and can be corrected.

This also covers what remains of the [explained burst evidence](#explained-burst-evidence):
the photographer confirms or corrects the proposed region, and a correction invalidates the
evidence that depends on it.

### Finish eye state

Eye state matters most for portraits, where Capture One, Lightroom Classic and Narrative are
strongest. It finds about half of the closed faces today. Raise that number on a larger
labelled set, reported for glasses, profiles, small faces, low light and groups. Then use it
outside People Ranking: as a caution on the burst recommendation, a closed-eye filter, the
burst AI assessment and Review. `unknown` stays visible rather than guessed. The
[shipped part and the open rows](#shipped-eye-state) are under Completed.

### Explained burst evidence

Steps 1 and 2 are [completed](#finished-tasks). Two steps remain:

3. Offer a subject region from the existing segmentation that the photographer can confirm or
   correct. Part of [subject-locked comparison](#new-subject-locked-comparison).
4. Only then send a Close Up shortlist to Review with frozen inputs, and mark the report stale
   when those inputs change.

Two loose ends: `failed` is defined but unused until the coordinator reports failures per
burst, and the file-changed-after-scoring rule needs a scoring revision per file.

### Later

| Feature | Next step |
| --- | --- |
| **XMP follow-ups**: pick flags and colour labels where editors agree, import of the `rdf:parseType="Resource"` rating form, state-file pruning for moved folders | Build when users ask; each needs real editor fixtures and a round trip |
| **Camera table and speed numbers** | Publish a per-camera matrix, and time and peak memory for 500, 2,000 and 10,000 images. Reviewers lead with minutes per 1,000 images |
| **Review presets over MCP**, shared MCP IPC module | Small audience; after the presets are checked on real photos |
| **Bird and wildlife eye detection** (deferred) | Decided by the head count in [Focus Landing](#new-focus-landing), which the check now reports. If the AF point is rarely off the head, close this. If it is common, try a caution first |

**Not planned:** RAW editing, retouching, galleries, cloud delivery, a model marketplace, new
segmentation models without a measured gain, and a Windows or Linux port. Ingest backups,
renaming and metadata templates remain a later item.

## Open tasks

Engineering work that is not finished. The feature work above is not repeated here.
The original documents are in git history at
[`e32a93fa`](https://github.com/rsyncOSX/RawCull/tree/e32a93faee7f9e4f3f7de52ef0068e905b85c862/Docs).

**Suggested order**

1. Try the [build 495 fixes](#fixes-in-build-495) in the running app.
2. SAM 3 pack: confirm the prompt length, then export and qualify a SAM 3-only pack. Since build 487 it needs a new app build, because the app checks the file hashes.
3. Lint baseline (step 1), then CI (steps 2–3) and the Vision regression test (step 4).
4. The full RC-04 fix, then RC-06 after measuring.
5. Review follow-ups, lint pay-down, coverage and the remaining MCP TestFlight gates as time allows.

Open findings from the documentation reviews are in the
[review record]({{< relref "/docs/update.md" >}}#open-source-findings).

### Bugs from the 3.4.9 review

Reviewed against commit `0513a30e`. RC-03 and RC-07 were [fixed in build 487](#finished-tasks), RC-05 and RC-01 [in build 495](#fixes-in-build-495). The two below are still open; RC-04 has its small fix. None of them modifies original photographs. RC-06 is narrower than it was: 3.5.3 removed the burst map's catalog-wide dictionary, but `bestFrameFiles` still builds one.

| Order | ID | Severity | Problem | Fix |
|---|---|---|---|---|
| 1 | RC-04 | Low since build 495 | A late focus result can no longer replace a newer group. Still open: it replaces whole image states, and `.onChange(of: effectiveFocusConfig)` starts an unstructured `Task {}`. | Return focus results keyed by file and merge only focus fields. |
| 2 | RC-06 | Low | `BurstCullingWorkspaceView.bestFrameFiles` builds a catalog-wide dictionary on every evaluation, and `files`, `selectedFile` and `closeUpFiles` each evaluate it again. | Measure first. Then filter the catalog once by `Set(rankedIDs)` and order by rank, or reuse an existing ID lookup. Count builds while navigating a small burst in a large catalog. |

**To check after build 487.** Unloading an idle Qwen model has no automated test. Not yet tried in the running app: downloading each AI model in a TestFlight build, where
the new file check runs for real, and cancelling a long similarity indexing run.

**Gap left by RC-02.** After **Delete Saved Files**, a burst snapshot that still exists can restore its copy of the review marks.

**Not covered by that review** (it was a partial pass): actor reentrancy in `ScanAndCreateThumbnails`, `SharedMemoryCache` and `DiskCacheManager`, the 16 `Task.detached` uses, MCP job lifecycle and grant scope, and the large SwiftUI views. Also unverified: frame-time measurements, a VoiceOver walkthrough, and entitlement and network audits of a packaged release.

**Refactoring candidates from the same review:** split decision persistence out of `BurstWorkflowController` first; then index supersession, waiters and completion out of `SimilarityScoringModel`. See [Code Complexity]({{< relref "code-complexity.md" >}}).

### SAM 3 pack and Core AI runtime

From the 3.5.2 model review (December 2, 2026). Nothing has been built. CLIP and Qwen packs need **no** rebuild; only SAM 3 does.

**The problem.** PhotoAIKit's `Tools/export_sam3.py` exports with `processor.tokenizer(["dummy"])`, so the model has 3 prompt slots (`<sot> word <eot>`). Every prompt of two or more words is cut: `bird head` loses its end token, `bird of prey` loses `prey`, `white-tailed eagle` becomes `white -`. Qwen proposes 1–3-word SAM 3 queries in combined review, so this affects real use. Outline scoring does not: it asks only for `bird` and `animal`. Apple fixed the same bug in coreai-models PR #385.

Tasks, in order:

1. **Confirm the prompt length.** Log the `input_ids` shape the engine reports when the shipped SAM 3 model loads. The 3-slot length is inferred from the exporter code only.
2. **Optional interim workaround.** Ask Qwen for a single-word `query` per concept until the new pack ships (`great egret` → `egret`).
3. **Change the export** in PhotoAIKit `Tools/export_sam3.py`:
   - pad the example prompt: `padding="max_length", max_length=32`;
   - wrap the model so it computes `attention_mask` from `input_ids` (mark end tokens, cumulative sum, keep every slot up to and including the first end token) and pass it to `transformers.Sam3Model`;
   - keep inputs (`pixel_values`, `input_ids`) and outputs (`pred_masks`, `pred_boxes`, `pred_logits`, `presence_logits`, `semantic_seg`) unchanged;
   - run `Tools/select_sam3_asset.py` to refresh the bundle fingerprint.
   Do **not** copy Apple's separate `attention_mask` input: the coreai-models 1.0.0 engine never fills it, so current app builds would fail.
4. **Qualify the pack:**
   - `input_ids` is `[1, 32]`, input and output names unchanged;
   - one-word prompts (`bird`, `head`, `subject`) are at least as good as today;
   - multi-word prompts (`bird head`, `great egret`, `bird of prey`, `white-tailed eagle`) improve on the same images;
   - `make combinedinputstest` and `make combinedselectiontest` (in RawCull-test since build 481) pass with the candidate installed;
   - outline scoring keeps its order: `make soft-frames SOFT_ARGS=--outline` gives the same result or better on the measured cards;
   - record archive SHA-256, source revision, exporter commit and notices as described on the [AI models page]({{< relref "/docs/ai/rawcullai.md" >}}).
5. **Ship** a new version of the `rawcull-sam3` asset pack together with an app build that has its file hashes (`RawCullAIModelFileHashes.swift`). Build 487 removes a downloaded pack whose files differ.

Open questions:

- **Delivery:** build 487 cannot install a pack with other files than it was built for. Before a new pack replaces the old one, decide how people on build 487 get the model: a pack under a new name, or an app update first. Confirm in App Store Connect which pack version an existing build receives, and whether a pack needs App Review.
- **Export:** the in-model cumulative-sum mask must survive Apple's converter and run on the Neural Engine. Only a real export will tell.
- **Next app build:** update `expectedArchiveSHA256`, the hashes in `RawCullAIModelFileHashes.swift` and the provenance links in `RawCullAIModelDownloadCatalog.swift` (the conversion link still points at coreai-models `bffc38fe`), or `ReleaseMetadataTests` fail.
- **Cached masks:** confirm on a test machine that masks saved with the old model are discarded after the fingerprint changes.
- **Exporter packages:** the AI models recipe pins `coreai-core 1.0.0b2` / `coreai-torch 0.4.1`; coreai-models `main` uses `1.0.0b3` / `0.4.3` / `coreai-opt 0.4.0`. Recheck exporter options before any re-export.

**Later, when Apple tags the next coreai-models release** (`main` is 137 commits past the pinned `1.0.0`):

1. Raise the pin in PhotoAIKit (it pins `exact: "1.0.0"`), then in RawCull.
2. Check Qwen engine selection after PR #388 (vision-language bundles now reject engine variants they cannot run). Confirm the stop-token change (PR #530) and the JSON grammar fixes (PRs #359, #368, #532).
3. Consider moving SAM 3 to Apple's exporter with a separate `attention_mask` input. This needs a matching app build.

Possible new model families (each a new model with its own export and qualification, not a drop-in update): SAM 3.1, Qwen3.5/3.6 vision-language, MobileCLIP2 or SigLIP2 as a CLIP replacement.

### Build, CI and code quality

The 2026-11-21 review scored RawCull about 6.9 / 10, held down by build/CI (4.0), process and history (4.5) and missing coverage. These steps should bring it to about 8. Checked at build 487: there is still no CI workflow, `lint` target, lint baseline, changelog or Vision regression test.

| Step | Task | Size | Done when |
|---|---|---|---|
| 1 | **Lint and format baseline.** Add `lint` (`swiftlint lint --strict --baseline .swiftlint-baseline.json`), `lint-baseline`, `format-check` (`swiftformat --lint .`) and `format` to the Makefile. Commit a baseline of today's violations (304 errors, 2,584 warnings on 2026-11-21). Run `swiftformat .` once on its own commit when no other branch is open (157 files) and add it to `.git-blame-ignore-revs`. Optional: an Xcode build phase that lints changed files. | S | `make lint` and `make format-check` pass on a clean tree and fail on a new violation. |
| 2 | **CI for RawCull.** Self-hosted runner on your Mac (label `xcode-27`, separate macOS user, own repositories only, no fork PRs). `ci.yml` on every PR and push to `main`: `lint`, `verify-ai-import-boundary`, `verify-model-provenance`, `test-scripts`, `test-mcp`, `test-smoke`. `nightly.yml`: `test-full` (Thread Sanitizer), the `RawCull` test plan in parallel 3× in a row, `test-performance` with results stored as an artifact. Require `ci.yml` on `main`. Find out whether the test host runs with `CODE_SIGNING_ALLOWED=NO` (the app uses a team-prefixed app group). Keep release, sharpness, combined-review and MCP-release targets manual. | M | A PR with a deliberate lint error fails, the same PR without it passes, and one nightly run is green. |
| 3 | **CI for the five packages** (PhotoAIKit, PhotoAnalysisKit, PhotoEvidenceKit, RawCullCore, RawParserKit): `swift build` and `swift test`; PhotoAnalysisKit also with `--sanitize=thread`. A package release needs a green run on its tag. | S | Each package shows a green run on `main`. |
| 4 | **Vision regression test.** Add `VisionConcurrencyRegressionTests` to `RawCullTests`: `activeProcessorCount × 3` concurrent feature prints through the shared `VisionFeaturePrintBackend` from `RawCullAIModelRuntime` plus the same number of `SharpnessScoringModel` scorings, with `.timeLimit(.minutes(1))`. If it fails on a loaded runner, capture a `sample` before raising the limit. | S | Passes 3 runs in a row in the nightly job. |
| 7 | **Pay down the baseline**, one PR each: `identifier_name` (281 errors, 209 in tests; rename or add a looser nested `.swiftlint.yml` for `RawCullTests/`, pick one way); `force_unwrapping` in app code first (`CombinedReviewResponse.swift` 6, `ReviewImageSource.swift` 4); `SimilarityScoringModel.swift` is about 810 lines; keep indexing and ranking together. Run `make lint-baseline` after each PR so the baseline only shrinks, and track the error count. | M | 0 errors in `RawCull/`, no app type body over 600 lines. |
| 8 | **Commit and release hygiene**: imperative commit titles that name the area, and no more "update"; a `commit-msg` hook in `Scripts/hooks/` installed by `make install-hooks`; squash-merge feature branches, one commit per plan step; a `CHANGELOG.md` section per tagged version; write these rules down for contributors. | XS | No "update" commits on `main` since the change; every shipped build has a tag and a changelog entry. |
| 9 | **Coverage.** Enable code coverage in `RawCull.xctestplan` for the `RawCull` target (keep `test-smoke` without it), collect it nightly. Add `Scripts/CoverageReport.py` (`xcrun xccov view --report --json`, line coverage per `Intelligence/`, `Main/`, `Model/`, `Actors/`, `Views/`) with a `Test*.py`. Measure a week, then set minimums 2 points below for `Intelligence/`, `Main/` and `Model/`. Packages: `swift test --enable-code-coverage`, print the total, no minimum yet. | S | The nightly job publishes per-folder coverage and enforces the three minimums. |

Order: step 1 before step 2, because CI needs a lint command that passes. Step 4 before CI turns on parallel tests. Steps 8 and 9 can be done any time.

Optional, not started: a shared MCP IPC module (`RawCullMCPShared` in `Tools/RawCullMCP/Package.swift`).

Out of scope: notarization and App Store upload in CI (they need signing secrets), an architecture overview and a dependency audit.

### Review feature follow-ups

Open items from the code review after Review replaced the older AI screens in 3.4.9. `periphery` also still reports the phantom `Kind` type parameter in `ReviewID`, which is kept on purpose.

- **Masks from saved runs.** The subject outline (S key) and mask badges come only from the run on screen (`displayedResults`; 3.5.3 indexes it but reads nothing else). A new run, or a relaunch before Review is opened, hides masks of photos reviewed earlier. Look masks up in saved runs.
- **Rating-key test.** The Review rating keys (X, P/0, 1–5, T) have no test; the key handler is private to `CombinedReviewView`.
- **Silent rating key on a changed file.** A rating key does nothing, with no message, when the photo changed on disk after the review. Check `isUnchanged` in `unavailableReason`.
- **Leftover names and store.** Rename `isDeepAIReviewBlockedByOtherWork` (it gates MCP), `CatalogController+AIAnalysis.swift`, and move `ObjectInstanceDeduplicator` out of `Intelligence/ObjectAnalysis/`. The `SAM3Masks` store is still created and shown in AI settings, but nothing writes to it: remove the store and its settings row.

### Vision gate

Every Vision request now goes through `VisionRequestGate.shared` (PhotoAnalysisKit 1.4.0, PhotoAIKit 3.1.0). Still open:

- **End-to-end burst analysis through the installed app** (`Scripts/PrepareBursts.py` over MCP). Needs a build of the current branch installed as the app; it replaces the app's shared analysis result.
- Optional: time similarity indexing on a 500-image catalog. The 275-photo check showed 1.0 s alone and 1.8 s next to sharpness scoring.
- Known risk of the same kind: `FocusMaskEngine.runCancellableWorker` runs Core Image rendering synchronously on the cooperative pool. Watch it if it ever needs a pool thread to complete.

### MCP

The MCP release verdict (TestFlight 3.4.6 build 452, helper 0.7.0) is "ready for release", and photo assessments for explicit photos and `burstId` are in the app. The signed TestFlight gates for assessment steps 3–5 are still open. Use a disposable macOS profile and copied RAWs for these checks: RawCull stores one saved catalog grant and one current burst result. Record build, helper version, approval choice, backend, job and request IDs, and exact outcomes.

#### Release follow-ups and deferred TestFlight tests

- The **last-window-close** variant of quit-and-resume a pending setup request.
- **Automated** quit-versus-deny coverage for setup requests.
- Test 7: worker-exit recovery after a force-quit was not retested on 452.
- Test 9: the burst-cursor rejection check and the Settings grant-replacement UI are unverified.
- Test 10: the full clear-then-revoke sequence on 452, including the Settings display after each action.
- Test 12: setup expiry after 10 minutes at each screen.
- Test 13: a 513-character `catalogHint` is rejected.
- Test 14: ambiguous (same-name) and unavailable catalog hints.
- The MCP folder picker kept **Open** disabled for a disposable folder. **File → Add Catalog** is a working workaround; fix the picker.
- The helper reports `appBuild: null`. Accepted for release, but not fixed.

#### Step 3 gate: assessments of explicit photos

- **Missing model:** in a profile without Qwen, a valid assessment returns `modelUnavailable`, no findings, and readable source rankings.
- **Fresh Approve and Remember** and **live Revoke during inference** on a disposable profile: the grant disappears, source and assessment become inaccessible, and a fresh assessment returns `permissionRequired`.
- **Diagnostic file-capture suppression:** run with `RAWCULL_AI_CAPTURE_DIR` pointing at a destination the app can verifiably write to, and confirm MCP assessments write nothing there. Give the folder and filenames unique markers and check that neither appears in the structured response, along with no image bytes, paths, raw model output or unrequested findings.
- **Process activity** during a no-polling run was not observed independently.
- **Limits are provisional:** confirm the four-photo cap and the 180-second timeout with retry-heavy inputs.

#### Step 4 gate: target a burst directly

In one fresh chat on a signed TestFlight build, run the "Analyze a new catalog" prompt, then "Compare the recommendation and alternate". Confirm the client carries the source IDs across turns and reports the saved picks, original ranks and burst frame count.

#### Step 5 gate: release workflow

| Check | Expected result |
|---|---|
| Upgrade with an existing grant and result | The candidate's bundled helper reads the previous build's grant, job, coverage and first ranked pair before a new job, also after a full quit. |
| Previous app process after in-place upgrade | A `burstId` request to an old running process returns `incompatibleApp` before admission; baseline reads still work. After relaunch, the retry succeeds. |
| Previous helper against the updated app | Tool discovery, metadata and ranking reads work. The old helper rejects `burstId` with `invalidRequest`; explicit-photo assessment still works. |
| Both backends and both selectors | Fresh Vision and CLIP runs, each with a burst comparison and an explicit-photo assessment. Include multiple burst pages and a confidence tie. |
| Cold launch and one-time approval | **Approve This Job**, quit, start a follow-up: RawCull relaunches, authorization is unchanged, and the result is readable again after another quit. |
| Disable switch | With **Settings → MCP** open before the request, turning off **Enable MCP photo assessments** gives `photoAssessmentsEnabled: false` and `assessmentDisabled`; rankings and grant stay readable; after re-enabling, the old assessment stays unavailable. |
| Cancel, quit and process death | Separate requests: cancel gives `cancelled` with no result; normal quit the same; force-quit gives `interrupted`; the source is still readable and a new request runs after relaunch. |
| Clear and revoke | Clearing an assessment gives `resultCleared` with rankings readable; clearing the burst removes dependent assessments; revoking during inference removes the grant and gives `permissionRequired`. |
| Missing Qwen and diagnostic privacy | As in the step 3 gate. |

#### Prompt library

The MCP prompts were last revised on 18 November 2026. Recheck them against the 3.5.x MCP tools and move the prompt library to the [MCP page]({{< relref "mcp.md" >}}) or a page of its own.

## How RawCull compares

Only five applications are compared: the two editors many photographers already own, the
established manual culler, and two dedicated AI cullers. **No independent usage figures were
found**, so this choice is a judgment, based on which products recur in public roundups and
reviews. Imagen, FilterPixel, FastRawViewer, Excire, digiKam, darktable and the small bird
cullers were removed in this review; the earlier text is in git history.

| Application | Why photographers choose it | What it means for RawCull |
| --- | --- | --- |
| **Lightroom Classic** | Assisted Culling inside the catalog, with subject and eye criteria, face scores and reasons [L] | RawCull must save time or show more than a first pass the customer already owns |
| **Photo Mechanic** | Fast manual review, multi-card ingest, renaming and metadata; no AI culling on its tour page [P] | Speed and dependable handoff can matter more than another AI score |
| **Capture One** | Cull view with Assisted Review (Beta): closed eyes and sharpness per face, also while tethering [C] | Hard to displace for portraits; complement it on difficult bursts |
| **Aftershoot** | Automatic, assisted and manual culling, duplicates, blur and closed-eye checks, **Cull to Target**, and now editing and retouching [A] | Strongest on the automatic first pass; do not follow it into editing |
| **Narrative** | Close-ups of every face with eye and focus assessment, and focus on the key element when there is no face [N] | The model for fewer zoom actions; it contests animals too |

| Capability | RawCull | Lightroom Classic | Photo Mechanic | Capture One | Aftershoot | Narrative |
| --- | --- | --- | --- | --- | --- | --- |
| Closed-eye check | Partial, about half found | Yes | Not documented | Yes, per face | Yes | Yes |
| Subject sharpness | Yes, measured region visible | Yes | Not documented | Yes, per face | Blur check | Yes |
| Automatic first pass | No; AI assessment of two frames per burst | Yes | No | Flags problems | Yes, with a target count | Ranking and assessments |
| Camera AF point beside measured sharpness | **Yes** (Sony, Nikon) | Not found; plug-ins exist | Not found | Not checked | Not checked | Not found |
| Region, mask and reason behind a result | **Yes** | Reasons | Not documented | Marks in the Viewer | Not checked | Face and focus assessments |
| Access for desktop AI clients (MCP) | **Yes** | None found | None found | None found | None found | None found |
| Ingest, renaming, metadata templates | rsync copy only | Not compared | **Yes** | Not compared | Not compared | Not compared |
| Windows version | No | Yes | Yes | Yes | Yes | Yes |

RawCull leads on evidence that can be inspected and on local AI-client access. It trails on an
automatic first pass, closed eyes and ingest. The plan above builds on the lead instead of
chasing the automatic first pass. The macOS 27 and Apple silicon requirement limits who can
use it at all; say so clearly.

These are advertised functions, not measured quality. *Not found* means not mentioned on the
pages read, which is not proof that it is missing.

**Sources.** [L] [Adobe Assisted Culling](https://helpx.adobe.com/lightroom-classic/desktop/organize-photos-in-lightroom-classic/assisted-culling.html), last read 5 November 2026 because Adobe refuses automated reading.
[P] [Photo Mechanic tour](https://home.camerabits.com/tour-photo-mechanic/), 16 December.
[C] [Capture One releases](https://www.captureone.com/en/explore-features/whats-new), 16 December: no culling change in the November or December release; [October release](https://www.captureone.com/en/explore-features/whats-new/16-9) and [cull workflow](https://learn.captureone.com/page/17/) as read earlier.
[A] [Aftershoot changelog](https://aftershoot.com/changelog/), 16 December: newest entry 2.25.0 of 29 October, retouching only; [culling guide](https://support.aftershoot.com/en/articles/5223473-get-started-with-aftershoot-culling), 12 December.
[N] [Narrative features](https://narrative.so/blog/narrative-review), 16 December; [Narrative Select](https://narrative.so/select), 12 December.

### What reviewers say matters most

Public reviews were read on 12 December 2026. Most have affiliate links, and Excire sells a
competing product, so treat them as signals. Each number comes from one reviewer's shoot.

| What reviewers weigh | What they report | RawCull today |
| --- | --- | --- |
| **Agreement with their own picks** | On one portrait shoot, Narrative 79 % and Lightroom 65 % [V1] | Not better than chance among good frames. Do not claim pick quality |
| **Time to a finished cull** | 15 minutes by hand against 3–5 with AI for 589 images [V1] | Fast browsing, but no published timing |
| **Closed eyes and expressions** | Expected for portraits and weddings [V4][V5]; Lightroom called inconsistent [V2] | Partial; no expression check |
| **Control** | Lightroom criticised for no control over the number kept [V1] | **Strength**: nothing is rated automatically |
| **Bursts and duplicates** | Lightroom criticised for lacking burst grouping [V3] | **Strength**: says when a burst is a close call |
| **Local analysis and privacy** | A central criterion [V3][V4] | **Strength** |
| **Wildlife** | Lightroom found no bird eyes and rejected sharp bird frames [V2] | AF point, outline and burst ranking; no bird-eye detection |
| **Ingest, rename, backup** | Missed in Narrative by wedding photographers [V5] | Gap, lower priority |

[V1] [The M Frames](https://themframes.com/features/the-best-photo-culling-software/),
[V2] [Excire](https://excire.com/en/lightroom-classic-ai-culling-vs-excire-search-plugin/),
[V3] [PhotoWorkout](https://www.photoworkout.com/best-ai-culling-software/),
[V4] [The Photo Testers](https://www.thephototesters.com/best-photo-culling-software),
[V5] [Adventure Wedding Academy](https://adventureweddingacademy.com/culling-software-for-photographers/).

## Completed

Everything finished, in one place. Changes per release are in the
[documentation index]({{< relref "_index.md" >}}#what-is-new-in-354).

### Finished tasks

| Done in | What |
| --- | --- |
| After build 495 | Burst shortcuts, [listed below](#burst-shortcuts-after-build-495) |
| Build 495 | Copy and preview fixes, [listed below](#fixes-in-build-495) |
| Build 492 | The soft-frame check judges the animal's head on a fixed scale and marks frames with **No subject** ([549a07e2](https://github.com/rsyncOSX/RawCull/commit/549a07e248d9d2cae9ee3bba8f62a5e77e47944d)) |
| Build 492 | `Z` in the zoom view shows the embedded JPG at actual pixels on the AF point ([74e4349f](https://github.com/rsyncOSX/RawCull/commit/74e4349fd22d167db8676b31b09d738d0e65e257)) |
| Build 491 | The soft-frame check ranks the bursts it has checked, and the **Subject Outline** setting is removed ([fe0e264a](https://github.com/rsyncOSX/RawCull/commit/fe0e264a42f540982a2acf15dadcf86fcf28077b)); MCP publishes the same ranking ([074359db](https://github.com/rsyncOSX/RawCull/commit/074359db7dd3c30e26c347389a19f332a860d15e)) |
| Build 491 | One **Burst checks** panel ([a895e57b](https://github.com/rsyncOSX/RawCull/commit/a895e57b4ede1d94707bb62f3f647381ecf8b6b2)), AI comments saved per catalog ([bd03c7ea](https://github.com/rsyncOSX/RawCull/commit/bd03c7eab6796d86287c72204c5127fdf6700ba3)) and in-app Help ([ec0a43fa](https://github.com/rsyncOSX/RawCull/commit/ec0a43fae7726b95163c34b54e4701df20bb48b2)) |
| Build 491 | The thumbnail strip no longer stays blank after a long burst ([4c53bb2d](https://github.com/rsyncOSX/RawCull/commit/4c53bb2da38a081913563399084bf71480565d02)) |
| Build 490 | Soft-frame marks in **View AI Assessment** ([3a5bcc87](https://github.com/rsyncOSX/RawCull/commit/3a5bcc8718e8e8aa1553893087b5e5bbd0ef256a)) |
| Build 489 | Soft frames are checked before Qwen in the app ([093f30ea](https://github.com/rsyncOSX/RawCull/commit/093f30ea17354fa4e1bdfc0e270e2aaa6a0e3ae5)) and for MCP ([faed409c](https://github.com/rsyncOSX/RawCull/commit/faed409cef66ced5bd7a73daf260b1a1acb08f00)) |
| Build 488 | The next-step bar ([805cf178](https://github.com/rsyncOSX/RawCull/commit/805cf1785ac02d05aaedf278d2ace21421481af7)), cancelling burst preparation ([04035f34](https://github.com/rsyncOSX/RawCull/commit/04035f342f324eeb9b88d660762ce4122f933a00)), reuse of compared photos ([286352fd](https://github.com/rsyncOSX/RawCull/commit/286352fda0ed33f3054a98ed962b5c929f1d25d0)) and **Copy Keepers** ([33873ce1](https://github.com/rsyncOSX/RawCull/commit/33873ce1ba4b59b618cee5dec8e50a74c2d24655)) |
| Build 487 | Fixes from the 17 December code review, [listed below](#fixes-in-build-487) |
| Build 487 | **RC-03**: reloading one comparison image no longer discards the load of the others ([72b0126a](https://github.com/rsyncOSX/RawCull/commit/72b0126a2b76a394a8808a60875601852ad993df)) |
| Build 487 | **RC-07**: the similarity sort no longer orders the anchor before itself ([7099ba1a](https://github.com/rsyncOSX/RawCull/commit/7099ba1a5bc2b50fdc8a1b87125555221fbf911e)) |
| Build 486 | **Check for Soft Frames** on the burst screen ([b18c154b](https://github.com/rsyncOSX/RawCull/commit/b18c154b)) and for many bursts in **Burst Groups** ([d449e8ae](https://github.com/rsyncOSX/RawCull/commit/d449e8ae)) |
| Build 486 | The AI assessment card says what a run completed instead of offering **Dismiss** ([9e4a5adb](https://github.com/rsyncOSX/RawCull/commit/9e4a5adbdfaf1a9a7e7e18084849345e5b93230a)) |
| Build 485 | A grid **Re-score** ranks analysed bursts again, and **Possibly soft** compares current scores ([fbe48962](https://github.com/rsyncOSX/RawCull/commit/fbe48962ab71d7bfb819eabf06f39548b9686e6b)) |
| Build 484 | Optional sharpness inside the subject's outline, with **Possibly soft** and a fallback notice ([15e66f4b](https://github.com/rsyncOSX/RawCull/commit/15e66f4b92109330d008797a24d6fb7a81c0d1ba)) |
| Build 483 | **RC-02**: reviewed and deferred marks are saved with the ratings and survive long catalog paths, **Delete Cache** and reindexing ([5fe2e055](https://github.com/rsyncOSX/RawCull/commit/5fe2e055175885cb57bd5b0ca54bdf229540ce48)) |
| Build 483 | Sharpness at 1,024 px or more ([c7944f78](https://github.com/rsyncOSX/RawCull/commit/c7944f78082c06371aaac473b077f29dca82d680)), one-click actions that no longer reject ([f035eb92](https://github.com/rsyncOSX/RawCull/commit/f035eb92d2000e66927657d273bd94d941eda7a0)), and labels that say *sharpest* instead of *best* ([ea6a14db](https://github.com/rsyncOSX/RawCull/commit/ea6a14dbc8503a2a4872335c68d6d29846cde760)) |
| Build 482 | People Ranking for groups |
| Build 481 | Eye state per face; burst grouping and the search forwarding layer moved out of `SimilarityScoringModel`; a superseded thumbnail preload stops and waits |
| Build 481 | Full Thread Sanitizer run, 830 tests |
| 3.5.2 | XMP exchange; explained burst evidence steps 1 and 2: `BurstFrameEvidence` shows measurements with region and state, `BurstEvidenceComparability` withholds values that do not compare, and `BurstRecommendationExplanation` writes the [Why]({{< relref "/docs/closeups.md#read-the-burst-evidence-on-each-card" >}}) |
| 3.5.2 | `periphery scan` run and unused code removed ([a970a053](https://github.com/rsyncOSX/RawCull/commit/a970a05383f0fa4480bd1952c783539a601b4862)) |
| 3.5.2, 3.5.3 | Releases tagged |
| 3.4.9 | Review replaced Deep AI Review, Qwen Vision and Objects as the only in-app AI review |
| Review plan of 21 November | Vision phases 2–3 (steps 5–6), the release tag check, `make release-check` and `make analyze`; every Vision request goes through one gate |
| Contributor rule for `try?` | Enforced by `try_optional_empty_data_fallback` in `.swiftlint.yml` |
| 15–16 December | Burst-pick agreement and soft-frame ranking measured (below) |

### Burst shortcuts after build 495

In [280a79b9](https://github.com/rsyncOSX/RawCull/commit/280a79b9f2bbc73ee49540b875e9d056c86ae6bf), without a new build number yet. Tested with unit tests; not yet tried in the running app.

| Key | What changed |
| --- | --- |
| **L** | New: saves the open burst for later in the burst screen, as the **Save for Later** button does |
| **2** | Rates two stars everywhere. In the burst list it no longer rates the top two frames |
| **K** | New key for **Keep Top Two** in the burst list |
| **B** | Rates the top frame in the burst screen too, and is in the shortcut guide with **L** |

### Fixes in build 495

Tested with unit tests, including real rsync runs; not yet tried in the running app.

| Area | What changed |
| --- | --- |
| Copying, missing files | macOS `rsync` copied nothing listed after a file that was missing from the source. Missing files are now left out of the copy list and named, and the run counts as failed ([fd641af5](https://github.com/rsyncOSX/RawCull/commit/fd641af5fe28fdf3b2c2b091900b33f654b1ad10)) |
| Copying, output | **RC-05**: the details view dropped the last 11 lines, which hid the errors of a short failed run. It now drops only the statistics summary and shows errors in their own section ([fd641af5](https://github.com/rsyncOSX/RawCull/commit/fd641af5fe28fdf3b2c2b091900b33f654b1ad10)) |
| Thumbnails | **RC-01**: a request for the preview size is no longer answered from the 200 px grid cache ([0e146fc9](https://github.com/rsyncOSX/RawCull/commit/0e146fc9d28239828a2f401bcb6d5c53fc10eea5)) |
| Comparison | **RC-04**, small fix: a focus run still in progress cannot replace the images of a newer group ([0e146fc9](https://github.com/rsyncOSX/RawCull/commit/0e146fc9d28239828a2f401bcb6d5c53fc10eea5)) |

### Fixes in build 487

A code review of the core was checked against the source on 17 December 2026, and the confirmed
findings were fixed.

| Area | What changed |
| --- | --- |
| Saved ratings | When the saved culling data is damaged, RawCull offers **Restore Backup** if a backup exists. Resetting keeps a copy of the backup ([2a9ab979](https://github.com/rsyncOSX/RawCull/commit/2a9ab979cf20ce4138cebbbc094853a0c6a7fc65)). Unreadable settings are set aside before new ones are written ([7099ba1a](https://github.com/rsyncOSX/RawCull/commit/7099ba1a5bc2b50fdc8a1b87125555221fbf911e)) |
| Copying | If ratings cannot be written to XMP sidecars, nothing is copied until the photographer chooses **Copy Anyway** ([2a9ab979](https://github.com/rsyncOSX/RawCull/commit/2a9ab979cf20ce4138cebbbc094853a0c6a7fc65)). File names with spaces are shown correctly, and folder access is kept until rsync has ended ([7099ba1a](https://github.com/rsyncOSX/RawCull/commit/7099ba1a5bc2b50fdc8a1b87125555221fbf911e)) |
| Bursts | A winner chosen by hand takes first place in **Keep Top Two** ([2a9ab979](https://github.com/rsyncOSX/RawCull/commit/2a9ab979cf20ce4138cebbbc094853a0c6a7fc65)). Rating a frame no longer clears an applied decision, a chosen winner or a deferral ([72b0126a](https://github.com/rsyncOSX/RawCull/commit/72b0126a2b76a394a8808a60875601852ad993df)) |
| Indexing | Similarity results are saved 64 photos at a time, so a cancel loses at most one batch ([82e45033](https://github.com/rsyncOSX/RawCull/commit/82e45033c48cbb8a393f0042263f5f6e08ee2e3c)) |
| Thumbnails and export | Extended-range images get a grid thumbnail, and an early cancel of a JPG export or cache warm-up counts ([72b0126a](https://github.com/rsyncOSX/RawCull/commit/72b0126a2b76a394a8808a60875601852ad993df)) |
| Disk caches | Entries unused for 30 days are removed, once per launch ([82e45033](https://github.com/rsyncOSX/RawCull/commit/82e45033c48cbb8a393f0042263f5f6e08ee2e3c)) |
| AI models | Downloaded files are checked against known hashes and removed if they differ, and a model that failed to load can be tried again ([82e45033](https://github.com/rsyncOSX/RawCull/commit/82e45033c48cbb8a393f0042263f5f6e08ee2e3c)). A damaged licence acceptance file leads to a new question ([2a9ab979](https://github.com/rsyncOSX/RawCull/commit/2a9ab979cf20ce4138cebbbc094853a0c6a7fc65)) |
| Qwen | The model is unloaded after 10 minutes idle, or 30 seconds when memory is short, and requests are served in order ([7099ba1a](https://github.com/rsyncOSX/RawCull/commit/7099ba1a5bc2b50fdc8a1b87125555221fbf911e)) |
| Review | Comparison text is checked by whole words, so *gazelle* is accepted ([72b0126a](https://github.com/rsyncOSX/RawCull/commit/72b0126a2b76a394a8808a60875601852ad993df)). The active run's inputs are protected from cache removal ([7099ba1a](https://github.com/rsyncOSX/RawCull/commit/7099ba1a5bc2b50fdc8a1b87125555221fbf911e)) |
| Eye state | A single visible eye is labelled by its side of the face ([7099ba1a](https://github.com/rsyncOSX/RawCull/commit/7099ba1a5bc2b50fdc8a1b87125555221fbf911e)) |
| MCP | A damaged or newer follow-up record no longer blocks new requests ([82e45033](https://github.com/rsyncOSX/RawCull/commit/82e45033c48cbb8a393f0042263f5f6e08ee2e3c)). File sizes are checked before reading ([7099ba1a](https://github.com/rsyncOSX/RawCull/commit/7099ba1a5bc2b50fdc8a1b87125555221fbf911e)) |

### What RawCull provides

| Area | Capability | Boundary that matters |
| --- | --- | --- |
| RAW browsing | Dedicated ARW, NEF and DNG paths, embedded previews, cached thumbnails, viewport-sized and full-resolution developed-RAW display | Generic formats use macOS decoding; extension recognition is not a tested camera-support guarantee |
| Broader format admission | Canon CR2/CR3/CRW, Fujifilm RAF, Olympus ORF, Panasonic RW2, Pentax PEF and other registered RAW extensions | Camera, compression and OS support still need qualification; generic admission adds no vendor AF parsing |
| Focus inspection | Sony and Nikon AF points rotated into the upright frame, focus masks, full-frame, salient-subject and AF-region sharpness. Ranking uses the gain-invariant focus ratio, compared within each burst, or in a burst checked for soft frames the detail inside the subject's outline (SAM 3) | A recorded AF location is not proof that the intended subject is sharp; scores depend on the analyzed render and do not compare across bursts |
| Burst review | Similarity grouping, ranked candidates with confidence and cautions, comparison, review/defer state, a bar that names the measured, ranked and AI best frames when they differ. **Previous/Next Burst** visit only open bursts, **Mark Reviewed** moves on, and the **Burst Map** shows every burst's state and AI assessment | Grouping and ranking assist the photographer; they do not establish a universally best photograph. Reviewed and deferred marks are saved with the ratings since build 483. High confidence is shown as **Clearly sharpest**, because it does not mean best photograph |
| Close Up | Manual crop comparison across frames with pinned references, saved regions, linked pan/zoom, JPG or developed-RAW source and **Use AF point**. In a burst, each card shows the burst evidence (sharpness, burst rank, ranking score, AF point, score source) and the recommended frame explains itself; values that do not compare are withheld with a reason | Linked pan/zoom copies inspection state; it does not track the same subject across frames. Sharpness is measured around the AF point or on the main subject, never on the card's manual region |
| Faces and animals | Automatic strip with human face crops and a local preview detail value, plus animal head and eye crops from Vision landmarks. Since build 481 each face shows **Eyes open / closed / unclear**, from eye-contour aperture and, when installed, a one-word Qwen check of the eye line. **People Ranking** reorders a burst by face evidence and moves frames where any face has closed eyes last. Since build 482 it also ranks groups: faces are matched frame to frame by overlap and each frame scores by its least detailed face | Eye state is conservative: with Qwen, on 75 labelled faces, it found 10 of 19 closed faces and called no open face closed (contours alone: 9 found, 1 open face called closed). It affects People Ranking only, not the burst ranking, the burst AI assessment, Review, MCP or XMP. Group matching uses an experimental overlap tolerance, not yet measured on labelled group bursts, and a face seen in only some frames (a passer-by, a missed profile) stops the ranking. Apple documents cat and dog support; birds and other wildlife are unvalidated |
| Similarity and search | Optional DataComp CLIP similarity and natural-language search; Vision similarity fallback | Text search requires CLIP; the Vision fallback is not semantic search |
| Review (single AI entry point) | **Focus check** (SAM 3 masks, subject focus measurement, CLIP; no Qwen), **Describe** (one Qwen assessment) and **Full** (all stages, per-object crops, written report) for 1–8 selected or tagged images. Focus point, focus mask and magnifier on the Review photo. Results offer Tag and Rate for eligible catalog files, plus Mark Reviewed for an unambiguous burst | Bounded shortlist review, not whole-catalog culling. Qwen output is advisory. Describe and Full need 16 GB of unified memory, 32 GB recommended |
| Burst AI assessment | Local Qwen assessment of the recommended and alternate frame of every open burst or only of the close calls (**AI comments** in **Burst checks**), with progress and cancel. A cancelled or interrupted run offers **Continue** and keeps its results. AI top, Sharpest and Ranked first marks appear in both filmstrips; **Previous/Next Assessment** skip closed bursts | Up to two distinct ranked frames per eligible burst. Comments are saved per catalog, and a new run replaces them. Disagreement is shown, never merged or rated automatically |
| MCP server | Bundled local helper: catalog queries while RawCull is closed, approved catalog setup, burst analysis, ranked recommendations and optional Qwen photo assessments from a desktop AI client | Authorization can be one-time or remembered. The AI client may send returned results to its own model provider. Review presets are not exposed |
| Decisions and handoff | Batch tag/reject/rating, saved decisions, JPEG export and rsync copying of keepers (`P` or 2 stars or more) or minimum-rated RAW files with live progress | Embedded-JPEG export is ARW/NEF/DNG-specific |
| XMP exchange | **Export Ratings to XMP…** (⇧⌘E) and **Import Ratings from XMP…** (⇧⌘I) with a per-file preview, conflict choice and result list; an import check when a catalog opens; sidecars copied with the RAW files and changed ratings written before copying. Built on [XMPSidecarKit]({{< relref "/docs/packages/xmpsidecarkit.md" >}}) 1.0.0 | Star ratings and reject only: no pick flags, colour labels, keywords or AI findings. Round trip qualified with DxO PhotoLab 9; Lightroom Classic checked through a real Adobe Bridge sidecar (same Adobe XMP Core 7.0). Capture One still uses a reconstructed fixture |
| Exposure inspection | Temporary EV/tone inspection, histogram and clipping overlays in zoom | Display-referred; not a sensor-domain RAW histogram, persistent edit or export adjustment |
| Model management | Optional download, validation, licence presentation and resource controls for CLIP, SAM 3 and Qwen3-VL-2B | Local analysis still costs setup time, storage and memory |

The macOS 27 and Apple silicon baseline is an adoption constraint compared with
most competitors. Communicate it clearly rather than treating every Mac owner as
an eligible user.

Detailed behavior: [RAW Formats and Exposure Inspection]({{< relref "/docs/raw-inspection.md" >}}),
[Close Up]({{< relref "/docs/closeups.md" >}}),
[Burst Groups]({{< relref "/docs/burstgroup.md" >}}),
[RawCull MCP]({{< relref "/docs/mcp.md" >}}) and
[AI Models in RawCull]({{< relref "/docs/ai/aiinrawcull.md" >}}). Source
boundaries:
[model choices](https://github.com/rsyncOSX/RawCull/blob/40a6dbf0221913a52bdd5af257f68cc77a2a9a4c/RawCull/Intelligence/Contracts/RawCullAIModels.swift),
[decision persistence](https://github.com/rsyncOSX/RawCull/blob/40a6dbf0221913a52bdd5af257f68cc77a2a9a4c/RawCull/Model/JSON/WriteSavedFilesJSON.swift),
[Review](https://github.com/rsyncOSX/RawCull/blob/40a6dbf0221913a52bdd5af257f68cc77a2a9a4c/RawCull/Intelligence/CombinedReview/CombinedReviewFeature.swift),
[eye state](https://github.com/rsyncOSX/RawCull/blob/2c0c483bf71b993bab795ca8f0f1bd955261b425/RawCull/Intelligence/EyeState)
and [build settings](https://github.com/rsyncOSX/RawCull/blob/40a6dbf0221913a52bdd5af257f68cc77a2a9a4c/RawCull.xcodeproj/project.pbxproj).

RawCull is distributed on the App Store only and needs Apple silicon and macOS 27. Details:
[RAW Formats and Exposure Inspection]({{< relref "/docs/raw-inspection.md" >}}),
[Close Up]({{< relref "/docs/closeups.md" >}}),
[Burst Groups]({{< relref "/docs/burstgroup.md" >}}),
[RawCull MCP]({{< relref "/docs/mcp.md" >}}) and
[AI Models in RawCull]({{< relref "/docs/ai/aiinrawcull.md" >}}).

### Measured burst-pick agreement

RawCull-test's `make burst-agreement` ([guide](https://github.com/rsyncOSX/RawCull-test/blob/main/Docs/BurstMeasurements.md)) runs RawCull's own scoring, grouping and ranking
with the default settings and compares the picks with frames the photographer had
already chosen in DxO PhotoLab: exported from DxO, or tagged with the keyword *web*.
Only bursts where some frames were chosen and others were not can be compared. One
photographer's archive, 163 folders and 2,123 photos, 15 December 2026,
scored at the 512 px default of that time:

| Choice | Bursts | RawCull's pick was a chosen frame | 95 % range | By chance |
| --- | ---: | ---: | ---: | ---: |
| Exported from DxO | 133 | 36 % | 28–45 % | 38 % |
| Exported, high confidence only | 11 | 36 % | 15–65 % | 31 % |
| Tagged *web* | 29 | 38 % | 23–56 % | 28 % |

At 1,024 px the exported agreement was 33 %, and at 2,048 px 38 %: more resolution
makes the pick stable, not closer to the photographer's taste.

- **What it shows.** Among good frames, sharpness does not predict the favourite. In
  the high-confidence misses that were looked at, the choice followed pose and whether
  the head was visible.
- **What it does not show.** Most rejects seem to have been deleted before the test, so
  it says nothing about how well RawCull finds *soft* frames. `make soft-frames` in
  RawCull-test measures that on a full card with the rejects still there; the
  [guide](https://github.com/rsyncOSX/RawCull-test/blob/main/Docs/BurstMeasurements.md#find-soft-frames) explains how to prepare one.
- **Confidence was too generous.** At 512 px, only 49 % of the high-confidence picks
  were still the pick at 2,048 px. At 1,024 px, now the default, 97 % were. Even then
  18 of 29 led the next frame by less than 5 %. See
  [Detailed Sharpness Scoring]({{< relref "/docs/detailsharpnessscoring.md" >}}#preset-and-quality).

### Measured soft-frame ranking

On 15 and 16 December 2026 the second question was measured too: does the score put *soft*
frames below sharp ones? With the focus ratio it often does not. On 408 unseen photos with
small birds and detailed backgrounds the order was right 45 % of the time, no better than
chance; on one puffin card it was 82 %. Measured inside the subject's outline at full size it
was 98 % on both. The numbers, and why they are still thin, are in
[Detailed Sharpness Scoring]({{< relref "/docs/detailsharpnessscoring.md" >}}#11-optional-outline-score).

For the guided burst cull this means:

- soft frames can be **pointed out** for a glance, which the soft-frame check does with **Possibly soft**;
- they should **not be set aside automatically** yet. A cutoff on the outline score that loses no good frame found
  most soft frames on one card and few on the other. The [head rule]({{< relref "/docs/detailsharpnessscoring.md" >}}#what-was-measured) found 31 of 35 and marked
  no good frame, but on the photos its limit was chosen from;
- the standard score should not be used for it on small subjects. It stays as the quick first ranking;
- time matters: about 4 seconds per photo is about 70 minutes for 1,000 photos on an M3 Pro.

### Shipped: eye state

| In 3.5.4 builds 481 and 482 | Still open |
| --- | --- |
| **Eyes open / closed / unclear** badge under every human face crop in Close Up, with the per-eye measurement in its help | Eye sharpness (in focus versus open) |
| Eye-contour aperture from Vision landmarks, thresholds calibrated on 150 labelled eyes; small eyes and turned heads are unclear, not guessed | Closed-eye recall: 10 of 19 closed faces found with Qwen on the labelled set, 9 with contours alone |
| A one-word Qwen check of the eye-line crop when Qwen is installed (**Settings › AI › Check eyes with Qwen**, on by default); paused while another AI task holds the lease | Use in the burst ranking, the burst AI assessment, Review, MCP and XMP |
| People Ranking moves frames where any face has closed eyes last; since build 482 it also ranks groups (faces matched frame to frame by overlap, each frame scored by its least detailed face) | Group matching measured on labelled group bursts (the evaluation script is ready, the labelled set is not); faces seen in only some frames stop the ranking instead of being set aside |
| Results cached on disk per file, thresholds, landmarks revision and model | Animal and bird eyes (deferred, see [Later](#later)) |

A wink or half blink counts as closed. No rating or reject is set from eye state.
Details: [Close Up]({{< relref "/docs/closeups.md#eye-state-on-human-faces" >}}) and
[People Ranking]({{< relref "/docs/burstgroup.md#people-ranking-in-the-comparison-workspace" >}}).

### Shipped: XMP exchange

| In 3.5.2 | Still deferred |
| --- | --- |
| Export ratings and reject state to XMP sidecars beside the originals, with a preview of every file and value | Writing metadata into RAW files |
| Read existing sidecars when a catalog opens (banner) or on request, with an import preview | Background two-way sync and folder watching |
| Preserve unrelated XMP, including editor adjustments, through minimal text patches | RAW development settings exchange |
| Detect changes since the last exchange and show conflicts; never resolve by newest timestamp | Pick flags and colour labels (see [Later](#later)) |
| Copy RAW plus sidecar together in the rsync handoff, writing changed ratings first | Burst winners, AI findings and caches in XMP |
| Editor procedures recorded in the RawCullXMP test plan; DxO PhotoLab 9 qualified | Editing editor databases directly |

No AI recommendation becomes a rating because export was opened. A failed write
stays retryable and is never reported as handed off. A written sidecar does not
mean an open editor catalog has re-read it; each editor's read step is
documented. Editors differ on reject: DxO PhotoLab 9 shows `-1` as 0 stars. The
package and the app changes are in
[XMPSidecarKit Architecture]({{< relref "/docs/packages/xmpsidecarkit.md" >}}).

## How to test the comparison

Use the same labelled shoots in RawCull and selected competitors: birds and
wildlife, sports, portraits and groups, landscapes and low light. Test supported
camera and compression combinations, embedded versus developed renders,
difficult subjects and intentional creative blur. Let photographers record
acceptable alternatives rather than forcing one winner.

Measure end-to-end time from opening a shoot to accepted editor handoff,
including setup, uploads where applicable, review and corrections. Report
first-use model preparation separately from warm use. Run 500-, 2,000- and
10,000-image catalogs and record hardware, storage, app versions, settings,
failures, peak memory and tail latency.

For selection quality, measure missed keepers, preferred-frame agreement, manual
overrides and time spent inspecting faces or subject crops. For eye state,
compare false-closed and false-open rates per face against Capture One and
Lightroom Classic on the same group shots, with and without Qwen, and report
RawCull's unclear rate beside them. For group People Ranking, label each person's
face across the burst and run `EvaluatePeopleRanking.py --group` in RawCull-test:
it reports keeper agreement and how often the automatic face matching disagrees
with the labels. Audit every Likely Reject in the
labelled sample. For Review, separate valid structured output from visually
correct observations and useful comparisons. For handoff, check ratings and
unrelated metadata after a round trip through each target editor.
