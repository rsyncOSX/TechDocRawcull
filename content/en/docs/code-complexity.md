+++
author = "Thomas Evensen"
title = "Code Complexity Assessment"
linkTitle = "Code Complexity"
description = "Where RawCull's source is large, dense, or hard to follow, and what to refactor first."
date = "2026-11-30"
lastmod = "2026-12-14"
tags = ["complexity", "refactoring", "swift", "swiftui"]
categories = ["technical details"]
weight = 90

reviewed_commit = "2c0c483bf71b993bab795ca8f0f1bd955261b425"
reviewed_version = "3.5.4"
reviewed_build = 481
reviewed_on = "2026-12-14"
review_scope = "Remeasured at 3.5.4 build 481 with a rewritten heuristic script, and the most connected nodes taken from the graphify graph rebuilt on 2026-12-14."
+++

# Code Complexity Assessment

This page records how complex RawCull's code is, where the complexity sits, and which parts an average Swift and SwiftUI developer will find hard to follow.

**Overall rating: moderate, about 6 out of 10** (10 is hardest to follow). Most of the code is well structured. The complexity is concentrated in a handful of places, and most of it comes from the problem itself (AI pipelines, concurrency, burst analysis) rather than from careless code.

{{% alert title="About the numbers" color="info" %}}
All figures were measured on the app target (`RawCull/RawCull`, tests excluded) at 3.5.4 build 481. Line counts, nesting depth and branch counts come from a quick heuristic script that matches braces and declarations, so they are approximate. Type sizes add up the main declaration and all its extensions. The script was rewritten for this pass, so nesting and branch counts can differ by one or two from earlier versions of this page even where the code did not change. The "most connected" figures come from the graphify knowledge graph rebuilt on 2026-12-14, which also covers the local packages and the MCP tool.
{{% /alert %}}

## What is in good shape

- About 54,000 lines across 355 source files, so the average file is about 150 lines.
- Functions are mostly small. Of about 1,560 functions, the median is 8 lines and 90% are under 37 lines. Only 20 are over 100 lines, and 14 of those are SwiftUI `body` properties.
- Modern Swift concurrency is used consistently: actors, `@MainActor` and `Task`. There are only 3 uses of `DispatchQueue` and 2 locks (an `OSAllocatedUnfairLock` in `SharedMemoryCache` and a `Mutex` in `EyeStateQwenSource`).
- The knowledge graph finds no import cycles.

## 1. Large types with several responsibilities

This is the main structural problem. Several types are split across `+Something.swift` extension files. That splits up the file, but not the responsibilities.

| Type | Lines (all files) | Files | Notes |
|---|---:|---:|---|
| `MCPAnalysisController` | ~1,430 | 4 | Setup, analysis and follow-ups in one controller. |
| `CombinedReviewFeature` | ~1,310 | 5 | The whole AI review pipeline: planning, segmentation, synthesis, manifest. |
| `SimilarityScoringModel` | ~1,050 | 1 | Embeddings and indexing, similarity ranking, burst grouping, and a forwarding layer into `RawCullSemanticSearchModel` (about 13 read-only properties and 8 methods that only pass the call on). The clearest example of a type with several jobs. |
| `CatalogController` | ~1,000 | 7 | Spread over Loading, AIAnalysis, Sharpness, Similarity and more. Acts as a coordinator for most features. |
| `BurstWorkflowController` | ~920 | 2 | `BurstWorkflowController+Grouping.swift` alone has about 54 functions: analysis lifecycle, re-grouping, user actions, review queue, undo and persistence. |
| `AnalysisJobStore` | ~830 | 2 | MCP job state and follow-ups, in the `RawCullMCP` tool rather than the app target. |
| `BurstCullingWorkspaceView` | ~710 | 1 | A single view holding a lot of state. It has grown by about 120 lines since this page was first written. |

The knowledge graph's most connected nodes point the same way. Of the top ten, `CGRect` (105 edges) is a system type. The other nine are:

1. `RawCullFileItem`: 343 edges. Fine for the core model type.
2. `BurstWorkflowController`: 120 edges.
3. `CombinedReviewFeature`: 107 edges.
4. `SimilarityScoringModel`: 104 edges.
5. `CatalogController`: 102 edges.
6. `AnalysisJobStore`: 87 edges.
7. `RawCullSimilarityFeature`: 83 edges.
8. `MCPAnalysisController`: 82 edges.
9. `RawCullViewModel`: 81 edges.

`BurstWorkflowController` gained the most edges since the previous graph (111 to 120), which matches the burst work that went into recent builds.

## 2. The hardest code to read: the Combined Review pipeline

`CombinedReviewFeature.plan(_:context:)` in `Intelligence/CombinedReview/Execution/CombinedReviewExecution.swift` is about 160 lines. It is the hardest code in the project to follow:

- It often puts several statements and declarations on one line.
- 48 lines in the file are over 160 characters. Most of the project stays well within normal line widths: of the 195 such lines in the app target, nearly all are in `Intelligence/CombinedReview/`.
- Async closures are nested inside `perform(...)` blocks, and those closures build records inline.
- It leans on a lot of domain vocabulary: subjects, masks, registration, provenance, omissions, limitations, "abstain".

`synthesize` in the same file (about 106 lines) is similar. So is the rest of `Intelligence/CombinedReview/`:

| File | Lines over 160 characters |
|---|---:|
| `Execution/CombinedReviewExecution.swift` | 48 |
| `CombinedReviewResponse.swift` | 19 |
| `Evidence/ReviewEvidence.swift` | 17 |
| `Evidence/ReviewSynthesisGrounding.swift` | 16 |
| `Execution/CombinedReviewComparisonExecution.swift` | 13 |

Two more functions in this area are long: `ReviewImageSourceService.load` in `Imaging/ReviewImageSource.swift` (about 140 lines), and `ReviewSelectionReport.validate` in `Evidence/ReviewEvidence.swift`, which is only about 65 lines but has more branches than any function outside the views.

The Swift in this area isn't advanced. It is hard because of the density and the amount of domain knowledge it assumes. Reformatting it to the line width used elsewhere would already help a lot.

## 3. Cancellation and freshness checks

Long-running work (similarity indexing, burst analysis, artifact hydration) protects itself against stale results with several patterns at once:

- Generation counters (a number bumped each time a new run starts, so older runs can tell they are out of date)
- Cancellation epochs
- Idle waiters
- `[weak self]` captures with `MainActor.run` hops back to the main actor

`SimilarityScoringModel.indexFiles` is about 220 lines of this. The code looks correct, but the reader has to keep track of which counter guards which result. `SimilarityScoringModel.swift` alone mentions "Generation" 25 times. Across the app target there are about 530 uses of `nonisolated` and about 150 `Task {}` / `Task.detached` sites.

This is the second area that needs real concurrency experience. See also [Concurrency]({{< ref "concurrency.md" >}}).

## 4. Large SwiftUI views

These are long rather than conceptually hard, and pulling out subviews fixes them.

**Longest `body` properties**

| View | Lines | Nesting | Branches |
|---|---:|---:|---:|
| `BurstCullingWorkspaceView` | 255 | 6 | 42 |
| `MemoryTab` | 181 | 8 | 3 |
| `ZoomOverlayView` | 179 | 4 | 14 |
| `SharedMainToolbarContent` | 161 | 5 | 29 |
| `CandidateInspectorView` | 160 | 5 | 38 |
| `ThumbnailKeyNavigationModifier` | 153 | 6 | 50 |
| `RawCullMainView` | 149 | 4 | 20 |
| `CacheSettingsTab` | 144 | 5 | 15 |

`BurstCullingWorkspaceView.body` is now about 30 lines longer than when this page was first written. `RawCullMainView.body` went the other way, and the toolbar it builds now lives in `SharedMainToolbarContent`, which is itself one of the longest bodies.

**Deepest nesting (8–9 levels)**

- `ImageTableVerticalView.body`
- `CullingGridView.body`
- `MemoryTab.body`
- `ThumbnailSizesTab.body`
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

1. **Shrink `SimilarityScoringModel` in two steps.** The steps carry different risk, so they are listed separately:
   1. **Remove the semantic-search forwarding layer (low risk).** About 13 properties and 8 methods only pass calls on to `RawCullSemanticSearchModel`. Almost all callers are in `RawCullSemanticSearchFeature` and its tests, and views never reach the model directly, so the compiler finds every call site. Three links are not forwarding and must stay: `gridContentRevision` adds both models' counters so the grid redraws when search results change, indexing hands new embeddings to the semantic model through `acceptArtifacts`, and `reset()` resets both.
   2. **Then move burst grouping into its own type (medium-low risk).** Grouping has its own state (groups, lookup, boundary evidence, sensitivity, the adjacent-distance cache) and only reads a snapshot of `embeddings`. The reset path has to keep bumping the grouping generation, so a grouping run left over from before a reset can never match a newer one.

   Keep indexing and ranking together. Ranking is small and reads the indexing state directly, and `RawCullSimilarityFeature` deliberately keeps one observable owner for that state, so splitting them costs more than it gains.
2. **Reformat and break up `CombinedReviewFeature.plan` and `synthesize`.** One statement per line, normal line width, and the per-concept segmentation and head association moved into named helpers.
3. **Pull the key routing out of `ThumbnailKeyNavigationModifier`** into a plain, testable type, with named constants instead of raw key codes.
4. **Break up the longest SwiftUI `body` properties** into subviews, starting with `BurstCullingWorkspaceView`, which keeps growing, and `CandidateInspectorView`.
5. Consider whether `BurstWorkflowController+Grouping` should become separate collaborators: analysis lifecycle, review queue, and user actions with undo.
