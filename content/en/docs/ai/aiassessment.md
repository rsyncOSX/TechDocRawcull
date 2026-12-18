+++
author = "Thomas Evensen"
title = "AI Assessment"
linkTitle = "AI Assessment"
date = "2026-12-18"
lastmod = "2026-12-18"
description = "How AI Assessment of bursts works, which options exist and where they are set, and how to run it from the app, an MCP client or the Python scripts."
weight = 57
tags = ["ai", "qwen", "sam3", "burst", "soft frames", "mcp", "python"]
categories = ["technical details"]
mermaid = true
reviewed_commit = "ff67f955e43be9fc6ee2ad0b91405290eb3297cc"
reviewed_version = "3.5.4"
reviewed_build = 489
reviewed_on = "2026-12-18"
review_scope = "Written against 3.5.4 build 489 at ff67f955: AI Assessment in the burst list, the soft-frame check inside it, MCP photo assessment with the soft-frame check, PrepareBursts.py and AssessBursts.py."
+++

AI Assessment helps you choose between the frames of a burst. RawCull has already grouped the burst and ranked its frames. AI Assessment adds two kinds of evidence:

- **Soft frames.** The SAM 3 model finds the subject's outline in every frame and measures sharpness inside it. Frames much softer than the burst's sharpest frame are marked **Possibly soft**.
- **A visual assessment.** The local Qwen model looks at the **recommended** and the **alternate** frame and scores composition, exposure and subject visibility, with a short text for each.

Everything runs on your Mac. Nothing is rated, rejected or moved: the findings are advice, and you make the choice.

You can run AI Assessment in three ways:

| Where | Started by | Results shown in |
| --- | --- | --- |
| [The burst list in RawCull](#in-the-app) | The **AI assessment** card | The **AI Assessments** workspace (**View Results**) |
| [An MCP client such as Codex](#from-an-mcp-client) | Your prompt; the client calls the RawCull tools | The client's chat, and the client's own files |
| [The Python script `AssessBursts.py`](#with-the-python-scripts) | A Terminal command | A JSON results file, plus a line per burst in Terminal |

All three use the same models, the same rubric and the same soft-frame measurement.

## The short version

| I want… | Do this |
| --- | --- |
| Soft frames marked while bursts are prepared, everywhere | Turn on **Subject Outline** in **Scoring Parameters**, then prepare or re-score the bursts. |
| Soft frames only, without Qwen | Use the **Soft-frame check** card in the burst list, or press **C** on a burst. |
| Soft frames and the Qwen assessment, in the app | Use the **AI assessment** card: **Assess Closest Calls** or **Assess All Bursts**. |
| The same from Codex or another MCP client | Ask for a photo assessment of a burst. The soft-frame check is on by default. |
| The same from Terminal | Run `PrepareBursts.py` (optional) and then `AssessBursts.py`. |
| Qwen only, without the soft-frame check | MCP: pass `checkSoftFrames: false`. Script: `--no-soft-check`. In the app the check always runs when SAM 3 is installed. |

## The two models

| Model | Used for | Needs | Time |
| --- | --- | --- | --- |
| **SAM 3** | Finding the subject's outline. Used by Subject Outline scoring and by the soft-frame check. | Install it in **Settings → AI**. | About 2–3 seconds per photo on an M4. A photo is measured once; later runs read the saved result. |
| **Qwen3-VL-2B** | The visual assessment of the recommended and alternate frame. | Install it in **Settings → AI**. At least 16 GB of unified memory. | A few seconds per assessed photo. At most two photos per burst. |

Without SAM 3, AI Assessment still runs Qwen and says that soft frames were not checked. Without Qwen, AI Assessment can't start; the soft-frame check card still works.

## Where each option is set

| Option | Where | What it changes |
| --- | --- | --- |
| **Subject Outline**: *Measure only inside the bird or animal* | Toolbar **Scoring Parameters** (or **Scoring…** in the grid), group **Subject Outline** | Sharpness is scored inside the subject's outline with SAM 3. These scores rank the frames, and they already count as a soft-frame check. Re-score to apply. |
| **Assess Closest Calls** / **Assess All Bursts** | Burst list, **AI assessment** card | Which bursts the in-app assessment covers. |
| **Check Closest Calls** / **Check All Bursts** | Burst list, **Soft-frame check** card | Which bursts a soft-frame check on its own covers. |
| **Allow MCP burst analysis and photo assessments** | **Settings → MCP**, Catalog access | Lets an MCP client analyze the authorized catalog. |
| **Enable MCP photo assessments** | **Settings → MCP** | Lets an MCP client request Qwen assessments. Turning it off cancels running assessments and clears their shared findings. |
| `checkSoftFrames` | Argument of the MCP tool `start_photo_assessment` | `false` skips the soft-frame check for that request. Leave it out to keep the check. |
| `--no-soft-check` | `AssessBursts.py`, for a new progress file | Sends `checkSoftFrames: false` for every burst. |

## What each route includes

This is the table to come back to. *Soft frames* means every frame of the burst gets a **Possibly soft** mark or not.

| Route | Sharpness scores and ranking | Soft frames | Qwen findings |
| --- | --- | --- | --- |
| Prepare bursts, Subject Outline **off** (app, MCP or `PrepareBursts.py`) | Standard score | No | No |
| Prepare bursts, Subject Outline **on** | Outline score | **Yes**, from the outline scores | No |
| **Soft-frame check** card, or **C** on a burst | Unchanged | **Yes**, measured with SAM 3 | No |
| **AI assessment** card in the app | Unchanged | **Yes**: checked first when SAM 3 is installed | **Yes**: recommended and alternate |
| MCP `start_photo_assessment` with `burstId` | Unchanged | **Yes**, unless `checkSoftFrames` is `false` | **Yes**: recommended and alternate |
| MCP `start_photo_assessment` with `photoIds` | Unchanged | No | **Yes**: the listed photos, at most four |
| `AssessBursts.py` | Prepares the bursts first if you start a new analysis | **Yes**, unless `--no-soft-check` | **Yes**, every burst |
| `PrepareBursts.py` | Yes | Only with Subject Outline on | No |

Two rules hold everywhere:

1. **A burst is checked once.** If the bursts were scored with Subject Outline on, or a burst was already checked, the soft-frame check reads that result and measures nothing.
2. **The soft-frame check doesn't depend on the Subject Outline setting.** It needs SAM 3, not the setting. The setting is only a shortcut: it does the same measurement while the bursts are scored.

## What happens in an assessment

```mermaid
flowchart TD
    A[Bursts prepared:<br/>grouped, scored, ranked] --> B{Soft-frame check<br/>wanted?}
    B -- no --> Q
    B -- yes --> C{Burst already checked?<br/>outline scores or earlier check}
    C -- yes --> R[Use the saved result]
    C -- no --> D{SAM 3 installed?}
    D -- no --> S[Skip, and say why]
    D -- yes --> M[Measure every frame<br/>inside the subject's outline]
    R --> Q
    S --> Q
    M --> Q[Qwen assesses the<br/>recommended and alternate frame]
    Q --> O[Findings, Sharpest mark<br/>and Possibly soft marks]
```

1. **Bursts are prepared.** RawCull groups similar frames, scores sharpness and ranks each burst. The best frame is the *recommended* frame and the next is the *alternate*. Each burst gets a confidence: high, medium or low.
2. **The soft-frame check.** Every frame of the burst is measured inside the subject's outline. Each frame gets its sharpness as a share of the burst's sharpest frame:

   | Share of the sharpest | Label |
   | --- | --- |
   | 75 % or more | Sharp |
   | 50–75 % | Good |
   | under 50 % | **Possibly soft** |

   About 1 % of clearly sharp frames fell under 50 % on the tested bursts, so the label means *take a look*, never *reject*.
3. **The Qwen assessment.** Qwen looks at the recommended and the alternate frame, at most 2048 pixels on the long side. For each, it gives a score and a short text for **composition**, **exposure** and **subject visibility**. If the two frames are the same photo, only one is assessed.
4. **The result.** In the app, the comparison shows the findings side by side. The **Sharpest** mark and the **Possibly soft** marks come from the soft-frame check when the burst was checked, so they agree with each other.

### Which bursts are included

- **Closest calls** are bursts where the analysis was unsure: low or medium confidence, with two different top frames. Low confidence comes first.
- **All bursts** are every ranked burst with at least two frames, in group order.
- In the app, the soft-frame check skips bursts you have already **reviewed**, since you are done with them. AI Assessment still assesses them with Qwen. MCP and the scripts don't know what you reviewed, so they check every burst they assess.
- Single photos are never assessed.

## In the app

Open the burst list (**Burst Groups**). It has two cards below **Your queue**.

### The AI assessment card

- **Assess Closest Calls (N)** runs on the close calls only. This is the quick choice and the default.
- **Assess All Bursts** runs on every burst.
- While it runs, the card shows the step it is on:
  1. *Checking for soft frames: photo X of Y* (when SAM 3 is installed and there are open, unchecked bursts)
  2. *Loading the Qwen model…*
  3. *Assessing close call X of Y* or *Assessing burst X of Y*
- **Cancel** stops after the current photo. Measured frames and finished bursts are kept. **Continue (N left)** picks up where the run stopped.
- **View Results** opens the **AI Assessments** workspace.
- Starting again when results exist asks you to **Clear and Start Over**. Results are kept for the session only; they are gone when RawCull quits.
- If SAM 3 is missing, the completion message ends with *Soft frames were not checked* and the reason.

### The Soft-frame check card

Use it to find soft frames without Qwen, for example on a Mac without enough memory for Qwen.

- **Check Closest Calls (N)** and **Check All Bursts (N)** measure the open, unchecked bursts. The card shows how many photos that is and how long it should take.
- **Cancel** keeps the frames measured so far; **Continue** checks the rest.
- While an AI assessment runs the check, this card shows *Checking as part of the AI assessment.*
- Bursts scored with Subject Outline on already count as checked, so they don't appear here.

In a burst, the soft-frame button (key **C**) checks just that burst.

### Only one AI task at a time

AI Assessment, the soft-frame check, Review and MCP assessments share one AI lease. While one runs, the others wait with *Another AI task is running*. Burst preparation must also be finished.

## From an MCP client

MCP lets a desktop AI client such as Codex drive RawCull. The client sends tool calls to the `rawcull-mcp` helper bundled inside RawCull, and RawCull does the work on your Mac. Setting up the connection is described in [RawCull MCP]({{< relref "/docs/mcp.md" >}}).

### Before you start

1. Install **Qwen3-VL-2B** and, for soft frames, **SAM 3** in **Settings → AI**.
2. In **Settings → MCP**, turn on **Enable MCP photo assessments**.
3. Register the helper in your client, for example:

   ```sh
   codex mcp add rawcull -- /Applications/RawCull.app/Contents/MacOS/rawcull-mcp
   ```

4. Optional: turn on **Subject Outline** in **Scoring Parameters** before the burst analysis. Then soft frames come free with the scores, and the assessment measures nothing.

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

1. **Burst analysis.** `request_catalog_setup` with the folder path. RawCull opens and asks you to approve the folder. Then it runs the same burst analysis as the app, with the app's **current** scoring settings, Subject Outline included.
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

- `possiblySoft` lists the softest frames first, at most 40. `possiblySoftCount` is the full number.
- When the check couldn't run, `status` is `skipped` and `reason` says why, for example *The SAM 3 model isn't installed.* The Qwen findings are still there.
- A request with `photoIds`, or with `checkSoftFrames: false`, has no `softFrameCheck` field.
- The model's text is untrusted data. Results stay available for 24 hours while the source job and approval are valid.

### Time limit

An assessment request has 180 seconds. When frames must be measured, RawCull adds 30 seconds for loading SAM 3 and 3 seconds per frame not measured before. A 60-frame burst gets about 6 minutes on its first check and the plain 180 seconds after that.

### Seeing MCP results in the app

The soft-frame measurements go into the same cache the app uses. When you open that catalog in RawCull, the bursts show the **Possibly soft** marks without another check.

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

The scores use the app's current scoring settings. With **Subject Outline** on, the prepared bursts already carry soft-frame results.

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
# 1. Prepare the bursts once, with Subject Outline on in RawCull for free soft frames.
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

**Does AI Assessment use the Subject Outline setting?**
Not directly. The soft-frame check always measures inside the outline with SAM 3. The setting only decides whether the *scores* are outline scores. If they are, the check reads them and measures nothing.

**Why are some bursts not checked for soft frames?**
In the app, reviewed bursts are skipped. Everywhere, a burst already checked is read rather than measured again, and without SAM 3 nothing is measured. The completion message, or `reason` in MCP, says which.

**Why does the first run take so long?**
SAM 3 measures each frame once, about 2–3 seconds per photo. Later runs, in the app, MCP or the scripts, read the saved measurements.

**Can AI Assessment reject or rate photos?**
No. It only marks and describes. You choose the keepers.

**What if I change scoring settings during an MCP run?**
A burst analysis stops with *The catalog or analysis settings changed during the job.* Start a new job.

## Source map

| Source | What to look for |
| --- | --- |
| `RawCull/Model/ViewModels/BurstBatchAssessment.swift` | The in-app run: plan, soft-frame step, Qwen loop, Continue. |
| `RawCull/Intelligence/SoftFrameCheck/SoftFrameCheck.swift` | Measuring frames with SAM 3, the cache, `checkForAssessment`. |
| `RawCull/Views/ComparisonGridView/BurstSoftFrames.swift` | Outline scores counting as a check; the labels. |
| `RawCull/Main/MCPAnalysisController+FollowUp.swift` and `+SoftFrames.swift` | The MCP assessment and its soft-frame check and time limit. |
| `Tools/RawCullMCP/Sources/RawCullMCP/AnalysisTools.swift` | The MCP tool schemas, `checkSoftFrames` and `softFrameCheck`. |
| `Scripts/PrepareBursts.py`, `Scripts/AssessBursts.py` | The Terminal runners. |
