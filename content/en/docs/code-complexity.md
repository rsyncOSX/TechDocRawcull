+++
author = "Thomas Evensen"
title = "Code Complexity Assessment"
linkTitle = "Code Complexity"
description = "Where RawCull's source is large, dense, or hard to follow, and what to refactor first."
date = "2026-11-30"
lastmod = "2026-12-10"
tags = ["complexity", "refactoring", "swift", "swiftui"]
categories = ["technical details"]
weight = 90

reviewed_commit = "2c0c483bf71b993bab795ca8f0f1bd955261b425"
reviewed_version = "3.5.4"
reviewed_build = 481
reviewed_on = "2026-12-13"
review_scope = "Delta-verified against 3.5.4 build 481: the measurements stay at build 472; build 481 adds about 900 lines of eye state in small files and moves tests out, which the prioritised list does not depend on."
+++

# Code Complexity Assessment

This page records how complex that code is, where the complexity sits, and which parts an average Swift and SwiftUI developer will find hard to follow.

**Overall rating: moderate, about 6 out of 10** (10 is hardest to follow). Most of the code is well structured. The complexity is concentrated in a handful of places, and most of it comes from the problem itself (AI pipelines, concurrency, burst analysis) rather than from careless code.

{{% alert title="About the numbers" color="info" %}}
Line counts, nesting depth and branch counts come from a quick heuristic script that matches braces and declarations. They are approximate. Type sizes add up the main declaration and all its extensions. The "most connected" figures come from the graphify knowledge graph built on the same commit.
{{% /alert %}}

{{% alert title="Since build 472" color="warning" %}}
The figures below were measured at 3.5.1 build 472 and were not remeasured. A file-level count at 3.5.3 build 478 ([108c4fa5](https://github.com/rsyncOSX/RawCull/commit/108c4fa5d851c39b1f123cb9ed4e4058b860aec3)) shows where they have moved. The app target gained about 2,000 lines and 10 files, mostly XMP exchange, burst evidence on Close Up cards and the burst map. `BurstCullingWorkspaceView.swift` grew from about 590 to about 710 lines, so the view singled out below is now larger. The other large types in the table changed by fewer than 25 lines each. The overall rating stands.
{{% /alert %}}

## What is in good shape

- About 54,000 lines across 351 source files, so the average file is about 150 lines.
- Functions are mostly small. Of about 1,500 functions, the median is 8 lines and 90% are under 37 lines. Only 23 are over 100 lines, and most of those are SwiftUI `body` properties.
- Modern Swift concurrency is used consistently: actors, `@MainActor` and `Task`. There are only 3 uses of `DispatchQueue` and 1 lock.
- The knowledge graph finds no import cycles.

## 1. Large types with several responsibilities

This is the main structural problem. Several types are split across `+Something.swift` extension files. That splits up the file, but not the responsibilities.

| Type | Lines (all files) | Files | Approx. stored state | Notes |
|---|---:|---:|---:|---|
| `MCPAnalysisController` | ~1,450 | 4 | ~18 | Setup, analysis and follow-ups in one controller. |
| `CombinedReviewFeature` | ~1,270 | 5 | ~40 | The whole AI review pipeline: planning, segmentation, synthesis, manifest. |
| `SimilarityScoringModel` | ~1,100 | 1 | ~50 | Embeddings and indexing, similarity ranking, burst grouping, and a forwarding layer of about 12 properties into `RawCullSemanticSearchModel`. The clearest example of a type with several jobs. |
| `CatalogController` | ~1,020 | 7 | ~25 | Spread over Loading, AIAnalysis, Sharpness, Similarity and more. Acts as a coordinator for most features. |
| `BurstWorkflowController` | ~900 | 2 | ~36 | `BurstWorkflowController+Grouping.swift` alone has about 50 methods: analysis lifecycle, re-grouping, user actions, review queue, undo and persistence. |
| `AnalysisJobStore` | ~815 | 2 | — | MCP job state and follow-ups. |
| `BurstCullingWorkspaceView` | ~590 | 1 | ~45 | A single view holding a lot of state. |

The knowledge graph's most connected nodes point the same way:

1. `RawCullFileItem`: 346 edges. Fine for the core model type.
2. `BurstWorkflowController`: 111 edges.
3. `SimilarityScoringModel`: 106 edges.
4. `CombinedReviewFeature`: 103 edges.
5. `CatalogController`: 101 edges.
6. `AnalysisJobStore`: 88 edges.
7. `MCPAnalysisController`: 83 edges.

## 2. The hardest code to read: the Combined Review pipeline

`CombinedReviewFeature.plan(_:context:)` in `Intelligence/CombinedReview/Execution/CombinedReviewExecution.swift` is about 160 lines. It is the hardest code in the project to follow:

- It often puts several statements and declarations on one line.
- 48 lines in the file are over 160 characters. Most of the project stays well within normal line widths.
- Async closures are nested inside `perform(...)` blocks, and those closures build records inline.
- It leans on a lot of domain vocabulary: subjects, masks, registration, provenance, omissions, limitations, "abstain".

`synthesize` in the same file (about 113 lines) is similar. So is the rest of `Intelligence/CombinedReview/`:

| File | Lines over 160 characters |
|---|---:|
| `Execution/CombinedReviewExecution.swift` | 48 |
| `CombinedReviewResponse.swift` | 19 |
| `Evidence/ReviewEvidence.swift` | 17 |
| `Evidence/ReviewSynthesisGrounding.swift` | 16 |
| `Execution/CombinedReviewComparisonExecution.swift` | 13 |

The Swift in this area isn't advanced. It is hard because of the density and the amount of domain knowledge it assumes. Reformatting it to the line width used elsewhere would already help a lot.

## 3. Cancellation and freshness checks

Long-running work (similarity indexing, burst analysis, artifact hydration) protects itself against stale results with several patterns at once:

- Generation counters (a number bumped each time a new run starts, so older runs can tell they are out of date)
- Cancellation epochs
- Idle waiters
- `[weak self]` captures with `MainActor.run` hops back to the main actor

`SimilarityScoringModel.indexFiles` is about 220 lines of this. The code looks correct, but the reader has to keep track of which counter guards which result. `SimilarityScoringModel.swift` alone mentions "Generation" 25 times. Across the project there are about 500 uses of `nonisolated` and about 150 `Task {}` / `Task.detached` sites.

This is the second area that needs real concurrency experience. See also [Concurrency]({{< ref "concurrency.md" >}}).

## 4. Large SwiftUI views

These are long rather than conceptually hard, and pulling out subviews fixes them.

**Longest `body` properties**

| View | Lines | Nesting | Branches |
|---|---:|---:|---:|
| `BurstCullingWorkspaceView` | 226 | 6 | 32 |
| `MemoryTab` | 181 | 9 | 4 |
| `ZoomOverlayView` | 179 | 3 | 15 |
| `RawCullMainView` | 174 | 5 | 22 |
| `CandidateInspectorView` | 160 | 6 | 33 |
| `ThumbnailKeyNavigationModifier` | 154 | 6 | 42 |
| `CacheSettingsTab` | 144 | 6 | 9 |

**Deepest nesting (9–10 levels)**

- `ImageTableVerticalView.body`
- `MemoryTab.body`
- `CullingGridView.body`
- `BurstWorkspaceFilmstrip.body`
- `CombinedReviewTaskHistory.body`

`ThumbnailKeyNavigationModifier.body` deserves a special mention. Inside an `NSEvent` key monitor closure it does keyboard routing, file-list filtering and sorting, and maps raw key codes (123–126). It has more branches than any other function in the project.

## Can an average Swift/SwiftUI developer follow it?

| Area | Verdict |
|---|---|
| Views, settings, catalog loading, caching, most models | **Yes.** Plain, idiomatic Swift and SwiftUI. |
| Burst workflow, similarity indexing | **With effort**, mostly because of the generation and cancellation patterns. |
| Combined Review pipeline, MCP analysis controller | **Hard.** You need to know the domain, and the code is written very densely. |

## Suggested follow-ups

In order of value:

1. **Split `SimilarityScoringModel`** into indexing, ranking and burst grouping, and remove the semantic-search forwarding properties. Callers can talk to `RawCullSemanticSearchModel` directly.
2. **Reformat and break up `CombinedReviewFeature.plan` and `synthesize`.** One statement per line, normal line width, and the per-concept segmentation and head association moved into named helpers.
3. **Pull the key routing out of `ThumbnailKeyNavigationModifier`** into a plain, testable type, with named constants instead of raw key codes.
4. Break up the longest SwiftUI `body` properties into subviews, starting with `BurstCullingWorkspaceView` and `CandidateInspectorView`.
5. Consider whether `BurstWorkflowController+Grouping` should become separate collaborators: analysis lifecycle, review queue, and user actions with undo.
