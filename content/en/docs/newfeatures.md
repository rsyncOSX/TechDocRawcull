+++
author = "Thomas Evensen"
title = "RawCull Roadmap"
linkTitle = "Roadmap"
date = "2026-09-01"
lastmod = "2026-12-23"
description = "What is not yet done in RawCull: the next features and every open task."
tags = ["roadmap", "features", "tasks"]
categories = ["technical details"]
weight = 55
aliases = ["/docs/newfeatures/newfeatures/", "/docs/open-tasks/"]

reviewed_commit = "280a79b9f2bbc73ee49540b875e9d056c86ae6bf"
reviewed_version = "3.5.5"
reviewed_build = 495
reviewed_on = "2026-12-23"
review_scope = "Cleaned up to open work only. Finished work, decisions, measurements and the competitor comparison were removed; they are in git history up to efa45b5. The open items were not checked against the source again."
+++

# RawCull Roadmap

Only work that is not yet done. Finished work is in the release notes, and earlier versions of
this page are in git history.

## What to build next

These are recommendations, not release commitments. Effort is relative and includes testing on
real photos.

| Rank | Feature | Effort | Done when |
| --- | --- | --- | --- |
| **1** | [Soft-frame check: judge the labels](#soft-frame-check) | Small | The labels and the new suggestions are judged helpful on another shoot |
| **2** | [Guided burst cull](#guided-burst-cull) | Small | A real shoot takes less total time than without it, and nothing is rejected without the photographer |
| **3** | [Focus Landing](#focus-landing) | Small | On real bursts, the photographer agrees with the *off the subject* label nearly every time it shows |
| **4** | [Subject-locked comparison](#subject-locked-comparison) | Medium | A bird burst is decided faster in a photographer trial than with linked pan and zoom |
| **5** | [Finish eye state](#finish-eye-state) | Small–medium | Closed-eye recall is reported per condition on a larger labelled set, and a closed face cautions the burst recommendation |

A **real Capture One XMP round trip**, a check of the three Review presets on 20 real photos,
and [CI](#build-ci-and-code-quality) are also open. They do not block rank 1.

### Soft-frame check

The [check]({{< relref "/docs/burstgroup.md" >}}#check-a-burst-for-soft-frames) is built. What is
left is to judge it on real photos. The
[TestFlight plan](https://github.com/rsyncOSX/RawCull-test/blob/main/Docs/OutlineTestPlan.md) covers
it; part 3, whether the labels are useful, matters most.

| Open | Why |
| --- | --- |
| Run the check on another tagged shoot | The head limit, 0.042, was chosen on the 112 photos it was measured on |
| Look at animals facing away, with a wing in front of the head, and at portraits of people | The head measurement has not been tested on them |
| Look at more flight bursts at 100 %, also for soft frames that were not marked | Without a clear head the 50 % limit still decides, and wing position and distance change the visible detail |
| Count bursts where one frame was measured over the whole frame | The score grows with the measured area, so such a frame can become the *sharpest*, make good frames look soft and, since the check ranks the burst, be suggested |
| Compare with `make soft-frames SOFT_ARGS=--outline` on the 112 tagged photos | The app's labels should match the [test plan's table](https://github.com/rsyncOSX/RawCull-test/blob/main/Docs/OutlineTestPlan.md#2-known-photos) |
| Time a burst of ten frames on an M4 | About 4 seconds per photo was measured on an M3 Pro; an M4 has not been timed with the head measurement |
| Judge a card that was not used for measuring, including portrait-orientation photos | Portrait orientation has not been tested |
| Try that leaving a burst stops its check, and that the sidebar lock and the completion message work | Changed after the 16 December trials in the app |

If the labels mislead more often than they help, improve the measurement before the next release.

### Guided burst cull

- **A starting view** that remembers the photographer's choice: Close Up open on the AF
  point, and the soft-frame check on or off.
- **A summary at the end** that shows what was rejected and left unrated.
- **Watch two or three photographers** cull a real card before building more of the flow.
- **Later:** a whole-shoot Keep / Review / Likely Reject summary or a target count, only if the
  soft-frame numbers hold on more cards.

### Focus Landing

Built on the `focus-landing` branch: each frame checked for soft frames says where the camera's
focus point landed.

| Open | Why |
| --- | --- |
| Run the check on a tagged shoot and look at the **Off subject** frames at 100 % | The *done when* above depends on it |
| Adjust the 1.5 % margin and the three quarters if the labels are wrong | Both are first guesses, not tested on photos |
| Read the off-the-head count | It decides [bird-eye detection](#later) |
| Try it in the running app | Only the rule and the check have unit tests |
| Merge the `focus-landing` branch and put it in a build | It is in no build yet |

**Later:** a **shoot focus report** with the share of frames on the subject per lens and
shutter speed.

### Subject-locked comparison

With the saved outline, or the AF point where there is none, each Close Up follows the **same
animal at the same scale** through the burst, so that only pose, head turn and sharpness change.
The crop region is visible and can be corrected.

### Finish eye state

| Open | Note |
| --- | --- |
| Raise closed-eye recall on a larger labelled set | 10 of 19 closed faces found today. Report glasses, profiles, small faces, low light and groups |
| Use eye state outside People Ranking | A caution on the burst recommendation, a closed-eye filter, the burst AI assessment, Review, MCP and XMP. `unknown` stays visible |
| Measure group matching on labelled group bursts | The evaluation script is ready, the labelled set is not |
| Handle a face seen in only some frames | It stops the ranking instead of being set aside |
| Eye sharpness | In focus, not only open |

### Explained burst evidence

Two steps remain:

3. Offer a subject region from the existing segmentation that the photographer can confirm or
   correct. A correction invalidates the evidence that depends on it. Part of
   [subject-locked comparison](#subject-locked-comparison).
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
| **Bird and wildlife eye detection** (deferred) | Decided by the head count in [Focus Landing](#focus-landing), which the check now reports. If the AF point is rarely off the head, close this. If it is common, try a caution first |

## Open tasks

Engineering work that is not finished. The feature work above is not repeated here.
The original documents are in git history at
[`e32a93fa`](https://github.com/rsyncOSX/RawCull/tree/e32a93faee7f9e4f3f7de52ef0068e905b85c862/Docs).

**Suggested order**

1. Try the [untested changes](#try-in-the-running-app) in the running app.
2. SAM 3 pack: confirm the prompt length, then export and qualify a SAM 3-only pack. Since build 487 it needs a new app build, because the app checks the file hashes.
3. Lint baseline (step 1), then CI (steps 2–3) and the Vision regression test (step 4).
4. The full RC-04 fix, then RC-06 after measuring.
5. Review follow-ups, lint pay-down, coverage and the remaining MCP TestFlight gates as time allows.

Open findings from the documentation reviews are in the
[review record]({{< relref "/docs/update.md" >}}#open-source-findings).

### Try in the running app

These have unit tests but have not been tried in the app:

- **Copying with missing files:** they are named, the others are copied, and the run counts as failed. The details view shows rsync errors in their own section.
- **Previews and comparison:** no small grid thumbnail where the preview is asked for, and no late focus result replacing a newer group.
- **Burst shortcuts:** **L** saves for later, **B** rates the top frame, **2** rates two stars everywhere, **K** is Keep Top Two in the burst list.
- **Since build 487:** downloading each AI model in a TestFlight build, where the file check runs for real, and cancelling a long similarity indexing run.

### Open bugs

Neither modifies original photographs.

| Order | ID | Severity | Problem | Fix |
|---|---|---|---|---|
| 1 | RC-04 | Low since build 495 | A late focus result can no longer replace a newer group. Still open: it replaces whole image states, and `.onChange(of: effectiveFocusConfig)` starts an unstructured `Task {}`. | Return focus results keyed by file and merge only focus fields. |
| 2 | RC-06 | Low | `BurstCullingWorkspaceView.bestFrameFiles` builds a catalog-wide dictionary on every evaluation, and `files`, `selectedFile` and `closeUpFiles` each evaluate it again. | Measure first. Then filter the catalog once by `Set(rankedIDs)` and order by rank, or reuse an existing ID lookup. Count builds while navigating a small burst in a large catalog. |

**Missing test.** Unloading an idle Qwen model has no automated test.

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

The 2026-11-21 review scored RawCull about 6.9 / 10, held down by build/CI (4.0), process and history (4.5) and missing coverage. These steps should bring it to about 8. Checked at build 487: there is no CI workflow, `lint` target, lint baseline, changelog or Vision regression test.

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

- **End-to-end burst analysis through the installed app** (`Scripts/PrepareBursts.py` over MCP). Needs a build of the current branch installed as the app; it replaces the app's shared analysis result.
- Optional: time similarity indexing on a 500-image catalog. The 275-photo check showed 1.0 s alone and 1.8 s next to sharpness scoring.
- Known risk, of the kind the Vision request gate removed: `FocusMaskEngine.runCancellableWorker` runs Core Image rendering synchronously on the cooperative pool. Watch it if it ever needs a pool thread to complete.

### MCP

The signed TestFlight gates for assessment steps 3–5 are still open. Use a disposable macOS profile and copied RAWs for these checks: RawCull stores one saved catalog grant and one current burst result. Record build, helper version, approval choice, backend, job and request IDs, and exact outcomes.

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

## Test against other applications

Not yet done. Use the same labelled shoots in RawCull and in competitors: birds and wildlife,
sports, portraits and groups, landscapes and low light, across supported cameras and compression.

- **Time:** from opening a shoot to accepted editor handoff, with first-use model preparation
  apart from warm use. Run 500-, 2,000- and 10,000-image catalogs and record hardware, settings,
  failures, peak memory and tail latency.
- **Selection:** missed keepers, preferred-frame agreement, manual overrides and time spent
  inspecting faces or subjects. Audit every Likely Reject in the labelled sample.
- **Eye state:** false-closed and false-open rates per face against Capture One and Lightroom
  Classic, with and without Qwen, and RawCull's unclear rate. For group People Ranking, run
  `EvaluatePeopleRanking.py --group` in RawCull-test.
- **Review and handoff:** check that observations are visually correct, and that ratings and
  unrelated metadata survive a round trip through each editor.
