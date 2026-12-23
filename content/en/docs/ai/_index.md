+++
weight = 60
author = "Thomas Evensen"
title = "5. AI and Automation"
linkTitle = "5. AI"
date = "2026-08-21"
lastmod = "2026-12-19"
description = "Review, burst assessments, semantic search and the boundaries between RawCull and its model providers."
tags = ["ai", "clip", "sam3", "qwen", "photoaikit"]
categories = ["technical details"]
mermaid = true
reviewed_commit = "d899e03620a101804e97788cdf5141a64b5f1d4d"
reviewed_version = "3.5.5"
reviewed_build = 495
reviewed_on = "2026-12-23"
review_scope = "Checked against 3.5.5 build 495 at d899e036: build 495 changes, names, source links and package versions, and moved into the new structure; not re-read claim by claim. Before that: Delta-verified against 3.5.4 build 492 at 09d7be69 (head-based soft frames, Z in the zoom view): nothing this page describes changed. Before that: Checked against 3.5.4 build 491 at 074359db: where AI Assessments keeps its results. Before that: Delta-verified against 3.5.4 build 487 at 55f630d6 (code review fixes): nothing this page describes changed. Before that: Delta-verified against 3.5.4 build 486 at fff584d1 (soft-frame check, AI assessment card): nothing this page describes changed. Before that: Delta-verified against 3.5.4 build 485 at 61b8a2b9 (re-ranking after Re-score): nothing this page describes changed. Before that: Delta-verified against 3.5.4 build 484 at 562f4350 (optional outline sharpness): nothing this page describes changed. Before that: Delta-verified against 3.5.4 build 483 at ea6a14db (scoring size, review marks, one-click burst actions, burst labels): nothing this page describes changed. Before that: Delta-verified against 3.5.4 build 482 at 02d117d4 (People Ranking for groups): nothing this page describes changed. Before that: Delta-verified against 3.5.4 build 481 at aae5c498 (review fixes and the SimilarityScoringModel refactor): nothing this page describes changed. Before that: Delta-verified against 3.5.4 build 481: the section overview names no behavior that eye state, the Review selection rules or the moved tests changed."
+++

# Artificial intelligence in RawCull

Use **Review** to inspect selected or tagged photos. Use the burst list to assess ranked pairs across a catalog. Both workflows run inference locally. Each exposes different evidence and stores its results for a different lifetime.

Read in order:

1. [AI models in RawCull]({{< relref "/docs/ai/aiinrawcull.md" >}})
2. [The AI runtime]({{< relref "/docs/ai/airuntime.md" >}})
3. [Semantic search]({{< relref "/docs/ai/semantic-search.md" >}})
4. [Eye state]({{< relref "/docs/ai/eye-state.md" >}})
5. [Full Review execution]({{< relref "/docs/ai/full-review.md" >}})
6. [AI Assessment]({{< relref "/docs/ai/aiassessment.md" >}})
7. [MCP]({{< relref "/docs/ai/mcp.md" >}})
8. [Building the model packs]({{< relref "/docs/ai/rawcullai.md" >}})

| Task | Input and result | Guide |
| --- | --- | --- |
| Inspect focus, describe a photo or run all Review stages | One to eight selected or tagged images. Focus check is preselected. Review saves a run record and can retain the exact inputs behind a finding. | [Review presets and findings]({{< relref "/docs/ai/aiinrawcull.md" >}}) |
| Compare a burst’s top candidates across the catalog | The recommended and distinct alternate from each eligible ranked group. AI Assessments displays the results, saved per catalog since build 491. | [Burst groups]({{< relref "/docs/bursts/grouping.md" >}}) |
| Assess bursts with Qwen and find soft frames, in the app, from MCP or with the Python scripts | Every frame of a burst checked for soft frames with SAM 3, then the recommended and alternate assessed with Qwen. Which option includes what. | [AI Assessment]({{< relref "/docs/ai/aiassessment.md" >}}) |
| Request an assessment from a desktop AI client | An authorized MCP source job. The consumer reads structured findings under the shared job’s consent and retention rules. | [RawCull MCP]({{< relref "/docs/ai/mcp.md" >}}) |
| Find similar frames or search by description | Vision or CLIP image artifacts support visual similarity. Text queries require compatible CLIP embeddings. | [CLIP indexing and search]({{< relref "/docs/ai/aiinrawcull.md" >}}#how-clip-works-in-rawcull) |

## Model and application boundaries

**SAM 3** produces candidate masks for prompted subjects. Review uses registered masks for subject-detail measurements. **DataComp CLIP** encodes images and text for comparison. **Qwen3-VL** supplies whole-photo descriptions, crop observations and report text where the preset calls for them. Qwen also supplies the structured findings for burst and MCP assessments. A stored model finding is advisory. Tagging, rating and marking a burst reviewed require an explicit action.

PhotoAIKit owns provider contracts, model validation, inference backends and reusable indexing workflows. RawCull owns the catalog, file access, model activation, run budgets, evidence presentation and culling decisions. PhotoAnalysisKit owns sharpness and Vision measurement facilities. Its Vision queue is also used by the app’s PhotoAIKit feature-print backend.

- [Full Review execution]({{< relref "/docs/ai/full-review.md" >}}) follows the preset from SwiftUI through model URLs, prompts, inference and saved evidence.
- [AI runtime]({{< relref "/docs/ai/airuntime.md" >}}) traces how settings changes reach a running service.
- [Model preparation]({{< relref "/docs/ai/rawcullai.md" >}}) records the pinned build recipe for the three model packs.
- [Package snapshot]({{< relref "/docs/reference/packages/_index.md" >}}) identifies the revisions used by the application.

The earlier AI Analysis tabs appeared in development builds. Their source-level replacement and rationale are recorded in the [AI feature decision](https://github.com/rsyncOSX/RawCull/blob/6f2fc03ed7dcb0faf693a96a55e1ae31af39b7b7/Docs/ai-features-decision.md).
