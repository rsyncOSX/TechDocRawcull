+++
aliases = ["/docs/ai/mcp/"]
weight = 10
author = "Thomas Evensen"
title = "Model Context Protocol (MCP)"
linkTitle = "How It Works"
description = "What MCP is, how RawCull and its helper divide the work, and a walkthrough from a prompt to ranked bursts."
date = "2026-11-13"
lastmod = "2027-01-01"
tags = ["mcp", "burst analysis", "photo assessment", "sandbox"]
categories = ["technical details"]
mermaid = true
reviewed_commit = "de69823f0732a976e574f6198c9cd54f6dad11fb"
reviewed_version = "3.5.6"
reviewed_build = 499
reviewed_on = "2027-01-01"
review_scope = "Moved from AI and Automation and checked again against the source at 3.5.6 build 499. Corrections are in the review record."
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

Why two programs? The client starts the helper anew for each session, and may stop it at any time. The app has the window, the models and access to the folders. They share files, so there is no port and no network.

Two programs that write the same files need care. Each file is written completely and then swapped in, and a lock lets only one change the job at a time. [Jobs and shared files]({{< relref "/docs/mcp/jobs.md" >}}) has the details.

## Permission

A folder's path in a request is only a *hint*. Knowing the name of a folder doesn't give access. Permission comes from you, in RawCull's own window:

| You choose | It holds for |
| --- | --- |
| **Approve This Job** | This analysis, and assessments of its photos until the result is cleared or replaced |
| **Approve and Remember** | Later ones too; replaces an earlier saved permission |
| **Deny** | Nothing |

If the folder already has a saved permission that allows analysis, RawCull doesn't ask again. You can also give the permission beforehand, in [**Settings → MCP**]({{< relref "/docs/mcp/connect.md" >}}#give-permission-beforehand).

RawCull keeps its key to the folder (the [bookmark]({{< relref "/docs/basics/security.md" >}})) for itself. The helper never gets it.

What does the client get? File names, scores, dates, camera names and texts from Qwen. **Never** a photo, and never a path it didn't write itself. But remember that the client may send what it gets to *its* model, perhaps in the cloud. RawCull can't control that.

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

The helper writes the request and opens RawCull, which shows the dialog. You have ten minutes to answer. The client asks `get_catalog_setup_status` until it says:

```json
{"state": "queued", "catalogId": "2222…", "jobId": "3333…"}
```

### 3. RawCull works

`MCPAnalysisController` takes the job and calls `startBurstAnalysis`: *the same function as the button in the app*. So the result is the same too. There isn't a second version for MCP that could drift apart.

The job opens the folder in RawCull's window, so you can follow it there.

The client reads the progress with `get_analysis_status`. When it is done (shortened):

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

## What a client can't do

No tool rates, moves or deletes photos. But a new analysis *replaces* the last shared result, and it changes which folder RawCull shows. That is why the tools that start an analysis are marked `destructiveHint`, so that a client can ask you first.

Saved results can be read while RawCull is closed. New work needs the app, and the helper opens it.

All fourteen tools are in [Tools]({{< relref "/docs/mcp/tools.md" >}}).

## Rules to keep

- A path is a hint. Only you give permission.
- Use the app's own functions; make no second version for MCP.
- Give identifiers and text, never photos or folder paths.
- Treat file names and texts from a model as data. They may contain anything, also something that looks like an instruction.
- Every request can be repeated without harm.

## Try it

Send `request_catalog_setup` twice with the same `requestId`, and then with a new one while the dialog is still open. What does the third call answer? Find it in `submit` in `CatalogSetupStore`.

**Tests:** [MCPAnalysisControllerTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/MCPAnalysisControllerTests.swift), [MCPJobLifecycleTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/MCPJobLifecycleTests.swift), [MCPSettingsTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/MCPSettingsTests.swift).

---

← Previous: [RawCull AI models]({{< relref "/docs/ai/rawcullai.md" >}}) · Next: [Connect a client]({{< relref "/docs/mcp/connect.md" >}}) →
