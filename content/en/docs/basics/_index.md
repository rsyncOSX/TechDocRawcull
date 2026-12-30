+++
title = "1. Basics"
linkTitle = "1. Basics"
weight = 20
description = "Start the app, open a folder, show photos, rate them, save and copy."
reviewed_commit = "de69823f0732a976e574f6198c9cd54f6dad11fb"
reviewed_version = "3.5.6"
reviewed_build = 499
reviewed_on = "2026-12-30"
review_scope = "Read in full against the source at 3.5.6 build 499 and rewritten as a learning chapter. Earlier reviews are in the review record."
+++

This part follows the app from launch to a copied photo. By the end you know who owns the state on screen, how a folder becomes a list of files, how a picture reaches the grid, what a key press does, and which files RawCull writes.

Read the pages in order. The last two are references that you can return to.

| Page | The question it answers |
| --- | --- |
| [App launch and state owners]({{< relref "/docs/basics/app-launch.md" >}}) | What exists after launch, and who owns it? |
| [Opening a catalog]({{< relref "/docs/basics/opening-a-catalog.md" >}}) | How does a folder become photos, and why is a quick change of folder safe? |
| [Thumbnails and the scan pipeline]({{< relref "/docs/basics/thumbnail.md" >}}) | How do thousands of pictures arrive without filling memory? |
| [Viewers and keyboard ownership]({{< relref "/docs/basics/viewer-architecture.md" >}}) | How do the photo screens share one design, and who gets a key press? |
| [Rating, filtering and saving]({{< relref "/docs/basics/rating-and-saving.md" >}}) | How does `X` become a saved rejection? |
| [Copy, JPG export and XMP]({{< relref "/docs/basics/copy-and-export.md" >}}) | How do decisions leave the app? |
| [File read and write reference]({{< relref "/docs/basics/filereadandwrite.md" >}}) | Which files does RawCull read and write? |
| [Security-scoped URLs]({{< relref "/docs/basics/security.md" >}}) | How does a sandboxed app keep access to your folders? |

> **A word you will meet everywhere:** a *catalog* is simply a folder of RAW files that RawCull has opened. There is no import step and no database of photos.

