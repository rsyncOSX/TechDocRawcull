+++
weight = 60
author = "Thomas Evensen"
title = "5. AI and Automation"
linkTitle = "5. AI"
date = "2026-08-21"
lastmod = "2026-12-30"
description = "Review, burst assessments, semantic search and the boundaries between RawCull and its model providers."
tags = ["ai", "clip", "sam3", "qwen", "photoaikit"]
categories = ["technical details"]
mermaid = true
reviewed_commit = "de69823f0732a976e574f6198c9cd54f6dad11fb"
reviewed_version = "3.5.6"
reviewed_build = 499
reviewed_on = "2026-12-30"
review_scope = "Read in full against the source at 3.5.6 build 499 and rewritten as a learning chapter. Earlier reviews are in the review record."
+++

RawCull uses four kinds of models. All of them run on your Mac. No photo is sent anywhere.

| Model | Good at | Can't do |
| --- | --- | --- |
| **Apple Vision** | How alike two photos are, faces, simple subject names | Understand a sentence |
| **CLIP** | Comparing a photo with a text, such as "bird in flight" | Say where in the photo the bird is |
| **SAM 3** | Drawing the exact outline of a subject | Describe it |
| **Qwen3-VL** | Looking at a photo and writing about it | Measure sharpness, count reliably |

Each has one job. RawCull combines them by letting one model's answer be the next one's *question*, never by averaging their opinions.

| Page | The question it answers |
| --- | --- |
| [AI models in RawCull]({{< relref "/docs/ai/aiinrawcull.md" >}}) | What does each model do, and how do I read a review? |
| [The AI runtime]({{< relref "/docs/ai/airuntime.md" >}}) | How are models loaded, shared and replaced? |
| [Semantic search]({{< relref "/docs/ai/semantic-search.md" >}}) | How does a text find photos? |
| [Eye state]({{< relref "/docs/ai/eye-state.md" >}}) | Are the eyes open? |
| [Full Review, step by step]({{< relref "/docs/ai/full-review.md" >}}) | What happens from a click to a saved report? |
| [AI Assessment]({{< relref "/docs/ai/aiassessment.md" >}}) | How are bursts assessed, in the app and from outside? |
| [Building the model packs]({{< relref "/docs/ai/rawcullai.md" >}}) | How are the downloads made? |

How another program can ask RawCull to work is a part of its own: [MCP Server]({{< relref "/docs/mcp/_index.md" >}}).

## Three rules for the whole part

1. **AI advises, you decide.** No model gives a star, rejects a photo or finishes a burst.
2. **Say what is missing.** If a model isn't installed or an answer can't be used, the result says so. It is never filled in with a guess.
3. **Text from a model is not a fact.** It is checked for form, shown with its source, and may still be wrong.

## Who does what

- **PhotoAIKit** knows how to load and run the models.
- **RawCull** decides when, on which photos, and what is shown.
- **PhotoAnalysisKit** measures sharpness and runs Apple Vision, one request at a time.

The app says what it wants through protocols from PhotoAIKit. A test can therefore put in a false model that answers at once, and the whole review can be tested without a gigabyte of downloads.

