+++
title = "Start Here"
weight = 10
description = "How to read these pages, one photograph's journey through the app, and the Swift patterns RawCull repeats."
+++

These pages are written to be read in order, like a book. Each part builds on the one before it.

| Part | What it answers |
| --- | --- |
| **Start Here** | What does the app do, and which Swift habits do I need to recognize? |
| [1. Basics]({{< relref "/docs/basics/_index.md" >}}) | How does the app start, open a folder, show photos, and save decisions? |
| [2. Speed and Memory]({{< relref "/docs/speed/_index.md" >}}) | How does it stay responsive with thousands of large files? |
| [3. Image Analysis]({{< relref "/docs/analysis/_index.md" >}}) | How does it read RAW files and measure focus? |
| [4. Bursts]({{< relref "/docs/bursts/_index.md" >}}) | How does it group, rank and compare bursts? |
| [5. AI and Automation]({{< relref "/docs/ai/_index.md" >}}) | How do the local models, Review and MCP work? |
| [6. Reference]({{< relref "/docs/reference/_index.md" >}}) | Packages, internal API, settings, roadmap and review history. |

## How to read a chapter

Keep the RawCull checkout open beside the page. Source links point to one fixed commit, so a line you
read about is the line you see. Your checkout may be newer.

When you want to follow a behavior that no chapter covers, work in this direction:

1. Find the SwiftUI control, key handler or `.task` that starts it.
2. Find the model or controller it calls.
3. Find which actor, adapter or package does the slow or shared work.
4. Follow the value back to the `@Observable` state that the view reads.
5. Open the tests named after that type before you change it.

## Pages in this part

1. [One photograph's journey]({{< relref "/docs/start/photo-journey.md" >}})
2. [Swift and SwiftUI patterns in RawCull]({{< relref "/docs/start/swift-patterns.md" >}})
