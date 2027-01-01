+++
weight = 30
author = "Thomas Evensen"
title = "The MCP Tools"
linkTitle = "Tools"
description = "All fourteen tools of the RawCull MCP server: arguments, answers, page sizes, limits and error codes."
date = "2027-01-01"
lastmod = "2027-01-01"
tags = ["mcp", "tools", "reference"]
categories = ["technical details"]
reviewed_commit = "de69823f0732a976e574f6198c9cd54f6dad11fb"
reviewed_version = "3.5.6"
reviewed_build = 499
reviewed_on = "2027-01-01"
review_scope = "Written from the MCP helper and controller source at 3.5.6 build 499. The MCP source is unchanged in build 500."
+++

**You will learn** which tools the server has, what each needs, and what it answers.

**Read these files in order:** [ToolHandlers.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/Tools/RawCullMCP/Sources/RawCullMCP/ToolHandlers.swift), [AnalysisTools.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/Tools/RawCullMCP/Sources/RawCullMCP/AnalysisTools.swift).

You rarely need the names. The client chooses tools from their descriptions. This page is for those who write a script, or want to know what a client is allowed to do.

## The usual order

1. `request_catalog_setup` starts the work, after your permission.
2. `get_catalog_setup_status` gives a `catalogId` and a `jobId`.
3. `get_analysis_status`, until the state is `completed`.
4. `list_bursts`, page by page.
5. `start_photo_assessment` for a burst, if you want a closer look.

If the folder already has a saved permission, `list_catalogs` and `start_catalog_analysis` can replace the first two steps.

## Read what is saved

These four work while RawCull is closed. So does reading a finished result.

| Tool | Needs | Answers |
| --- | --- | --- |
| `rawcull_status` | | Version, app build, the list of tools, and whether photo assessments are on |
| `list_catalogs` | | The folder with saved permission: ID, name, and what is allowed. Empty if there is none |
| `catalog_summary` | `catalogId` | Number of photos, first and last date, photos per camera, and what the last analysis covered |
| `list_photos` | `catalogId`, and if wanted `limit`, `cursor` | File name, date and camera for each photo |

They read the list as it was when it was saved, not the folder as it is now. `snapshotAt` says when.

## Ask for a folder

| Tool | Needs | Answers |
| --- | --- | --- |
| `request_catalog_setup` | `catalogHint`, `jobType`, `requestId` | A state, and the IDs when the job is queued |
| `get_catalog_setup_status` | `requestId` | The same |

- `catalogHint` is a folder name or a full path, at most 512 characters (Unicode scalars).
- `jobType` is always `burstAnalysis`. It leaves room for other kinds later.

| State | Means |
| --- | --- |
| `pendingApproval` | Waiting for you |
| `queued` | Approved. Continue with `get_analysis_status` |
| `denied` | You said no, or closed the dialog |
| `failed` | It couldn't be done. `message` says why |

`queued` doesn't change when the analysis is finished. The setup has done its part, and the job has its own status.

## Analyse bursts

| Tool | Needs | Answers |
| --- | --- | --- |
| `start_catalog_analysis` | `catalogId`, `requestId` | The job. Its `jobId` is the `requestId` you sent |
| `get_analysis_status` | `catalogId`, `jobId` | State, stage, counts, and coverage at the end |
| `cancel_analysis` | `catalogId`, `jobId` | The job. Ask for the status until it says `cancelled` |
| `list_bursts` | `catalogId`, `jobId`, and if wanted `limit`, `cursor` | Ranked bursts |

The states are `queued`, `running`, `completed`, `cancelled` and `failed`.

**Coverage** tells how much of the folder the result stands on. Photos that were left out are counted by reason in `skippedByReason`: `missingSharpness`, `missingSimilarity`, `missingSharpnessAndSimilarity` or `notGrouped`. A client should mention them. *"No bursts"* means little if half the photos couldn't be read.

One burst from `list_bursts` (shortened):

```json
{
  "id": "2222…:3333…:0",
  "frameCount": 3,
  "recommendedPhotoId": "2222…:2",
  "alternatePhotoId": "2222…:1",
  "confidence": "high",
  "candidates": [
    {"photoId": "2222…:2", "name": "DSC0419.ARW", "score": 0.91},
    {"photoId": "2222…:1", "name": "DSC0418.ARW", "score": 0.78}
  ]
}
```

`candidates` has at most five frames, with the recommended and the alternate first. `frameCount` is the real size of the burst.

## Look closer

| Tool | Needs | Answers |
| --- | --- | --- |
| `start_photo_assessment` | `catalogId`, `sourceJobId`, `requestId`, `rubric`, and *one* of `burstId` or `photoIds` | State |
| `get_photo_assessment_status` | `requestId` | State, and an error code if it failed |
| `get_photo_assessment_result` | `requestId` | Scores and texts |
| `cancel_photo_assessment` | `requestId` | State |

The states are `queued`, `running`, `completed`, `cancelled`, `interrupted` and `failed`. The arguments, an example and the time limit are in [AI Assessment]({{< relref "/docs/ai/aiassessment.md" >}}#from-an-ai-client).

## Pages

Long lists come in pages. Send `nextCursor` from one answer as `cursor` in the next, until it is `null`.

| Tool | Normal page | Largest |
| --- | --- | --- |
| `list_photos` | 50 | 100 |
| `list_bursts` | 10 | 25 |

A cursor has the catalog ID in it, and for `list_bursts` the job ID too. A cursor from an old job is therefore refused. It can't return a page from another result.

## The same request again

Three tools start something: `request_catalog_setup`, `start_catalog_analysis` and `start_photo_assessment`. All need a `requestId`, a UUID that the client makes itself.

| The client sends | RawCull answers |
| --- | --- |
| The same ID and the same arguments | The first request, as it is now. No new work |
| The same ID with other arguments | An error |
| A new ID | New work, if nothing else is running |

**Example.** The connection breaks just after `start_catalog_analysis`. Did the request arrive? The client doesn't need to know. It sends the same again, and gets the running job or starts it.

## Limits

| What | Limit |
| --- | --- |
| Folders with saved permission | 1 |
| Analyses or assessments at a time | 1 |
| Shared analysis results | The last one |
| Time to answer a permission dialog | 10 minutes |
| Time before RawCull must pick up a job | 2 minutes |
| Photos in one assessment | 4, or the two best of a burst |
| An assessment can be read | 24 hours |
| Setup requests in a day | 128 |
| File names and ranking texts | Cut at 512 characters. Control characters become spaces |

## Errors

Wrong arguments give an ordinary answer with `isError: true` and a sentence that says what to do. The model can read it and try again. The assessment tools also give a code:

| Code | Means |
| --- | --- |
| `invalidRequest` | An argument is missing or has the wrong form |
| `invalidTarget` | The photos or the burst aren't in that analysis |
| `conflictingReplay` | The ID was used with other arguments |
| `permissionRequired` | The folder isn't approved |
| `assessmentDisabled` | Turned off in Settings |
| `incompatibleApp` | The right RawCull isn't running, or the server isn't inside an app |
| `staleSource` | The analysis was replaced, cleared or is too old |
| `expiredResult` | More than 24 hours have passed |
| `resultTooLarge`, `invalidResult` | The saved result can't be used |
| `unavailable` | No such assessment, or it isn't finished |
| `storageError` | The shared folder couldn't be read |
| `busy` | Something else is running. Try again |

An assessment that *started* can also fail. The status then has one of these codes:

| Code | Means |
| --- | --- |
| `busy` | RawCull was doing something else |
| `pickupTimeout` | RawCull didn't pick it up within two minutes |
| `executionTimeout` | It took too long |
| `modelUnavailable` | Qwen isn't installed |
| `modelChanged` | The model was replaced during the work |
| `reauthorizationRequired` | RawCull has lost access to the folder |
| `allPhotosFailed` | None of the photos could be assessed |
| `assessmentFailed` | Anything else |

The codes in the second table are sent as they are written in `MCPAssessmentStopReason`, except `pickupTimeout`, which the store sets. Clients and scripts may depend on them, so they must not be renamed.

## Rules to keep

- A tool's description is part of its interface. The model reads it, and nothing else, before it chooses.
- Refuse unknown arguments. A misspelled `limit` that is ignored is hard to find.
- Say in the error what to do next.
- Mark what a tool does: `readOnlyHint` for those that only read, `destructiveHint` for those that replace a result or stop a job.

## Try it

Read the description of `list_bursts` in `AnalysisTools.swift`. It tells the client how to order bursts by confidence. Why is that written there, and not in this book?

**Tests:** [ToolHandlerTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/Tools/RawCullMCP/Tests/RawCullMCPTests/ToolHandlerTests.swift).

---

← Previous: [Connect a client]({{< relref "/docs/mcp/connect.md" >}}) · Next: [Inside the server]({{< relref "/docs/mcp/server.md" >}}) →
