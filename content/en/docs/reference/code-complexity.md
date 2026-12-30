+++
aliases = ["/docs/code-complexity/"]
weight = 40
author = "Thomas Evensen"
title = "Code Complexity Assessment"
linkTitle = "Code Complexity"
description = "Where RawCull's source is large, dense, or hard to follow, and what to refactor first."
date = "2026-11-30"
lastmod = "2026-12-30"
tags = ["complexity", "refactoring", "swift", "swiftui"]
categories = ["technical details"]
reviewed_commit = "de69823f0732a976e574f6198c9cd54f6dad11fb"
reviewed_version = "3.5.6"
reviewed_build = 499
reviewed_on = "2026-12-30"
review_scope = "Read in full against the source at 3.5.6 build 499 and rewritten as a learning chapter. Earlier reviews are in the review record."
+++

# Code Complexity Assessment

**You will learn** where RawCull's code is hard to read, why, and how to find such places in your own code.

**Overall: moderate, about 6 out of 10**, where 10 is hardest. Most of the code is easy to follow. The difficult parts are few, and most are difficult because the problem is: AI pipelines, concurrency and burst analysis.

{{% alert title="About the numbers" color="info" %}}
Measured on the app target (`RawCull/`, without tests) at 3.5.6 build 499, commit `de69823f`. A small script matches braces and declarations, so the numbers are approximate. The script was rewritten for this review and also counts short functions that the earlier one missed. Compare numbers within this page, not with older versions of it. Type sizes include all extensions.
{{% /alert %}}

## Three kinds of difficult

A long function is not always hard, and a short one is not always easy. Ask *what must I hold in my head?*

| Kind | What you must remember | Example in RawCull | Usual cure |
| --- | --- | --- | --- |
| **Size** | Where you are | `BurstCullingWorkspaceView.body` | Split it |
| **Density** | Many things per line | `CombinedReviewFeature.plan` | One statement per line, named steps |
| **Time** | What may have changed during an `await` | `SimilarityScoringModel.indexFiles` | One owner for the check, and tests that force the order |

Splitting helps against size. It can make *time* worse, because the checks are then in different files from the work they protect.

## What is in good shape

- About 60,000 lines in 379 files, so an average file has about 160 lines.
- About 1,860 functions. The median is 9 lines and 90 % have at most 32. Twenty have more than 100.
- Swift concurrency is used throughout. `DispatchQueue` appears 3 times and there are 2 locks: one in `SharedMemoryCache` and one in `EyeStateQwenSource`. Both protect a value that must be read without `await`.

## 1. Large types with several jobs

| Type | Lines | Files | What it holds |
| --- | ---: | ---: | --- |
| `MCPAnalysisController` | 1,560 | 5 | Setup, analysis, soft frames and follow-ups for MCP |
| `CombinedReviewFeature` | 1,320 | 5 | The whole Review: plan, segmentation, report, manifest |
| `BurstWorkflowController` | 1,210 | 3 | Analysis, regrouping, decisions, review queue, undo, saving |
| `CatalogController` | 1,020 | 7 | Loading, filters, sharpness, similarity, AI input |
| `BurstCullingWorkspaceView` | 830 | 1 | The burst screen |
| `SimilarityScoringModel` | 760 | 1 | Indexing and similarity ranking |
| `BurstBatchAssessment` | 580 | 1 | AI comments for many bursts |
| `BurstAnalysisCoordinator` | 580 | 3 | Runs and stores one burst analysis |

Several are spread over `Type+Something.swift` files. That makes each *file* shorter. The type still has the same state and the same number of reasons to change.

**How to see the difference.** `SimilarityScoringModel` once held burst grouping too. It moved into `SimilarityBurstGroupingModel`, with its own groups, task and run counter. That was a real split: you can now read grouping without knowing indexing. Moving the same functions to `SimilarityScoringModel+Grouping.swift` would have changed nothing but the scrolling.

Not every large type should be split. Indexing and ranking stay together, because ranking is small and reads the indexing state directly.

## 2. Dense code: the Review pipeline

`CombinedReviewFeature.plan(_:context:)` has about 160 lines, and is the hardest code in the project.

- Several statements often share one line.
- Closures are nested in `perform(…)` calls and build records inline.
- You must know the words: subject, mask, registration, provenance, omission, limitation.

Long lines show where the density is. The app has 228 lines of more than 160 characters:

| File | Such lines |
| --- | ---: |
| `CombinedReviewExecution.swift` | 48 |
| `HelpContent.swift` (Help text, not logic) | 25 |
| `CombinedReviewResponse.swift` | 19 |
| `ReviewEvidence.swift` | 17 |
| `ReviewSynthesisGrounding.swift` | 16 |
| `CombinedReviewComparisonExecution.swift` | 13 |

The Swift is not advanced. Read [Full Review Execution]({{< relref "/docs/ai/full-review.md" >}}) first, then the code: when the stages have names in your head, the lines are much easier.

## 3. Time: is this result still wanted?

Long work protects itself in several ways at once:

- a **generation**, a number raised for each new run
- a **cancellation epoch**
- waiters that resume when the work is idle
- `[weak self]` and a return to the main actor

`SimilarityScoringModel.indexFiles` is about 230 lines of this, the longest function in the app. The word *generation* appears about 30 times in that file. For each `await` you must know which counter protects the line after it.

**Example.** The index run for folder A is waiting for a save. You open folder B. When A continues, its data is correct and must still be thrown away. Nothing in the *data* shows that. Only the counter does. See [Swift patterns]({{< relref "/docs/start/swift-patterns.md" >}}) and [Concurrency]({{< relref "/docs/speed/concurrency.md" >}}).

The app has about 180 places that start a `Task`, 17 of them detached.

## 4. Long SwiftUI views

| `body` of | Lines | Nesting | Branches |
| --- | ---: | ---: | ---: |
| `BurstCullingWorkspaceView` | 273 | 7 | 44 |
| `RawCullMainView` | 184 | 4 | 27 |
| `MemoryTab` | 181 | 8 | 3 |
| `ZoomOverlayView` | 180 | 4 | 14 |
| `CandidateInspectorView` | 160 | 5 | 38 |
| `ThumbnailKeyNavigationModifier` | 153 | 6 | 50 |
| `CacheSettingsTab` | 147 | 5 | 16 |
| `AIAssessmentWorkspace` | 128 | 5 | 19 |
| `CullingGridView` | 126 | 9 | 13 |

Read the columns together. `MemoryTab` is long and deep with 3 branches: a list of rows, easy to read. `CandidateInspectorView` is shorter, but its 38 branches mean many possible pictures.

`ThumbnailKeyNavigationModifier` is the special one. Its `body` installs a key monitor, filters and sorts files, and handles raw key codes such as 18, 29 and 126. The codes have comments, but a test cannot reach the choice without a window.

## Can you follow it?

| Area | |
| --- | --- |
| Views, settings, loading, caches, most models | **Yes**, with ordinary Swift and SwiftUI |
| Burst workflow, similarity indexing | **With effort**, because of time |
| Review pipeline, MCP controller | **Hard.** Learn the domain first |

## What to improve first

1. **Reformat `plan` and `synthesize`** in the Review pipeline: one statement per line, and named helpers for the steps per concept.
2. **Move key routing out of `ThumbnailKeyNavigationModifier`** into a plain type with named keys, as `ThumbnailKeyAction` already does for some.
3. **Split the longest `body` properties**, starting with `BurstCullingWorkspaceView`.
4. **Consider splitting `BurstWorkflowController`** into analysis, review queue, and decisions with undo.

## Try it

Choose one function of more than 100 lines. Decide which of the three kinds it is *before* you think about a cure. Then write down what a reader has to remember on its middle line.

