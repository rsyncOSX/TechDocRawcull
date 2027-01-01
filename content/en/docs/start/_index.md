+++
title = "Start Here"
weight = 10
description = "How to read these pages, one photograph's journey through the app, and the Swift patterns RawCull repeats."
reviewed_commit = "de69823f0732a976e574f6198c9cd54f6dad11fb"
reviewed_version = "3.5.6"
reviewed_build = 499
reviewed_on = "2026-12-30"
review_scope = "Read in full against the source at 3.5.6 build 499 and rewritten as a learning chapter. Earlier reviews are in the review record."
+++

This is a book about how one Mac app is built. RawCull helps a photographer go through thousands of RAW files, find the sharp ones and copy the keepers. Behind that simple job are problems most real apps share: slow files, limited memory, work that finishes too late, and data that must never be lost.

You should know basic Swift and SwiftUI. You do not need to know photography or image processing; the terms are explained where they first matter.

## The parts

Each part builds on the one before it.

| Part | The question it answers |
| --- | --- |
| **Start Here** | What does the app do, and which Swift habits do I need to recognize? |
| [1. Basics]({{< relref "/docs/basics/_index.md" >}}) | How does the app start, open a folder, show photos and save decisions? |
| [2. Speed and Memory]({{< relref "/docs/speed/_index.md" >}}) | How does it stay responsive with thousands of large files? |
| [3. Image Analysis]({{< relref "/docs/analysis/_index.md" >}}) | How does it read RAW files and measure focus? |
| [4. Bursts]({{< relref "/docs/bursts/_index.md" >}}) | How does it group, rank and compare frames taken together? |
| [5. AI and Automation]({{< relref "/docs/ai/_index.md" >}}) | How do local models and Review work? |
| [6. MCP Server]({{< relref "/docs/mcp/_index.md" >}}) | How can an AI client ask RawCull to work, and what may it see? |
| [7. Test Results]({{< relref "/docs/tests/_index.md" >}}) | What have tests on real photos and models shown, and what not? |
| [8. Reference]({{< relref "/docs/reference/_index.md" >}}) | Packages, internal API, settings, roadmap and review history. Look things up here; don't read it in order. |

## How to read a chapter

A chapter normally has the same shape:

1. **You will learn** says what you can explain afterwards.
2. The middle follows one action through the code, with short excerpts.
3. **Worked example** uses real numbers or a concrete sequence of events.
4. **Rules to keep** lists what a change must not break, and why.
5. **Try it** gives an exercise in the RawCull source.

Keep a RawCull checkout open beside the page. Excerpts are shortened: `...` marks what was left out. Every source link points to one fixed commit, so the linked file matches the text even when your checkout is newer.

### The example shoot

Many examples use the same imaginary folder, so that you can follow one photo through the whole book:

```text
Saturday Shoot/
  DSC0417.ARW   kingfisher on a branch
  DSC0418.ARW   kingfisher diving, frame 1  ┐
  DSC0419.ARW   kingfisher diving, frame 2  │ taken within half a second
  DSC0420.ARW   kingfisher diving, frame 3  ┘
  DSC0421.ARW   the river, by itself
```

`.ARW` is Sony's RAW format. A RAW file holds the sensor data, camera settings, and usually one or more ready-made JPG previews. Those previews are why RawCull can show a photo long before it could develop one.

## When no chapter covers your question

Work from the screen inwards:

1. Find the SwiftUI control, key handler or `.task` that starts the behavior.
2. Find the model or controller it calls.
3. Find which actor, adapter or package does the slow or shared work.
4. Follow the value back to the `@Observable` state the view reads.
5. Open the tests named after that type before you change it.

**Try it:** press `X` on a photo and answer the five questions with the source open. Then compare with [Rating, Filtering and Saving]({{< relref "/docs/basics/rating-and-saving.md" >}}).

## Pages in this part

1. [One photograph's journey]({{< relref "/docs/start/photo-journey.md" >}})
2. [Swift and SwiftUI patterns in RawCull]({{< relref "/docs/start/swift-patterns.md" >}})

