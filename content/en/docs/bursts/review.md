+++
weight = 20
description = "The burst list, the burst screen, its shortcuts and saved review state."
author = "Thomas Evensen"
title = "Reviewing Bursts"
date = "2026-07-15"
lastmod = "2026-12-30"
tags = ["burst", "similarity", "grouping", "vision", "sharpness"]
categories = ["technical details"]
mermaid = true

reviewed_commit = "de69823f0732a976e574f6198c9cd54f6dad11fb"
reviewed_version = "3.5.6"
reviewed_build = 499
reviewed_on = "2026-12-30"
review_scope = "Read in full against the source at 3.5.6 build 499 and rewritten as a learning chapter. Earlier reviews are in the review record."
+++

**You will learn** how you move through the bursts, what each key does, and how a decision is kept even when the groups change.

**Read these files in order:** [BurstGroupsHomeView.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Views/SimilarityGridView/BurstGroupsHomeView.swift), [BurstCullingWorkspaceView.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Views/ComparisonGridView/BurstCullingWorkspaceView.swift), [BurstKeyboardController.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Views/ComparisonGridView/BurstKeyboardController.swift), [BurstReviewSessionModel.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Model/ViewModels/BurstReviewSessionModel.swift).

## Two screens

```mermaid
flowchart LR
    L["Burst list"] -->|Return| W["Burst screen"]
    W -->|"R or Escape"| L
    W -->|"Mark Reviewed or L"| W
```

- The **list** shows all bursts, with the best frames of each and a sidebar of categories.
- The **burst screen** shows one frame large, the others in a filmstrip, and why one is suggested.

You choose *Burst Groups* in the toolbar or with **⌘2**.

## One burst from start to end

1. You press **Return** on the kingfisher burst. `compareBurstGroup` opens it at the suggested frame.
2. The header says how many frames there are, how sure RawCull is, and "3 of 12 open".
3. You press **N** and **P** to compare. The neighbours are [already loaded]({{< relref "/docs/basics/viewer-architecture.md" >}}#keep-three-frames-ready).
4. You agree and press **B**. `DSC0419` gets three stars, and the burst is marked as done.
5. You press **⌘Return**. The next open burst appears.

What happened in step 4?

```swift
guard canApplyOneClickCulling(groupID: groupID) else { return }
...
captureUndo(groupID: groupID, files: groupFiles)
host.updateRating(for: best, rating: 3)
markDecisionApplied(groupID: groupID)
```

First: *may I?* Only with high confidence. Then remember the old ratings, *then* change. The other two frames are not touched. If they had a rating, they keep it.

## Keys

| Key | In the burst screen | In the burst list |
| --- | --- | --- |
| **P** / **N**, arrows | Previous / next frame | |
| **Return** | | Open the burst |
| **B** | Keep the best frame | The same |
| **K** | | Keep the best two (3 and 2 stars) |
| **U** | | Undo the last of these |
| **L** | Save the burst for later | |
| **C** / **V** | Check for soft frames / next possibly soft | |
| **0**–**5**, **X** | Rate the frame | Rate the frame |
| **J** | Camera's JPG | |
| **F** / **S** / **A** | Focus mask / subject outline / focus point | |
| **R**, **Escape** | Back to the list | |
| **⌘Return** | The next step | The next step |

Holding **B** or **L** down counts once. The key repeats many times a second, and could otherwise go through several bursts.

The same letter can mean something else on another screen. [Viewer architecture]({{< relref "/docs/basics/viewer-architecture.md" >}}#the-same-letter-in-different-screens) explains why **R** and **P** do.

A command that can't be carried out is still *consumed*. If **B** isn't allowed in the list, the key must not fall through and become a rating.

## The header

The two menus in the header collect what isn't needed all the time:

| Menu | Contains |
| --- | --- |
| **Checks** | Check for soft frames, People Ranking, View AI Comments |
| **Display** | Order by ranking or sharpness, highlight a mark, JPG or RAW for the close-ups |

The menus' *titles* tell what is going on: "Checks · 2 possibly soft", or "Display · Sharpness". A setting hidden in a closed menu could make you wonder why the order looks strange.

*Order by sharpness* changes only the display, not the suggestion.

## Browse open bursts and the burst map

A burst is **open** when it has two or more frames and you haven't finished it or saved it for later.

| Action | Goes to | Changes the state |
| --- | --- | --- |
| **Previous / Next Burst** | The nearest open burst | No |
| **Mark Reviewed** (⌘Return) | The next open one; after the last, the first that is still open | Yes: reviewed |
| **Save for Later** (**L**) | The next open one; after the last, the list | Yes: saved for later |

`adjacentOpenBurstGroupID` finds the nearest by walking through the list in one direction. *Looking* at a burst and *deciding* about it are separate actions, so you can browse without leaving marks.

The **burst map** below the header shows up to 60 bursts around you as small marks: open, reviewed or saved for later. The grid button shows them all. Turn it on or off with **⇧⌘B**.

## Review states

RawCullCore has seven states. For you there are three:

| Stored | Means |
| --- | --- |
| `reviewed`, `decisionApplied`, `manualWinnerOverride` | Finished |
| `deferred` | Saved for later |
| `none`, `needsReview`, `algorithmReviewed` | Open |

`BurstReviewQueuePolicy.effectiveState(for:)` translates. **High confidence does not finish a burst.** Only you can.

- Rating a frame in an open burst also marks the burst as reviewed.
- It never overwrites a state that you chose yourself, such as *saved for later*.
- Choosing the same mark again removes it.

The two last names in the *Finished* row need an explanation. `decisionApplied` is set by **B** and **K**. `manualWinnerOverride` comes from an older version, where you could name a winner. No screen creates it now, but saved ones still work.

## Review marks

A mark is a decision, as much as a rating is. It is saved in `savedfiles.json`, not only with the burst analysis, which may be deleted at any time.

But what is a mark attached to? Not to "burst 7". Move the slider and burst 7 is another one. It is attached to the **members**:

```text
[DSC0418.ARW, DSC0419.ARW, DSC0420.ARW] → reviewed
```

**Example.** You review the burst and make the groups looser, so 0421 is included. The group of four has no mark: you never saw it as one. You tighten the slider again. The group of three is back, and so is its mark.

Details worth knowing:

- Saved marks win over the copy in the analysis, also when a mark was *removed*.
- If saving fails, the marks are treated [like ratings]({{< relref "/docs/basics/rating-and-saving.md" >}}): kept in memory and tried again.
- **Delete Cache** keeps them. **Delete Saved Files** removes them.

## User actions

| Action | Function |
| --- | --- |
| Keep best | `keepBestInGroup` |
| Keep top two | `keepTopTwoInGroup` |
| Open a burst | `compareBurstGroup` |
| Nearest open burst | `openAdjacentOpenBurstGroup(from:by:)` |
| Mark or unmark | `toggleBurstGroupReviewed`, `toggleBurstGroupDeferred` |
| Undo | `undoLastBurstAction` |
| Re-index | `reindexBurstAnalysis` |

Undo restores the *ratings* of the last one-click action. It goes back only one step, and leaves the burst marked.

## The next-step bar

After a break it is easy to forget where you were. The bar above the photos names *one* next step, and **⌘Return** does it.

`NextStep` calculates it from a plain value, `NextStepState`: how many bursts are open, how many keepers there are, and so on.

| Phase | Steps |
| --- | --- |
| Prepare | Choose a folder, find burst groups |
| Review | Open bursts, then those saved for later, then single images |
| Finish | Copy the keepers |

You can skip the ones saved for later and the single images. The bar remembers that, and asks again only if there are *more* than when you skipped them.

Since the rule is a function from values to a step, every case is tested without a window. That is why the rule is not in a view. **View → Show Next Step** turns the bar on or off.

## Single Images

Photos without a burst also have to be reviewed. Opening 400 "bursts" of one photo each would be tiresome, so they are shown as *one* group with the number **−1**.

That number exists only on screen. It has no ranking, and is never saved. If you mark the group as reviewed, the mark is given to each photo's real group, and saved once. If the photos have different marks, the group shows none.

## People Ranking in the comparison workspace

For portraits and groups, the sharpest frame is no good if somebody blinks. **Apply People Ranking** looks at faces:

1. Every frame must show the same number of faces, at about the same size.
2. Each face is matched with the same face in the frame before, by overlap.
3. Each face's detail is compared with *that face's* best.
4. A frame is as good as its **weakest** face.
5. Frames with closed eyes are moved to the end.

**Example.** Anna and Ben in three frames:

| Frame | Anna | Ben | Weakest | Eyes |
| --- | ---: | ---: | ---: | --- |
| 1 | 100 % | 70 % | 70 % | Open |
| 2 | 90 % | 95 % | **90 %** | Open |
| 3 | 95 % | 100 % | 95 % | Ben's closed |

Frame 3 has the best detail, but goes last. The order is 2, 1, 3.

If the faces can't be matched, no order is applied, and a message says which frame is the problem. It changes only the order on this screen: no rating, no suggestion. The matching has not been tested on a larger set of group photos.

## Close-ups in the burst screen {#manual-close-ups-in-the-current-workspace}

**Close-ups** opens a panel with the same detail from several frames. [Close Up]({{< relref "/docs/bursts/closeups.md" >}}) describes it.

## Drawing a large list quickly

The burst list is built by `CullingGridProjection`: which photos are visible, in which burst, with which badges. That is much work for 3,000 photos, and SwiftUI may ask many times a second.

The projection is therefore stored, with a key of everything it depends on. The key doesn't contain the data itself but *revision numbers*. When a review state changes, `contentRevision` goes up by one, the key is different, and the list is built again. Comparing two numbers is much cheaper than comparing 3,000 photos.

If you add something the list depends on, its revision must be in the key. Otherwise the screen shows old information, and only until something else changes. That is a hard error to find.

## Rules to keep

- Check, remember for undo, change, mark. In that order.
- A suggestion never finishes a burst.
- Attach a mark to photos, never to a group number.
- Never save the group −1.
- Browsing must not change a state.

## Try it

Review a burst, move the sensitivity slider to both ends and back again. Follow the mark in [BurstReviewStateMapping.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Intelligence/BurstAnalysis/BurstReviewStateMapping.swift). Why would a group number have given the wrong result?

**Tests:** [BurstReviewMarkPersistenceTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/BurstReviewMarkPersistenceTests.swift), [NextStepTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/NextStepTests.swift), [CullingGridCoordinatorTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/CullingGridCoordinatorTests.swift), [CullingGridProjectionTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/CullingGridProjectionTests.swift), [ReviewKeyboardScopeTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/ReviewKeyboardScopeTests.swift), [ThumbnailKeyboardRoutingTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/ThumbnailKeyboardRoutingTests.swift).

---

← Previous: [Similarity, Grouping and Ranking]({{< relref "/docs/bursts/grouping.md" >}}) · Next: [Burst Checks and Soft Frames]({{< relref "/docs/bursts/checks.md" >}}) →
