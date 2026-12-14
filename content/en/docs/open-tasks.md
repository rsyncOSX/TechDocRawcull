---
title: Open Tasks
description: Every task from the former RawCull Docs folder that is not done yet, grouped by area, with what "done" means for each.
weight: 96
lastmod: 2026-12-14
reviewed_commit: "02d117d44d9714f5e1459c3e272daf5f31052637"
reviewed_version: "3.5.4"
reviewed_build: 482
reviewed_on: "2026-12-14"
review_scope: "Delta-verified against 3.5.4 build 482 at 02d117d4 (People Ranking for groups): nothing this page describes changed. Before that: Checked against 3.5.4 build 481 at aae5c498: full Thread Sanitizer run recorded, SimilarityScoringModel split partly done; the rest as reviewed at 2c0c483b."
---

This page replaces the `Docs` folder of the RawCull repository. It keeps only work that has **not** been done. It was written for version 3.5.1 (build 472) and rechecked against 3.5.3 build 478 ([108c4fa5](https://github.com/rsyncOSX/RawCull/commit/108c4fa5d851c39b1f123cb9ed4e4058b860aec3)); the only task finished since is the `periphery` run. Finished plans, test logs and decisions are left out. The full original documents are in git history at commit [`e32a93fa`](https://github.com/rsyncOSX/RawCull/tree/e32a93faee7f9e4f3f7de52ef0068e905b85c862/Docs).

## Sources

| Former document | What it was | Open work left |
|---|---|---|
| [review-actions-plan.md](https://github.com/rsyncOSX/RawCull/blob/e32a93faee7f9e4f3f7de52ef0068e905b85c862/Docs/review-actions-plan.md) | Plan for CI, lint, coverage and commit hygiene (review of 2026-11-21) | Most of it, see [Build, CI and code quality](#build-ci-and-code-quality) |
| [review349.md](https://github.com/rsyncOSX/RawCull/blob/e32a93faee7f9e4f3f7de52ef0068e905b85c862/Docs/review349.md) | 3.4.9 engineering review, findings RC-01 to RC-07 | All seven findings and one product question, see [Bugs from the 3.4.9 review](#bugs-from-the-349-review) |
| [ver352models.md](https://github.com/rsyncOSX/RawCull/blob/e32a93faee7f9e4f3f7de52ef0068e905b85c862/Docs/ver352models.md) | 3.5.2 model review: Core AI updates and SAM 3 prompts | All of it, see [SAM 3 pack and Core AI runtime](#sam-3-pack-and-core-ai-runtime) |
| [ai-features-decision.md](https://github.com/rsyncOSX/RawCull/blob/e32a93faee7f9e4f3f7de52ef0068e905b85c862/Docs/ai-features-decision.md) | Decision to keep Review as the only in-app AI review (shipped in 3.4.9) | Four code-review follow-ups (the `periphery` run was done in 3.5.2), see [Review feature follow-ups](#review-feature-follow-ups) |
| [visionupdate.md](https://github.com/rsyncOSX/RawCull/blob/e32a93faee7f9e4f3f7de52ef0068e905b85c862/Docs/visionupdate.md) | Plan to make Vision calls safe to run concurrently (done) | One end-to-end check, see [Vision gate](#vision-gate) |
| [mcpserver.md](https://github.com/rsyncOSX/RawCull/blob/e32a93faee7f9e4f3f7de52ef0068e905b85c862/Docs/mcpserver.md) | MCP setup, tool reference and TestFlight evidence | Deferred tests and the signed gates, see [MCP](#mcp) |
| [aiandmcp.md](https://github.com/rsyncOSX/RawCull/blob/e32a93faee7f9e4f3f7de52ef0068e905b85c862/Docs/aiandmcp.md) | Design and release gates for MCP photo assessments | Gates 3–5 (tracked under [MCP](#mcp)) |
| [prompts.md](https://github.com/rsyncOSX/RawCull/blob/e32a93faee7f9e4f3f7de52ef0068e905b85c862/Docs/prompts.md) | MCP prompt library | Recheck against the 3.5.x tools |
| [contributing.md](https://github.com/rsyncOSX/RawCull/blob/e32a93faee7f9e4f3f7de52ef0068e905b85c862/Docs/contributing.md) | Contributor rule for `try?` | None. The rule is enforced by `try_optional_empty_data_fallback` in `.swiftlint.yml`. |

The user-facing MCP setup and tool reference is on the [MCP page]({{< relref "mcp.md" >}}).

## Suggested order

1. Quick bug fixes from the 3.4.9 review: RC-05, RC-07, RC-01, then the minimal RC-04 fix.
2. SAM 3 pack: confirm the prompt length, then export and qualify a SAM 3-only pack. It can ship without a new app build.
3. RC-02, together with the decision on whether **Clear caches** may erase review decisions.
4. Lint baseline (step 1), then CI (steps 2–3) and the Vision regression test (step 4).
5. RC-03 + RC-04 full fix, then RC-06 after measuring.
6. Review follow-ups, lint pay-down, coverage and the remaining MCP TestFlight gates as time allows.

## Bugs from the 3.4.9 review

Reviewed against commit `0513a30e`. None of the findings is fixed at 3.5.3 build 478. RC-06 is narrower: 3.5.3 removed the burst map's catalog-wide dictionary, but `bestFrameFiles` still builds one. None of them modifies original photographs.

| Order | ID | Severity | Problem | Fix |
|---|---|---|---|---|
| 1 | RC-05 | Medium, most visible | `DetailsView` drops the last 11 lines of rsync output with `dropLast(11)`. A short failed copy shows zero detail rows, and longer failures lose their diagnostics. | Do **not** pass `originalRecords` straight through: `dropLast(11)` hides the `--stats` trailer on success. Keep failure diagnostics apart from rsync output and show them in their own section. Detect the start of the stats block (for example `Number of files:`) instead of counting lines, because openrsync and GNU rsync 3.x print different counts. Extend the real-rsync completion test with a short failure. |
| 2 | RC-07 | Nit/Low | The similarity sort comparator in `CatalogController+Loading.swift` returns `true` when comparing the anchor with itself, which breaks strict ordering. | `if lhs.id == anchorID { return rhs.id != anchorID }`. Test anchor vs. itself, anchor on each side, and tied distances. |
| 3 | RC-01 | Nit (API hazard) | `ThumbnailLoader` checks `targetSize <= 200` before resolving a `0` request to the preview size, so a warm 200 px grid image can answer a preview request. No caller passes `0` today. | Compute `resolvedTargetSize(targetSize)` before the grid-cache branch and use it for admission and decoding. Test a `0` request with a warm 200 px cache and a 1,024 px setting. |
| 4 | RC-04 | Medium | A late focus result can replace the image states of a newer group: `loadImages` never bumps `imageMutationRevision`. Trigger: a focus-setting change, then a group switch before regeneration finishes. | Minimal: at the top of `loadImages`, cancel `focusRegenerationTask` and bump the revision. Full: return focus results keyed by file and merge only focus fields (with RC-03). Also: the `.onChange(of: effectiveFocusConfig)` starts an unstructured `Task {}`. |
| 5 | RC-02 | Medium | The burst cache filename is the base64 of the whole catalog path. Paths of about 188 bytes or more exceed the 255-byte limit (macOS error 63). The manual review-state save (`BurstAnalysisCoordinator.swift`, `save(_:catalog:)`) discards the failure, so reviewed/deferred decisions are lost silently. | Use a SHA-256 digest of `standardizedFileURL.absoluteString`, as `FaceEvidenceCache.recordURL` does. On a miss, read the legacy name only if it is ≤ 255 bytes, and delete it only after the new write succeeds. Return the save result and show a non-blocking "Couldn't save review state" notice plus a log line. Tests: deep-path round trip, legacy migration, failing writer then retry. |
| 6 | RC-03 | Medium, narrow trigger | Reloading one comparison pane bumps the session-wide revision, so an in-flight bulk load is discarded and the other panes keep spinning. The policy test never checks panes B and C. | Keep a `Set<FileItem.ID>` of files reloaded since the bulk load started; if the generation still matches, publish the bulk result for every other file. Also clear `bulkLoadTask` / `bulkLoadGeneration` on rejection. Test both completion orders through the injected image service. |
| 7 | RC-06 | Low | `BurstCullingWorkspaceView.bestFrameFiles` builds a catalog-wide dictionary on every evaluation, and `files`, `selectedFile` and `closeUpFiles` each evaluate it again. | Measure first. Then filter the catalog once by `Set(rankedIDs)` and order by rank, or reuse an existing ID lookup. Count builds while navigating a small burst in a large catalog. |

**Open product question.** Should **Clear caches** or a model-driven reindex erase reviewed and deferred decisions? Today they live in the same snapshot as derived scores, and the purge clears it. If they should survive, store manual decisions apart from derived scores, as ratings are in `CullingModel`. Then extract decision persistence from `BurstWorkflowController`. Decide this together with RC-02.

**Not covered by that review** (it was a partial pass): actor reentrancy in `ScanAndCreateThumbnails`, `SharedMemoryCache` and `DiskCacheManager`, the 16 `Task.detached` uses, MCP job lifecycle and grant scope, and the large SwiftUI views. A full Thread Sanitizer run has since passed (`make test-full`, 830 tests, 3.5.4 build 481 at `aae5c498`), and build 481 makes a superseded thumbnail preload stop and wait for the old one to drain. Still unverified: frame-time measurements, a VoiceOver walkthrough, and entitlement and network audits of a packaged release.

**Refactoring candidates from the same review:** split decision persistence out of `BurstWorkflowController` first; then index supersession, waiters and completion out of `SimilarityScoringModel`. Build 481 already moved burst grouping and the semantic-search forwarding layer out of that model; see [Code Complexity]({{< relref "code-complexity.md" >}}).

## SAM 3 pack and Core AI runtime

From the 3.5.2 model review (December 2, 2026). Nothing has been built. CLIP and Qwen packs need **no** rebuild; only SAM 3 does.

**The problem.** PhotoAIKit's `Tools/export_sam3.py` exports with `processor.tokenizer(["dummy"])`, so the model has 3 prompt slots (`<sot> word <eot>`). Every prompt of two or more words is cut: `bird head` loses its end token, `bird of prey` loses `prey`, `white-tailed eagle` becomes `white -`. Qwen proposes 1–3-word SAM 3 queries in combined review, so this affects real use. Apple fixed the same bug in coreai-models PR #385.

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
   - record archive SHA-256, source revision, exporter commit and notices as described on the [AI models page]({{< relref "/docs/ai/rawcullai.md" >}}).
5. **Ship** a new version of the `rawcull-sam3` asset pack.

Open questions:

- **Delivery:** confirm in App Store Connect that a new version of an Apple-hosted asset pack reaches existing app builds, and whether it needs App Review.
- **Export:** the in-model cumulative-sum mask must survive Apple's converter and run on the Neural Engine. Only a real export will tell.
- **Next app build:** update `expectedArchiveSHA256` and the provenance links in `RawCullAIModelDownloadCatalog.swift` (the conversion link still points at coreai-models `bffc38fe`), or `ReleaseMetadataTests` fail.
- **Cached masks:** confirm on a test machine that masks saved with the old model are discarded after the fingerprint changes.
- **Exporter packages:** the AI models recipe pins `coreai-core 1.0.0b2` / `coreai-torch 0.4.1`; coreai-models `main` uses `1.0.0b3` / `0.4.3` / `coreai-opt 0.4.0`. Recheck exporter options before any re-export.

**Later, when Apple tags the next coreai-models release** (`main` is 137 commits past the pinned `1.0.0`):

1. Raise the pin in PhotoAIKit (it pins `exact: "1.0.0"`), then in RawCull.
2. Check Qwen engine selection after PR #388 (vision-language bundles now reject engine variants they cannot run). Confirm the stop-token change (PR #530) and the JSON grammar fixes (PRs #359, #368, #532).
3. Consider moving SAM 3 to Apple's exporter with a separate `attention_mask` input. This needs a matching app build.

Possible new model families (each a new model with its own export and qualification, not a drop-in update): SAM 3.1, Qwen3.5/3.6 vision-language, MobileCLIP2 or SigLIP2 as a CLIP replacement.

## Build, CI and code quality

The 2026-11-21 review scored RawCull about 6.9 / 10, held down by build/CI (4.0), process and history (4.5) and missing coverage. These steps should bring it to about 8. Already done: Vision phases 2–3 (steps 5–6), `make release-check` and `make analyze`.

| Step | Task | Size | Done when |
|---|---|---|---|
| 1 | **Lint and format baseline.** Add `lint` (`swiftlint lint --strict --baseline .swiftlint-baseline.json`), `lint-baseline`, `format-check` (`swiftformat --lint .`) and `format` to the Makefile. Commit a baseline of today's violations (304 errors, 2,584 warnings on 2026-11-21). Run `swiftformat .` once on its own commit when no other branch is open (157 files) and add it to `.git-blame-ignore-revs`. Optional: an Xcode build phase that lints changed files. | S | `make lint` and `make format-check` pass on a clean tree and fail on a new violation. |
| 2 | **CI for RawCull.** Self-hosted runner on your Mac (label `xcode-27`, separate macOS user, own repositories only, no fork PRs). `ci.yml` on every PR and push to `main`: `lint`, `verify-ai-import-boundary`, `verify-model-provenance`, `test-scripts`, `test-mcp`, `test-smoke`. `nightly.yml`: `test-full` (Thread Sanitizer), the `RawCull` test plan in parallel 3× in a row, `test-performance` with results stored as an artifact. Require `ci.yml` on `main`. Find out whether the test host runs with `CODE_SIGNING_ALLOWED=NO` (the app uses a team-prefixed app group). Keep release, sharpness, combined-review and MCP-release targets manual. | M | A PR with a deliberate lint error fails, the same PR without it passes, and one nightly run is green. |
| 3 | **CI for the five packages** (PhotoAIKit, PhotoAnalysisKit, PhotoEvidenceKit, RawCullCore, RawParserKit): `swift build` and `swift test`; PhotoAnalysisKit also with `--sanitize=thread`. A package release needs a green run on its tag. | S | Each package shows a green run on `main`. |
| 4 | **Vision regression test.** Add `VisionConcurrencyRegressionTests` to `RawCullTests`: `activeProcessorCount × 3` concurrent feature prints through the shared `VisionFeaturePrintBackend` from `RawCullAIModelRuntime` plus the same number of `SharpnessScoringModel` scorings, with `.timeLimit(.minutes(1))`. If it fails on a loaded runner, capture a `sample` before raising the limit. | S | Passes 3 runs in a row in the nightly job. |
| 7 | **Pay down the baseline**, one PR each: `identifier_name` (281 errors, 209 in tests; rename or add a looser nested `.swiftlint.yml` for `RawCullTests/`, pick one way); `force_unwrapping` in app code first (`CombinedReviewResponse.swift` 6, `ReviewImageSource.swift` 4); `SimilarityScoringModel` is down to about 780 lines after build 481 moved burst grouping out and removed the forwarding layer; keep indexing and ranking together. Run `make lint-baseline` after each PR so the baseline only shrinks, and track the error count. | M | 0 errors in `RawCull/`, no app type body over 600 lines. |
| 8 | **Commit and release hygiene** (tag check is done): imperative commit titles that name the area, and no more "update"; a `commit-msg` hook in `Scripts/hooks/` installed by `make install-hooks`; squash-merge feature branches, one commit per plan step; a `CHANGELOG.md` section per tagged version; write these rules down for contributors. | XS | No "update" commits on `main` since the change; every shipped build has a tag and a changelog entry. |
| 9 | **Coverage.** Enable code coverage in `RawCull.xctestplan` for the `RawCull` target (keep `test-smoke` without it), collect it nightly. Add `Scripts/CoverageReport.py` (`xcrun xccov view --report --json`, line coverage per `Intelligence/`, `Main/`, `Model/`, `Actors/`, `Views/`) with a `Test*.py`. Measure a week, then set minimums 2 points below for `Intelligence/`, `Main/` and `Model/`. Packages: `swift test --enable-code-coverage`, print the total, no minimum yet. | S | The nightly job publishes per-folder coverage and enforces the three minimums. |

Order: step 1 before step 2, because CI needs a lint command that passes. Step 4 before CI turns on parallel tests. Steps 8 and 9 can be done any time.

Optional, not started: a shared MCP IPC module (`RawCullMCPShared` in `Tools/RawCullMCP/Package.swift`).

Out of scope: notarization and App Store upload in CI (they need signing secrets), an architecture overview and a dependency audit.

## Review feature follow-ups

Review replaced Deep AI Review, Qwen Vision and Objects in 3.4.9. Open items from the code review after the deletion:

- **Masks from saved runs.** The subject outline (S key) and mask badges come only from the run on screen (`displayedResults`; 3.5.3 indexes it but reads nothing else). A new run, or a relaunch before Review is opened, hides masks of photos reviewed earlier. Look masks up in saved runs.
- **Rating-key test.** The Review rating keys (X, P/0, 1–5, T) have no test; the key handler is private to `CombinedReviewView`.
- **Silent rating key on a changed file.** A rating key does nothing, with no message, when the photo changed on disk after the review. Check `isUnchanged` in `unavailableReason`.
- **Leftover names and store.** Rename `isDeepAIReviewBlockedByOtherWork` (it gates MCP), `CatalogController+AIAnalysis.swift`, and move `ObjectInstanceDeduplicator` out of `Intelligence/ObjectAnalysis/`. The `SAM3Masks` store is still created and shown in AI settings, but nothing writes to it: remove the store and its settings row.
- **Done in 3.5.2:** `periphery scan` was run and the unused code it reported was removed ([a970a053](https://github.com/rsyncOSX/RawCull/commit/a970a05383f0fa4480bd1952c783539a601b4862)). It still reports the phantom `Kind` type parameter in `ReviewID`, which is kept on purpose.

## Vision gate

Every Vision request now goes through `VisionRequestGate.shared` (PhotoAnalysisKit 1.4.0, PhotoAIKit 3.1.0). Still open:

- **End-to-end burst analysis through the installed app** (`Scripts/PrepareBursts.py` over MCP). Needs a build of the current branch installed as the app; it replaces the app's shared analysis result.
- Optional: time similarity indexing on a 500-image catalog. The 275-photo check showed 1.0 s alone and 1.8 s next to sharpness scoring.
- Known risk of the same kind: `FocusMaskEngine.runCancellableWorker` runs Core Image rendering synchronously on the cooperative pool. Watch it if it ever needs a pool thread to complete.

## MCP

The MCP release verdict (TestFlight 3.4.6 build 452, helper 0.7.0) is "ready for release", and photo assessments for explicit photos and `burstId` are in the app. The signed TestFlight gates for assessment steps 3–5 are still open. Use a disposable macOS profile and copied RAWs for these checks: RawCull stores one saved catalog grant and one current burst result. Record build, helper version, approval choice, backend, job and request IDs, and exact outcomes.

### Release follow-ups and deferred TestFlight tests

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

### Step 3 gate: assessments of explicit photos

- **Missing model:** in a profile without Qwen, a valid assessment returns `modelUnavailable`, no findings, and readable source rankings.
- **Fresh Approve and Remember** and **live Revoke during inference** on a disposable profile: the grant disappears, source and assessment become inaccessible, and a fresh assessment returns `permissionRequired`.
- **Diagnostic file-capture suppression:** run with `RAWCULL_AI_CAPTURE_DIR` pointing at a destination the app can verifiably write to, and confirm MCP assessments write nothing there. Give the folder and filenames unique markers and check that neither appears in the structured response, along with no image bytes, paths, raw model output or unrequested findings.
- **Process activity** during a no-polling run was not observed independently.
- **Limits are provisional:** confirm the four-photo cap and the 180-second timeout with retry-heavy inputs.

### Step 4 gate: target a burst directly

In one fresh chat on a signed TestFlight build, run the "Analyze a new catalog" prompt, then "Compare the recommendation and alternate". Confirm the client carries the source IDs across turns and reports the saved picks, original ranks and burst frame count.

### Step 5 gate: release workflow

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

### Prompt library

The MCP prompts were last revised on 18 November 2026. Recheck them against the 3.5.x MCP tools and move the prompt library to the [MCP page]({{< relref "mcp.md" >}}) or a page of its own.
