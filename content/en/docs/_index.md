---
title: RawCull Tech Documentation
linkTitle: Documentation
menu: { main: { weight: 20 } }
lastmod: 2026-12-30

reviewed_commit: "de69823f0732a976e574f6198c9cd54f6dad11fb"
reviewed_version: "3.5.6"
reviewed_build: 499
reviewed_on: "2026-12-30"
review_scope: "Read in full against the source at 3.5.6 build 499 and rewritten as the opening of the book. Earlier reviews are in the review record."
---

## RawCull Developer Notes

**You will learn** how a real macOS app is built: where the code is, how a photo moves through it, and which rules must survive a change.

You should know some Swift and SwiftUI. You do not need to know RawCull, RAW files or AI models. Those are explained where they are needed.

**Read it like a book.** The parts go from the basics to the advanced features. Most chapters have the same form:

1. **You will learn**: one sentence, so you can skip what you know.
2. **Read these files in order**: open them beside the page.
3. **The problem**: what goes wrong with the simple solution.
4. **How RawCull does it**, with an example.
5. **Rules to keep**, and something to **try**.

**The same five photos follow you.** *Saturday Shoot* is a folder with `DSC0417` to `DSC0421`. The middle three are a burst of a kingfisher, and `DSC0419` is the best. When a chapter needs an example, it is usually one of these. Their numbers are invented to make the calculation easy to follow, unless the text says *measured*.

| Part | Contents |
| --- | --- |
| [Start Here]({{< relref "/docs/start/_index.md" >}}) | the journey of one photo and the Swift patterns |
| [1. Basics]({{< relref "/docs/basics/_index.md" >}}) | launch, open, show, rate, save, copy |
| [2. Speed and Memory]({{< relref "/docs/speed/_index.md" >}}) | concurrency, caches, memory pressure |
| [3. Image Analysis]({{< relref "/docs/analysis/_index.md" >}}) | RAW files, focus points, sharpness, subject outline |
| [4. Bursts]({{< relref "/docs/bursts/_index.md" >}}) | grouping, ranking, reviewing, checks |
| [5. AI and Automation]({{< relref "/docs/ai/_index.md" >}}) | models, search, eye state, Review, assessment |
| [6. MCP Server]({{< relref "/docs/mcp/_index.md" >}}) | connecting an AI client, tools, the helper, shared jobs |
| [7. Test Results]({{< relref "/docs/tests/_index.md" >}}) | what tests on real photos have shown |
| [8. Reference]({{< relref "/docs/reference/_index.md" >}}) | packages, API, settings, roadmap, review record |

Source paths are relative to the named repository. Source links point to fixed
commits. Package paths belong to the separately versioned Swift packages that
`RawCull.xcodeproj` references; this documentation repository does not contain
source snapshots.

The pages were last updated for **RawCull 3.5.6 build 499**. See
[What is new]({{< relref "/docs/reference/whats-new.md" >}}) and the
[review record]({{< relref "/docs/reference/update.md" >}}), which says what was checked and lists
known defects. Those defects are useful exercises: each names the code, the
mistake and the rule that would have prevented it.

## Repository And Target Map

| Area                       | Primary source                                                            | Responsibility                                                                                                                |
| -------------------------- | ------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| App composition            | [RawCull/Main/RawCullApp.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Main/RawCullApp.swift)                                           | Uses `RawCullApplicationState.live()` to assemble stable models/features, inject environment state, and define windows and commands |
| Main presentation          | [RawCull/Main/RawCullMainView.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Main/RawCullMainView.swift)                                      | Shows one of the four places, Photos, Bursts, Rated and AI Review, or a comparison, and owns top-level sheets and overlays                  |
| App orchestration          | [RawCull/Model/ViewModels/RawCullViewModel.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Model/ViewModels/RawCullViewModel.swift) | Assembles catalog, culling, burst, presentation and AI owners for environment injection                         |
| Background ownership       | `RawCull/Actors/`                                                         | Serializes scans, thumbnail requests, caches, persistence, extraction, and contention gates                                   |
| App services and adapters  | `RawCull/Model/`                                                          | Connects the UI model to RAW parsing, sharpness analysis, AI providers, persistence, diagnostics, and rsync                   |
| Reusable domain logic      | `RawCullCore` package                                                     | Value models and pure algorithms such as burst grouping and ranking                                                           |
| RAW decoding               | `RawParserKit` package                                                    | Dedicated ARW/NEF/DNG and generic macOS-backed RAW dispatch, metadata normalization, MakerNote parsing, thumbnail extraction, and preview creation              |
| Image analysis             | `PhotoAnalysisKit` package                                                | Sharpness, saliency, focus evidence, masks, and analysis descriptors                                                          |
| AI contracts and workflows | `PhotoAIKit` package products                                             | Typed similarity artifacts, Vision/CLIP backends, semantic search, segmentation, and storage contracts                        |
| Tests                      | `RawCullTests/` and package test targets                                  | Executable behavior contracts, concurrency checks, cache identity checks, and integration coverage                            |

## Architectural Shape

```mermaid
flowchart TD
    App["RawCullApp: composition root"] --> Main["RawCullMainView: presentation router"]
    App --> VM["RawCullViewModel: workspace composition"]
    VM --> Owners["Observable state and workflow controllers"]
    Main --> Owners
    Owners --> Feature["Feature models: culling, sharpness, similarity, Review, settings"]
    Owners --> Actors["Actors: scan, thumbnail, cache, persistence, export"]
    Feature --> Analysis["PhotoAnalysisKit"]
    Feature --> AI["PhotoAIKit services and typed artifacts"]
    Actors --> Parser["RawParserKit"]
    Owners --> Core["RawCullCore pure models and algorithms"]
    Actors --> Storage["Application Support, Caches, selected folders"]
```

The boundaries are based on ownership:

- SwiftUI views render observable state and translate gestures, commands, and
  bindings into model actions.
- `RawCullViewModel` and feature view models are `@MainActor` because their
  state drives presentation.
- Actors own shared mutable background state and serialize work such as cache
  access, thumbnail coalescing, and writes.
- `RawCullCore` contains reusable value models and pure decisions that do not
  need UI isolation.
- `RawParserKit`, `PhotoAnalysisKit`, and `PhotoAIKit` hide specialized parsing
  and analysis implementations behind typed boundaries.
- Security-scoped access remains alive at the app or operation boundary for as
  long as user-selected files are used.

## Follow One Feature Through The Code

When investigating a behavior, read it in this direction:

1. Find the SwiftUI control or lifecycle trigger.
2. Find the environment model or controller that handles the action.
3. Identify which actor, adapter, or package owns the expensive or mutable work.
4. Follow the value returned to main-actor state.
5. Read the tests named after the actor, model, or feature before changing the
   invariant.

This approach is more reliable than starting with an individual utility type
because it shows both ownership and the complete lifetime of the operation.

### Example: what happens when you press B?

You are looking at the kingfisher burst and press **B**.

| Step | Question | Answer |
| --- | --- | --- |
| 1 | What is the trigger? | A key press in the burst workspace view |
| 2 | Who handles it? | `BurstWorkflowController.keepBestInGroup(from:)` |
| 3 | Who owns what changes? | `CullingModel` owns the rating. The controller owns undo and the review mark |
| 4 | How does the screen know? | Both are observable, so the views that read them are drawn again |
| 5 | What must stay true? | Read the burst tests: the other frames keep their ratings, and one undo restores everything |

You have now read five files instead of 379. Start with [Start Here]({{< relref "/docs/start/_index.md" >}}).

