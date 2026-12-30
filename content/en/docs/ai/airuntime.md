+++
weight = 20
author = "Thomas Evensen"
title = "The RawCull AI Runtime"
linkTitle = "AI Runtime"
date = "2026-09-03"
lastmod = "2026-12-30"
description = "Runtime ownership, model activation, preset admission, inference sharing and Vision scheduling in RawCull."
tags = ["ai", "architecture", "runtime", "swift", "dependency-injection", "review"]
categories = ["technical details"]
mermaid = true
reviewed_commit = "de69823f0732a976e574f6198c9cd54f6dad11fb"
reviewed_version = "3.5.6"
reviewed_build = 499
reviewed_on = "2026-12-30"
review_scope = "Read in full against the source at 3.5.6 build 499 and rewritten as a learning chapter. Earlier reviews are in the review record."
+++

**You will learn** how models that take gigabytes are found, checked, shared by many features and replaced while the app runs.

**Read these files in order:** [RawCullIntelligenceRuntime.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Intelligence/Composition/RawCullIntelligenceRuntime.swift), [RawCullAIModelRuntime.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Intelligence/Composition/RawCullAIModelRuntime.swift), [CombinedReviewLease.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Intelligence/CombinedReview/Storage/CombinedReviewLease.swift), [QwenInferenceRuntime.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Intelligence/Qwen/QwenInferenceRuntime.swift).

## The problem

Three things make models harder than ordinary code:

- They **come and go**. You can download or remove one while the app is running.
- They are **slow to check and load**. The window can't wait.
- They are **large**. Two at the same time may be more than the Mac has room for.

## Two objects with different lives

| | Question | Lives |
| --- | --- | --- |
| `RawCullAIModelRuntime` | Which models can be used *right now*? | The app; its content changes |
| `RawCullIntelligenceRuntime` | Which features does the app have? | The app; never replaced |

Why not one? A view watches a *feature*, for example similarity. If the feature were created again each time a model changed, the view would go on watching the old one, and progress would be lost. So the feature stays, and only the service inside is replaced.

```mermaid
flowchart TD
    App["RawCullApp"] --> R["RawCullIntelligenceRuntime"]
    R --> M["RawCullAIModelRuntime"]
    R --> S["Similarity"]
    R --> T["Semantic search"]
    R --> C["AI Review"]
    M --> V["Vision"]
    M --> CL["CLIP"]
    M --> SA["SAM 3"]
    M --> Q["Qwen"]
```

## From start to ready

1. **At once:** all objects are created. No model is loaded. Vision is ready, the others are *checking*.
2. **The window opens.** You can work.
3. **In the background:** `settingsModel.refresh()` finds the installed models and checks them.
4. **When they are approved,** a new configuration is published, and for example CLIP takes over from Vision.

One detail in step 1 is easy to get wrong. AI Review doesn't get a *backend*, but a **function that makes one**:

```swift
combinedReviewFeature = CombinedReviewFeature { [weak modelRuntime, weak settingsModel] in
    guard let modelRuntime else { throw ReviewRunError.modelUnavailable }
    ...
    return try CombinedReviewLiveBackend(...)
}
```

The function runs when a review starts. If the backend had been made in step 1, it would have remembered "no models installed" for as long as the app was open.

## The states of a model

| State | Meaning |
| --- | --- |
| `checking` | Not known yet |
| `available` | Checked and usable |
| `missing` | Not found |
| `invalid` | Found, but damaged or can't be loaded |
| `unavailable` | Can't be offered, for another reason |

*Missing* and *invalid* need different actions from you: download, or remove and download again. That is why there isn't just one "no".

Checking files of several gigabytes takes time. `RawCullAIModelResourceManager`, an actor, remembers the names, sizes and dates of the files. If they are the same as last time, the old answer is used.

## Applying a configuration

Settings never says "now use CLIP" to one feature after the other. It sends one complete **configuration** with a number:

| Part | Purpose |
| --- | --- |
| **Revision**: 7, 8, 9 … | Which is the newest? An older one is thrown away |
| **Identity**: descriptors of the models | Has anything really changed? If not, do nothing |

You need both. The number alone would restart work for nothing, and the identity alone couldn't stop an old answer that comes late.

**Example.** You turn CLIP off and on again quickly. Three configurations are on their way: 7 (CLIP), 8 (Vision), 9 (CLIP). If 9 arrives before 8, then 8 is dropped as too old. The result is CLIP, as you chose last.

`apply(configuration:)` compares part by part, and replaces only what differs. A new similarity service cancels burst analysis, because the old distances don't count any more. Semantic search is left alone.

### An unchanged refresh leaves a running task alone

The settings window checks the models every time it opens. That once stopped a running AI job, only because you looked at the settings.

Now `RawCullAISettingsModel` remembers which locations it sent last. If they are the same and an AI job is running, it doesn't touch the models. If a location *did* change, the job is stopped and waited for before the model is replaced.

## Qwen model lifetime

Loaded, Qwen takes several gigabytes. So it is loaded late and released early:

| Event | What happens |
| --- | --- |
| The files are checked | Nothing is loaded |
| First question | Loaded |
| Next question | The same model, with a fresh conversation |
| Ten minutes without questions | Released |
| The Mac is short of memory | Released if idle for 30 seconds or more |
| Another version of the files | Running answers are cancelled and dropped |

Each question has its own conversation. Otherwise the answer about photo 2 could be coloured by what was said about photo 1.

## Shared inference: the lease and the generation gate

There are two locks. They protect different things:

| | Like | Holds for | Used by |
| --- | --- | --- | --- |
| `CombinedReviewLease` | Booking the meeting room | A whole job, perhaps an hour | AI Review, burst comments, soft frames, MCP |
| `QwenGenerationGate` | Taking turns to speak | One answer | Everybody who asks Qwen |

The lease makes sure that only *one* large job runs. While it is held, the other buttons are disabled with an explanation.

**Why the gate, when `QwenInferenceRuntime` is an actor?** Because an actor lets others in at every `await`. While the first question waits for the model, a second could start. The gate keeps a queue: first come, first served, and a cancelled question leaves it.

### Cancel is a request

When a job is cancelled, the lease is *not* released at once. The job releases it itself, when it has really stopped. Otherwise the next job could load SAM 3 while the last answer from Qwen was still being made.

Whoever wants to replace a model calls `invalidateAndWait()`: ask the job to stop, and *sleep until it has*.

### The job that stopped itself

Here is a real error, and a good exercise. A job takes the lease and finds that the models aren't checked yet. It asks for a refresh. A refresh stops the one who has the lease ... which is the job itself.

The solution is to let the refresh know *who is asking*:

```swift
@TaskLocal private static var refreshingOwner: UUID?

func refreshModels(for owner: UUID, _ refresh: @MainActor () async -> Void) async {
    await Self.$refreshingOwner.withValue(owner) {
        await refresh()
    }
}
```

A **task-local** value follows the call through every function it calls, without being a parameter in each. When the refresh comes to the lease, the lease sees that the owner itself is asking, and lets it go on. A refresh from the settings window has no such value, and still stops the job.

Why not refresh first and take the lease afterwards? Then another job could take it in between.

### Eye state steps aside

[Eye state]({{< relref "/docs/ai/eye-state.md" >}}) also asks Qwen, but never takes the lease: it is a small helper, not a job. When somebody takes the lease, eye state is paused, and uses the shape of the eye instead.

## Where the work runs

| Part | Where |
| --- | --- |
| Settings, features, progress | Main actor |
| Checking files | One actor per model |
| Running CLIP and SAM 3 | Actors in PhotoAIKit |
| Running Qwen | `QwenInferenceRuntime`, an actor |
| Vision | One queue for the whole app |

The main actor decides and shows. It never computes.

## Late answers

Cancelling is a request, so late answers always come. Each has its own guard:

| Guard | Stops |
| --- | --- |
| `refreshGeneration` | An old check that finishes after a new one |
| Configuration revision | An old choice that arrives late |
| `modelGeneration` in Qwen | An answer from a removed model |
| Files' fingerprints in a review | A result about a photo that was changed |
| `isStillCurrent` in a burst job | Comments on bursts that no longer exist |

## When something is missing

A choice *before* the work may fall back: without CLIP, Vision is used. Work that has *begun* may not. Half a folder from CLIP and half from Vision could not be compared.

| Missing | Result |
| --- | --- |
| CLIP | Vision groups the bursts. No search by text |
| SAM 3 | No soft-frame check and no *Focus check* |
| Qwen | No comments, no *Describe* or *Full* |

## Rules to keep

- Keep features; replace services.
- Take the lease before you load a large model, and release it when you have *stopped*.
- Compare revision for order and identity for change.
- Check your generation after each `await`.
- Fall back before the work, never during it.

## Try it

1. Set a breakpoint in `RawCullIntelligenceRuntime.apply`.
2. Turn CLIP off in **Settings → AI**.
3. Compare the two identities. Which lines differ?
4. Follow the call to `replaceSimilarityService`. What is cancelled first, and why?

**Tests:** [RawCullIntelligenceRuntimeTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/RawCullIntelligenceRuntimeTests.swift), [RawCullAIModelRuntimeTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/RawCullAIModelRuntimeTests.swift), [QwenFeatureTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/QwenFeatureTests.swift), [BurstBatchAssessmentTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/BurstBatchAssessmentTests.swift).

---

← Previous: [AI Models in RawCull]({{< relref "/docs/ai/aiinrawcull.md" >}}) · Next: [Semantic Search]({{< relref "/docs/ai/semantic-search.md" >}}) →
