+++
weight = 20
author = "Thomas Evensen"
title = "The RawCull AI Runtime"
linkTitle = "AI Runtime"
date = "2026-09-03"
lastmod = "2026-12-19"
description = "Runtime ownership, model activation, preset admission, inference sharing and Vision scheduling in RawCull."
tags = ["ai", "architecture", "runtime", "swift", "dependency-injection", "review"]
categories = ["technical details"]
mermaid = true
reviewed_commit = "d899e03620a101804e97788cdf5141a64b5f1d4d"
reviewed_version = "3.5.5"
reviewed_build = 495
reviewed_on = "2026-12-23"
review_scope = "Checked against 3.5.5 build 495 at d899e036: build 495 changes, names, source links and package versions, and moved into the new structure; not re-read claim by claim. Before that: Checked against 3.5.4 build 492 at 09d7be69: the head request to SAM 3. Before that: Checked against 3.5.4 build 491 at 074359db: users of SAM 3 and saved AI comments. Before that: Checked against 3.5.4 build 487 at 55f630d6: Qwen lifetime, the generation queue and provider retry. Before that: Checked against 3.5.4 build 486 at fff584d1: the soft-frame check as a user of SAM 3 and the lease. Before that: Delta-verified against 3.5.4 build 485 at 61b8a2b9 (re-ranking after Re-score): nothing this page describes changed. Before that: Checked against 3.5.4 build 484 at 562f4350: sharpness scoring as a second user of SAM 3. Before that: Delta-verified against 3.5.4 build 483 at ea6a14db (scoring size, review marks, one-click burst actions, burst labels): nothing this page describes changed. Before that: Delta-verified against 3.5.4 build 482 at 02d117d4 (People Ranking for groups): nothing this page describes changed. Before that: Delta-verified against 3.5.4 build 481 at aae5c498 (review fixes and the SimilarityScoringModel refactor): nothing this page describes changed. Before that: Checked against 3.5.4 build 481: eye state is a Qwen caller outside the lease that the lease pauses, with its Settings toggle; the rest as reviewed at build 480."
+++

# The RawCull AI runtime

`RawCullApplicationState.live()` assembles the catalog workspace and long-lived intelligence services. `RawCullApp` holds the view model and intelligence runtime in SwiftUI state. The main view receives the similarity, semantic search, settings and Review features explicitly. Source code still uses the name `CombinedReviewFeature` for the feature behind the **AI Review** toolbar item. [RawCullApp](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Main/RawCullApp.swift) · [RawCullIntelligenceRuntime](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Intelligence/Composition/RawCullIntelligenceRuntime.swift)

The model runtime and the intelligence runtime are separate on purpose. The first one answers "which providers are valid right now?". The second one answers "which feature objects does the app keep for its whole lifetime?". Models come and go when the user downloads, removes or selects them. Feature objects do not.

| Lifetime | Owner | What it owns |
| --- | --- | --- |
| App | `RawCullAIModelRuntime` | Validated CLIP and SAM providers, Vision similarity, subject-mask stores and the Qwen inference actor |
| App | `RawCullIntelligenceRuntime` | Similarity and semantic search features, Review, settings and downloads, configuration revision, and Review Record navigation |
| App session | `BurstBatchAssessment` and `AIAssessmentNavigation` | Qwen batch task, its progress and the burst entries shown in AI Assessments. Since build 491 the entries are saved per catalog by `AICommentStore` |
| App session | `SoftFrameCheck` | SAM 3 task over one burst or many, its progress and the measured frames (build 486) |
| Review run | `CombinedReviewFeature` | Frozen inputs, model snapshots, task and lease, evidence, manifest and optional retained inputs |
| Displayed Review results | `ReviewSubjectMasks` | Lookup of a primary or highest-confidence retained mask for a catalog photo. Image loads verify the photo fingerprint. |

## Runtime topology

```mermaid
flowchart TD
    App["RawCullApp (@State)"] --> VM["RawCullViewModel"]
    App --> Runtime["RawCullIntelligenceRuntime"]
    App --> Batch["BurstBatchAssessment"]
    App --> Soft["SoftFrameCheck"]
    App --> Nav["AIAssessmentNavigation"]

    Runtime --> Models["RawCullAIModelRuntime"]
    Runtime --> Settings["RawCullAISettingsModel"]
    Settings --> Downloads["RawCullAIModelDownloadsModel"]
    Runtime --> Similarity["RawCullSimilarityFeature"]
    Runtime --> Semantic["RawCullSemanticSearchFeature"]
    Runtime --> Review["CombinedReviewFeature"]
    VM --> Similarity
    VM --> Semantic
    VM --> Masks["ReviewSubjectMasks"]
    Masks -. weak .-> Review

    Similarity --> Scoring["SimilarityScoringModel"]
    Semantic --> Scoring
    Scoring --> SemanticState["RawCullSemanticSearchModel"]

    Models --> CLIP["CLIP resource managers and providers"]
    Models --> SAM["SAM 3 resource manager and provider"]
    Models --> Qwen["QwenInferenceRuntime actor"]
    Models --> Vision["Vision similarity service"]

    Review --> Backend["CombinedReviewLiveBackend, built per run"]
    Backend --> Qwen
    Backend --> SAM
    Backend --> CLIP
    Batch --> Qwen
    Review --> Lease["CombinedReviewLease.shared"]
    Batch --> Lease
```

Solid arrows mix ownership and use. The dashed arrow is a weak reference. Similarity, semantic search and the view model refer to the *same* scoring model and feature instances. Debug assertions in `RawCullApplicationState.make` check this, because a second instance would have its own tasks, progress, artifacts and observation.

Two things in the model runtime look more active than they are. The subject-mask stores, `subjectMaskRepository` and `sam3Segmentation` are rebuilt when the SAM provider changes, but no feature reads them at this revision. Review builds its own `ObjectSegmentationService` through `combinedSegmentationService()` with an empty store list and an eight-instance limit, and keeps masks in its own artifact store. From that older pipeline Review uses only `sam3Configuration.modelIdentity`, which becomes part of the saved SAM snapshot.

The soft-frame check is the second user of SAM 3. `subjectOutlineFinder()` wraps the same provider in its own `ObjectSegmentationService` (2,048 px, four instances, no stores) as a `SAM3SubjectOutlineFinder` in [RawCullAIModelRuntime](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Intelligence/Composition/RawCullAIModelRuntime.swift). `RawCullApplicationState.make` hands it to [SoftFrameCheck](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Intelligence/SoftFrameCheck/SoftFrameCheck.swift) as a `SubjectOutlineAccess` with three closures: whether the model is known to be missing, the finder itself, which refreshes the model check first if it has not finished, and `modelIdentity`, which names the installed pack for saved results. The finder has two calls: `outline(in:)` tries the concepts "bird" and then "animal", and `head(in:)`, since [549a07e2](https://github.com/rsyncOSX/RawCull/commit/549a07e248d9d2cae9ee3bba8f62a5e77e47944d), asks for "head". So SAM 3 runs two or three times per photo. The closures also read the observable settings model, so views update when the pack is installed or removed.

The check holds the lease and wraps the finder in `refreshModels(for:)`, because asking for it can start the refresh that stops the lease owner. `BurstWorkflowController.bind(softFrameCheck:)` connects it to the burst rankings; the controller holds it weakly. The app, an AI comments run and an MCP assessment all use this one instance. From build 484 until 19 December 2026 sharpness scoring was another user, without the lease; that was removed in [fe0e264a](https://github.com/rsyncOSX/RawCull/commit/fe0e264a42f540982a2acf15dadcf86fcf28077b). [Check a burst for soft frames]({{< relref "/docs/bursts/checks.md" >}}#check-a-burst-for-soft-frames)

## Construction, step by step

`RawCullApplicationState.live()` creates a default `RawCullAIModelRuntime` and calls `make(...)`. Tests call `make` directly with substitute stores, preferences and download coordinators.

**Phase 1. The model runtime does only bounded, synchronous work.** It creates one resource-manager actor per model (SAM 3, DataComp CLIP, OpenAI CLIP) with no candidate URL yet, one Vision backend with the app's serializer, the mask stores, a placeholder `UnavailableSegmentationProvider`, and a first capability snapshot in which Vision is available and every model is `checking`. No model engine is loaded here.

**Phase 2. `make` assembles the stable graph** in this order:

1. `RawCullAIModelDownloadsModel` from the runtime's paths and the production catalog.
2. `RawCullAISettingsModel` from the model runtime, downloads model and user defaults. It reads the saved CLIP and segmentation choices.
3. A synchronous revision-0 configuration. Nothing is validated yet, so this normally selects Vision.
4. One `SimilarityScoringModel` from that configuration, then `RawCullSimilarityFeature` and `RawCullSemanticSearchFeature` around it.
5. `ReviewSubjectMasks`, then `RawCullViewModel` with those exact instances.
6. `RawCullIntelligenceRuntime`, which constructs `CombinedReviewFeature` with a backend *factory* rather than a backend, and sets the 16 GB and 32 GB memory messages.
7. The weak callbacks: semantic search to `CatalogController`, settings to the runtime, subject masks to Review. Binding settings publishes the first configuration, so it happens after every receiver exists.

**Phase 3. Validation happens later.** `RawCullApp` starts `settingsModel.refresh()` from the main window's `.task`. The app is usable with Vision similarity while disk checks run.

The factory in step 6 matters. A backend captures provider values for one run, so it must be built at the moment a run starts. If Review stored a backend at launch, it would hold "no models installed" for the whole session.

[RawCullIntelligenceRuntime](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Intelligence/Composition/RawCullIntelligenceRuntime.swift) · [RawCullAIModelRuntime](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Intelligence/Composition/RawCullAIModelRuntime.swift) · [RawCullApp](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Main/RawCullApp.swift)

## From settings to a running Review

1. Settings validates installed model locations and publishes a complete configuration. The runtime compares its revision with the last accepted revision. Equal or older revisions leave the active services in place.
2. A newer revision with identical descriptors advances the revision alone. Changes to similarity or semantic identity replace those services independently. A segmentation change selects the provider through the model runtime.
3. The Review backend factory reads the currently available Qwen URL, the SAM object-instance segmenter, and the CLIP provider and location. The preset determines which model snapshots the run requests. Qwen validation checks encoder capability and bundle identity for a Qwen preset. Focus check can construct a backend with no Qwen URL.
4. After admission, the feature holds the shared lease, retains access to selected files, freezes their fingerprints and persists the initial work manifest. Resume uses the original snapshot. A provider or file change can make work incompatible.
5. The record window reads the same feature and navigation selection as the main workspace. Opening it does not create another run. The old SAM/CLIP, Qwen and Objects tab controllers have been removed. At startup the model runtime attempts to remove the obsolete Objects mask directory.

[RawCullAIModelRuntime](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Intelligence/Composition/RawCullAIModelRuntime.swift) · [CombinedReviewLiveBackend](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Intelligence/Composition/CombinedReviewLiveBackend.swift) · [CombinedReviewFeature](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Intelligence/CombinedReview/CombinedReviewFeature.swift) · [CombinedReviewRecordWindow](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Views/AIAnalysis/CombinedReviewRecordWindow.swift)

For a debugger walkthrough of Full, including the precise instruction and pixel inputs at each provider boundary, see [Full Review execution]({{< relref "/docs/ai/full-review.md" >}}).

## Startup Refresh and Installed-Model Activation

The graph is usable immediately with Vision while disk checks happen later.
`RawCullApp` attaches the settings refresh to the main window's root view:

```swift
.task {
    await intelligenceRuntime.settingsModel.refresh()
}
```

The call path is:

```mermaid
sequenceDiagram
    participant View as Main window .task
    participant Settings as RawCullAISettingsModel
    participant Downloads as RawCullAIModelDownloadsModel
    participant Models as RawCullAIModelRuntime
    participant Resource as Resource-manager actors
    participant Runtime as RawCullIntelligenceRuntime

    View->>Settings: refresh()
    Settings->>Downloads: refresh()
    Downloads-->>Settings: applyManagedModelLocations(snapshot)
    Settings->>Models: applyManagedModelLocations(snapshot)
    Models->>Models: stop the lease owner and wait
    Models->>Models: validate or clear Qwen
    Models-->>Settings: Qwen status
    par model validation
        Settings->>Models: refreshCapabilities()
        Models->>Resource: load SAM 3 and both CLIP choices
    and saved evidence
        Settings->>Settings: scan burst caches
    end
    Models-->>Settings: capabilities
    Settings->>Runtime: apply(revisioned configuration)
    Runtime-->>Settings: current capabilities
```

### One complete location snapshot

`applyManagedModelLocations(_:)` is the only activation path for a complete set
of installed locations. It gives the current SAM and CLIP URLs to their resource
managers. A missing Qwen URL calls `qwenInference.clear()`; a present URL is
standardized and validated.

Before it touches anything, the method calls
`CombinedReviewLease.shared.invalidateAndWait()`. That asks a running Review,
burst batch or MCP assessment to stop and suspends until it has released the
lease. `refreshCapabilities()` does the same. Model replacement therefore never
runs underneath active inference. The one exception is a run that refreshes the
models itself before its first inference, described under
[the lease](#shared-inference-the-lease-and-the-generation-gate).

Using a complete snapshot avoids a transient mixture such as “new CLIP, old
SAM, removed Qwen still active.” Every invocation describes one model-install
state.

### An unchanged refresh leaves a running task alone

The Settings tabs refresh every time they appear: the AI tab, the model
downloads list and the Cache tab all call `refresh()`. Up to build 478 each of
those reapplied the locations, so opening Settings during an AI assessment
stopped the lease owner and revalidated Qwen, which unloaded it.

Since build 480 `RawCullAISettingsModel` remembers the locations it last handed
to the model runtime, after `applyManagedModelLocations` returned. When the new
snapshot equals them and `CombinedReviewLease.shouldDeferUnchangedModelRefresh`
is true, Settings only rescans saved burst evidence and returns. That property
is true when the lease is held and the current task is not the owner's own
refresh, so a run that refreshes for itself still applies the models. A changed
location, or a refresh with no AI task running, takes the full path. The
deferral holds for any lease owner: Review, the burst batch and an MCP
assessment.

### Generation-gated refresh

Settings increments `refreshGeneration` before beginning work. The generation
is checked after Qwen validation and after the concurrent capability/evidence
work. A later refresh therefore supersedes an earlier one; the earlier result
cannot publish merely because its disk work finished last.

The `defer` that clears `isScanningSavedBurstData` also checks the generation,
so an obsolete refresh cannot hide the current refresh's progress indicator.

### Concurrent capability validation

`RawCullAIModelRuntime.refreshCapabilities()` starts SAM 3, DataComp CLIP, and
OpenAI CLIP loads with `async let`. Each resource-manager actor computes a
lightweight recursive metadata snapshot. When unchanged, the previous validated
capability/provider result is reused. Since build 487 a provider that failed to
initialize is tried again, without validating the unchanged bundle once more. When changed, PhotoAIKit validates the
bundle and constructs a provider.

After all three complete, the main-actor runtime atomically replaces its
provider dictionaries and resolved location dictionaries, translates package
statuses into RawCull statuses, builds semantic-search readiness separately,
stores one new capability snapshot, and activates the selected segmentation
provider.

## Applying a revisioned configuration

Settings never calls individual setters on the features. It builds one complete
`RawCullIntelligenceConfiguration`: a revision number, the similarity service,
the semantic capability and optional service, and the segmentation choice. Its
`identity` contains only descriptors. Concrete services stay on the main actor,
and the `Sendable` identity cannot carry a provider across an isolation boundary.

`RawCullIntelligenceRuntime.apply(configuration:)` then works in this order:

1. Reject a revision that is not newer than the last accepted one. An assertion
   catches a publisher that reuses one revision for two identities.
2. If the identity is unchanged, record the revision and stop. No work is reset.
3. If segmentation changed, ask the model runtime to select it.
4. If the similarity backend or accepted artifact backends changed, replace the
   service inside the existing `RawCullSimilarityFeature`.
5. If semantic capability or backend changed, replace that part alone.
6. Record the identity and revision, and return current capabilities.

Revision and identity solve different problems. The revision orders decisions,
so an older one cannot win by arriving late. The identity decides whether a
newer decision needs any work at all.

### What a replacement invalidates

`replaceSimilarityService` cancels and resets burst analysis through the weak
application context, installs the new service, cancels the running image
hydration, advances its generation, and rehydrates the open catalog for the new
descriptors. `replaceSemanticSearchConfiguration` does the same for semantic
artifacts with its own task and generation. Changing one concern does not
discard the other.

The feature object itself is kept. Rebuilding it would leave SwiftUI views
observing the old object while commands reached the new one, and would drop
progress, hydrated artifacts and task handles that are still valid.

## Capability State Is More Than “Loaded”

`RawCullAICapabilityStatus` distinguishes:

| State | Meaning |
| --- | --- |
| `checking(expectedLocations:)` | Validation is pending. |
| `available(location:)` | Bundle validation and provider construction succeeded, or an always-available service such as Vision is ready. |
| `missing(expectedLocations:)` | No candidate bundle was found. |
| `invalid(location:reason:)` | A candidate exists but validation or provider construction failed. |
| `unavailable(reason:)` | The runtime cannot offer the capability for another explicit reason. |

CLIP model availability and semantic-search readiness are separate. A provider
must expose the text/image contracts before semantic search is `.ready`. Vision
remains a valid similarity service but can never satisfy semantic text search.

Qwen uses an internal `QwenModelStatus` with not-configured, checking,
available, missing, and invalid states. Settings translates it to the common
capability presentation and retains the validated Qwen status for the Review backend factory.

## Resource Managers and Their Cache

`RawCullAIModelResourceManager<Provider>` is an actor because filesystem
inspection, cryptographic bundle validation, and provider initialization must
not run on the main actor or race with a managed-location change.

The resource cache has two keys:

- `RawCullAIModelResourceSnapshot`, a sorted list of path, file kind, byte
  count, modification time, and symlink target; and
- the resulting capability, optional provider, and optional provider-init
  failure.

`setManagedCandidateURL` invalidates both when the URL changes. `load()` also
detects modifications within the same directory. The snapshot only decides
whether validation may be reused. PhotoAIKit's resolver remains responsible for
metadata, required files, asset extension, fingerprint, and checksum validity.

Bundle validity and provider construction are reported separately. A bundle can
be structurally valid yet fail to initialize its concrete runtime; RawCull maps
that case to `.invalid` with the provider error so Settings can explain the
actual stage that failed.

## Selecting the Similarity Runtime

`RawCullAIModelRuntime.similarityService(prefersCLIP:clipModel:)` has a strict
selection order:

1. If the user disabled CLIP, return the existing Vision service.
2. If the selected CLIP provider is absent, log the expected/resolved path and
   return Vision.
3. If the provider exists but its resolved location is missing, return Vision.
4. Otherwise return a new `RawCullCLIPSimilarityService` around the validated
   provider and supply a factory that can reconstruct a provider from the exact
   validated location for finite-vector recovery.

The service value can change while `RawCullSimilarityFeature` and
`SimilarityScoringModel` retain their identities. Backend descriptors determine
whether existing artifacts are still compatible.

Semantic search is constructed only from a currently validated CLIP provider.
The provider itself satisfies both `TextEmbeddingProviding` and
`ImageTextSimilarityComparing`, so `RawCullCLIPSemanticSearchService` can use
the same model identity as the cached image embeddings.

## Model identity at Review admission

The live Review backend accepts Qwen when the installed bundle hash and encoder contract match its expected configuration: a 448 × 448 stretch input, 196 image tokens and a 4096-token context. For CLIP it recognizes two bundle hashes and records the corresponding 224- or 256-pixel encoder geometry. An unrecognized CLIP hash leaves Review without CLIP relevance. The SAM entry records the segmenter identity and source-normalized mask preprocessing. A preset requests only its participating models. For example, Focus check skips Qwen bundle hashing entirely. [CombinedReviewLiveBackend](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Intelligence/Composition/CombinedReviewLiveBackend.swift)

The backend also stores a runtime-version string containing historical abbreviated revisions and the OS version. That string participates in saved evidence identity. Use the [application lockfile]({{< relref "/docs/reference/packages/_index.md" >}}) for the actual Swift package revisions in this build.

## Qwen model lifetime

Validation cancels active generation, advances the model generation, checks vision modality and retains a provider. The first request lazily constructs the vision-language model. Subsequent requests can reuse that model, each with a fresh session. A generation gate limits responses to one at a time. A request waiting for its turn rechecks its captured generation after admission. After model loading and response generation the actor checks cancellation and generation again before publishing text. [QwenInferenceRuntime](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Intelligence/Qwen/QwenInferenceRuntime.swift)

Build 487 changed two things ([7099ba1a](https://github.com/rsyncOSX/RawCull/commit/7099ba1a5bc2b50fdc8a1b87125555221fbf911e)):

- **Unchanged files keep the model.** `validate(url:)` compares a metadata snapshot of the
  bundle. If nothing changed, it returns at once and leaves the loaded model and any running
  generation alone.
- **An idle model is unloaded.** The loaded model takes several gigabytes. It is released ten
  minutes after the last generation. On a memory-pressure event it is released if it has been
  idle for at least 30 seconds. The provider stays, so the next request only loads the model again.

[QwenInferenceRuntime at build 487](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Intelligence/Qwen/QwenInferenceRuntime.swift)

## Shared inference: the lease and the generation gate

Two mechanisms protect different scopes. They are easy to confuse.

| Mechanism | Scope | Protects |
| --- | --- | --- |
| `CombinedReviewLease.shared` | Main actor, one whole run | Only one of Review, the in-app burst batch, the soft-frame check and an MCP assessment can own AI work. It also lets model replacement stop the owner, and pauses eye state's use of Qwen while held. |
| `QwenGenerationGate` | Inside the Qwen actor, one response | Only one generation runs at a time, across all callers. |

The gate is needed even though `QwenInferenceRuntime` is an actor. An actor
method that awaits gives up the actor, so a second `respond(to:)` call could
enter while the first is waiting for the model. Since build 487 `acquire()` parks
the caller on a continuation, and `release()` hands the gate to the one that has waited
longest. A cancelled caller leaves the queue. Before, waiting callers polled with short
sleeps, so the order was not fixed.

Cancelling the owner does not release the lease. The worker releases it in its
`defer`, when it has really stopped. `invalidateAndWait()` suspends on that
release and throws `CancellationError` if its own caller is cancelled.
`RawCullSimilarityFeature.index` and semantic search return early while the
lease is held.

Because a model refresh also goes through the lease, a run that *holds* the lease must
not start an ordinary refresh: it would stop the lease owner, which is the caller.
`BurstBatchAssessment.run` and the MCP follow-up both need a refresh after acquiring
the lease, if Qwen has no identity yet. Up to commit `5169ffd3` they called it directly
and so cancelled themselves.

[328b570b](https://github.com/rsyncOSX/RawCull/commit/328b570bf14d44bcf33efc58dc23da94bfadf439) fixes this and keeps the lease held. The caller wraps its
preparation in `lease.refreshModels(for: owner, …)`, which sets a `@TaskLocal` owner
for the duration:

```swift
func refreshModels(for owner: UUID, _ refresh: @MainActor () async -> Void) async {
    await Self.$refreshingOwner.withValue(owner) {
        await refresh()
    }
}
```

`invalidate()` and `invalidateAndWait()` do nothing when the current task's value
matches the lease owner. A task-local value suits this well. It follows the awaited
call chain through Settings and the model runtime without adding a parameter to every
method, including `async let` child tasks. A refresh started independently, for example
from Settings, does not see the value, so it still stops the run when the model
locations changed; an unchanged one is deferred, as described
[above](#an-unchanged-refresh-leaves-a-running-task-alone). An unstructured
`Task {}` created inside the scope would inherit it, and `Task.detached` would not. Moving the refresh ahead of `acquire` would also avoid the self-cancel, but
another AI run could then start in the gap.

A cancel ends the run, but since build 480 the burst batch keeps the plan and
the bursts it finished. **Continue** acquires the lease again with a new run ID
and assesses only the rest. It first rechecks the catalog and burst-analysis
generation, and discards the plan if they changed. See
[Burst Groups]({{< relref "/docs/bursts/checks.md" >}}#continue-a-cancelled-run).

Eye state in Burst Review (build 481) is a fourth Qwen caller, but it never
takes the lease. `RawCullAISettingsModel` publishes the validated Qwen runtime
and model name to `EyeStateQwenSource.shared` whenever the Qwen status changes,
and publishes `nil` when Qwen is unavailable. `acquire` pauses that source and
`release` resumes it, so eye state leaves Qwen to whichever task owns the lease.
A model handed out before a pause throws `Paused` on its next question; the
loader then returns the contour result without caching it. The toggle
**Settings › AI › Check eyes with Qwen** (UserDefaults key
`eyeStateChecksWithQwen`, on when absent) switches the source off entirely. Each
eye-state request still passes through `QwenGenerationGate`. See
[Close Up]({{< relref "/docs/bursts/closeups.md" >}}#eye-state-on-human-faces).
[EyeStateQwenSource](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Intelligence/EyeState/EyeStateQwenSource.swift)

The in-app batch and MCP follow-ups use `assessForMCP`, which binds each request
to one model generation, retries one invalid response, and throws
`modelChanged` if the model is replaced. MCP also has a cross-process worker
lock and authorization checks for shared jobs. A batch writes session entries
using the open catalog's access. MCP results use the job's catalog grant.

[CombinedReviewLease](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Intelligence/CombinedReview/Storage/CombinedReviewLease.swift) · [QwenGenerationGate](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Intelligence/Qwen/QwenGenerationGate.swift) · [QwenInferenceRuntime](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Intelligence/Qwen/QwenInferenceRuntime.swift) · [BurstBatchAssessment](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Model/ViewModels/BurstBatchAssessment.swift) · [MCPAnalysisController+FollowUp](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Main/MCPAnalysisController+FollowUp.swift) · [RawCullAISettingsModel](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Intelligence/ModelManagement/RawCullAISettingsModel.swift)

### What the interface disables during AI work

`RawCullMainView.toolbarIsDisabled` is true while Review, the burst batch *or* a soft-frame
check runs. The re-index and similarity actions in the burst list's **More** menu are also
disabled during a batch. These are conveniences. The lease and the
`isStillCurrent` check between bursts remain the real guards.

### Vision scheduling

Vision similarity has a different constraint. RawCull injects
`RawCullVisionWorkSerializer` into its feature-print backend. That adapter
forwards Vision request bodies to PhotoAnalysisKit's process-wide serial queue.
Waiting tasks suspend while the queue executes the blocking Vision request.
Image decoding still proceeds four wide. [Concurrency]({{< relref "/docs/speed/concurrency.md" >}})

## Where the work runs

| Component | Isolation | Why |
| --- | --- | --- |
| `RawCullAIModelRuntime`, `RawCullIntelligenceRuntime` | `@MainActor` | Publish capabilities and replace services used by observable features in one step |
| Settings, features, `CombinedReviewFeature`, `BurstBatchAssessment` | `@MainActor` | Own observable state, tasks and progress |
| `RawCullAIModelResourceManager` | actor | Serializes location and cache state, keeps filesystem work off the main actor |
| `CoreAICLIPProvider`, `CoreAISAM3Provider` | actors (PhotoAIKit) | Own lazily loaded engines and tokenizers |
| `QwenInferenceRuntime` | actor | Owns provider, loaded model and model generation |
| `ObjectSegmentationService` | actor (PhotoAIKit) | Coordinates concept inference for one service |
| `CombinedReviewLiveBackend` | nonisolated value | Captured providers are immutable for the run. Bundle hashing is `@concurrent`. |

The main actor coordinates. It does not hash bundles, run models, decode images
or compare vectors.

## Stale-result defences

Task cancellation is cooperative, so late results are always possible. Each
counter below rejects a different kind of late result.

| Counter or identity | Rejects |
| --- | --- |
| Settings `refreshGeneration` | An older refresh that finishes after a newer one |
| Runtime configuration revision | An older settings decision that arrives late |
| Image, semantic and catalog hydration generations | Hydration for a replaced service or catalog |
| Ranking generation plus catalog and backend identity | Ranking for an old anchor, catalog or backend |
| Qwen `modelGeneration` | A load or response from a removed or replaced model |
| Review snapshot id, model snapshots and file fingerprints | Saved evidence that no longer matches the run or photo |
| Batch `isStillCurrent` | A batch whose bursts were regrouped or whose catalog was closed |

## Failure and fallback policy

- CLIP disabled, missing, invalid or failing to construct: similarity uses Vision.
- A CLIP pass that has started never mixes in Vision artifacts. Failed files stay unindexed.
- Semantic search is unavailable without a validated CLIP provider.
- Focus check needs SAM 3. Describe and Full need Qwen. Other missing models reduce what a run can establish, and the run records why.
- A missing Qwen location clears the actor. An invalid or text-only bundle is reported as invalid.
- A mask disk store that cannot be created is reported as a capability and never blocks launch.

Choosing a service may fall back. An operation that is already running does not.
That keeps one batch from containing two kinds of evidence.

## Weak coordination edges

Children call back to owners through weak protocol references, so the graph has
one ownership direction and tests can release it.

| Strong owner | Weak callback |
| --- | --- |
| Intelligence runtime → settings | `RawCullIntelligenceConfigurationApplying` |
| Settings → downloads model | `RawCullAIManagedModelLocationsApplying` |
| View model → similarity feature | `RawCullSimilarityApplicationContext` |
| View model → semantic feature | `RawCullSemanticSearchApplicationTarget` |
| View model → `ReviewSubjectMasks` | `CombinedReviewFeature` |

## Exercise: trace a CLIP switch

1. Put a breakpoint in `RawCullAISettingsModel.setUseCLIPForSimilarity`.
2. Turn the CLIP option off in Settings and step into `publishConfiguration()`. Note the revision.
3. Step into `RawCullIntelligenceRuntime.apply`. Compare the two identities.
4. Step into `replaceSimilarityService`. Watch the burst reset happen before the service changes.
5. Explain why semantic search keeps its artifacts. The semantic capability and backend in the identity did not change.

For preset requirements, evidence limits and culling actions, see [AI Models in RawCull]({{< relref "/docs/ai/aiinrawcull.md" >}}).

---

← Previous: [AI Models in RawCull]({{< relref "/docs/ai/aiinrawcull.md" >}}) · Next: [Semantic Search]({{< relref "/docs/ai/semantic-search.md" >}}) →
