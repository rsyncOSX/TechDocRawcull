+++
aliases = ["/docs/packages/"]
weight = 10
author = "Thomas Evensen"
title = "RawCull Packages"
linkTitle = "Packages"
date = "2026-08-21"
lastmod = "2026-12-30"
description = "Pinned package revisions, imported products, dependency direction, and the recommended architecture reading order."
tags = ["ai", "analysis", "raw", "swift-package", "packages"]
categories = ["technical details"]
mermaid = true
reviewed_commit = "de69823f0732a976e574f6198c9cd54f6dad11fb"
reviewed_version = "3.5.6"
reviewed_build = 499
reviewed_on = "2026-12-30"
review_scope = "Read in full against the source at 3.5.6 build 499 and rewritten as a learning chapter. Earlier reviews are in the review record."
+++

# RawCull Packages

**You will learn** which packages RawCull is made of, what crosses each border, and how to know exactly which version you are reading.

**Read these files in order:** [Package.resolved](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull.xcodeproj/project.xcworkspace/xcshareddata/swiftpm/Package.resolved), then one `Package.swift` at a time, starting with [Package.swift](https://github.com/rsyncOSX/RawCullCore/blob/ea8ac2fc6611949af2b55ec433456bfe502cf886/Package.swift). New to packages, products, targets and modules? Read [One Package, Three Imports]({{< relref "/docs/reference/packages/package-modules.md" >}}) first.

**The problem.** RawCull reads RAW files, measures pixels, runs AI models, ranks bursts and exchanges ratings. In one target, any file could use any other, and a small change in one place could break something far away. A package can only be used through its public door, and it cannot reach back into the app.

RawCull is the place where they meet. It joins five architecture packages, XMPSidecarKit for ratings, and four small packages for rsync and saving. It alone knows about selection, folder access, caches, saved files and the photographer's decisions.

## Worked example: one photo crosses four borders

`DSC0419` is ranked in its burst.

| Step | Package | In | Out |
| --- | --- | --- | --- |
| 1 | RawParserKit | A file URL | `CGImage` and `RawImageMetadata` |
| 2 | PhotoAnalysisKit | `PhotoAnalysisInput`: the image, ISO, aperture, AF point | `PhotoAnalysisResult` with a focus ratio of 0.60 |
| 3 | PhotoAIKit | `AIImageSource` and the image | A `SimilarityArtifact`, and a distance to `DSC0418` |
| 4 | RawCullCore | `RawCullFileItem`, scores, distances | `BurstAnalysisResult`: 0419 is suggested |

No package knows the one before it. PhotoAnalysisKit never sees a URL, and RawCullCore never sees an image. RawCull translates between them. That is why `RawParserKitImageLoader` and `RawCullPhotoAnalysisAdapter` exist, and why they are good places to start reading.

## Resolved dependencies in build 499

The lockfile has 25 packages. Compared with build 495, PhotoEvidenceKit went from 1.1.6 to 1.1.7, and five indirect ones changed: `swift-asn1`, `swift-collections`, `swift-huggingface`, `swift-jinja` and `swift-nio`. The MCP helper has its own graph and [lockfile](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/Tools/RawCullMCP/Package.resolved).

Every *direct* package has an **exact** version in the Xcode project. An update is therefore always a deliberate edit, never a surprise.

| Identity | Version | Revision |
| --- | --- | --- |
| `coreai-models` | `1.0.0` | `5de95c6cd29e5e390fb36d87e13b2396668f7974` |
| `decodeencodegeneric` | `1.0.0` | `b5ecbbbe1b244191efec1532a979f6ae342d6617` |
| `eventsource` | `1.6.1` | `c3c9534a38895f13a6fd929ea18619c97f889631` |
| `parsersyncoutput` | `1.0.2` | `919711d2eedb56b48cbf199d47cd5d828a96694f` |
| `photoaikit` | `3.1.0` | `26647c62d9933968d92bd00b162290cdd7c78fee` |
| `photoanalysiskit` | `1.4.3` | `88c7fa67348607063d47d588b922b056195dc542` |
| `photoevidencekit` | `1.1.7` | `c6cdd660341ae01d30458c208e507130cd916e2c` |
| `rawcullcore` | `1.1.5` | `ea8ac2fc6611949af2b55ec433456bfe502cf886` |
| `rawparserkit` | `1.3.3` | `26df4abc2178d5c07d08f3883d84d0648f5141d3` |
| `rsyncarguments` | `1.0.0` | `0ff6518136c208dfbecc1a918f045048ca79853d` |
| `rsyncprocessstreaming` | `1.0.0` | `dd86f012b352888fd146e0b6e103740dc237f740` |
| `swift-asn1` | `1.8.1` | `298eca20ac3bff311aea140d21ee221f1cc04460` |
| `swift-atomics` | `1.3.1` | `0442cb5a3f98ab802acb777929fdb446bda11a34` |
| `swift-collections` | `1.7.8` | `c423e344e9d88520855da70b8e51c38624895e8b` |
| `swift-crypto` | `4.5.2` | `da9d28d69ebe3894b18376c8f2395c2f37b8448f` |
| `swift-huggingface` | `1.0.3` | `8a7e49cd3b2f2b2396155a9109f20ced07dca741` |
| `swift-jinja` | `3.6.0` | `81ca063d3717d3d0394b8763c5c8aaa3a429242c` |
| `swift-log` | `1.18.0` | `a8e21d20ba39cdcbd148faf0ea78c7c28206449c` |
| `swift-nio` | `2.106.1` | `ba59188d8fe2b3ae302e70d8836c62a0d50fc38d` |
| `swift-sdk` | `0.12.1` | `a0ae212ebf6eab5f754c3129608bc5557637e605` |
| `swift-system` | `1.9.1` | `97add3185a407c9c2a8b5a09578c49bda2706dba` |
| `swift-transformers` | `1.4.0` | `402a8a1105f52038b0949d9596981fc9e32bed17` |
| `xgrammar` | `0.2.2` | `4d145cc13d878c751ebeed36af1c013074be76bc` |
| `xmpsidecarkit` | `1.0.0` | `11c3cb0d0ffb1e855def9fe8e5bdb541f5fd7eb3` |
| `yyjson` | `0.13.0` | `6447536015f3d600f3d65323b10976103b337ca7` |

Ten are direct dependencies of the app: the five architecture packages, XMPSidecarKit, RsyncArguments, RsyncProcessStreaming, ParseRsyncOutput and DecodeEncodeGeneric. `swift-sdk` belongs to the `rawcull-mcp` helper. The rest come along, mostly through the Core AI backends in PhotoAIKit and the MCP SDK.

**Read the version the app uses.** A package folder beside RawCull on your disk may be newer or older than the pin. To read a file at the pinned version, without changing the folder:

```bash
git -C ../PhotoAIKit show 26647c62d9933968d92bd00b162290cdd7c78fee:Package.swift
```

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

## Rules to keep

1. **No package imports another just to share a type.** Two similar types and one adapter in RawCull are cheaper than a dependency.
2. **Raise a pin on purpose, alone, and read the diff.** Then check the guide for that package.
3. **A package never decides about a photo.** It measures, suggests or shows.

## Try it

Find `import PhotoAnalysisKit` in the RawCull source. Count how many files are views. Then ask what would have to change if you replaced the package.

