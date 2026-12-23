+++
aliases = ["/docs/code-complexity/"]
weight = 40
author = "Thomas Evensen"
title = "Code Complexity Assessment"
linkTitle = "Code Complexity"
description = "Where RawCull's source is large, dense, or hard to follow, and what to refactor first."
date = "2026-11-30"
lastmod = "2026-12-17"
tags = ["complexity", "refactoring", "swift", "swiftui"]
categories = ["technical details"]
reviewed_commit = "d899e03620a101804e97788cdf5141a64b5f1d4d"
reviewed_version = "3.5.5"
reviewed_build = 495
reviewed_on = "2026-12-23"
review_scope = "Checked against 3.5.5 build 495 at d899e036: build 495 changes, names, source links and package versions, and moved into the new structure; not re-read claim by claim. Before that: Delta-verified against 3.5.4 build 492 at 09d7be69 (head-based soft frames, Z in the zoom view): nothing this page describes changed. Before that: Delta-verified against 3.5.4 build 491 at 074359db (next step, Burst checks, ranking by the soft-frame check): nothing this page describes changed. Before that: Checked against 3.5.4 build 487 at 55f630d6: SimilarityScoringModel sizes only. Before that: Delta-verified against 3.5.4 build 486 at fff584d1 (soft-frame check, AI assessment card): nothing this page describes changed. Before that: Delta-verified against 3.5.4 build 485 at 61b8a2b9 (re-ranking after Re-score): nothing this page describes changed. Before that: Delta-verified against 3.5.4 build 484 at 562f4350 (optional outline sharpness): nothing this page describes changed. Before that: Checked against 3.5.4 build 483 at ea6a14db: BurstWorkflowController size remeasured. Before that: Delta-verified against 3.5.4 build 482 at 02d117d4 (People Ranking for groups): nothing this page describes changed. Before that: Remeasured at 3.5.4 build 481 (aae5c498, after the SimilarityScoringModel refactor) with a rewritten heuristic script; the most connected nodes come from the graphify graph rebuilt on 2026-12-14 just before that refactor."
+++

# Code Complexity Assessment

This page records how complex RawCull's code is, where the complexity sits, and which parts an average Swift and SwiftUI developer will find hard to follow.

**Overall rating: moderate, about 6 out of 10** (10 is hardest to follow). Most of the code is well structured. The complexity is concentrated in a handful of places, and most of it comes from the problem itself (AI pipelines, concurrency, burst analysis) rather than from careless code.

{{% alert title="About the numbers" color="info" %}}
All figures were measured on the app target (`RawCull/RawCull`, tests excluded) at 3.5.4 build 481, commit `aae5c498`, which includes the `SimilarityScoringModel` refactor. Line counts, nesting depth and branch counts come from a quick heuristic script that matches braces and declarations, so they are approximate. Type sizes add up the main declaration and all its extensions. The script was rewritten for this pass, so nesting and branch counts can differ by one or two from earlier versions of this page even where the code did not change. The "most connected" figures come from the graphify knowledge graph rebuilt on 2026-12-14, which also covers the local packages and the MCP tool. That graph was built just before the refactor, so its figures for `SimilarityScoringModel` still include burst grouping.
{{% /alert %}}

## What is in good shape

- About 54,000 lines across 356 source files, so the average file is about 150 lines.
- Functions are mostly small. Of about 1,550 functions, the median is 8 lines and 90% are under 37 lines. Only 20 are over 100 lines, and 14 of those are SwiftUI `body` properties.
- Modern Swift concurrency is used consistently: actors, `@MainActor` and `Task`. There are only 3 uses of `DispatchQueue` and 2 locks (an `OSAllocatedUnfairLock` in `SharedMemoryCache` and a `Mutex` in `EyeStateQwenSource`).
- The knowledge graph finds no import cycles.

## 1. Large types with several responsibilities

This is the main structural problem. Several types are split across `+Something.swift` extension files. That splits up the file, but not the responsibilities.

| Type | Lines (all files) | Files | Notes |
|---|---:|---:|---|
| `MCPAnalysisController` | ~1,430 | 4 | Setup, analysis and follow-ups in one controller. |
| `CombinedReviewFeature` | ~1,310 | 5 | The whole AI review pipeline: planning, segmentation, synthesis, manifest. |
| `CatalogController` | ~1,000 | 7 | Spread over Loading, AIAnalysis, Sharpness, Similarity and more. Acts as a coordinator for most features. |
| `BurstWorkflowController` | ~950 | 2 | `BurstWorkflowController+Grouping.swift` alone has about 54 functions: analysis lifecycle, re-grouping, user actions, review queue, undo and persistence. |
| `AnalysisJobStore` | ~830 | 2 | MCP job state and follow-ups, in the `RawCullMCP` tool rather than the app target. |
| `SimilarityScoringModel` | ~760 | 1 | Embeddings and indexing, and similarity ranking. Down from about 1,050 lines: build 481 moved burst grouping into `SimilarityBurstGroupingModel` (about 260 lines) and removed the forwarding layer into `RawCullSemanticSearchModel`. |
| `BurstCullingWorkspaceView` | ~710 | 1 | A single view holding a lot of state. It has grown by about 120 lines since this page was first written. |

The knowledge graph's most connected nodes point the same way. Of the top ten, `CGRect` (105 edges) is a system type. The other nine are:

1. `RawCullFileItem`: 343 edges. Fine for the core model type.
2. `BurstWorkflowController`: 120 edges.
3. `CombinedReviewFeature`: 107 edges.
4. `SimilarityScoringModel`: 104 edges, counted before burst grouping moved out.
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

`SimilarityScoringModel.indexFiles` is about 230 lines of this. The code looks correct, but the reader has to keep track of which counter guards which result. `SimilarityScoringModel.swift` alone mentions "Generation" 20 times. Burst grouping keeps its own run counter in `SimilarityBurstGroupingModel`. Across the app target there are about 530 uses of `nonisolated` and about 150 `Task {}` / `Task.detached` sites.

This is the second area that needs real concurrency experience. See also [Concurrency]({{< relref "/docs/speed/concurrency.md" >}}).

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

1. **Reformat and break up `CombinedReviewFeature.plan` and `synthesize`.** One statement per line, normal line width, and the per-concept segmentation and head association moved into named helpers.
2. **Pull the key routing out of `ThumbnailKeyNavigationModifier`** into a plain, testable type, with named constants instead of raw key codes.
3. **Break up the longest SwiftUI `body` properties** into subviews, starting with `BurstCullingWorkspaceView`, which keeps growing, and `CandidateInspectorView`.
4. Consider whether `BurstWorkflowController+Grouping` should become separate collaborators: analysis lifecycle, review queue, and user actions with undo.

**Done in build 481: shrinking `SimilarityScoringModel`.** It was the first follow-up on this list and was done in two steps. First, the semantic-search forwarding layer went: about 13 properties and 8 methods that only passed calls on to `RawCullSemanticSearchModel`. Callers now use `similarityModel.semanticSearchModel` directly. Then burst grouping moved into `SimilarityBurstGroupingModel`, which `SimilarityScoringModel` owns as `burstGrouping`. It holds the groups, the lookup, boundary evidence, sensitivity, burst mode, the grouping task and its run counter, and the adjacent-distance cache. `groupBursts` stays on `SimilarityScoringModel` because it hands the current embeddings and similarity service to the run. Views are unchanged; they still go through `RawCullSimilarityFeature`. The full test plan with Thread Sanitizer passed afterwards (830 tests).

Indexing and ranking stay together on purpose. Ranking is small and reads the indexing state directly, so splitting them would cost more than it gains.
