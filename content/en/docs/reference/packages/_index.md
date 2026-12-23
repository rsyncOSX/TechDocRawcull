+++
aliases = ["/docs/packages/"]
weight = 10
author = "Thomas Evensen"
title = "RawCull Packages"
linkTitle = "Packages"
date = "2026-08-21"
lastmod = "2026-12-13"
description = "Pinned package revisions, imported products, dependency direction, and the recommended architecture reading order."
tags = ["ai", "analysis", "raw", "swift-package", "packages"]
categories = ["technical details"]
mermaid = true
reviewed_commit = "d899e03620a101804e97788cdf5141a64b5f1d4d"
reviewed_version = "3.5.5"
reviewed_build = 495
reviewed_on = "2026-12-23"
review_scope = "Checked against 3.5.5 build 495 at d899e036: build 495 changes, names, source links and package versions, and moved into the new structure; not re-read claim by claim. Before that: Delta-verified against 3.5.4 build 492 at 09d7be69 (head-based soft frames, Z in the zoom view): nothing this page describes changed. Before that: Delta-verified against 3.5.4 build 491 at 074359db (next step, Burst checks, ranking by the soft-frame check): nothing this page describes changed. Before that: Delta-verified against 3.5.4 build 487 at 55f630d6 (code review fixes): nothing this page describes changed. Before that: Delta-verified against 3.5.4 build 486 at fff584d1 (soft-frame check, AI assessment card): nothing this page describes changed. Before that: Delta-verified against 3.5.4 build 485 at 61b8a2b9 (re-ranking after Re-score): nothing this page describes changed. Before that: Delta-verified against 3.5.4 build 484 at 562f4350 (optional outline sharpness): nothing this page describes changed. Before that: Delta-verified against 3.5.4 build 483 at ea6a14db (scoring size, review marks, one-click burst actions, burst labels): nothing this page describes changed. Before that: Delta-verified against 3.5.4 build 482 at 02d117d4 (People Ranking for groups): nothing this page describes changed. Before that: Delta-verified against 3.5.4 build 481 at aae5c498 (review fixes and the SimilarityScoringModel refactor): nothing this page describes changed. Before that: Moved the pin table to build 481: nine pins changed, among them PhotoAnalysisKit 1.4.3; still 25 pins."
+++

# RawCull Packages

Start here: [One Package, Three Imports: Understanding Swift Modules]({{< relref "/docs/reference/packages/package-modules.md" >}})
explains packages, products, targets and imports using PhotoEvidenceKit before
you read the individual package architecture guides.

RawCull is the composition root for five architecture packages, XMPSidecarKit for
rating exchange (since 3.5.2), and four small rsync/persistence support packages. Package repositories are separately versioned;
paths under `Sources/` and `Tests/` refer to the named repository, not files copied
into this documentation site. The app translates between package contracts and
owns selection, file access, caches, persistence, and review decisions.

The pin table describes what RawCull 3.5.4 build 481 resolves. Most package
guides audit the revision of build 472 and say so; PhotoAnalysisKit's notes the
1.4.2 and 1.4.3 changes, and XMPSidecarKit's audits 1.0.0, the pinned version. A sibling checkout may be ahead of the
revision the app builds, so always read the lockfile first.

## Resolved dependencies in build 481

The application lockfile records 25 remote pins. 3.5.2 updated ParseRsyncOutput to 1.0.2, PhotoAnalysisKit to 1.4.2 and PhotoEvidenceKit to 1.1.6, and added XMPSidecarKit 1.0.0; 3.5.3 did not edit the lockfile. 3.5.4 build 481 updated nine pins: PhotoAnalysisKit to 1.4.3 (it only adds a catalog evaluation tool), and the transitive EventSource 1.6.1, swift-asn1 1.7.6, swift-collections 1.7.7, swift-huggingface 1.0.2, swift-jinja 3.4.0, swift-log 1.18.0, swift-nio 2.106.0 and swift-system 1.9.1. The MCP helper's lockfile is unchanged since build 472. Every direct package reference uses an *exact* version requirement, so an update is always a deliberate edit to the Xcode project. The MCP helper has a separate package graph. [Application lockfile](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull.xcodeproj/project.xcworkspace/xcshareddata/swiftpm/Package.resolved) · [MCP helper lockfile](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/Tools/RawCullMCP/Package.resolved)

| Identity | Version | Revision |
| --- | --- | --- |
| `coreai-models` | `1.0.0` | `5de95c6cd29e5e390fb36d87e13b2396668f7974` |
| `decodeencodegeneric` | `1.0.0` | `b5ecbbbe1b244191efec1532a979f6ae342d6617` |
| `eventsource` | `1.6.1` | `c3c9534a38895f13a6fd929ea18619c97f889631` |
| `parsersyncoutput` | `1.0.2` | `919711d2eedb56b48cbf199d47cd5d828a96694f` |
| `photoaikit` | `3.1.0` | `26647c62d9933968d92bd00b162290cdd7c78fee` |
| `photoanalysiskit` | `1.4.3` | `88c7fa67348607063d47d588b922b056195dc542` |
| `photoevidencekit` | `1.1.6` | `32910ddeccf869dcb95282d7fdd43465ba8c0f49` |
| `rawcullcore` | `1.1.5` | `ea8ac2fc6611949af2b55ec433456bfe502cf886` |
| `rawparserkit` | `1.3.3` | `26df4abc2178d5c07d08f3883d84d0648f5141d3` |
| `rsyncarguments` | `1.0.0` | `0ff6518136c208dfbecc1a918f045048ca79853d` |
| `rsyncprocessstreaming` | `1.0.0` | `dd86f012b352888fd146e0b6e103740dc237f740` |
| `swift-asn1` | `1.7.6` | `811e7af3a1829600a9bc34e03ff70d2e849c28c7` |
| `swift-atomics` | `1.3.1` | `0442cb5a3f98ab802acb777929fdb446bda11a34` |
| `swift-collections` | `1.7.7` | `1fafba0208bc3daf47ecd707fc41d2f40c4337e7` |
| `swift-crypto` | `4.5.2` | `da9d28d69ebe3894b18376c8f2395c2f37b8448f` |
| `swift-huggingface` | `1.0.2` | `4937896c2202083ddeb7af4396ab6be909c5b572` |
| `swift-jinja` | `3.4.0` | `6221a38fbf4719ef1b5cfe406eedf38d035edfde` |
| `swift-log` | `1.18.0` | `a8e21d20ba39cdcbd148faf0ea78c7c28206449c` |
| `swift-nio` | `2.106.0` | `7934ad32eaff7925ae07ec4eb1b06e7cfaabd0c8` |
| `swift-sdk` | `0.12.1` | `a0ae212ebf6eab5f754c3129608bc5557637e605` |
| `swift-system` | `1.9.1` | `97add3185a407c9c2a8b5a09578c49bda2706dba` |
| `swift-transformers` | `1.4.0` | `402a8a1105f52038b0949d9596981fc9e32bed17` |
| `xgrammar` | `0.2.2` | `4d145cc13d878c751ebeed36af1c013074be76bc` |
| `xmpsidecarkit` | `1.0.0` | `11c3cb0d0ffb1e855def9fe8e5bdb541f5fd7eb3` |
| `yyjson` | `0.13.0` | `6447536015f3d600f3d65323b10976103b337ca7` |

Ten of these are direct dependencies of the app: the five architecture packages,
XMPSidecarKit (since 3.5.2), and RsyncArguments, RsyncProcessStreaming,
ParseRsyncOutput and DecodeEncodeGeneric. ParseRsyncOutput 1.0.2 writes its
`parse_rsync_error_<timestamp>.txt` debug file only on request, and RawCull no
longer calls `getstats()` when rsync output has no stats summary, so a failed parse
no longer leaves that file in the home folder. `swift-sdk` is used by the `rawcull-mcp` helper target. The
rest are transitive, mostly through PhotoAIKit's Core AI backends and the MCP SDK.

Do not infer the app boundary from every transitive pin. Xcode product
references and source imports define what RawCull actually consumes. Dated
snapshots from October and November are in this site's Git history.

## Imported Products And Boundary Types

| Package                               | Products imported by RawCull                                                                                                                                 | Values or protocols crossing the boundary                                                                                                                                                  |
| ------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [RawParserKit]({{< relref "/docs/reference/packages/rawparserkit.md" >}})         | `RawParserKit`                                                                                                                                               | `RawImageLoader`, `RawImageMetadata`, `RawFocusPoint`, `RawFormatRegistry`, `CGImage` results; the app maps them through `RawParserKitImageLoader`                                         |
| [PhotoAnalysisKit]({{< relref "/docs/reference/packages/photoanalysiskit.md" >}}) | `PhotoAnalysisKit`                                                                                                                                           | `PhotoAnalyzer`, `PhotoAnalysisInput`, `SharpnessAnalysisDescriptor`, `PhotoAnalysisResult`, focus evidence and mask values, `VisionRequestGate`, `FaceEvidenceAnalyzer`, `AnimalCloseUpDetector`                                                                    |
| [RawCullCore]({{< relref "/docs/reference/packages/rawcullcore.md" >}})           | `RawCullCore`                                                                                                                                                | `RawCullFileItem`, `RawCullSourceCatalog`, `ExifMetadata`, burst inputs/results/configurations, ranking evidence, histograms; the app exposes compatibility typealiases such as `FileItem` |
| [PhotoAIKit]({{< relref "/docs/reference/packages/photoaikit.md" >}})             | `PhotoAIContracts`, `CoreAICLIPBackend`, `CoreAIQwenBackend`, `CoreAISAM3Backend`, `VisionFeaturePrintBackend`, `PhotoAIWorkflows`, `PhotoAIStorage` (`CoreAIEfficientSAMBackend` is linked but not imported) | `AIImageSource`, model identities/resources, similarity artifacts/descriptors, provider protocols, segmentation requests/results, mask stores and workflows                                |
| [PhotoEvidenceKit]({{< relref "/docs/reference/packages/photoevidencekit.md" >}}) | `PhotoEvidenceContracts`, `PhotoEvidenceEngine`, `PhotoEvidenceUI` | `CloseUpFrame`, region/viewport/source descriptors, AF availability, renderer and region-store protocols, `CloseUpModel`, `CloseUpPanel` |
| RsyncArguments                        | `RsyncArguments`                                                                                                                                             | rsync argument builders used by `Params` and `ArgumentsSynchronize`                                                                                                                        |
| RsyncProcessStreaming                 | `RsyncProcessStreaming`                                                                                                                                      | `RsyncProcess` and `ProcessHandlers` used by the copy executor                                                                                                                             |
| ParseRsyncOutput                      | `ParseRsyncOutput`                                                                                                                                           | parsed transfer progress and totals used by `RemoteDataNumbers`                                                                                                                            |
| DecodeEncodeGeneric                   | `DecodeEncodeGeneric`                                                                                                                                        | generic JSON encode/decode used by saved-file persistence                                                                                                                                  |
| [XMPSidecarKit]({{< relref "/docs/reference/packages/xmpsidecarkit.md" >}}) | `XMPSidecarKit`, `XMPSidecarUI` | Sidecar planning, patching and exchange state; `XMPSidecarUI` supplies the plan table in the review sheet; used by `XMPExchangeController`, `XMPExchangeAdapter` and `XMPExchangeSheet` |

RawCull owns the translations between these vocabularies. None of the five
architecture packages imports another merely to share an app model.

## Dependency Direction

```mermaid
flowchart TD
    UI["RawCull SwiftUI"] --> Host["RawCull composition, adapters, policy, persistence"]
    Host --> Parser["RawParserKit\nRAW decode + normalized metadata"]
    Host --> Analysis["PhotoAnalysisKit\nmeasurements + masks"]
    Host --> AI["PhotoAIKit products\nAI contracts + backends + workflows"]
    Host --> Core["RawCullCore\npure grouping + ranking"]
    Host --> Evidence["PhotoEvidenceKit products\nmanual close-up inspection"]
    Host --> Args["RsyncArguments"]
    Host --> Process["RsyncProcessStreaming"]
    Host --> Output["ParseRsyncOutput"]
    Host --> JSON["DecodeEncodeGeneric"]
    Parser -. "app adapter" .-> Core
    Analysis -. "app adapter" .-> Core
    AI -. "app adapter" .-> Core
```

Solid arrows are compile-time imports by the app. Dotted arrows
are value translation performed by RawCull, not package dependencies.

The three rsync support packages do not depend on one another. RawCull connects
argument building, process execution and streamed-output parsing in its copy
workflow. The runtime sequence is not a package import chain.

## Recommended Reading Order

1. [RawParserKit]({{< relref "/docs/reference/packages/rawparserkit.md" >}}) — a file becomes an orientation-normalized
   image and neutral metadata.
2. [PhotoAnalysisKit]({{< relref "/docs/reference/packages/photoanalysiskit.md" >}}) — a decoded image becomes sharpness,
   saliency, focus evidence, and masks.
3. [RawCullCore]({{< relref "/docs/reference/packages/rawcullcore.md" >}}) — measurements become burst boundaries,
   recommendations, and review state.
4. [PhotoAIKit]({{< relref "/docs/reference/packages/photoaikit.md" >}}) — optional CLIP similarity/semantic search and
   segmentation run behind typed contracts.
5. [PhotoEvidenceKit]({{< relref "/docs/reference/packages/photoevidencekit.md" >}}) — manual regions, retained references,
   source-labeled crops, and optional recorded AF-point assistance.
6. [XMPSidecarKit]({{< relref "/docs/reference/packages/xmpsidecarkit.md" >}}) — ratings and rejects exchanged with
   editors through XMP sidecars, with change detection and minimal patches.
   Version 1.0.0; not yet imported by RawCull.
7. Return to the app pages to see RawCull compose those independent boundaries,
   persist results, and present policy.

When a package pin changes, compare its manifest and public source at the new
resolved revision before updating this documentation. A sibling checkout may be
ahead of the revision RawCull actually builds.

The Xcode project also lists `PhotoEvidenceDemo`, the package's executable
example, as a product reference. RawCull source imports the three library
products above; the demo is not a fourth library API.

## End-to-End Ownership

| Step | Package output | RawCull responsibility |
| --- | --- | --- |
| Decode | RawParserKit image and metadata | Retain sandbox access, select preview/development policy, cache decoded work |
| Measure | PhotoAnalysisKit scores, evidence, masks | Combine source identity with analysis descriptor and reject stale results |
| Infer | PhotoAIKit embeddings, semantic results, segmentation | Install models, admit requests, choose fallback and publish current results |
| Recommend | RawCullCore grouping and ranking values | Supply ordered inputs and evidence; preserve photographer decisions |
| Inspect | PhotoEvidenceKit crops and session state | Supply truthful source labels, file/settings revisions, AF mapping and region storage |

PhotoEvidenceKit consumes host-rendered images through an injected renderer.
It does not import the decoder, analysis, AI, or ranking packages. A close-up
can help a photographer evaluate a recommendation without becoming new ranking
evidence automatically. See the individual guides for invalidation and failure
behavior at each boundary.
