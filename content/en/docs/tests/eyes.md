+++
title = "Eye State"
linkTitle = "Eye State"
weight = 30
description = "Faces found in 136 photos of people, and closed eyes on labeled photos."
lastmod = "2026-12-31"
reviewed_commit = "5c146b08e1091b50aaac123b4088b50f95f86855"
reviewed_version = "3.5.6"
reviewed_build = 500
reviewed_on = "2026-12-31"
review_scope = "Written from the saved results of the full test run of 31 December 2026, not from the source."
+++

RawCull finds faces with Apple Vision and measures how open the eyes are. Qwen then looks at each face and has the last word when it gives a clear answer.

## All photos of people

136 photos from Canon, Fujifilm and Sony cameras:

| | |
| --- | ---: |
| Photos read | 136 of 136 |
| Photos with at least one face | 135 |
| Faces found | 371 |
| Faces where Qwen gave a clear answer | 371 |
| Judged open | 273 |
| Judged closed | 98 |
| Errors | 0 |

These faces have no labels, so this doesn't show how many of the answers are right.

### The measurement and Qwen

The measurement alone gave no clear answer for 105 of the 371 faces. For the other 266, the two agreed on 206 (77 %):

| Measurement | Qwen: open | Qwen: closed |
| --- | ---: | ---: |
| Open | 162 | 29 |
| Closed | 31 | 44 |
| Unclear | 80 | 25 |

Where they disagree, RawCull uses Qwen's answer. The table doesn't show which of the two was right.

## Labeled photos

Six of the photos have faces labeled by hand, 14 in all:

| | Faces | Judged closed | Judged open |
| --- | ---: | ---: | ---: |
| Eyes closed | 6 | **3** | 3 |
| Eyes open | 8 | **0** | 8 |

- **No open face was called closed.**
- **Half of the closed faces were missed.**

**Earlier and larger:** in December 2026, 75 labeled faces were tested. With Qwen, 10 of 19 closed faces were caught, and none of the 56 open faces was called closed. In both tests, every warning about closed eyes on a labeled face was right, but about half of the closed eyes gave no warning.

How it works: [Eye state]({{< relref "/docs/ai/eye-state.md" >}}).
