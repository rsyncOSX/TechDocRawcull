+++
title = "App Launch and State Owners"
linkTitle = "App Launch"
weight = 10
reviewed_commit = "de69823f0732a976e574f6198c9cd54f6dad11fb"
reviewed_version = "3.5.6"
reviewed_build = 499
reviewed_on = "2026-12-30"
review_scope = "Read in full against the source at 3.5.6 build 499 and rewritten as a learning chapter. Earlier reviews are in the review record."
+++

**You will learn** what is created when RawCull starts, who owns which state, how the main window chooses what to show, and why quitting is harder than starting.

**Read these files in order:** [RawCullApp.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Main/RawCullApp.swift), [RawCullIntelligenceRuntime.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Intelligence/Composition/RawCullIntelligenceRuntime.swift), [RawCullViewModel.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Model/ViewModels/RawCullViewModel.swift), [RawCullMainView.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Main/RawCullMainView.swift).

## The idea: one place that builds everything

A large app needs many objects that know about each other. RawCull creates them in one place, the *composition root*, and hands each object what it needs. No type goes looking for its collaborators. You can therefore read the whole wiring in two `init` methods, and a test can build the same graph with a fake store.

## Step 1: build the object graph

`RawCullApp.init()` calls `RawCullApplicationState.live()` once. It builds the model runtime, settings, similarity and semantic-search features, the workspace view model and the intelligence runtime, and connects them. `live()` calls `make(modelRuntime:…)`, whose parameters let tests replace stores, settings and the download catalog.

The app keeps the results in `@State`, so they live as long as the app does. If they were created in a view's `body`, a redraw could throw away an open catalog.

## Step 2: the workspace owners

`RawCullViewModel` creates the long-lived objects and passes them to each other. Despite its name it holds little logic. Each kind of state has one owner:

| Owner | Holds |
| --- | --- |
| `CatalogWorkspace` | Sources, scanned and filtered files, sort order, search text, scan progress, focus points |
| `CatalogController` | Loading, sorting, filtering, scoring targets and AI input |
| `CatalogLifecycleCoordinator` | Folder transitions, the load task and the security-scoped grant |
| `SelectionModel` | Focused file, multi-selection, comparison set and rendered grid order |
| `RatingsModel` | The `CullingModel` store, the rating lookup and the rating filter |
| `CullingController` | Rating actions and recovery of the saved-data file |
| `BurstWorkflowController` | Burst analysis, review queue, keep-best and undo |
| `WorkspaceNavigationModel` | View mode, the last Photos layout, and where a comparison was opened from |
| `ZoomOverlayModel`, `LoupeViewportModel` | Zoom overlay content, loupe pan and zoom |
| `WorkspacePresentationModel` | Sheets, alerts, banners and menu flags |
| `FileOperationsModel` | JPG extraction and file-operation progress |
| `SharpnessScoringModel` | Scores, saliency and scoring configuration |
| `XMPExchangeController` | Export and import of XMP ratings |

Notice the split between *workspace* and *controller*. `CatalogWorkspace` is state that views read. `CatalogController` is the code that changes it. A view that shows a file count depends on the first and never on the second.

Two objects sometimes need each other, and an `init` cannot give both. The wiring therefore ends with three `bind` calls that close those loops, and one callback: `onCatalogRatingsReady` starts the XMP sidecar check when a catalog's ratings are loaded.

## Step 3: scenes

| Scene | Opens |
| --- | --- |
| `Window("Photo Culling")` | The main window |
| `Settings` | [Settings]({{< relref "/docs/reference/settings-and-help.md" >}}) |
| `Window("Review Record")` | The full record of one AI review |
| `Window("About RawCull")` | About |
| `Window("RawCull Help")` | Help. It never opens or restores by itself. |

Each scene has its own environment. An owner that is injected only in the main window is missing in Settings, and reading it there crashes. `workspaceEnvironment(_:)` exists so that every scene gets the same set.

## Step 4: startup tasks

The main window runs independent `.task` closures. None of them waits for another.

| Task | Purpose |
| --- | --- |
| `assessmentNavigation.observeResults()` and `openCatalog(_:)` | Follow saved AI comments for the selected folder |
| `ratings.cullingModel.ensureLoaded()` | Read the saved ratings |
| `catalogController.applyStoredScoringSettings()` | Restore scoring choices |
| `intelligenceRuntime.settingsModel.refresh()` | Look for installed AI models |

Independent tasks are faster, but nobody may assume that one has finished. Code that needs the ratings therefore awaits `ensureLoaded()` itself. The first caller starts the load, and later callers wait for the same task.

`onAppear` calls `AppDelegate.configure(…)`, which starts the MCP analysis controller.

## Step 5: choose the view

The user sees four **places** in the middle of the toolbar and in the View menu:

| Place | Shortcut | Available when |
| --- | --- | --- |
| Photos | ⌘1 | Always. Without a catalog it is where you add one. |
| Bursts | ⌘2 | A catalog is open and has visible files |
| Rated | ⌘3 | The catalog has saved records |
| AI Review | ⌘4 | Photos are selected or tagged |

The code has six **modes**. `RawCullMainView.mainContent` switches on `navigation.mainViewMode`:

| `MainViewMode` | What you see | Place |
| --- | --- | --- |
| `loupe` | Sidebar, file table and one large photo | Photos |
| `grid` | Thumbnail grid | Photos |
| `similarityGrid` | Burst home and similarity search | Bursts |
| `comparisonGrid` | One burst, or a comparison of photos picked by hand | Bursts or Photos |
| `ratedGrid` | Rated photos | Rated |
| `combinedReview` | AI Review | AI Review |

[WorkspacePlaces.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Model/ViewModels/WorkspacePlaces.swift) translates between the two:

```swift
var currentPlace: WorkspacePlace {
    switch navigation.mainViewMode {
    case .loupe, .grid: .photos
    case .similarityGrid: .bursts
    case .comparisonGrid: burstWorkflow.activeBurstComparisonGroupID == nil ? .photos : .bursts
    case .ratedGrid: .rated
    case .combinedReview: .aiReview
    }
}
```

The place is *computed*, not stored. A stored copy would have to be updated wherever the mode changes, and one forgotten update would highlight the wrong button. The toolbar, the View menu and the enabled state all ask the same three functions: `currentPlace`, `canShow(_:)` and `show(_:)`.

Two things sit above this switch. When AI comments are open, `AIAssessmentWorkspace` replaces the whole content. The zoom overlay is drawn on top of any mode while `zoomOverlay.isVisible`.

### How a menu command reaches the window

Menus live outside the window, so a menu item cannot read the window's environment. `WorkspaceMenuValues` in [MenuCommands.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Views/Tools/MenuCommands.swift) publishes *focused scene values*: what the active window can do now, and a binding to ask for it.

1. The user chooses **View → Bursts**. The command sets `focusPlace = .bursts`.
2. `onChange` in the main window sees the value, sets it back to `nil`, and calls `viewModel.show(.bursts)`.
3. While AI work blocks the toolbar, the published set of places is empty, so the menu items are disabled too.

Resetting to `nil` matters. Without it, choosing the same item twice would not be a change, and nothing would happen the second time.

## Step 6: quitting

macOS asks the app whether it may quit. RawCull might have a rating that is not on disk yet, so `applicationShouldTerminate` answers `.terminateLater` and saves first.

```mermaid
flowchart TD
    Q["Quit"] --> F["flushPersistence()"]
    F -->|saved| R["Stop MCP, finish saving comments,<br/>release folder access"]
    F -->|failed| A["Alert"]
    A -->|Retry| F
    A -->|Cancel Quit| K["Keep running, changes still in memory"]
    A -->|Quit Without Saving| R
    R --> E["Reply true: the app quits"]
```

A second quit request while the first is pending returns `.terminateLater` and starts nothing new. Without that guard, pressing ⌘Q twice would run two saves and reply twice.

`beginTermination` takes all its steps as closures. A test can fail the save, choose *Cancel* and check the reply, without ending the test process.

## Rules to keep

- Create long-lived objects in the application state or the view model, not in a view body.
- Inject a new owner in `workspaceEnvironment(_:)`, so every scene that reads it has it.
- Change place through `show(_:)`. Setting `mainViewMode` directly skips the checks and leaves an old burst active.
- Do not release folder access before the last save.

## Try it

Follow ⌘3 from `MenuCommands` to the rated grid. Then find the line that keeps ⌘3 disabled in a catalog without ratings.

**Tests:** [QuitRecoveryTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/QuitRecoveryTests.swift), [WorkspacePlacesTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/WorkspacePlacesTests.swift) and [CatalogLifecycleCoordinatorTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/CatalogLifecycleCoordinatorTests.swift).

---

← Previous: [Swift and SwiftUI Patterns in RawCull]({{< relref "/docs/start/swift-patterns.md" >}}) · Next: [Opening a Catalog]({{< relref "/docs/basics/opening-a-catalog.md" >}}) →
