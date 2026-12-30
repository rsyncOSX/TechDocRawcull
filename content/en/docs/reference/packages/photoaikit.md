+++
aliases = ["/docs/packages/photoaikit/"]
author = "Thomas Evensen"
title = "How PhotoAIKit Is Constructed"
linkTitle = "PhotoAIKit Architecture"
date = "2026-08-21"
lastmod = "2026-12-30"
description = "A detailed guide to PhotoAIKit's contracts, CLIP image and text inference, semantic comparison, SAM 3 and EfficientSAM, workflows, storage, concurrency, and model identity."
tags = ["ai", "swift-package", "clip", "semantic-search", "sam3", "architecture"]
categories = ["technical details"]
mermaid = true
weight = 10
reviewed_commit = "de69823f0732a976e574f6198c9cd54f6dad11fb"
reviewed_version = "3.5.6"
reviewed_build = 499
reviewed_on = "2026-12-30"
review_scope = "Read in full against the source at 3.5.6 build 499 and rewritten as a learning chapter. Earlier reviews are in the review record."
+++

# How PhotoAIKit Is Constructed

**You will learn** how CLIP, SAM 3, Qwen and Apple Vision are wrapped so that an app can use them without knowing tensors, and how a stored result is protected against reuse by the wrong model.

**Read these files in order:** [Package.swift](https://github.com/rsyncOSX/PhotoAIKit/blob/26647c62d9933968d92bd00b162290cdd7c78fee/Package.swift), [AIImageSource.swift](https://github.com/rsyncOSX/PhotoAIKit/blob/26647c62d9933968d92bd00b162290cdd7c78fee/Sources/PhotoAIContracts/AIImageSource.swift), [SimilarityArtifact.swift](https://github.com/rsyncOSX/PhotoAIKit/blob/26647c62d9933968d92bd00b162290cdd7c78fee/Sources/PhotoAIContracts/SimilarityArtifact.swift), [ModelBundleResolver.swift](https://github.com/rsyncOSX/PhotoAIKit/blob/26647c62d9933968d92bd00b162290cdd7c78fee/Sources/PhotoAIContracts/ModelBundleResolver.swift), [CoreAICLIPProvider.swift](https://github.com/rsyncOSX/PhotoAIKit/blob/26647c62d9933968d92bd00b162290cdd7c78fee/Sources/CoreAICLIPBackend/CoreAICLIPProvider.swift), [SimilarityArtifactIndexer.swift](https://github.com/rsyncOSX/PhotoAIKit/blob/26647c62d9933968d92bd00b162290cdd7c78fee/Sources/PhotoAIWorkflows/SimilarityArtifactIndexer.swift). Then the app side: [RawCullAIModelRuntime.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Intelligence/Composition/RawCullAIModelRuntime.swift).

This page describes version `3.1.0`, commit `26647c62d9933968d92bd00b162290cdd7c78fee`, which RawCull 3.5.6 build 499 uses.

PhotoAIKit is a Swift package taken out of RawCull. That the models run is not the interesting part. The interesting part is that they run without knowing about RawCull's views, RAW files, folders, sandbox or culling rules.

**The problem.** Two lists of 512 numbers can always be compared. The result is a number, and it looks fine, also when the lists come from two different models and the number means nothing. Most of this package exists to make that mistake impossible.

How RawCull uses the models is described in [AI Models in RawCull]({{< relref "/docs/ai/aiinrawcull.md" >}}) and [AI Runtime]({{< relref "/docs/ai/airuntime.md" >}}).

## 1. Begin With The Package Boundary

The package owns:

- typed, `Sendable` contracts;
- model-bundle validation and fingerprinted model identity;
- Core AI CLIP image and text inference plus SAM 3 and EfficientSAM inference;
- validated image/text semantic comparison;
- Apple Vision feature-print generation and comparison;
- bounded similarity indexing and explicit fallback;
- segmentation, mask selection, geometry, and catalog workflows;
- optional artifact codecs and mask stores.

The host application owns:

- model download, installation, candidate URLs, and sandbox bookmarks;
- RAW decoding and application image models;
- SwiftUI, Observation state, and display wording;
- app-specific task staleness such as “latest selection wins”;
- query admission, result ordering, filtering, and semantic-search presentation;
- culling, burst ranking, sharpness, saliency, and rating policy;
- helper-process launch and application restart behavior.

This boundary makes PhotoAIKit reusable. A package that imports `FileItem` or
searches `Bundle.main` for a RawCull resource might be convenient for one app,
but it would silently encode application policy into the AI layer.

## 2. Read [Package.swift](https://github.com/rsyncOSX/PhotoAIKit/blob/26647c62d9933968d92bd00b162290cdd7c78fee/Package.swift) As An Architecture Diagram

[PhotoAIKit/Package.swift](https://github.com/rsyncOSX/PhotoAIKit/blob/26647c62d9933968d92bd00b162290cdd7c78fee/Package.swift) declares Swift tools 6.4, macOS 27, Swift 6 language
mode, **eight** library products and one test target. `CoreAIQwenBackend` is the
eighth library product. The inspected manifest requires `apple/coreai-models`
exactly at `1.0.0`; RawCull resolves it to
`5de95c6cd29e5e390fb36d87e13b2396668f7974`. It declares
`huggingface/swift-transformers` from 1.3.3, and RawCull resolves 1.4.0.

```mermaid
flowchart TD
    CLIP["CoreAICLIPBackend"] --> Contracts["PhotoAIContracts\nvalues + protocols"]
    Efficient["CoreAIEfficientSAMBackend"] --> Contracts
    SAM3["CoreAISAM3Backend"] --> Contracts
    Qwen["CoreAIQwenBackend"] --> Contracts
    Vision["VisionFeaturePrintBackend"] --> Contracts
    Workflows["PhotoAIWorkflows"] --> Contracts
    Storage["PhotoAIStorage"] --> Contracts
    CLIP --> Seg["coreai-models\nCoreAISegmentation"]
    Efficient --> Seg
    SAM3 --> Seg
    Qwen --> LM["coreai-models\nCoreAILM"]
    CLIP --> Tok["swift-transformers\nTokenizers"]
```

Every arrow means “depends on”. The test target depends on all of them.

There is intentionally no large umbrella target in which every feature can reach
every implementation. Each higher-level product depends on `PhotoAIContracts`,
but the backends, workflows, and storage products do not depend on one another.

Why this shape helps:

- A host can import only the products it uses.
- Workflow code is testable with fake providers and decoders.
- Storage does not need to know which inference backend produced a value.
- A backend cannot accidentally reach into RawCull or into another backend.
- Framework-heavy dependencies remain concentrated in concrete backend targets.

## 3. `PhotoAIContracts`: The Stable Center

Contracts are the innermost layer. They contain data and protocol definitions,
not application decisions.

### 3.1 Translate Host Photos Into `AIImageSource`

[Sources/PhotoAIContracts/AIImageSource.swift](https://github.com/rsyncOSX/PhotoAIKit/blob/26647c62d9933968d92bd00b162290cdd7c78fee/Sources/PhotoAIContracts/AIImageSource.swift) defines the package-owned source
value:

```swift
public struct AIImageSource: Codable, Hashable, Identifiable, Sendable {
    public let id: UUID
    public let url: URL
    public let displayName: String
}
```

RawCull maps `FileItem` into this type at its integration boundary. PhotoAIKit
therefore receives only what a reusable indexing or segmentation workflow needs.
It never learns ratings, focus data, camera metadata, or view state.

`SourceFileIdentity` reads size and modification date. `SourceFingerprint` adds
the standardized path. These values let persisted artifacts answer a crucial
cache question: “Was this result produced for the current contents of this
source file?”

### 3.2 Invert Image Decoding

PhotoAIKit declares:

```swift
public protocol ImageDecoding: Sendable {
    func image(for source: AIImageSource) async throws -> CGImage
}
```

The package needs a `CGImage`, but it should not prescribe how one is obtained.
A JPEG host can use ImageIO; RawCull can try `RawParserKit` first; tests can
return a generated image. The workflow depends on the capability, not on a
camera-format implementation.

This is the dependency-inversion principle in a small, concrete form:

```mermaid
flowchart LR
    Workflow["PhotoAIKit indexer"] --> Protocol["ImageDecoding protocol"]
    Raw["RawCull RAW decoder"] -. conforms .-> Protocol
    Test["Test decoder"] -. conforms .-> Protocol
```

### 3.3 Separate Generation From Comparison

[Sources/PhotoAIContracts/SimilarityArtifact.swift](https://github.com/rsyncOSX/PhotoAIKit/blob/26647c62d9933968d92bd00b162290cdd7c78fee/Sources/PhotoAIContracts/SimilarityArtifact.swift) defines two protocols:

- `ImageSimilarityArtifactProviding` creates an artifact from a `CGImage` and
  source.
- `ImageSimilarityArtifactComparing` computes the distance between two
  compatible artifacts.

The combined `ImageSimilarityBackend` type alias requires both.

The split matters because generation can be actor-isolated and expensive, while
comparison may be synchronous and nonisolated. It also keeps distance semantics
with the backend that understands its payload. RawCull does not decode a
`VNFeaturePrintObservation`, nor does it implement CLIP cosine distance from
unverified arbitrary data.

### 3.4 Keep Text Queries Query-Scoped

[Sources/PhotoAIContracts/TextEmbedding.swift](https://github.com/rsyncOSX/PhotoAIKit/blob/26647c62d9933968d92bd00b162290cdd7c78fee/Sources/PhotoAIContracts/TextEmbedding.swift) defines a second, deliberately
different similarity value. `TextEmbedding` contains a normalized text vector
and a `TextEmbeddingDescriptor` with the complete backend identity, dimensions,
tokenizer version, and schema version.

Text embeddings are not file-backed `SimilarityArtifact` values. They have no
source fingerprint and are intended to live for one query. The split public
protocols mirror the image API:

- `TextEmbeddingProviding` tokenizes and encodes a query.
- `ImageTextSimilarityComparing` compares a compatible image artifact with the
  text embedding.
- `ImageTextSimilarityBackend` combines both capabilities.

The comparison returns cosine similarity in `-1...1`, where a larger value is a
closer semantic match. It is a relative retrieval score, not a confidence or a
keep/reject decision.

### 3.5 Make Persisted Artifacts Self-Describing

A `SimilarityArtifact` has two fields:

```text
SimilarityArtifact
├── descriptor
│   ├── backend
│   ├── model fingerprint
│   ├── dimensions
│   ├── representation
│   ├── preprocessing version
│   ├── normalization version
│   ├── configuration version
│   ├── source fingerprint
│   └── schema version
└── payload (backend-owned Data)
```

This looks more elaborate than storing `[Float]`, but it prevents subtle cache
bugs. A vector is not reusable merely because its dimension matches. Reuse is
valid only if the source, model asset, preprocessing, normalization,
configuration, representation, and schema are still the same.

`SimilarityArtifactDescriptor.isCompatibleForDistance(with:)` intentionally
compares every backend/configuration field but excludes the source fingerprint.
Two different photos must have different source fingerprints, yet their
artifacts can still be compared when they were produced by the same backend
definition.

### Worked example: may these two results be compared?

RawCull has a stored artifact for `DSC0418`. It now needs the distance to `DSC0419`.

| Stored for 0418 | New for 0419 | Answer |
| --- | --- | --- |
| CLIP A, 512 numbers | CLIP A, 512 numbers | **Yes.** The source fingerprints differ, as they should: they are two photos |
| CLIP A, 512 numbers | CLIP B, 512 numbers | **No.** Same length, other model fingerprint |
| CLIP A, resized by stretching | CLIP A, resized and cropped | **No.** Other preprocessing version |
| Vision feature print | CLIP A | **No.** Other backend and representation |
| CLIP A for an older version of the file | CLIP A | The distance *can* be computed, but the artifact is outdated. The source fingerprint shows it, and RawCull makes a new one |

The first four rows are answered by `isCompatibleForDistance(with:)`. The last is answered by comparing the source fingerprint with the file. They are two questions, and both must be asked.

### 3.6 Treat Model Identity As Data

The model types are spread across:

- [ModelIdentity.swift](https://github.com/rsyncOSX/PhotoAIKit/blob/26647c62d9933968d92bd00b162290cdd7c78fee/Sources/PhotoAIContracts/ModelIdentity.swift);
- [ModelAssetFingerprint.swift](https://github.com/rsyncOSX/PhotoAIKit/blob/26647c62d9933968d92bd00b162290cdd7c78fee/Sources/PhotoAIContracts/ModelAssetFingerprint.swift);
- [ModelBundleResolver.swift](https://github.com/rsyncOSX/PhotoAIKit/blob/26647c62d9933968d92bd00b162290cdd7c78fee/Sources/PhotoAIContracts/ModelBundleResolver.swift);
- [ModelResource.swift](https://github.com/rsyncOSX/PhotoAIKit/blob/26647c62d9933968d92bd00b162290cdd7c78fee/Sources/PhotoAIContracts/ModelResource.swift).

`ModelIdentity.cacheIdentifier` preserves compatibility with older cache naming.
`artifactIdentifier` adds the selected asset fingerprint for new artifacts. This
distinction allows migration without pretending that two different model
binaries are the same model.

`ModelResourceDescriptor.clip` and `.sam3` describe package-neutral requirements
and version strings. `ModelCapabilityStatus` reports `available`, `missing`, or
`invalid` without user-facing wording. The host translates that status into its
own settings UI.

## 4. Model Bundles Are Supplied, Not Discovered

PhotoAIKit never chooses an application directory. The host supplies one URL or
an ordered list of candidates.

A valid bundle has this conceptual layout:

```text
ModelBundle/
├── metadata.json
├── tokenizer/
│   └── tokenizer.json
└── selected-model.aimodel  (or .aimodelc)
```

`metadata.json` names the selected model in `assets.main`. New exports can also
provide `asset_fingerprints.main`.

`ModelBundleResolver` validates, in order:

1. the URL exists and is a directory;
2. `metadata.json` decodes;
3. `assets.main` is present and non-empty;
4. the asset extension is accepted;
5. the selected asset exists;
6. required resources such as `tokenizer/tokenizer.json` exist;
7. the model asset can be fingerprinted;
8. a manifest checksum, when present, matches the actual asset.

For a file asset, the cryptographic algorithm is SHA-256. For a compiled model
directory, PhotoAIKit hashes a stable sorted tree representation. Older
manifests without a checksum receive a size/modification-time fallback
fingerprint. That fallback can detect replacement in place but is marked as not
cryptographically verified.

`ModelProviderFactory<Provider>` connects validation to a backend constructor. A
backend supplies “how to make me from a validated URL”; the host supplies “which
URLs should be considered, and in what order.”

Candidate order is policy, not just presentation. `ModelResourceResolver` skips
a candidate that is missing, but returns immediately when it finds an invalid
candidate. This prevents a damaged higher-priority installation from being
silently hidden by a lower-priority fallback.

CLIP has a second validation layer after generic bundle resolution.
`CLIPRuntimeConfiguration` reads the model contract from metadata: source model
and revision, architecture, pretrained checkpoint, embedding dimensions,
preprocessing dimensions and normalization, tokenizer context and padding, named
image/text functions, normalization version, and configuration version. Current
bundles use shortest-side resize, a centered square crop, and bicubic
interpolation. Older PhotoAIKit bundles remain compatible through the original
224-pixel stretch and bilinear defaults.

This separation prevents a library update from unexpectedly changing an
application's installation or sandbox policy.

## 5. Concrete Backend Products

### 5.1 `CoreAICLIPBackend`

`CoreAICLIPProvider` is an actor conforming to image embedding, artifact
generation/comparison, text embedding, and image/text comparison protocols.

Its responsibilities are deliberately backend-specific:

- validate the supplied CLIP bundle;
- lazily load and cache the named image and text Core AI functions;
- validate tensor names, shapes, scalar types, dimensions, and metadata;
- create the image, token, and attention-mask NDArrays;
- apply the model-declared resize/crop policy in sRGB and CLIP channel
  normalization;
- L2-normalize image vectors through `ImageEmbedding`;
- validate that the exported graph's text vector is finite, non-empty, correctly
  shaped, and already L2-normalized;
- encode the vector as an artifact payload;
- compute cosine distance only after descriptor and payload validation.

The actor owns `loadedModel`, so lazy initialization is isolated from concurrent
callers.

For a semantic query, the same provider creates a `TextEmbedding` and
`similarity(image:text:)` rejects every incompatible model, representation,
dimension, preprocessing, normalization, configuration, tokenizer, schema, or
payload before computing a dot product. Vision artifacts are rejected because
they are not in CLIP's image/text embedding space.

RawCull's `RawCullCLIPSemanticSearchService` keeps the product policy outside
the backend: it trims and admits a literal query, selects already-persisted
compatible image artifacts, isolates per-file failures, reports progress, and
orders equal scores deterministically. It never decodes an image or persists a
query embedding.

### 5.2 `CoreAIEfficientSAMBackend`

`CoreAIEfficientSAMProvider` is an actor conforming to `SubjectSegmenting`. It
validates the EfficientSAM bundle, lazily owns `ImageSegmenter`, uses the
model's empty point query (center point or regular grid depending on the
export), selects the highest-scoring mask, and adapts it to the same
`SubjectSegmentationResult` contract used by SAM 3. The pinned provider uses a
`0.5` mask threshold and at most one segment.

### 5.3 `CoreAISAM3Backend`

`CoreAISAM3Provider` conforms to `SubjectSegmenting`. It owns tokenizer setup,
lazy model loading, request inference, query selection, confidence conversion,
mask decoding, resizing, thresholding, feathering, timing, and diagnostics.

The provider creates `CoreAIClipTokenizer` and asks Core AI for up to five
segments. Postprocessing prefers the exhaustive semantic probability map when
the exporter supplies one. Otherwise it unions every returned instance mask,
rather than selecting only the highest-scoring instance. The resulting
`SubjectSegmentationResult` therefore represents all subjects matching the
prompt. `SAM3MultiSubjectTests` protects both the semantic-map and instance-union
paths.

The public contract speaks in `SubjectSegmentationRequest` and
`SubjectSegmentationResult`, not Core AI tensors. This lets workflows and hosts
work at the domain level while the backend handles framework details.

The same actor also conforms to `ObjectInstanceSegmenting`. Where
`SubjectSegmenting` answers “where is everything that matches this prompt?” with one
mask, instance segmentation returns separate, scored instances with boxes. Review
uses this second contract, because it has to decide which bird a finding is about.

### 5.4 `CoreAIQwenBackend`

`CoreAIQwenProvider` validates a supplied Qwen bundle, reads its configuration
(modality, context size, compression) and makes the local vision-language model on
request. It holds no prompts, sessions or photo schemas. Those belong to the host.

### 5.5 `VisionFeaturePrintBackend`

This actor uses `VNGenerateImageFeaturePrintRequest`. The produced
`VNFeaturePrintObservation` is securely archived into an opaque artifact
payload.

The Vision request runs through the injected serializer. `perform(_:)` blocks its
thread, and Vision needs a free pool thread to finish. If every cooperative thread
were blocked in Vision, or blocked waiting to start Vision, the process would stop.
`SerialVisionWorkQueue` therefore runs bodies on a dispatch queue and lets callers
*suspend*. Each caller holds a `Ticket` whose state is protected by a `Mutex`.
Whoever moves the ticket out of `.waiting`, the queue or the cancellation handler,
resumes the continuation. That is how “resume exactly once” is guaranteed when
cancellation and start race. A body must never call `run` again, because it would
wait for itself.

Comparison returns to this backend, which unarchives the observations and calls
Vision's native `computeDistance`. The observation never becomes part of
RawCull's persistence API. This is an example of **information hiding**: callers
can store and route the artifact without learning its private representation.

## 6. `PhotoAIWorkflows`: Reusable Orchestration

Backends operate on one image or request. Workflows coordinate many sources and
reusable policies.

### 6.1 Similarity Indexing

`EmbeddingIndexer` is the vector-specific API. `SimilarityArtifactIndexer` is
the more general API used when the fallback might have an opaque representation
such as a Vision feature print.

Both indexers accept:

- package-owned sources;
- an injected decoder;
- a primary provider;
- an optional fallback provider;
- an explicit fallback policy;
- a concurrency limit;
- an async progress callback.

They use a throwing task group but enqueue only `concurrencyLimit` children.
Each time one finishes, one new source is added. This is bounded concurrency: a
catalog with 20,000 files does not create 20,000 live tasks and decoded images.

The fallback policies are:

| Policy        | Behavior                                                                 | Appropriate when                                |
| ------------- | ------------------------------------------------------------------------ | ----------------------------------------------- |
| `.none`       | Keep primary successes and failures                                      | There is no compatible fallback                 |
| `.perItem`    | Retry only a failed item                                                 | Primary and fallback results can safely coexist |
| `.wholeBatch` | If any primary item fails, rerun every requested source through fallback | A batch must use one comparable representation  |

The indexer does not decide which policy is correct for a host. RawCull's
current CLIP service selects `.none`: it keeps successful CLIP artifacts and
reports per-file failures. RawCull selects Vision before indexing when CLIP is
disabled or no validated provider exists. The generic `.wholeBatch` mechanism
remains available to other hosts, but is not the current RawCull CLIP path.

### 6.2 Segmentation Workflows

The SAM 3 side is split into focused units:

| Type                        | Responsibility                                                                                   |
| --------------------------- | ------------------------------------------------------------------------------------------------ |
| `SegmentationService`       | Resize/preprocess coordination, cache lookup, inference, persistence, partitioning, and prefetch |
| `SegmentationBatchPipeline` | Batch generation, progress events, summary, and versioned JSON-lines transport                   |
| `SubjectMaskRepository`     | Cache-only access using explicit prompt/model/size configuration                                 |
| `SubjectMaskSelector`       | Ordered prompt fallback, quality/confidence thresholds, and best-mask selection                  |
| `ObjectSegmentationService` | Concept-based instance segmentation with input bounds, an instance limit and optional stores      |
| `SubjectMaskCatalogIndex`   | Incremental cache inventory without invoking inference                                           |
| `SubjectMaskGeometry`       | Alpha coverage, bounds, centroid, and freshness                                                  |
| `SubjectMaskQuality`        | Reusable geometry-based quality classification                                                   |

The package can decide which mask best satisfies a general selection strategy.
RawCull still decides which photo is a culling candidate or winner. Reusable
mask quality is not the same concern as product ranking policy.

## 7. `PhotoAIStorage`: Optional Persistence Mechanics

Storage depends only on contracts.

For similarity data:

- `SimilarityArtifactCodec` wraps an artifact in a versioned envelope.
- `EmbeddingCodec` writes descriptor-complete CLIP artifacts.
- `decodeMigrating` reads current data and two version-1 formats, but legacy
  values are accepted only against the real current model identity and are
  marked for immediate rewrite.
- `LegacyCLIPEmbeddingCodec` remains a staged migration reader; its
  identity-incomplete writer is deprecated.

For segmentation:

- `ObjectMaskMemoryStore` and `ObjectMaskDiskStore` do the same for instance masks.
- `SubjectMaskMemoryStore` is an injected actor-backed dictionary.
- `SubjectMaskDiskStore` stores PNG mask data plus JSON metadata, validates the
  storage key, reports disk usage, supports pruning, and rejects stale or
  corrupt entries.

The host injects the disk directory. PhotoAIKit owns how the record is encoded
and validated, while the application owns where records live and when they are
removed.

## 8. Concurrency And Isolation

PhotoAIKit targets Swift 6 and makes boundary values `Sendable`.

The main patterns are:

- **Actors for mutable runtime state:** providers lazily cache loaded models;
  services and stores protect mutable state.
- **Value types for transport:** sources, identities, descriptors, progress,
  failures, and configuration values cross tasks safely.
- **Bounded task groups:** indexers and prefetch workflows limit simultaneous
  work.
- **Cooperative cancellation:** workflow boundaries and expensive stages call
  `Task.checkCancellation()`.
- **Async progress callbacks:** the package reports neutral progress values; a
  host decides how and where to publish UI state.

Actor isolation does not remove the need for a host policy. RawCull still owns
generation tokens and catalog checks that prevent an older task from replacing
results for a newer selection.

## 9. RawCull integration

RawCull imports the package products and assembles concrete providers in
`RawCullAIModelRuntime`. `RawCullApplicationState` binds those providers to
stable features owned by `RawCullIntelligenceRuntime`:

| Package contract or implementation                                                               | RawCull adapter/consumer                                                                 | Policy that remains in RawCull                                                                                                                                                     |
| ------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `CoreAICLIPProvider`, `ImageSimilarityArtifactProviding`, and `ImageSimilarityArtifactComparing` | `RawCullCLIPSimilarityService`, `SimilarityScoringModel`, and `RawCullSimilarityFeature` | managed model locations, selected CLIP model, RAW decoding, concurrency 1, retry/replacement recovery, per-file persistence, burst thresholds, and subject-mismatch adjustment     |
| `VisionFeaturePrintBackend`                                                                      | `RawCullVisionSimilarityService`                                                         | always-available startup service, concurrency 4, service selection, cache admission, and UI state                                                                                  |
| `TextEmbeddingProviding` and `ImageTextSimilarityComparing`                                      | `RawCullCLIPSemanticSearchService` and `RawCullSemanticSearchFeature`                    | query admission, progress, catalog/rating filters, deterministic ties, result count, selection/navigation binding, and ephemeral query lifetime                                    |
| `VisionWorkSerializing` | `RawCullVisionWorkSerializer` | forwarding to PhotoAnalysisKit's process-wide gate |
| `ObjectInstanceSegmenting` and `ObjectSegmentationService` | `RawCullAIModelRuntime.combinedSegmentationService()` and `CombinedReviewLiveBackend` | eight-instance limit, empty store list, mask registration, deduplication, subject priority and saved evidence |
| `ObjectSegmentationService` for the soft-frame check | `RawCullAIModelRuntime.subjectOutlineFinder()` | outline of the bird or animal in a checked burst, and its head: concepts "bird" then "animal", and "head", score at least 0.5, four instances, 2,048 px, no stores |
| `CoreAIQwenProvider` | `QwenInferenceRuntime` | lazy model lifetime, generation gate, prompts, schemas, retries and diagnostics |
| `SubjectSegmenting`, `SegmentationService`, `SubjectMaskRepository` and mask stores | `RawCullAIModelRuntime` | kept ready by the runtime; no feature reads them at this revision |

The package owns validation, descriptors, backend actors, mathematical
comparison, bounded generic workflows, and reusable codecs/stores. The app owns
filesystem/security scope, camera decoding, settings, capability wording,
generation tokens, catalog identity, cache policy, culling rules, and UI. In
particular, PhotoAIKit does not know `FileItem`, a burst winner, or where
RawCull installs a model. `RawCullIntelligenceRuntime` owns stable feature
lifetimes and applies revisioned configuration; views consume the focused
features and controller rather than low-level package providers.

## 10. Testing The Architecture, Not Only The Math

Most of `Tests/PhotoAIKitTests/` exercises the products through public APIs. The
CLIP text suite also uses `@testable import` for deterministic tokenizer, batch,
tensor-shape, and preprocessing checks that sit below the provider boundary.
Together the tests cover architectural promises such as:

- model bundles are accepted through supplied URLs;
- manifest fingerprints become artifact identity;
- provider factories and resource resolvers share validation;
- CLIP normalization and cosine distance remain stable;
- model-declared CLIP preprocessing and legacy preprocessing remain compatible;
- token batches, attention masks, text-output validation, and image/text
  compatibility checks reject malformed or mismatched data;
- the generic whole-batch fallback policy produces a homogeneous result set
  (RawCull currently uses `.none` for CLIP);
- Vision artifacts stay opaque and use the native metric;
- segmentation caches by package-owned source values;
- disk stores reject stale or corrupt entries;
- legacy data is a rewrite candidate, not silently current data;
- batch transport has an explicit versioned schema;
- cancellation crosses the service boundary.
- SAM 3 preserves all matching subjects through its semantic-map or union fallback.

Fake decoders, providers, and stores make these tests possible. That testability
is a direct consequence of putting protocols in the innermost target.

## 11. Developer Tools And Model Assets

The package includes tools under `Tools/` for exporting CLIP and SAM 3 assets,
selecting a SAM 3 asset, generating fingerprints, and producing reference CLIP
image/text similarities. Output paths are explicit.

[export_clip.py](https://github.com/rsyncOSX/PhotoAIKit/blob/26647c62d9933968d92bd00b162290cdd7c78fee/Tools/export_clip.py) supports the existing OpenAI `clip-vit-base-patch32` model and
OpenCLIP `ViT-B-32-256` with `datacomp_s34b_b86k` weights. It writes the image
and text encoders as named functions in one Core AI asset, verifies tokenizer
parity for the OpenCLIP export, and records the runtime metadata consumed by
`CLIPRuntimeConfiguration`.

The Swift package itself declares no model resources. It does not embed
`.aimodel`, `.aimodelc`, tokenizer, or metadata assets. Model binaries are large
deployment inputs with their own lifecycle; keeping them out of the library
avoids coupling package source, application installation, and model
distribution.

## 12. How To Add Another Similarity Backend

Use the existing layering as a checklist:

1. Add or reuse package-neutral contract values in `PhotoAIContracts`; do not
   add host types.
2. Create a separate backend target that depends on contracts.
3. Conform to artifact providing and comparing protocols.
4. Give the backend a complete `SimilarityBackendDescriptor`.
5. Put framework-specific payload encoding and distance semantics inside that
   backend.
6. If the backend supports text, add a query-scoped descriptor and keep
   image/text compatibility checks with that backend.
7. Reuse `SimilarityArtifactIndexer` and inject the host's decoder.
8. Decide explicitly whether fallback is none, per-item, or whole-batch.
9. Add public-API tests with fake sources and model-free inputs where possible.
10. Let the host choose model URLs, cache locations, settings, and product
    policy.

If a proposed type needs SwiftUI, `FileItem`, a RawCull path, or a burst rating,
it probably belongs in RawCull's adapter layer instead.

## 13. Two Checks Before Publishing

A result can be wrong in two independent ways.

| Mistake | Caught by |
| --- | --- |
| It is a good result for a question nobody asks any more | The host's request generation |
| It is a current answer made with an incompatible model or source | The descriptor and the source fingerprint |

Cancellation does not replace either. Native model work can finish after a cancel, and an outdated artifact can be read by a perfectly current task.

| Change | What the host must do |
| --- | --- |
| Another model file | Resolve the identity again and drop artifacts that no longer match |
| CLIP to Vision, or back | Find or make artifacts for that backend and use its own comparison |
| Other pixels or preprocessing | Change the source or configuration identity |
| Another query or selection | Do not publish the previous request's result |

A backend can also be right while the host refuses its answer. Qwen may write valid JSON that breaks one of RawCull's rules. RawCull owns prompts, limits, retries and response rules, so it rejects the answer. See [Full Review Execution]({{< relref "/docs/ai/full-review.md" >}}).

A box from SAM 3 is not a mask. RawCull's `ReviewMaskRegistration` places the decoded mask on the source image before anything is measured or drawn.

## Rules to keep

1. **No RawCull type in the package.** If you need `FileItem`, SwiftUI, a folder or a rating, you are in the wrong layer.
2. **The host supplies every URL.** The package never searches for a model.
3. **An invalid model is not a missing model.** Stop at a damaged installation. Do not hide it behind the next candidate.
4. **Comparison belongs to the backend that made the payload.**
5. **Limit the number of tasks, not only the number of results.** A decoded image costs far more than its embedding.

## Try it

Read `isCompatibleForDistance(with:)` and list the fields it compares. Remove `preprocessingVersion` from the list in your head: which row of the worked example gives a wrong *yes*, and how would you notice it in the app?

## Source Map

| Topic                                     | PhotoAIKit source                                                                                                                                                                                                  |
| ----------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Products and dependency graph             | [Package.swift](https://github.com/rsyncOSX/PhotoAIKit/blob/26647c62d9933968d92bd00b162290cdd7c78fee/Package.swift)                                                                                                                                                                                                    |
| Host-neutral image and decoder boundary   | [Sources/PhotoAIContracts/AIImageSource.swift](https://github.com/rsyncOSX/PhotoAIKit/blob/26647c62d9933968d92bd00b162290cdd7c78fee/Sources/PhotoAIContracts/AIImageSource.swift), [ImageEmbedding.swift](https://github.com/rsyncOSX/PhotoAIKit/blob/26647c62d9933968d92bd00b162290cdd7c78fee/Sources/PhotoAIContracts/ImageEmbedding.swift)                                                                                                                                             |
| Model validation and identity             | [Sources/PhotoAIContracts/ModelBundleResolver.swift](https://github.com/rsyncOSX/PhotoAIKit/blob/26647c62d9933968d92bd00b162290cdd7c78fee/Sources/PhotoAIContracts/ModelBundleResolver.swift), [ModelResource.swift](https://github.com/rsyncOSX/PhotoAIKit/blob/26647c62d9933968d92bd00b162290cdd7c78fee/Sources/PhotoAIContracts/ModelResource.swift), [ModelIdentity.swift](https://github.com/rsyncOSX/PhotoAIKit/blob/26647c62d9933968d92bd00b162290cdd7c78fee/Sources/PhotoAIContracts/ModelIdentity.swift), [ModelAssetFingerprint.swift](https://github.com/rsyncOSX/PhotoAIKit/blob/26647c62d9933968d92bd00b162290cdd7c78fee/Sources/PhotoAIContracts/ModelAssetFingerprint.swift)                                                                                  |
| Similarity descriptors and protocols      | [Sources/PhotoAIContracts/SimilarityArtifact.swift](https://github.com/rsyncOSX/PhotoAIKit/blob/26647c62d9933968d92bd00b162290cdd7c78fee/Sources/PhotoAIContracts/SimilarityArtifact.swift)                                                                                                                                                                |
| Text embeddings and image/text comparison | [Sources/PhotoAIContracts/TextEmbedding.swift](https://github.com/rsyncOSX/PhotoAIKit/blob/26647c62d9933968d92bd00b162290cdd7c78fee/Sources/PhotoAIContracts/TextEmbedding.swift)                                                                                                                                                                     |
| Segmentation contracts                    | [Sources/PhotoAIContracts/SubjectSegmentation.swift](https://github.com/rsyncOSX/PhotoAIKit/blob/26647c62d9933968d92bd00b162290cdd7c78fee/Sources/PhotoAIContracts/SubjectSegmentation.swift), [SubjectMaskStorage.swift](https://github.com/rsyncOSX/PhotoAIKit/blob/26647c62d9933968d92bd00b162290cdd7c78fee/Sources/PhotoAIContracts/SubjectMaskStorage.swift)                                                                                                                                   |
| CLIP runtime and backend                  | [Sources/CoreAICLIPBackend/CLIPRuntimeConfiguration.swift](https://github.com/rsyncOSX/PhotoAIKit/blob/26647c62d9933968d92bd00b162290cdd7c78fee/Sources/CoreAICLIPBackend/CLIPRuntimeConfiguration.swift), [CoreAICLIPProvider.swift](https://github.com/rsyncOSX/PhotoAIKit/blob/26647c62d9933968d92bd00b162290cdd7c78fee/Sources/CoreAICLIPBackend/CoreAICLIPProvider.swift)                                                                                                                             |
| EfficientSAM backend                      | [Sources/CoreAIEfficientSAMBackend/CoreAIEfficientSAMProvider.swift](https://github.com/rsyncOSX/PhotoAIKit/blob/26647c62d9933968d92bd00b162290cdd7c78fee/Sources/CoreAIEfficientSAMBackend/CoreAIEfficientSAMProvider.swift)                                                                                                                                               |
| SAM 3 backend                             | [Sources/CoreAISAM3Backend/CoreAISAM3Provider.swift](https://github.com/rsyncOSX/PhotoAIKit/blob/26647c62d9933968d92bd00b162290cdd7c78fee/Sources/CoreAISAM3Backend/CoreAISAM3Provider.swift)                                                                                                                                                               |
| Qwen backend | [Sources/CoreAIQwenBackend/CoreAIQwenProvider.swift](https://github.com/rsyncOSX/PhotoAIKit/blob/26647c62d9933968d92bd00b162290cdd7c78fee/Sources/CoreAIQwenBackend/CoreAIQwenProvider.swift) |
| Object instance contracts and workflow | [Sources/PhotoAIContracts/ObjectSegmentation.swift](https://github.com/rsyncOSX/PhotoAIKit/blob/26647c62d9933968d92bd00b162290cdd7c78fee/Sources/PhotoAIContracts/ObjectSegmentation.swift), [ObjectSegmentationService.swift](https://github.com/rsyncOSX/PhotoAIKit/blob/26647c62d9933968d92bd00b162290cdd7c78fee/Sources/PhotoAIWorkflows/ObjectSegmentationService.swift) |
| Vision backend                            | [Sources/VisionFeaturePrintBackend/VisionFeaturePrintBackend.swift](https://github.com/rsyncOSX/PhotoAIKit/blob/26647c62d9933968d92bd00b162290cdd7c78fee/Sources/VisionFeaturePrintBackend/VisionFeaturePrintBackend.swift)                                                                                                                                                |
| Similarity orchestration                  | [Sources/PhotoAIWorkflows/EmbeddingIndexer.swift](https://github.com/rsyncOSX/PhotoAIKit/blob/26647c62d9933968d92bd00b162290cdd7c78fee/Sources/PhotoAIWorkflows/EmbeddingIndexer.swift), [SimilarityArtifactIndexer.swift](https://github.com/rsyncOSX/PhotoAIKit/blob/26647c62d9933968d92bd00b162290cdd7c78fee/Sources/PhotoAIWorkflows/SimilarityArtifactIndexer.swift)                                                                                                                               |
| Segmentation orchestration                | [Sources/PhotoAIWorkflows/SegmentationService.swift](https://github.com/rsyncOSX/PhotoAIKit/blob/26647c62d9933968d92bd00b162290cdd7c78fee/Sources/PhotoAIWorkflows/SegmentationService.swift), [SegmentationBatchPipeline.swift](https://github.com/rsyncOSX/PhotoAIKit/blob/26647c62d9933968d92bd00b162290cdd7c78fee/Sources/PhotoAIWorkflows/SegmentationBatchPipeline.swift), `SubjectMask*.swift`                                                                                                      |
| Codecs and stores                         | `Sources/PhotoAIStorage/`                                                                                                                                                                                          |
| Package boundary audit                    | `Documentation/ExtractionMap.md`                                                                                                                                                                                   |
| Public behavior tests                     | `Tests/PhotoAIKitTests/`                                                                                                                                                                                           |
| RawCull semantic-search policy            | [RawCull/Intelligence/SemanticSearch/RawCullSemanticSearchService.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Intelligence/SemanticSearch/RawCullSemanticSearchService.swift), [RawCull/Intelligence/SemanticSearch/RawCullSemanticSearchFeature.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Intelligence/SemanticSearch/RawCullSemanticSearchFeature.swift), [RawCull/Intelligence/Similarity/SimilarityScoringModel.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Intelligence/Similarity/SimilarityScoringModel.swift) |

Next, follow these ideas into the app in [How CLIP works in RawCull]({{< relref "/docs/ai/aiinrawcull.md" >}}#how-clip-works-in-rawcull).

