+++
weight = 60
author = "Thomas Evensen"
title = "AI Assessment"
linkTitle = "AI Assessment"
date = "2026-12-18"
lastmod = "2026-12-19"
description = "How AI Assessment of bursts works, which options exist and where they are set, and how to run it from the app, an MCP client or the Python scripts."
tags = ["ai", "qwen", "sam3", "burst", "soft frames", "mcp", "python"]
categories = ["technical details"]
mermaid = true
reviewed_commit = "d899e03620a101804e97788cdf5141a64b5f1d4d"
reviewed_version = "3.5.5"
reviewed_build = 495
reviewed_on = "2026-12-23"
review_scope = "Checked against 3.5.5 build 495 at d899e036: build 495 changes, names, source links and package versions, and moved into the new structure; not re-read claim by claim. Before that: Checked against 3.5.4 build 492 at 09d7be69: the head measurement, its labels, the MCP result and time limit. Before that: Checked against 3.5.4 build 491 at 074359db: Burst checks, saved comments, the removed setting and the ranking of checked bursts. Before that: Written against 3.5.4 build 489 at ff67f955: AI Assessment in the burst list, the soft-frame check inside it, MCP photo assessment with the soft-frame check, PrepareBursts.py and AssessBursts.py."
+++

AI Assessment helps you choose between the frames of a burst. RawCull has already grouped the burst and ranked its frames. AI Assessment adds two kinds of evidence:

- **Soft frames.** The SAM 3 model finds the subject's outline and head in every frame and measures sharpness inside them. Frames with little fine detail in the head are marked **Possibly soft**, frames without an animal **No subject**, and the burst is ranked again with these measurements.
- **A visual assessment.** The local Qwen model looks at the **recommended** and the **alternate** frame and scores composition, exposure and subject visibility, with a short text for each.

Everything runs on your Mac. Nothing is rated, rejected or moved: the findings are advice, and you make the choice.

You can run AI Assessment in three ways:

| Where | Started by | Results shown in |
| --- | --- | --- |
| [Burst Groups in RawCull](#in-the-app) | The **Burst checks** panel | The **AI Assessments** workspace (**View Results**) |
| [An MCP client such as Codex](#from-an-mcp-client) | Your prompt; the client calls the RawCull tools | The client's chat, and the client's own files |
| [The Python script `AssessBursts.py`](#with-the-python-scripts) | A Terminal command | A JSON results file, plus a line per burst in Terminal |

All three use the same models, the same rubric and the same soft-frame measurement.

## The short version

| I want… | Do this |
| --- | --- |
| Soft frames only, without Qwen | Turn on **Soft frames** in **Burst checks**, or press **C** in an open burst. |
| Soft frames and the Qwen assessment, in the app | Turn on **Soft frames** and **AI comments** in **Burst checks**, for all bursts or only close calls. |
| The same from Codex or another MCP client | Ask for a photo assessment of a burst. The soft-frame check is on by default. |
| The same from Terminal | Run `PrepareBursts.py` (optional) and then `AssessBursts.py`. |
| Qwen only, without the soft-frame check | MCP: pass `checkSoftFrames: false`. Script: `--no-soft-check`. App: turn on only **AI comments**. |

## The two models

| Model | Used for | Needs | Time |
| --- | --- | --- | --- |
| **SAM 3** | Finding the subject's outline and head. Used by the soft-frame check. | Install it in **Settings → AI**. | About 4 seconds per photo on an M3 Pro. A photo is measured once; later runs read the saved result. |
| **Qwen3-VL-2B** | The visual assessment of the recommended and alternate frame. | Install it in **Settings → AI**. At least 16 GB of unified memory. | A few seconds per assessed photo. At most two photos per burst. |

Without SAM 3, AI Assessment still runs Qwen and says that soft frames were not checked. Without Qwen, AI comments can't run; the soft-frame check still works.

## Where each option is set

| Option | Where | What it changes |
| --- | --- | --- |
| **Soft frames** | Burst Groups, **Burst checks** | Every frame of the chosen bursts is measured inside the subject's outline, and each burst is ranked again. |
| **AI comments** | Burst Groups, **Burst checks** | Qwen assesses the best two frames of the chosen bursts. |
| **All bursts** / **Only close calls** | Burst Groups, **Burst checks** | Which bursts both checks cover. |
| **Allow MCP burst analysis and photo assessments** | **Settings → MCP**, Catalog access | Lets an MCP client analyze the authorized catalog. |
| **Enable MCP photo assessments** | **Settings → MCP** | Lets an MCP client request Qwen assessments. Turning it off cancels running assessments and clears their shared findings. |
| `checkSoftFrames` | Argument of the MCP tool `start_photo_assessment` | `false` skips the soft-frame check for that request. Leave it out to keep the check. |
| `--no-soft-check` | `AssessBursts.py`, for a new progress file | Sends `checkSoftFrames: false` for every burst. |

## What each route includes

This is the table to come back to. *Soft frames* means every frame of the burst is judged as **Possibly soft** or not.

| Route | Sharpness scores and ranking | Soft frames | Qwen findings |
| --- | --- | --- | --- |
| Prepare bursts (app, MCP or `PrepareBursts.py`) | Standard score; a burst checked before keeps the check's ranking | Only from earlier checks | No |
| **Soft frames** in Burst checks, or **C** in a burst | Checked bursts are ranked again | **Yes**, measured with SAM 3 | No |
| **AI comments** alone | Unchanged | Only from earlier checks | **Yes**: recommended and alternate |
| **Soft frames** and **AI comments** | Checked bursts are ranked again first | **Yes** | **Yes**: the best two frames after the check |
| MCP `start_photo_assessment` with `burstId` | The app ranks the burst again; the job's rankings stay | **Yes**, unless `checkSoftFrames` is `false` | **Yes**: recommended and alternate of the job |
| MCP `start_photo_assessment` with `photoIds` | Unchanged | No | **Yes**: the listed photos, at most four |
| `AssessBursts.py` | Prepares the bursts first if you start a new analysis | **Yes**, unless `--no-soft-check` | **Yes**, every burst |
| `PrepareBursts.py` | Yes | Only from earlier checks, as the ranking | No |

Two rules hold everywhere:

1. **A burst is checked once.** If a burst was already checked, the saved result is read and nothing is measured.
2. **A checked burst is ranked with the check.** The quick standard score decides only until then. Until 19 December 2026 a **Subject Outline** setting could do the same measurement for the whole catalog, and the check itself only added marks; [fe0e264a](https://github.com/rsyncOSX/RawCull/commit/fe0e264a42f540982a2acf15dadcf86fcf28077b) replaced both.

## What happens in an assessment

```mermaid
flowchart TD
    A[Bursts prepared:<br/>grouped, scored, ranked] --> B{Soft-frame check<br/>wanted?}
    B -- no --> Q
    B -- yes --> C{Burst already checked?}
    C -- yes --> R[Use the saved result]
    C -- no --> D{SAM 3 installed?}
    D -- no --> S[Skip, and say why]
    D -- yes --> M[Measure every frame<br/>inside the subject's outline<br/>and its head]
    R --> K[Rank the burst again<br/>with the measurements]
    S --> Q
    M --> K
    K --> Q[Qwen assesses the<br/>recommended and alternate frame]
    Q --> O[Findings, Sharpest mark<br/>and Possibly soft marks]
```

1. **Bursts are prepared.** RawCull groups similar frames, scores sharpness and ranks each burst. The best frame is the *recommended* frame and the next is the *alternate*. Each burst gets a confidence: high, medium or low.
2. **The soft-frame check.** Every frame of the burst is measured inside the subject's outline, as a share of the burst's sharpest frame, and since build 492 ([549a07e2](https://github.com/rsyncOSX/RawCull/commit/549a07e248d9d2cae9ee3bba8f62a5e77e47944d)) in the animal's head, on a fixed scale:

   | Case | Label |
   | --- | --- |
   | No animal and no head found | **No subject** |
   | Little fine detail in the head, at any share | **Possibly soft** |
   | No clear head, and under 50 % of the sharpest | **Possibly soft** |
   | Otherwise, 75 % or more | Sharp |
   | Otherwise | Good |

   The head makes it possible to say that a whole burst is soft. On 112 tagged photos the rule found 31 of 35 rejected frames and marked none of the 77 in focus, but [its limit was chosen on those photos]({{< relref "/docs/analysis/detailsharpnessscoring.md" >}}#what-was-measured). The label means *take a look*, never *reject*. The app then [ranks the burst again]({{< relref "/docs/bursts/checks.md" >}}#ranking-a-checked-burst), so the recommended and alternate frame can change. In an MCP assessment they stay those of the source job.
3. **The Qwen assessment.** Qwen looks at the recommended and the alternate frame, at most 2048 pixels on the long side. For each, it gives a score and a short text for **composition**, **exposure** and **subject visibility**. If the two frames are the same photo, only one is assessed.
4. **The result.** In the app, the comparison shows the findings side by side. The **Sharpest** mark and the **Possibly soft** marks come from the soft-frame check when the burst was checked, and so does the suggested frame. They can still meet on one frame: the ranking compares the outline within the burst, while the head decides the mark.

### Which bursts are included

- **Closest calls** are bursts where the analysis was unsure: low or medium confidence, with two different top frames. Low confidence comes first.
- **All bursts** are every ranked burst with at least two frames, in group order.
- In the app, both checks skip bursts you have already **reviewed**, since you are done with them. MCP and the scripts don't know what you reviewed, so they cover every burst they are asked about.
- Single photos are never assessed.

## In the app

Open **Burst Groups**. The **Burst checks** panel has a row for **Sharpness ranking**, **Soft frames** and **AI comments**, each with a tag that says what has been done.

1. Turn on **Soft frames**, **AI comments**, or both.
2. Choose **All bursts** or **Only close calls**.
3. Press the button. It names what it starts, such as **Run Soft Frames and AI Comments**, and the line below it gives the number of photos and, when known, the time.

- While it runs, the panel shows the step and burst it is on. **Cancel** stops after the current photo. Measured frames and finished bursts are kept, and **Continue** does the rest. An AI run can be continued until you quit RawCull.
- **View Results** opens the **AI Assessments** workspace. **Run More Checks** goes back to the choices.
- AI comments are saved per catalog since build 491 and come back when you open it. A new run deletes all earlier comments of that catalog first, also with **Only close calls**; the panel shows how many and asks.
- If SAM 3 is missing, the completion message ends with *Soft frames were not checked* and the reason. On a Mac without enough memory for Qwen, **Soft frames** still works.

In a burst, the soft-frame button (key **C**) checks just that burst. [Burst checks]({{< relref "/docs/bursts/checks.md" >}}#burst-checks) describes the rules behind the panel.

### Only one AI task at a time

AI Assessment, the soft-frame check, Review and MCP assessments share one AI lease. While one runs, the others wait with *Another AI task is running*. Burst preparation must also be finished.

## From an MCP client

MCP lets a desktop AI client such as Codex drive RawCull. The client sends tool calls to the `rawcull-mcp` helper bundled inside RawCull, and RawCull does the work on your Mac. Setting up the connection is described in [RawCull MCP]({{< relref "/docs/ai/mcp.md" >}}).

### Before you start

1. Install **Qwen3-VL-2B** and, for soft frames, **SAM 3** in **Settings → AI**.
2. In **Settings → MCP**, turn on **Enable MCP photo assessments**.
3. Register the helper in your client, for example:

   ```sh
   codex mcp add rawcull -- /Applications/RawCull.app/Contents/MacOS/rawcull-mcp
   ```

### The flow

```mermaid
sequenceDiagram
    participant C as MCP client
    participant H as rawcull-mcp
    participant A as RawCull
    C->>H: request_catalog_setup (folder)
    A-->>C: approval in RawCull, then catalogId and jobId
    C->>H: get_analysis_status until completed
    C->>H: list_bursts (pages of up to 25)
    loop one burst at a time
        C->>H: start_photo_assessment (burstId)
        A->>A: soft-frame check, then Qwen
        C->>H: get_photo_assessment_status until completed
        C->>H: get_photo_assessment_result
    end
```

1. **Burst analysis.** `request_catalog_setup` with the folder path. RawCull opens and asks you to approve the folder. Then it runs the same burst analysis as the app, with the app's **current** scoring settings. A burst you have already checked for soft frames in RawCull keeps that ranking.
2. **Rankings.** `list_bursts` returns the ranked bursts, each with up to five candidate frames and the full frame count.
3. **Assessment.** `start_photo_assessment` for one burst at a time. Wait for each to finish before starting the next.

A prompt that does all of this:

> Use RawCull MCP to analyze `/Users/you/Pictures/Saturday Shoot` for bursts. When it finishes, assess the low-confidence bursts one at a time. For each, tell me the recommended and alternate frame, what Qwen found, and which frames may be soft.

### The `start_photo_assessment` arguments

| Argument | Required | Meaning |
| --- | --- | --- |
| `requestId` | yes | A new UUID for each request. Reuse it only to retry the identical request. |
| `catalogId`, `sourceJobId` | yes | From the burst analysis. |
| `rubric` | yes | One to three of `composition`, `exposure`, `subjectVisibility`. |
| `burstId` | one of these two | Assess the burst's recommended and alternate frame, and check all its frames for soft frames. |
| `photoIds` | | Assess up to four named photos. No soft-frame check. |
| `checkSoftFrames` | no | `false` skips the soft-frame check. Leaving it out, or `true`, keeps it. |

### What the result contains

`get_photo_assessment_result` returns the Qwen findings for each assessed photo. For a burst with the soft-frame check, it also returns `softFrameCheck`, and each assessed photo gets `burstRelativeSharpness`:

```json
{
  "assessedCount": 2,
  "failedCount": 0,
  "burstId": "…:…:12",
  "burstFrameCount": 14,
  "photos": [
    {"photoId": "…:3", "sourceRank": 1, "burstRelativeSharpness": 1,
     "findings": {"exposure": {"score": 4, "evidence": "…"}}},
    {"photoId": "…:4", "sourceRank": 2, "burstRelativeSharpness": 0.83,
     "findings": {"exposure": {"score": 3, "evidence": "…"}}}
  ],
  "softFrameCheck": {
    "status": "checked",
    "checkedFrames": 14,
    "sharpestPhotoId": "…:3",
    "possiblySoftCount": 3,
    "possiblySoft": [
      {"photoId": "…:9", "burstRelativeSharpness": 0.31},
      {"photoId": "…:10", "burstRelativeSharpness": 0.44},
      {"photoId": "…:7", "burstRelativeSharpness": 0.48}
    ]
  }
}
```

- `possiblySoft` lists the softest frames first, at most 40. `possiblySoftCount` is the full number. Since build 492 the head decides here too, so a frame can be listed with a high `burstRelativeSharpness`, even 1 in a burst that is soft throughout.
- Frames the app marks **No subject** are measured and counted in `checkedFrames`, but the result does not name them.
- When the check couldn't run, `status` is `skipped` and `reason` says why, for example *The SAM 3 model isn't installed.* The Qwen findings are still there.
- A request with `photoIds`, or with `checkSoftFrames: false`, has no `softFrameCheck` field.
- The model's text is untrusted data. Results stay available for 24 hours while the source job and approval are valid.

### Time limit

An assessment request has 180 seconds. When frames must be measured, RawCull adds 30 seconds for loading SAM 3 and 5 seconds per frame not measured before (3 before build 492). A 60-frame burst gets 8½ minutes on its first check and the plain 180 seconds after that.

### Seeing MCP results in the app

The soft-frame measurements go into the same cache the app uses. When you open that catalog in RawCull, the bursts show the **Possibly soft** and **No subject** marks and the new ranking without another check. The rankings the MCP job already published do not change; run the analysis again to get them.

## With the Python scripts

Two scripts in the repository's `Scripts` folder drive the same MCP helper from Terminal, without an AI client or subscription. They need Python 3.9 or later and only the standard library. RawCull must be installed; the scripts open it when needed.

| Script | Does | Doesn't |
| --- | --- | --- |
| `PrepareBursts.py` | Burst analysis of a whole catalog, and exports the ranked bursts to JSON. | Any Qwen assessment or soft-frame check of its own. |
| `AssessBursts.py` | Burst analysis (or reuses one), then the soft-frame check and Qwen assessment of **every** burst, one at a time. | Rate or move photos. |

### PrepareBursts.py

```sh
python3 Scripts/PrepareBursts.py --catalog "/Users/you/Pictures/Saturday Shoot" --output ~/Saturday-bursts.json
```

| Option | Meaning |
| --- | --- |
| `--catalog FOLDER` | The catalog folder for a new run. Asked for if left out. |
| `--output FILE` | The new results file. Asked for if left out; default `~/RawCullPreparedBursts.json`. |
| `--continue FILE` | Resume a stopped run without questions. |
| `--minutes N` | Stop after N minutes, `0` for no limit. Work RawCull has accepted keeps running; resume later. |
| `--helper PATH` | Another RawCull installation. |

The scores use the app's current scoring settings. Bursts checked for soft frames earlier are exported with the check's ranking, the same as in the app ([074359db](https://github.com/rsyncOSX/RawCull/commit/074359db7dd3c30e26c347389a19f332a860d15e)). A file exported by an older build keeps its older ranking; start a new output file to get the new one.

### AssessBursts.py

```sh
python3 Scripts/AssessBursts.py
```

The script asks:

1. **Progress/results file**, default `~/RawCullBurstResults.json`.
2. **Catalog folder**, an absolute path.
3. **Existing catalog ID and source job ID.** Give both to reuse a finished burst analysis, for example from `PrepareBursts.py` (its results file holds them as `catalogId` and `sourceJobId`) or an earlier run. Leave both blank to run a **new** analysis, which replaces the shared result.
4. **Maximum bursts** this run, `0` for all.
5. **Maximum minutes**, `0` for no limit.

Approve the folder in RawCull when it asks. Then each burst prints a progress line and, with the soft-frame check, one more:

```text
Burst 3/41: 2C1F…:9A7E…:12
  completed: 2 assessed, 0 failed
  Soft-frame check: 3 of 14 frames may be soft.
```

| Option | Meaning |
| --- | --- |
| `--continue FILE` | Resume a progress file without questions. Finished bursts are skipped, and an interrupted request is replayed with the same ID. |
| `--max-bursts N` | Assess at most N more bursts in this run, `0` for all. |
| `--minutes N` | Stop after N minutes, `0` for no limit. |
| `--no-soft-check` | Qwen only. Applies to a **new** progress file; a file that checks for soft frames can't switch it off later. |
| `--helper PATH` | Another RawCull installation. |

The progress file holds the full MCP result of every burst, `softFrameCheck` included. A run that stops prints the command to continue.

### A typical Terminal session

```sh
# 1. Prepare the bursts once.
python3 Scripts/PrepareBursts.py --catalog "/Users/you/Pictures/Saturday Shoot" --output ~/sat-bursts.json

# 2. Read the IDs that step 1 saved in its results file.
python3 -c "import json,os; s=json.load(open(os.path.expanduser('~/sat-bursts.json'))); print(s['catalogId'], s['sourceJobId'])"

# 3. Assess the bursts: give those two IDs when the script asks.
python3 Scripts/AssessBursts.py

# 4. Stopped or limited? Continue with the same file.
python3 Scripts/AssessBursts.py --continue ~/RawCullBurstResults.json
```

Run only one MCP client at a time. A new burst analysis replaces the shared result and the assessments that depend on it.

## Questions

**Where did the Subject Outline setting go?**
It was removed on 19 December 2026. The soft-frame check does the same measurement, only for the bursts you choose, and ranks them with it. Catalogs scored with the setting are scored again once with the quick score.

**Why is the suggested frame marked Possibly soft?**
The ranking finds the best frame *within* the burst, and the head says whether it is sharp at all. In a burst that is soft throughout, even the best frame is marked.

**Why must bursts be checked again after build 492?**
Results saved before have no head measurement, so they are not used. The bursts have the quick ranking until the next check.

**Why did the suggested frame change?**
A soft-frame check finished for that burst. Your ratings, review marks and a winner you chose yourself do not change.

**Why are some bursts not checked for soft frames?**
In the app, reviewed bursts are skipped. Everywhere, a burst already checked is read rather than measured again, and without SAM 3 nothing is measured. The completion message, or `reason` in MCP, says which.

**Why does the first run take so long?**
SAM 3 looks for the outline and the head in each frame once, about 4 seconds per photo on an M3 Pro. Later runs, in the app, MCP or the scripts, read the saved measurements.

**Can AI Assessment reject or rate photos?**
No. It only marks and describes. You choose the keepers.

**What if I change scoring settings during an MCP run?**
A burst analysis stops with *The catalog or analysis settings changed during the job.* Start a new job.

## Source map

| Source | What to look for |
| --- | --- |
| `RawCull/Model/ViewModels/BurstBatchAssessment.swift` | The in-app run: plan, soft-frame step, Qwen loop, Continue. |
| `RawCull/Intelligence/SoftFrameCheck/SoftFrameCheck.swift` | Measuring frames with SAM 3, the cache, `checkForAssessment`. |
| `RawCull/Model/ViewModels/FocusandSharpness/SubjectHeadDetail.swift` | The head measurement and its limit. |
| `RawCull/Model/ViewModels/BurstWorkflowController+Grouping.swift` | `applySoftFrameResults`: ranking the checked bursts. |
| `RawCull/Intelligence/SoftFrameCheck/BurstChecks.swift`, `RawCull/Views/SimilarityGridView/BurstChecksPanel.swift` | The panel: its rules and its view. |
| `RawCull/Views/ComparisonGridView/BurstSoftFrames.swift` | The labels in the burst screen. |
| `RawCull/Main/MCPAnalysisController+FollowUp.swift` and `+SoftFrames.swift` | The MCP assessment and its soft-frame check and time limit. |
| `Tools/RawCullMCP/Sources/RawCullMCP/AnalysisTools.swift` | The MCP tool schemas, `checkSoftFrames` and `softFrameCheck`. |
| `Scripts/PrepareBursts.py`, `Scripts/AssessBursts.py` | The Terminal runners. |

---

← Previous: [Full Review Execution]({{< relref "/docs/ai/full-review.md" >}}) · Next: [Model Context Protocol (MCP)]({{< relref "/docs/ai/mcp.md" >}}) →
