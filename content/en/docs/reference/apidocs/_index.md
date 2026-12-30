+++
aliases = ["/docs/apidocs/"]
weight = 20
author = "Thomas Evensen"
title = "Developer and API Documentation"
linkTitle = "API Documentation"
date = "2026-10-17"
lastmod = "2026-12-30"
description = "Developer guides and internal Swift API references for RawCull."
tags = ["API"]
categories = ["technical details"]
reviewed_commit = "de69823f0732a976e574f6198c9cd54f6dad11fb"
reviewed_version = "3.5.6"
reviewed_build = 499
reviewed_on = "2026-12-30"
review_scope = "Read in full against the source at 3.5.6 build 499 and rewritten as a learning chapter. Earlier reviews are in the review record."
+++

**You will learn** which of the two developer documents to open, and what *API* means here.

RawCull has no web server and no public library. *API* means the Swift functions that one part of the app offers to another. They can change with any commit. The documents explain what a function promises, because Swift's types only show a part of that.

**Example.** `startCopyFiles()` returns `Result<Void, CopyStartupFailure>`. The type says that it can fail. It does not say that success only means *rsync has started*. A view that shows "Copied" on success would be wrong.

| Document | Read it when |
| --- | --- |
| [RawCull developer guide]({{< relref "/docs/reference/apidocs/rawcullapidoc.md" >}}) | You want one connected tour from launch to export, or help with errors, tests and releases |
| [Internal Swift API]({{< relref "/docs/reference/apidocs/rawcull-internal-api.md" >}}) | You know the function and need its input, result, side effects and traps |

For screens and keys, read [Viewer Architecture]({{< relref "/docs/basics/viewer-architecture.md" >}}). For image sources, read [RAW Formats and Exposure Inspection]({{< relref "/docs/analysis/raw-inspection.md" >}}). For measured speed and its limits, read [Performance Measurement]({{< relref "/docs/speed/performance.md" >}}).

