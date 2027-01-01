+++
weight = 20
author = "Thomas Evensen"
title = "Connect an AI Client"
linkTitle = "Connect a Client"
description = "How to connect an AI client to RawCull, give permission to a folder, ask for work and stop sharing."
date = "2027-01-01"
lastmod = "2027-01-01"
tags = ["mcp", "setup", "permission"]
categories = ["technical details"]
reviewed_commit = "de69823f0732a976e574f6198c9cd54f6dad11fb"
reviewed_version = "3.5.6"
reviewed_build = 499
reviewed_on = "2027-01-01"
review_scope = "Written from the MCP helper and controller source at 3.5.6 build 499. The MCP source is unchanged in build 500. Nothing was tried in a client for this page."
+++

**You will learn** how to connect an AI client to RawCull, what to ask for, and how to stop sharing.

**Read these files in order:** [MCPSettingsTab.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Views/Settings/MCPSettingsTab.swift), [MCPAnalysisController+Setup.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Main/MCPAnalysisController+Setup.swift), [CatalogController+Loading.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Model/ViewModels/CatalogController+Loading.swift).

## Add the server

The server is already inside the app. There is nothing more to install. The client only needs to know where it is:

```text
/Applications/RawCull.app/Contents/MacOS/rawcull-mcp
```

In Codex:

```sh
codex mcp add rawcull -- /Applications/RawCull.app/Contents/MacOS/rawcull-mcp
```

Other clients that can start a local program (*stdio*) usually take the same path in a settings file:

```json
{
  "mcpServers": {
    "rawcull": {
      "command": "/Applications/RawCull.app/Contents/MacOS/rawcull-mcp"
    }
  }
}
```

Where the file is, and what it must look like, depends on the client. The recorded release tests were made with Codex.

**Use the server inside the app.** A copy in another place can't find RawCull, and can't start work.

## Check the connection

Start a new chat and ask:

> Use the `rawcull` MCP server. Check the helper version and the app build, and tell me whether a saved catalog grant exists.

This calls `rawcull_status` and `list_catalogs`, and changes nothing. At build 499 the version is `0.7.0`. The app build may be missing (`null`). That is a [known fault]({{< relref "/docs/reference/newfeatures.md" >}}#mcp) and harmless.

## Give permission when asked

The easiest way is to name a folder:

> Use RawCull to analyze `/Users/you/Pictures/Saturday Shoot` for bursts.

RawCull opens and asks. If it can't find the folder, or has no access to it, you choose it yourself first. Then you choose how long the permission holds: see [Permission]({{< relref "/docs/mcp/overview.md" >}}#permission).

A folder can also be named without its path, as `Saturday Shoot`. It must then be one that RawCull already knows, with exactly that name. If two folders have the same name, RawCull doesn't guess. It lets you choose.

## Give permission beforehand

Open the folder in RawCull, wait until the photos are loaded, and go to **Settings → MCP**. There are three levels:

| You turn on | The client can |
| --- | --- |
| Nothing, only **Authorize Selected Catalog** | Read the saved list: names, dates and cameras |
| **Allow MCP burst analysis and photo assessments** | Also start work on the photos that are there *now* |
| **Allow analysis of future photos in this folder** | Also start work after new photos have arrived |

**Example.** You authorize *Saturday Shoot* with the second level. On Sunday you copy ten more photos into it. The next analysis fails with *The catalog changed since authorization*. RawCull had saved a fingerprint of names, sizes and dates, and it no longer matches. For a folder you fill again and again, choose the third level.

Only one folder can have a saved permission. A new one replaces it, and removes the last shared result.

## Ask for more

| You want | Prompt |
| --- | --- |
| A summary | *How many photos are in my RawCull catalog, from which dates and cameras?* |
| The difficult bursts | *Read all bursts from the completed job. Show up to five with low confidence, with the reasons.* |
| A closer look | *Assess the burst with the lowest confidence. Compare the recommended frame and the alternate.* |
| One question about a few photos | *Assess the exposure of DSC0418 and DSC0419 from the completed job.* |
| To stop | *Cancel the analysis.* |

*A closer look* and *One question about a few photos* need **Enable MCP photo assessments** in **Settings → MCP**, and Qwen installed in **Settings → AI**. [AI Assessment]({{< relref "/docs/ai/aiassessment.md" >}}#from-an-ai-client) explains what comes back.

For *every* burst in a large folder, a script is better than a chat: see [`AssessBursts.py`](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/Scripts/AssessBursts.py).

## Stop sharing

In **Settings → MCP**:

| Button | Removes | Keeps |
| --- | --- | --- |
| **Clear**, on an assessment | That assessment | The bursts |
| **Clear Last Shared Result** | The bursts and their assessments | The permission and the photo list |
| **Revoke Access** | The permission, the photo list and the current job | |

Turning off **Enable MCP photo assessments** stops those that are running and removes their texts. When you turn it on again, a new analysis is needed first.

RawCull can't take back what a client has already read.

## When it doesn't work

| What the client says | What to do |
| --- | --- |
| *Another catalog setup request is awaiting a response* | Answer the dialog in RawCull |
| *A catalog setup request was declined. Wait at least … seconds* | You pressed **Deny**. Wait, and ask again |
| *The catalog setup request expired* | Ten minutes have passed. Ask again |
| *RawCull is running analysis or preparing burst results* | Wait until RawCull is finished, then ask again |
| *RawCull did not pick up the analysis* | RawCull didn't start the job within two minutes. Open it, and ask again |
| *The catalog changed since authorization* | Load the folder and authorize it again |
| *That job was cleared, replaced, or revoked* | Run a new analysis. Only the last result is kept |
| `incompatibleApp` | Quit other copies of RawCull, and open the one the server belongs to |
| `assessmentDisabled` | Turn on photo assessments in **Settings → MCP** |
| `staleSource` | The IDs are from an older analysis. Run a new one |

## Rules to keep

- Show the folder's real path before approval, and not only the name the client gave.
- A hint that fits two folders fits none.
- Make permission read-only. An AI client never needs to write to a photo folder.
- Say in the dialog what an approval will replace.

## Try it

Authorize a small test folder with the second level, add one photo and ask for an analysis. Then do the same with the third level. Follow the difference in `run` in [MCPAnalysisController+Analysis.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Main/MCPAnalysisController+Analysis.swift).

**Tests:** [MCPSettingsTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/MCPSettingsTests.swift), [MCPAnalysisControllerTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/MCPAnalysisControllerTests.swift).

---

← Previous: [How it works]({{< relref "/docs/mcp/overview.md" >}}) · Next: [Tools]({{< relref "/docs/mcp/tools.md" >}}) →
