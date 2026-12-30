+++
title = "2. Speed and Memory"
linkTitle = "2. Speed and Memory"
weight = 30
description = "Concurrency, caches, memory pressure and measurement."
reviewed_commit = "de69823f0732a976e574f6198c9cd54f6dad11fb"
reviewed_version = "3.5.6"
reviewed_build = 499
reviewed_on = "2026-12-30"
review_scope = "Read in full against the source at 3.5.6 build 499 and rewritten as a learning chapter. Earlier reviews are in the review record."
+++

Part 1 followed a photo through the app. This part explains why that code looks the way it does. Almost every surprising line comes from one of three facts:

- a RAW file takes tens to hundreds of milliseconds to read;
- a decoded photo takes up to 200 MB of memory;
- the user never waits before clicking the next thing.

| Page | The question it answers |
| --- | --- |
| [Concurrency]({{< relref "/docs/speed/concurrency.md" >}}) | How can much run at once without mixing up results? |
| [Cache system]({{< relref "/docs/speed/cache.md" >}}) | What is kept, where, and when is it out of date? |
| [Cache accounting]({{< relref "/docs/speed/cache-accounting.md" >}}) | Case study: two values that must always agree |
| [Memory pressure]({{< relref "/docs/speed/memorypressure.md" >}}) | What happens when the Mac runs low? |
| [Synchronous code]({{< relref "/docs/speed/heavy.md" >}}) | Where do calls that *can't* wait politely run? |
| [Performance measurement]({{< relref "/docs/speed/performance.md" >}}) | How do we know that something is faster? |

Read *Concurrency* first. The case study in *Cache accounting* is short, and a good test of whether you have understood it.

