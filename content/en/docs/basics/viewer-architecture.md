+++
aliases = ["/docs/viewer-architecture/"]
weight = 40
author = "Thomas Evensen"
title = "Viewer Architecture and Keyboard Ownership"
date = "2026-10-22"
lastmod = "2026-12-30"
description = "Trace loupe, zoom, burst, comparison and AI presentation through sessions, task owners, shared geometry and keyboard routing."
mermaid = true
reviewed_commit = "de69823f0732a976e574f6198c9cd54f6dad11fb"
reviewed_version = "3.5.6"
reviewed_build = 499
reviewed_on = "2026-12-30"
review_scope = "Read in full against the source at 3.5.6 build 499 and rewritten as a learning chapter. Earlier reviews are in the review record."
+++

**You will learn** the design that all photo screens share, how a slow image reaches the right screen, and how one key can mean different things in different places.

**Start with one screen:** [ZoomOverlayView.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Views/ZoomViews/ZoomOverlayView.swift), then [ZoomSessionModel.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Model/ViewModels/ZoomSessionModel.swift), [ZoomPreviewHandler.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Model/Handlers/ZoomPreviewHandler.swift) and [ZoomKeyboardController.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Views/ZoomViews/ZoomKeyboardController.swift).

## One pattern, four roles

A photo viewer does many things: it loads, zooms, draws overlays, reacts to keys and rates. In one large view, every change would redraw everything, and nothing could be tested alone. RawCull splits each viewer into four roles:

| Role | Job | In the zoom view |
| --- | --- | --- |
| **Screen** | Layout, and when tasks start and stop | `ZoomOverlayView` |
| **Session** | What this screen currently shows: source, zoom, overlays | `ZoomSessionModel` |
| **Coordinator** | Loads and analyzes images | `ZoomPreviewHandler`, `ZoomOverlayAnalysisCoordinator` |
| **Keyboard controller** | Turns an accepted key into a change | `ZoomKeyboardController` |

```mermaid
flowchart TD
    Event["Key press"] --> Scope["ReviewKeyboardScope: is it ours?"]
    Scope --> Keys["Keyboard controller: what does it mean?"]
    Keys --> Session["Session: source, zoom, overlays"]
    Keys --> Actions["CullingController: rate"]
    Screen["Screen"] --> Coord["Coordinator: load and analyze"]
    Coord --> Check["Still wanted?"]
    Check --> Session
    Session --> Parts["Small drawing views"]
```

Drawing views get values and closures. They don't load files and don't make decisions.

### The same roles in every viewer

| Screen | Session | Helpers |
| --- | --- | --- |
| [LoupeMainImageView.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Views/ThumbnailComponents/LoupeMainImageView.swift) | `LoupeSessionModel` | `LoupeFocusPresentationModel`, `LoupeKeyboardController` |
| [ZoomOverlayView.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Views/ZoomViews/ZoomOverlayView.swift) | `ZoomSessionModel` | `ZoomOverlayAnalysisCoordinator`, `ZoomKeyboardController` |
| [BurstCullingWorkspaceView.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Views/ComparisonGridView/BurstCullingWorkspaceView.swift) | `BurstWorkspaceSessionModel` | `BurstWorkspaceImageCoordinator`, `BurstKeyboardController` |
| [ComparisonGridView.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Views/ComparisonGridView/ComparisonGridView.swift) | `ComparisonSessionModel` | `ComparisonPager`, `ComparisonKeyboardController` |
| [CombinedReviewView.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Views/AIAnalysis/CombinedReviewView.swift) | `CombinedReviewFeature` | `CombinedReviewInspectorPane`, `ReviewMagnifier` |
| [AIAssessmentWorkspace.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Views/AIAssessments/AIAssessmentWorkspace.swift) | `AIAssessmentNavigation` | `AIAssessmentComparison`, `AIAssessmentFilmstrip` |

Loading one photo's image into the loupe is therefore the same problem as loading it into the zoom view, solved the same way.

## Redraw only what changed

A pinch gesture changes the zoom sixty or more times a second. If the whole overlay read the zoom value, the whole overlay would be rebuilt each time. The overlay only needs to know *whether* the photo is zoomed in:

```swift
var viewport = ComparisonViewportInteractionState() {
    didSet {
        let zoomed = viewport.scale > 1
        if zoomed != isZoomedIn { isZoomedIn = zoomed }
    }
}
private(set) var isZoomedIn = false
```

`isZoomedIn` changes once when the gesture passes "fit". The canvas reads `viewport` and moves every frame. The surrounding view reads `isZoomedIn` and is rebuilt once. The `if` is essential: assigning the same value would still notify observers.

**The general lesson:** when a view needs a fact about a value that changes often, store the fact.

## Follow a slow image

You press `R` in the zoom view to see the developed RAW.

1. The keyboard controller changes `sourceSelection`. The screen sees it and calls `reload()`.
2. `reload()` cancels the previous load and stores the new task.
3. `ZoomPreviewHandler` loads two images at once: the RAW render for the eye, and a thumbnail for focus analysis.
4. The render is published as soon as it is ready. The user doesn't wait for the analysis.
5. The focus mask is computed. Before *and* after, `ZoomOverlayAnalysisCoordinator` checks that the file, the analysis image and the source are still the same.
6. When the view closes, the session cancels its tasks, removes its key monitor and drops its overlays.

When a sharper version of the *same* photo is on its way, the current image stays on screen. When it is *another* photo, the old image is cleared first. A photo under the wrong name is worse than an empty screen.

> The focus mask comes from the analysis image, not from what you see. If a mask looks surprising in RAW view, check which image was analyzed.

## Keep three frames ready

In a burst the user steps back and forth all the time. `BurstWorkspaceImageCoordinator` keeps the current frame and one on each side:

| You are at | Kept | Order of loading |
| --- | --- | --- |
| Frame 5 of 12 | 4, 5, 6 | 5, then 4 and 6 |
| Frame 1 | 1, 2 | 1, then 2 |
| Step to 6 | 5, 6, 7 | Only 7 is new |

At 200 MB for each full image that is up to 600 MB, which is why the number is three and not ten. The cache key is the file *and* the source, so a small thumbnail can never answer for a developed RAW.

## When everything is on the main actor and still wrong

`ComparisonSessionModel` shows three or more photos beside each other. Two operations can overlap: loading all panes, and reloading one.

| Time | Event |
| --- | --- |
| 1 | Load of A, B and C starts |
| 2 | The user switches A to its thumbnail: reload of A starts |
| 3 | A's reload finishes and is shown |
| 4 | The load of A, B and C finishes, with an *old* A |

If step 4 publishes everything, A goes back to the old picture. If it publishes nothing, B and C stay empty. The answer is to remember what was reloaded, and publish the rest:

```swift
for id in reloadedDuringBulkLoad where states[id] != nil {
    states[id] = imageStates[id]
    flags[id] = useThumbnailSourceByFileID[id]
}
```

Everything here runs on the main actor, one piece at a time, and there is no data race. The *order* is still not guaranteed. The lesson: what you publish should have the same size as what can become outdated.

Focus masks need care too. They are computed for all panes from a copy of the images, so `loadImages` cancels that work and raises `imageMutationRevision` when it starts and again when it publishes.

## Tasks that match what they load

The Review photo shows an image with optional layers. Each layer has its own `.task(id:)`, and the ID says exactly when the layer is out of date:

| Task ID | Loads | `nil` means |
| --- | --- | --- |
| Overview reference | The photo | |
| `magnifierKey` | A full-size image for the lens | The magnifier is off |
| `maskKey` | The tinted subject mask | Nothing is highlighted |
| `focusMaskKey` | The focus mask | The layer is hidden |

An optional ID is a neat trick: a hidden layer has the ID `nil`, so it does no work, and showing it changes the ID and starts the task.

## Who gets the key?

AppKit gives a local key monitor *every* key press in the app. If you type "p" in the search field, no photo may be rated. [ReviewKeyboardScope.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Views/Modifiers/ReviewKeyboardScope.swift) accepts a key only when all of this is true:

- the event belongs to this window, and it is the active one;
- no sheet or dialog is open;
- Command, Control and Option are not pressed;
- no text field, button or other native control has the focus.

After that the screen's own controller decides what the key means.

### The same letter in different screens

| Key | Grid and file list | Loupe | Zoom | Burst frames | Comparison |
| --- | --- | --- | --- | --- | --- |
| `X`, `0`, `1`–`5`, `T` | Rate | Rate, by the file list | Rate | Rate | Rate |
| `P` | Pick | Pick, by the file list | Pick | **Previous frame** | Pick, or previous in a burst |
| `N` | | | | Next frame | Next, in a burst |
| `B` | Keep top frame, in the burst list | | | Keep top frame | Keep top frame |
| `L` | | | | Save for later | |
| `C` / `V` | | | | Check soft frames / next possibly soft | |
| `Z` | Open zoom at 100 % | Open zoom at 100 % | 100 % at the focus point | | Open zoom at 100 % |
| `J` / `R` | | JPG / RAW | JPG / RAW | `J`: JPG, `R`: back to the burst list | `J`: JPG or thumbnail |
| `F`, `A` | | Focus mask, focus points | Same | Same | Same |
| `S` | | Subject outline | Same | Same | |
| `Esc` | Burst list only | | Close | Back to the burst list | Close, or back to the burst |

In the burst screen `P` is resolved as "previous" before the rating keys are tried, so use `0` to pick there. This table is also a warning: don't copy one screen's key list into another.

A held key repeats. For arrows that is useful. For `B` and `L` it would decide the next bursts too, because each decision opens the next one. The burst screen therefore swallows repeats of those two:

```swift
if press.phase == .repeat, ["b", "l"].contains(press.characters.lowercased()) {
    return .handled
}
```

### A temporary mode

While you inspect RAW exposure in the zoom view, only `Esc` and the zoom keys work. Rating and navigation are swallowed, so you can't rate a photo by accident while adjusting it. `Esc` ends the inspection and restores the source and settings from before.

## Close-ups beside the photo

In the burst screen, **Close-ups** opens a panel with matching crops from several frames. It has its own selection, its own model and its own renderer, apart from the main photo:

- Clicking a frame in the filmstrip compares that one frame. Command-click adds or removes one, and Shift-click selects a range.
- With no explicit selection the panel follows the frame on the stage.
- Focus points shown on the stage and "use AF point" in the panel are kept equal. Each `onChange` first checks whether the values differ; without that check they would keep triggering each other.
- When you go to another burst, a new `CloseUpModel` is made.

The panel floats over the right margin, so opening it doesn't move the photo. The information card and the key guide do have to avoid it. [StageClearanceLayout.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Views/ComparisonGridView/StageClearanceLayout.swift) first centres them as if the panel weren't there. Only when they would touch it does it make them narrower, and moves them only if that isn't enough. See [Close-ups]({{< relref "/docs/bursts/closeups.md" >}}).

The filmstrip has `.id(FilmstripID(groupID:sortBySharpness:))`. A lazy list that is reused can keep the scroll position from a burst of 20 frames and show nothing for a burst of 3. A new identity gives a new list.

## Geometry: an overlay must sit on the photo

A photo is fitted into the window with empty bars on two sides. A focus point at 62 % of the photo is not at 62 % of the window. [ImageReviewGeometry.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Model/ImageReviewGeometry.swift) computes the photo's rectangle, and every overlay uses it.

**Example.** A 6000 × 4000 photo in a 1200 × 1000 window is fitted to 1200 × 800, with 100 points above and below. A point at (0.62, 0.41) is drawn at x = 744 and y = 100 + 0.41 × 800 = 428. Using the window's height would give 410, and the marker would be 18 points off.

## Rules to keep

- Find the owner of a value before you change a screen.
- Check file, source and generation after every `await`.
- Test for a real difference before assigning in `didSet` or `onChange`.
- Keep "is this key ours?" apart from "what does it mean?".
- One screen's decoded images belong to that screen. Keep the number small.

## Try it

Add an imaginary key `G` to the burst screen that opens the zoom. Which three places need to know about it? (Hint: the character set, the action enum and the controller.)

**Tests**

| Test file | What it protects |
| --- | --- |
| [ComparisonSessionModelTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/ComparisonSessionModelTests.swift) | Overlapping loads |
| [OverlayPresentationModelTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/OverlayPresentationModelTests.swift) | A cancelled mask never replaces a newer one |
| [ReviewKeyboardScopeTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/ReviewKeyboardScopeTests.swift) | Windows, sheets and text fields |
| [ZoomKeyboardControllerTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/ZoomKeyboardControllerTests.swift) | Keys during exposure inspection |
| [ZoomSessionModelTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/ZoomSessionModelTests.swift) | Restoring settings after inspection |
| [StageClearanceLayoutTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/StageClearanceLayoutTests.swift) | The information card and the key guide beside the floating panel |
| [ReviewViewBoundaryTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/ReviewViewBoundaryTests.swift) | What each view observes |

---

← Previous: [Thumbnails and Scan Pipeline]({{< relref "/docs/basics/thumbnail.md" >}}) · Next: [Rating, Filtering and Saving]({{< relref "/docs/basics/rating-and-saving.md" >}}) →
