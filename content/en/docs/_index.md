---
title: RawCull Tech Documentation
linkTitle: Documentation
menu: { main: { weight: 20 } }
lastmod: 2026-12-23

reviewed_commit: "d899e03620a101804e97788cdf5141a64b5f1d4d"
reviewed_version: "3.5.5"
reviewed_build: 495
reviewed_on: "2026-12-23"
review_scope: "Checked against 3.5.5 build 495 at d899e036: build 495 changes, names, source links and package versions, and moved into the new structure; not re-read claim by claim. Before that: Checked against 3.5.4 build 492 at 09d7be69: baseline, build 492 and what is new. Before that: Checked against 3.5.4 build 491 at 074359db: baseline, build 491 and what is new. Before that: Checked against 3.5.4 build 487 at 55f630d6: baseline, build 487 and what is new. Before that: Checked against 3.5.4 build 486 at fff584d1: baseline, build 486 and what is new. Before that: Checked against 3.5.4 build 485 at 61b8a2b9: baseline, build 485 and what is new. Before that: Checked against 3.5.4 build 484 at 562f4350: outline sharpness added to What is new and the baseline moved. Before that: Checked against 3.5.4 build 483 at ea6a14db: burst labels; the three changes listed under What is new. Before that: Checked against 3.5.4 build 482 at 02d117d4: group People Ranking added to What is new and the baseline moved to build 482; build 481 as reviewed at aae5c498; the rest as reviewed at 2c0c483b."
---

## RawCull Developer Notes

These pages explain RawCull from a developer's point of view. They are intended
for readers who already understand Swift and SwiftUI and now need to learn where
behavior lives, how data moves through the app, and which rules must survive a
change.

**Read them like a book.** The parts go from the basics to the advanced features,
and each chapter ends where the next one begins.

| Part | Contents |
| --- | --- |
| [Start Here]({{< relref "/docs/start/_index.md" >}}) | the journey of one photo and the Swift patterns |
| [1. Basics]({{< relref "/docs/basics/_index.md" >}}) | launch, open, show, rate, save, copy |
| [2. Speed and Memory]({{< relref "/docs/speed/_index.md" >}}) | concurrency, caches, memory pressure |
| [3. Image Analysis]({{< relref "/docs/analysis/_index.md" >}}) | RAW files, focus points, sharpness, subject outline |
| [4. Bursts]({{< relref "/docs/bursts/_index.md" >}}) | grouping, ranking, reviewing, checks |
| [5. AI and Automation]({{< relref "/docs/ai/_index.md" >}}) | models, search, eye state, Review, assessment, MCP |
| [6. Reference]({{< relref "/docs/reference/_index.md" >}}) | packages, API, settings, roadmap, review record |

Source paths are relative to the named repository. Source links point to fixed
commits. Package paths belong to the separately versioned Swift packages that
`RawCull.xcodeproj` references; this documentation repository does not contain
source snapshots.

The pages were last updated for **RawCull 3.5.5 build 495**. See
[What is new]({{< relref "/docs/reference/whats-new.md" >}}) and the
[review record]({{< relref "/docs/reference/update.md" >}}), which says what was checked and lists
known defects. Those defects are useful exercises: each names the code, the
mistake and the rule that would have prevented it.

## Repository And Target Map

| Area                       | Primary source                                                            | Responsibility                                                                                                                |
| -------------------------- | ------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| App composition            | [RawCull/Main/RawCullApp.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Main/RawCullApp.swift)                                           | Uses `RawCullApplicationState.live()` to assemble stable models/features, inject environment state, and define windows and commands |
| Main presentation          | [RawCull/Main/RawCullMainView.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Main/RawCullMainView.swift)                                      | Switches between loupe, grid, similarity, rated, comparison, and Review modes and owns top-level sheets and overlays                  |
| App orchestration          | [RawCull/Model/ViewModels/RawCullViewModel.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Model/ViewModels/RawCullViewModel.swift) | Assembles catalog, culling, burst, presentation and AI owners for environment injection                         |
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
