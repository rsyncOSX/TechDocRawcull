+++
weight = 50
author = "Thomas Evensen"
title = "Jobs and Shared Files"
linkTitle = "Jobs and Shared Files"
description = "How the helper and RawCull share jobs through files: locks, heartbeats, requests that can be repeated, and what happens when a program stops."
date = "2027-01-01"
lastmod = "2027-01-01"
tags = ["mcp", "files", "locks", "recovery"]
categories = ["technical details"]
mermaid = true
reviewed_commit = "de69823f0732a976e574f6198c9cd54f6dad11fb"
reviewed_version = "3.5.6"
reviewed_build = 499
reviewed_on = "2027-01-01"
review_scope = "Written from the MCP helper and controller source at 3.5.6 build 499. The MCP source is unchanged in build 500."
+++

**You will learn** how two programs can share work through a folder, and how the work survives when one of them stops.

**Read these files in order:** [AnalysisJob.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/Tools/RawCullMCP/Sources/RawCullMCP/AnalysisJob.swift), [AnalysisJobStore.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/Tools/RawCullMCP/Sources/RawCullMCP/AnalysisJobStore.swift), [CatalogSetupStore.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/Tools/RawCullMCP/Sources/RawCullMCP/CatalogSetupStore.swift), [AnalysisJobStore+FollowUps.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/Tools/RawCullMCP/Sources/RawCullMCP/AnalysisJobStore+FollowUps.swift), [MCPAnalysisController+Analysis.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Main/MCPAnalysisController+Analysis.swift).

## The problem

The helper and RawCull start and stop independently. There may be several helpers, one for each chat. Each can be stopped at any moment, also in the middle of a write.

Three questions need an answer every time:

- Is the file complete, or is someone writing it now?
- Is the job being worked on, or did the worker disappear?
- Is this a new request, or an old one sent again?

## The folder

Both programs belong to the same *app group*, and macOS gives them one shared folder:

| File | Contains |
| --- | --- |
| `catalog-grant.json` | The saved permission and the photo list. No file means no permission |
| `analysis-job.json` | The one analysis: state, progress and, at the end, the bursts |
| `analysis-job.lock` | Empty. Held while someone changes a file |
| `analysis-worker.lock` | Empty. Held as long as RawCull works |
| `catalog-setup/` | Requests for a folder, one file each |
| `follow-up-source.json` | Which photos the analysis used, for assessments |
| `follow-up-requests/` | Assessments and their results |
| `follow-up-host.json` | Which RawCull is running, and when it last said so |
| `follow-up-disabled` | If it is there, assessments are turned off |

One thing is *not* there: the bookmarks that open your folders. They are in RawCull's own preferences, where the helper can't reach them. `follow-up-source.json` has file paths *relative* to the folder, and no tool gives them out.

## A job from start to end

```mermaid
stateDiagram-v2
    [*] --> queued: helper writes the job
    queued --> running: RawCull takes it
    queued --> failed: not taken in 2 minutes
    queued --> cancelled: client cancels
    running --> completed: bursts saved
    running --> failed: an error, or RawCull disappeared
    running --> cancelled: client cancels, or RawCull quits
```

There is one job at a time, and one place for it. A new job replaces the old, with its result and its assessments. This is simple to understand and to clear away. The price is that an older analysis can't be read again.

RawCull looks for work once a second. It compares the file's identity and change time first, so a second without news costs almost nothing.

## One change at a time

All changes go through `withLock`, which takes `analysis-job.lock`:

```swift
guard flock(descriptor, LOCK_EX | LOCK_NB) == 0 else {
    ...
    throw StoreError.busy
}
```

`LOCK_NB` means *don't wait*. RawCull does this on the main actor, and must not stand still because a helper has the lock. It tries again every 50 milliseconds for two seconds while a job runs. The helper doesn't wait. It answers *busy, retry this call*.

The files themselves are written with `.atomic`: first to a new file, which then takes the old one's place. A reader sees the old or the new, never half of one. So reading often needs no lock.

## Who is working

How can the helper know that RawCull still works, and hasn't crashed? A state of `running` in a file says only what was true when it was written.

RawCull holds the second lock, `analysis-worker.lock`, as long as it works. macOS releases a lock when the program ends, *however* it ends. So the question becomes simple: try to take the lock. If you get it, nobody is working, and a job that says `running` can be marked `failed`.

The lock is held by an object, `WorkerLease`, which closes it when the object goes away. The code says `withExtendedLifetime(lease)` so that the compiler doesn't release it too early.

There is also a **heartbeat**: a time that is updated each second. If it is more than 45 seconds old while the lock is held, the client is told that RawCull is alive but silent. The clock used stands still while the Mac sleeps, so closing the lid isn't taken for a crash.

## The same request again

A client that got no answer sends the request again. For that not to start new work, each request is remembered:

| Request | Remembered | How long |
| --- | --- | --- |
| A folder | One file each in `catalog-setup/` | Answers the same for 24 hours. After that it is refused, as long as its file is kept: at most 7 days |
| Analysis | The current job, and the IDs of the last 128 it replaced | Until a folder request starts a new job, or access is revoked or authorized again in Settings |
| Assessment | One folder each in `follow-up-requests/` | The result for 24 hours, the request for 7 days |

After you answer, the folder's path isn't kept in a request. A SHA-256 *digest* of it is saved instead. That is enough to see that a repeated request has the same text.

## Asking too often

A model that is told no may simply ask again, and again. Each time a dialog opens on your screen. So each **Deny** within 15 minutes makes the wait longer:

| Denials | 1 | 2 | 3 | 4 | 5 | 6 or more |
| --- | --- | --- | --- | --- | --- | --- |
| Wait, seconds | 10 | 20 | 40 | 80 | 160 | 300 |

The client is told how long it must wait.

## Assessments

An assessment is about photos from an analysis, perhaps hours later. Are they still the same photos? When the analysis is saved, `follow-up-source.json` keeps each photo's path, size and date. Before a photo is read, `resolve` checks that

- the path doesn't lead out of the folder, not even through a link;
- it is an ordinary file;
- size and date are unchanged.

If not, that photo gets `unreadablePhoto`, and the others continue.

The file is written *before* the finished job, under the same lock. If RawCull stops between the two, there is a source with no finished job, and it isn't used. The other way round would be a finished job that promises something missing.

## When something goes wrong

| Problem | How it is handled |
| --- | --- |
| You quit RawCull during a job | The job is `cancelled`, with the message *RawCull quit* |
| RawCull crashes or is forced to quit | macOS releases the lock. The analysis is marked `failed`, an assessment `interrupted` |
| The helper stops | Nothing happens to the job. A new helper can read it |
| You quit while the dialog is open | The request waits. Ask again within ten minutes, and the dialog comes back |
| The job file is damaged | It is renamed to `analysis-job.damaged`, and a new job can start. If RawCull is working, it is left alone |
| One request or assessment is damaged | That one is dropped. The others work |
| A job file from a newer version | Not touched. The client is told to use the helper from the current RawCull |
| Assessment files are too large | The size is checked before reading: 16 KB for a result, 16 MB for the source |
| Folder or settings change during an analysis | The job fails and says why. A result that mixes two settings is never shared |

## Testing without waiting

`MCPAnalysisController` gets its surroundings from outside, as `MCPAnalysisEnvironment`: the folder, the preferences, the clock and the way a dialog is shown. A test gives it a temporary folder and its own clock, and calls `tick()` to move the job one step. Ten minutes pass in no time.

The stores take the time as an argument, `now:`, for the same reason.

## Rules to keep

- Change a file only with the lock, and write it whole.
- Never wait for a lock on the main actor.
- Don't believe a state in a file. Ask the lock if anyone is working.
- Check the permission again under the lock, just before a result is published. You may have revoked it during the work.
- Write what a result depends on before the result itself.
- Leave files from a newer version alone.

## Try it

Start an analysis of a large folder from a client, and force RawCull to quit. Ask for the status. What does the answer say, and which line wrote it? Look for `expireInterruptedJob`.

**Tests:** [MCPJobLifecycleTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/MCPJobLifecycleTests.swift), [MCPAnalysisControllerTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/MCPAnalysisControllerTests.swift), [SetupStoreTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/Tools/RawCullMCP/Tests/RawCullMCPTests/SetupStoreTests.swift).

---

← Previous: [Inside the server]({{< relref "/docs/mcp/server.md" >}})
