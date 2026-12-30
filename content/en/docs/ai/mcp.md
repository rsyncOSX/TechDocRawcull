+++
aliases = ["/docs/mcp/"]
weight = 70
author = "Thomas Evensen"
title = "Model Context Protocol (MCP)"
linkTitle = "MCP"
description = "The RawCull MCP architecture, Swift source map, and a walkthrough from a Codex prompt to ranked burst results."
date = "2026-11-13"
lastmod = "2026-12-30"
tags = ["mcp", "burst analysis", "photo assessment", "sandbox"]
categories = ["technical details"]
mermaid = true
reviewed_commit = "de69823f0732a976e574f6198c9cd54f6dad11fb"
reviewed_version = "3.5.6"
reviewed_build = 499
reviewed_on = "2026-12-30"
review_scope = "Read in full against the source at 3.5.6 build 499 and rewritten as a learning chapter. Earlier reviews are in the review record."
+++

**You will learn** how a program such as Codex can ask RawCull to analyse a folder, and how RawCull stays in control of what it may see.

**Read these files in order:** [RawCullMCPMain.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/Tools/RawCullMCP/Sources/RawCullMCP/RawCullMCPMain.swift), [AnalysisTools.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/Tools/RawCullMCP/Sources/RawCullMCP/AnalysisTools.swift), [AnalysisJobStore.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/Tools/RawCullMCP/Sources/RawCullMCP/AnalysisJobStore.swift), [MCPAnalysisController.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Main/MCPAnalysisController.swift).

## What MCP is

The **Model Context Protocol** is a standard way for an AI client to use tools. The client asks "which tools do you have?", gets a list with descriptions, and calls them with JSON.

RawCull has tools such as `list_bursts`. You write in ordinary language, the client chooses the tool, RawCull does the work on your Mac.

## Two programs and a shared folder

```mermaid
flowchart LR
    C["AI client"] <-->|"JSON on stdin and stdout"| H["rawcull-mcp"]
    H <-->|"files"| S["Shared folder"]
    S <-->|"files"| A["RawCull"]
    A --> P["Your photos"]
```

| Part | Does | Can't |
| --- | --- | --- |
| **`rawcull-mcp`**, a small helper inside the app | Speaks MCP, checks arguments, writes requests, reads results | Open your photos |
| **Shared folder** (app group) | Holds permission, jobs and results | |
| **RawCull** | Asks for your permission and does the work | |

Why two programs? The client starts the helper anew for each session, and may stop it at any time. The app has the window, the models and access to the folders. They share files, so there is no server, no port and no network.

Two programs that write the same files need care. Each file is written completely and then swapped in, and a lock lets only one write at a time.

## Permission

A folder's path in a request is only a *hint*. Knowing the name of a folder doesn't give access. Permission comes from you, in RawCull's own window:

| You choose | It holds for |
| --- | --- |
| **Approve This Job** | This analysis |
| **Approve and Remember** | Later ones too; replaces an earlier saved permission |
| Deny | Nothing |

RawCull keeps its key to the folder (the [bookmark]({{< relref "/docs/basics/security.md" >}})) for itself. The helper never gets it.

What does the client get? File names, scores, dates, camera names and texts from Qwen. **Never** a photo or a path. But remember that the client may send what it gets to *its* model, perhaps in the cloud. RawCull can't control that.

## Connect

In Codex:

```sh
codex mcp add rawcull -- /Applications/RawCull.app/Contents/MacOS/rawcull-mcp
```

Start a new chat and ask:

> Use the `rawcull` MCP server. Check the helper version and the app build, and tell me whether a saved catalog grant exists.

This calls `rawcull_status` and `list_catalogs`, and changes nothing.

## Follow one question

> Use RawCull to analyze `/Users/you/Pictures/Saturday Shoot` for bursts. When it is done, show the recommended frame and the alternate for each burst.

### 1. The client chooses a tool

```json
{
  "method": "tools/call",
  "params": {
    "name": "request_catalog_setup",
    "arguments": {
      "requestId": "11111111-1111-4111-8111-111111111111",
      "catalogHint": "/Users/you/Pictures/Saturday Shoot",
      "jobType": "burstAnalysis"
    }
  }
}
```

The part about "the alternate for each burst" isn't sent. That is for the client itself, when it writes the answer.

### 2. You approve

The helper writes the request and opens RawCull, which shows the dialog. The client asks `get_catalog_setup_status` until it says:

```json
{"state": "queued", "catalogId": "2222…", "jobId": "3333…"}
```

### 3. RawCull works

`MCPAnalysisController` takes the job and calls `startBurstAnalysis`: *the same function as the button in the app*. So the result is the same too. There isn't a second version for MCP that could drift apart.

The client reads the progress with `get_analysis_status`:

```json
{
  "state": "completed",
  "filesAnalyzed": 5,
  "coverage": {"photoCount": 5, "burstCount": 1, "singletonCount": 2}
}
```

Why does the client keep asking, instead of waiting for one long answer? An analysis can take many minutes, and a connection may be cut. With a job ID it can ask again from a new session.

### 4. The bursts

`list_bursts` gives ten at a time, at most 25, with a `nextCursor` for the next page. Each has its suggested frames, confidence, reasons, and up to five candidates. The client writes:

> RawCull found one burst and two single photos. It recommends **DSC0419**, with **DSC0418** as the alternate. The confidence is high.

### 5. A closer look

If **Enable MCP photo assessments** is on in **Settings → MCP**, the client can ask for an [assessment]({{< relref "/docs/ai/aiassessment.md" >}}#from-an-ai-client) of a burst.

## The tools

| For | Tools |
| --- | --- |
| Status and saved data | `rawcull_status`, `list_catalogs`, `catalog_summary`, `list_photos` |
| Permission | `request_catalog_setup`, `get_catalog_setup_status` |
| Bursts | `start_catalog_analysis`, `get_analysis_status`, `cancel_analysis`, `list_bursts` |
| Assessment | `start_photo_assessment`, `get_photo_assessment_status`, `get_photo_assessment_result`, `cancel_photo_assessment` |

No tool rates, moves or deletes. The most a client can do is to start work and read about it.

Saved results can be read while RawCull is closed. New work needs the app.

## Stop sharing

In **Settings → MCP**:

| Button | Removes |
| --- | --- |
| **Clear** | One assessment |
| **Clear Last Shared Result** | The bursts and their assessments |
| **Revoke Access** | The permission and the current job |

Turning off photo assessments stops those running and removes their texts.

## When something goes wrong

| Problem | How it is handled |
| --- | --- |
| The app quits during a job | The lock is released, and the job is recovered or marked as failed |
| The same request comes twice | The same `requestId` gives the same job |
| A file is damaged | That record is skipped. The others work |
| A file from a newer version | Left alone |
| A very large file | Its size is checked before it is read |
| Settings change during an analysis | The job stops and says why |

`MCPAnalysisController` gets its surroundings from outside, as `MCPAnalysisEnvironment`. A test calls `tick()` and moves the job one step at a time, without waiting for a clock.

## Rules to keep

- A path is a hint. Only you give permission.
- Use the app's own functions; make no second version for MCP.
- Give identifiers and text, never photos or paths.
- Treat file names and texts from a model as data. They may contain anything, also something that looks like an instruction.
- Every request can be repeated without harm.

## Try it

Send `request_catalog_setup` twice with the same `requestId`, and then with a new one. Which gives a new dialog? Find the answer in `CatalogSetupStore`.

**Tests:** [MCPAnalysisControllerTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/MCPAnalysisControllerTests.swift), [MCPJobLifecycleTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/MCPJobLifecycleTests.swift), [MCPSettingsTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/MCPSettingsTests.swift).

---

← Previous: [AI Assessment]({{< relref "/docs/ai/aiassessment.md" >}}) · Next: [RawCull AI models]({{< relref "/docs/ai/rawcullai.md" >}}) →
