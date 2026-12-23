+++
title = "App Launch and State Owners"
linkTitle = "App Launch"
weight = 10
reviewed_commit = "d899e03620a101804e97788cdf5141a64b5f1d4d"
reviewed_version = "3.5.5"
reviewed_build = 495
reviewed_on = "2026-12-23"
+++

**You will learn** what is created when RawCull starts, who owns which state, and how the main window
chooses what to show.

**Read these files in order:**
[RawCullApp.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Main/RawCullApp.swift),
[RawCullIntelligenceRuntime.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Intelligence/Composition/RawCullIntelligenceRuntime.swift),
[RawCullViewModel.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Model/ViewModels/RawCullViewModel.swift),
[RawCullMainView.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Main/RawCullMainView.swift).

## Step 1: build the object graph

`RawCullApp.init()` calls `RawCullApplicationState.live()` once. It builds the model runtime,
settings, similarity and semantic-search features, the workspace view model and the intelligence
runtime, and connects them. `live()` calls `make(modelRuntime:…)`, whose parameters let tests replace
stores, settings and the download catalog.

The app keeps the results in `@State`, so they live as long as the app does.

## Step 2: the workspace owners

`RawCullViewModel` creates the long-lived objects and passes them to each other. It holds little
logic of its own.

| Owner | Holds |
| --- | --- |
| `CatalogWorkspace` | Sources, scanned and filtered files, sort order, search text, scan progress, focus points |
| `CatalogController` | Loading, sorting, filtering, scoring targets and AI input |
| `CatalogLifecycleCoordinator` | Folder transitions, the load task and the security-scoped grant |
| `SelectionModel` | Focused file, multi-selection, comparison set and rendered grid order |
| `RatingsModel` | The `CullingModel` store, the rating lookup and the rating filter |
| `CullingController` | Rating actions and recovery of the saved-data file |
| `BurstWorkflowController` | Burst analysis, review queue, keep-best and undo |
| `WorkspaceNavigationModel`, `ZoomOverlayModel`, `LoupeViewportModel` | View mode, zoom overlay, loupe pan and zoom |
| `WorkspacePresentationModel` | Sheets, alerts, banners and menu flags |
| `FileOperationsModel` | JPG extraction and file-operation progress |
| `SharpnessScoringModel` | Scores, saliency and scoring configuration |
| `XMPExchangeController` | Export and import of XMP ratings |

The wiring ends with three `bind` calls and one callback: `onCatalogRatingsReady` starts the XMP
sidecar check when a catalog's ratings are loaded.

## Step 3: scenes

| Scene | Opens |
| --- | --- |
| `Window("Photo Culling")` | The main window |
| `Settings` | [Settings]({{< relref "/docs/reference/settings-and-help.md" >}}) |
| `Window("Review Record")` | The full record of one AI review |
| `Window("About RawCull")` | About |
| `Window("RawCull Help")` | Help. It never opens or restores by itself. |

## Step 4: startup tasks

The main window runs independent `.task` closures. None of them waits for another.

| Task | Purpose |
| --- | --- |
| `assessmentNavigation.observeResults()` and `openCatalog(_:)` | Follow saved AI assessments for the selected folder |
| `ratings.cullingModel.ensureLoaded()` | Read the saved ratings |
| `catalogController.applyStoredScoringSettings()` | Restore scoring choices |
| `intelligenceRuntime.settingsModel.refresh()` | Look for installed AI models |

`onAppear` calls `AppDelegate.configure(…)`, which starts the MCP analysis controller.

## Step 5: choose the view

`RawCullMainView.mainContent` shows the AI Assessment workspace when an assessment is presented.
Otherwise it switches on `navigation.mainViewMode`:

| `MainViewMode` | What you see |
| --- | --- |
| `loupe` | Sidebar, file table and one large photo |
| `grid` | Thumbnail grid, optionally grouped by burst |
| `similarityGrid` | Burst home and similarity search |
| `ratedGrid` | Rated photos |
| `comparisonGrid` | The burst screen, or the detailed comparison grid |
| `combinedReview` | AI Review |

The zoom overlay is a layer above all of them, shown while `zoomOverlay.isVisible`.

## Step 6: quitting

`applicationShouldTerminate` returns `.terminateLater` and saves first.

1. `cullingModel.flushPersistence()` writes unsaved ratings.
2. If that fails, an alert offers **Retry**, **Cancel Quit** or **Quit Without Saving**.
3. Only when quitting goes ahead, MCP work stops, assessments finish saving and folder access is released.

A second quit request while the first is pending returns `.terminateLater` and starts nothing new.

## Rules to keep

- Create long-lived objects in the application state or the view model, not in a view body.
- Inject a new owner in `workspaceEnvironment(_:)` for every scene that reads it.
- Do not release folder access before the last save.

**Tests:** [QuitRecoveryTests](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCullTests/QuitRecoveryTests.swift) and
[CatalogLifecycleCoordinatorTests](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCullTests/CatalogLifecycleCoordinatorTests.swift).

---

← Previous: [Swift and SwiftUI Patterns in RawCull]({{< relref "/docs/start/swift-patterns.md" >}}) · Next: [Opening a Catalog]({{< relref "/docs/basics/opening-a-catalog.md" >}}) →
