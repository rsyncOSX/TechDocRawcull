+++
title = "3. Image Analysis"
linkTitle = "3. Image Analysis"
weight = 40
description = "Reading RAW files and measuring focus."
reviewed_commit = "de69823f0732a976e574f6198c9cd54f6dad11fb"
reviewed_version = "3.5.6"
reviewed_build = 499
reviewed_on = "2026-12-30"
review_scope = "Read in full against the source at 3.5.6 build 499 and rewritten as a learning chapter. Earlier reviews are in the review record."
+++

RawCull never decides that a photo is *good*. It measures things that can be measured, and shows them so that you can look at the right place. This part explains what is in a RAW file, and how focus becomes a number.

| Page | The question it answers |
| --- | --- |
| [RAW formats and exposure inspection]({{< relref "/docs/analysis/raw-inspection.md" >}}) | Which picture am I looking at? |
| [Metadata and focus points]({{< relref "/docs/analysis/sonymakernoteparser.md" >}}) | Where did the camera try to focus? |
| [Focus mask and sharpness]({{< relref "/docs/analysis/focusmask.md" >}}) | The overview: four measurements that are easily confused |
| [Sharpness scoring in detail]({{< relref "/docs/analysis/detailsharpnessscoring.md" >}}) | From pixels to a number, step by step |
| [Focus mask in detail]({{< relref "/docs/analysis/detailsfocusmask.md" >}}) | From the same pixels to a red overlay |
| [Subject outline, head and focus landing]({{< relref "/docs/analysis/subject-outline.md" >}}) | A slower, more careful measurement for animals |

Read the overview before the two detailed pages. They have formulas, and each is followed by an example with numbers.

**One warning for the whole part.** Every number here compares photos that are alike. *0.6* is not "60 % sharp". It is sharper than *0.4* **in the same burst**.

