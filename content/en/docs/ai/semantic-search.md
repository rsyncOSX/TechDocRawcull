+++
title = "Semantic Search"
weight = 30
description = "Find photos by describing them, using cached CLIP embeddings."
reviewed_commit = "de69823f0732a976e574f6198c9cd54f6dad11fb"
reviewed_version = "3.5.6"
reviewed_build = 499
reviewed_on = "2026-12-30"
review_scope = "Read in full against the source at 3.5.6 build 499 and rewritten as a learning chapter. Earlier reviews are in the review record."
+++

**You will learn** how a text such as "bird in flight" becomes an ordered list of photos, and how that list becomes the set the rest of the app works on.

**Read these files in order:** [RawCullSemanticSearchFeature.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Intelligence/SemanticSearch/RawCullSemanticSearchFeature.swift), [RawCullSemanticSearchModel.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Intelligence/SemanticSearch/RawCullSemanticSearchModel.swift), [RawCullSemanticSearchService.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Intelligence/SemanticSearch/RawCullSemanticSearchService.swift).

You need the CLIP model. [How CLIP works in RawCull]({{< relref "/docs/ai/aiinrawcull.md" >}}#how-clip-works-in-rawcull) explains how a text and a photo can be compared at all.

```mermaid
flowchart LR
    Q["Your text"] --> E["Numbers for the text"]
    P["Saved numbers for each photo"] --> C["Compare"]
    E --> C --> S["Sort"] --> T["The best 20"]
```

## A search opens no photos

The numbers for the photos are made when they are indexed, together with the burst groups. A search only makes *one* new list, for your text, and compares it with those saved. That is why it takes a moment, also with thousands of photos.

If nothing is indexed, the state is `emptyIndex`, and you are told so. The search doesn't start indexing by itself: that takes minutes, and you only asked a question.

## One search, step by step

You type *kingfisher on a branch*.

1. `search(for:)` stops at once if another AI job has the [lease]({{< relref "/docs/ai/airuntime.md" >}}#shared-inference-the-lease-and-the-generation-gate).
2. The generation goes up by one. An older search can no longer show its result.
3. The photos that pass the filename and rating filters are listed.
4. Photos without numbers, or with numbers from another model, are counted and left out.
5. The text gets its numbers, and each photo a score.
6. The list is sorted, and the best 20 become the selection.

| Photo | Score | Place |
| --- | ---: | ---: |
| `DSC0419` | 0.31 | 1 |
| `DSC0418` | 0.30 | 2 |
| `DSC0421` | 0.19 | 3 |

With equal scores the order in the folder decides. The same search always gives the same list.

If one photo's numbers are damaged, that photo is reported. The others are still ranked.

## Scores are relative

0.31 does not mean "31 % kingfisher". It only means *closer than 0.30 in this search*. There is always a best match, also when you search for *elephant* in a folder of birds. That is why RawCull shows an order and not a verdict.

## The result becomes the working set

While a search is active, `activeCatalogFiles` returns only the selected matches. Burst groups, JPG export and copying therefore work on the *result*.

**Example.** You search for *kingfisher*, keep 20 matches, and find burst groups. Only those 20 are grouped. If you change to 40, the groups no longer fit, and are dropped.

**Show Bursts** takes you from the result to its bursts. Clear the search to get the whole folder back.

## A name for each photo

The same numbers have one more use. `classifySubjects(in:)` compares each photo with a fixed list of texts, and gives it the name that fits best.

## Rules to keep

- A search must never decode a photo or start indexing.
- Check the generation after each `await`.
- Ask for `activeCatalogFiles`, not `catalog.files`, when a command should follow the search.
- Don't show a score as a percentage, or compare it between searches.

## Try it

Start a search and at once another. Which line stops the first from showing its result?

**Tests:** [RawCullSemanticSearchTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/RawCullSemanticSearchTests.swift), [RawCullSemanticSearchUITests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/RawCullSemanticSearchUITests.swift).

---

← Previous: [The RawCull AI Runtime]({{< relref "/docs/ai/airuntime.md" >}}) · Next: [Eye State]({{< relref "/docs/ai/eye-state.md" >}}) →
