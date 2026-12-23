+++
title = "Semantic Search"
weight = 30
description = "Find photos by describing them, using cached CLIP embeddings."
reviewed_commit = "d899e03620a101804e97788cdf5141a64b5f1d4d"
reviewed_version = "3.5.5"
reviewed_build = 495
reviewed_on = "2026-12-23"
+++

**You will learn** how a text such as "bird in flight" becomes an ordered list of photos, and how that
list becomes the working set for the rest of the app. It needs the CLIP model.

**Read these files in order:**
[RawCullSemanticSearchFeature.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Intelligence/SemanticSearch/RawCullSemanticSearchFeature.swift),
[RawCullSemanticSearchModel.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Intelligence/SemanticSearch/RawCullSemanticSearchModel.swift),
[RawCullSemanticSearchService.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Intelligence/SemanticSearch/RawCullSemanticSearchService.swift).

```mermaid
flowchart LR
    Q["Query text"] --> A["Admitted files<br/>filename and rating filters"]
    A --> C["Files with a cached<br/>CLIP artifact"]
    C --> T["Embed the text once"]
    T --> R["Cosine score and rank"]
    R --> S["Top 20 become the<br/>active selection"]
```

## Search never decodes photos

Image embeddings are made by indexing, which also serves burst grouping. A search only embeds the
query and compares it with artifacts that already exist. With no compatible artifact the state is
`emptyIndex`.

## One search, step by step

1. `search(for:)` does nothing while a Review holds the shared AI lease. A blank query clears.
2. `actionGeneration` is advanced, so an older search cannot publish.
3. `semanticSearchAdmissionSnapshot()` gives the sorted files that pass the filename and rating filters.
4. `rankSemantically(query:files:)` pairs them with cached artifacts. Catalog order is kept to break ties.
5. `RawCullCLIPSemanticSearchService.rank` rejects artifacts from another backend, scores the rest and
   reports files that failed without stopping.
6. The model publishes `results` with counts of ranked, excluded and failed files.
7. `applySemanticSearchSelection()` narrows the catalog to the results.

The states are `idle`, `searching`, `results`, `emptyIndex` and `failed`.

## Scores are relative

A CLIP cosine score is not a confidence value. It orders the results of one query. Do not compare
scores between queries or show them as percentages.

## The results become the working set

The first 20 matches are selected. **Show all**, plus and minus change the count without ranking again,
and invalidate a burst analysis that was made for the old selection.

While results exist, `activeCatalogFiles` returns only the selected photos. Burst analysis, JPG export
and the copy lists therefore work on the search result. `clear()` restores the ordinary catalog.

## Coarse subject labels

`classifySubjects(in:)` reuses the same artifacts to score a fixed list of prompts and gives each photo
the best label.

## Rules to keep

- Never start indexing or decoding from a search.
- Check the generation after each `await`.
- Ask `activeCatalogFiles`, not `catalog.files`, when a command should follow the search.

Related: [How CLIP works in RawCull]({{< relref "/docs/ai/aiinrawcull.md" >}}#how-clip-works-in-rawcull).

---

← Previous: [The RawCull AI Runtime]({{< relref "/docs/ai/airuntime.md" >}}) · Next: [Eye State]({{< relref "/docs/ai/eye-state.md" >}}) →
