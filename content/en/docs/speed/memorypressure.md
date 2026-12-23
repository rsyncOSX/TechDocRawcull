---
aliases: ["/docs/memorypressure/"]
weight: 40
title: Memory Pressure
description: How RawCull measures memory and reacts to macOS pressure events
mermaid: true
lastmod: 2026-12-14
reviewed_commit: "d899e03620a101804e97788cdf5141a64b5f1d4d"
reviewed_version: "3.5.5"
reviewed_build: 495
reviewed_on: "2026-12-23"
review_scope: "Checked against 3.5.5 build 495 at d899e036: build 495 changes, names, source links and package versions, and moved into the new structure; not re-read claim by claim. Before that: Delta-verified against 3.5.4 build 492 at 09d7be69 (head-based soft frames, Z in the zoom view): nothing this page describes changed. Before that: Delta-verified against 3.5.4 build 491 at 074359db (next step, Burst checks, ranking by the soft-frame check): nothing this page describes changed. Before that: Delta-verified against 3.5.4 build 487 at 55f630d6 (code review fixes): nothing this page describes changed. Before that: Delta-verified against 3.5.4 build 486 at fff584d1 (soft-frame check, AI assessment card): nothing this page describes changed. Before that: Delta-verified against 3.5.4 build 485 at 61b8a2b9 (re-ranking after Re-score): nothing this page describes changed. Before that: Delta-verified against 3.5.4 build 484 at 562f4350 (optional outline sharpness): nothing this page describes changed. Before that: Delta-verified against 3.5.4 build 483 at ea6a14db (scoring size, review marks, one-click burst actions, burst labels): nothing this page describes changed. Before that: Delta-verified against 3.5.4 build 482 at 02d117d4 (People Ranking for groups): nothing this page describes changed. Before that: Checked against 3.5.4 build 481 at aae5c498: warning floors (50 MiB preview, 16 MiB grid) and the critical grid cap; the rest as reviewed at 2c0c483b."
---

# Memory Pressure

RawCull can hold many images in memory while scanning and culling. The memory-pressure code exists to keep the app responsive when macOS reports pressure and to make cache behavior visible during development.

## Source Map

| File | Role |
|---|---|
| [Actors/SharedMemoryCache.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Actors/SharedMemoryCache.swift) | Owns cache limits, memory-pressure dispatch source, pressure state, and cache clearing |
| [Model/ViewModels/MemoryViewModel.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Model/ViewModels/MemoryViewModel.swift) | Samples total system memory, used system memory, app memory, and pressure threshold for the UI |
| [Model/Cache/TrackedThumbnailCache.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Model/Cache/TrackedThumbnailCache.swift) | Serializes thumbnail storage, count/cost accounting, limit changes, and owned eviction callbacks |
| [Model/Cache/CacheConfig.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Model/Cache/CacheConfig.swift) | Contains `CacheRecommendationPolicy` and cache-limit calculation |
| [Views/Settings/MemoryTab.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Views/Settings/MemoryTab.swift) | Displays memory stats, cache limits, and pressure status |
| [Views/RawCullSidebarMainView/MemoryWarningLabelView.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Views/RawCullSidebarMainView/MemoryWarningLabelView.swift) | Shows the sidebar warning during pressure |

## Runtime Flow

```mermaid
flowchart TD
    A["SharedMemoryCache.ensureReady"] --> B["startMemoryPressureMonitoring"]
    B --> C["DispatchSourceMemoryPressure"]
    C --> D{"event"}
    D -->|"normal"| E["refreshConfig from settings/adaptive policy"]
    D -->|"warning"| F["shrink cache limits to 60 percent, not below the floors"]
    D -->|"critical"| G["clear memory caches, set 50 MiB preview and 16 MiB grid caps"]
    F --> H["Notify file handler warning"]
    G --> H
    E --> I["Clear warning"]
```

`SharedMemoryCache` starts monitoring lazily during `ensureReady()`. That is called before thumbnail cache use, so the memory-pressure handler is active before large thumbnail work begins.

## Measuring System Memory

`MemoryViewModel.getUsedSystemMemory()` uses Mach VM statistics:

```text
usedMemory = min((wired + active + compressed) * pageSize, physicalMemory)
```

The model intentionally uses a simple definition of "used":

| VM field | Meaning |
|---|---|
| `wire_count` | Wired pages that cannot be paged out |
| `active_count` | Pages currently active |
| `compressor_page_count` | Pages held by the VM compressor |

The result is clamped to physical memory so the UI cannot show impossible totals.

## Measuring App Memory

RawCull measures its own process footprint with:

```text
task_info(... TASK_VM_INFO ...).phys_footprint
```

That is the value displayed as app memory usage. It is a better signal than simply adding image sizes because it reflects what the kernel says the process currently costs.

## Percentages In The UI

`MemoryViewModel` exposes:

```text
memoryPressurePercentage = memoryPressureThreshold / totalMemory * 100
usedMemoryPercentage = usedMemory / totalMemory * 100
appMemoryPercentage = appMemory / usedMemory * 100
```

The default pressure threshold is 85 percent of physical memory:

```text
memoryPressureThreshold = totalMemory * 0.85
```

This UI threshold is informational. The actual pressure response is driven by macOS `DispatchSourceMemoryPressure` events.

## Cache Limit Policy

`CacheRecommendationPolicy.adaptiveLimits(...)` is the first place to inspect when tuning memory behavior.

RawCull has two independent RAM budgets:

| Cache | `TrackedThumbnailCache` | Primary content | Settings maximum |
|---|---|---|---|
| Preview | `memoryCache` | Preview and loupe thumbnails | `memoryCacheSizeMB` |
| Grid | `gridThumbnailCache` | Grid-size thumbnails | `gridCacheSizeMB` |

Both use byte cost as the binding constraint. The preview count limit is 10,000 and the grid count limit is 3,000, so normal eviction should be driven by pixel cost rather than item count.

At normal pressure:

1. Choose a baseline from physical RAM.
2. Estimate free memory from Mach stats.
3. Keep a 3 GB reserve.
4. Use half of the remaining expandable memory as extra cache budget.
5. Split that extra budget 65 percent preview cache and 35 percent grid cache.
6. Round to 256 MB steps.
7. Clamp by machine tier and user maximums.

The current tiers are:

| Physical RAM | Preview baseline | Grid baseline | Preview tier cap | Grid tier cap | Default user maxima |
|---|---:|---:|---:|---:|---|
| Less than 32 GB | 2,048 MB | 768 MB | 4,096 MB | 1,024 MB | 4,096 / 1,024 MB |
| 32 GB to less than 64 GB | 4,096 MB | 1,024 MB | 8,000 MB | 2,000 MB | 4,096 / 1,024 MB |
| 64 GB or more | 8,000 MB | 2,000 MB | 8,000 MB | 2,000 MB | 8,000 / 2,000 MB |

The policy never treats a user maximum as a target. It calculates an adaptive recommendation and then clamps preview and grid independently to their saved maxima. At warning or critical state, `calculateConfig(from:)` uses 60 percent of the tier baseline, rounded up to 256 MB and bounded by the configured minimum and user maximum.

At non-normal pressure, RawCull returns reduced baseline limits and then the live pressure handler may shrink or clear active caches immediately.

## Pressure Responses

| Event | Code path | Effect |
|---|---|---|
| Normal | `handleMemoryPressureEvent`, `.normal` | Set pressure level to normal, refresh config, clear warning |
| Warning | `.warning` | Set pressure level to warning, reduce the current preview and grid cost limits to 60 percent, but never below 50 MiB (preview) or 16 MiB (grid), retain entries for `NSCache` to evict, show warning |
| Critical | `.critical` | Set pressure level to critical, clear preview and grid RAM caches, reset their accounting through the wrappers, and set the preview limit to 50 MiB and the grid limit to 16 MiB |

The grid cache is cleared on critical pressure too. The disk caches are not deleted; only RAM is released.

Warning shrinks the *current* limit, so repeated warning events compound: two warnings leave 36 percent of the original limit. The compounding stops at the floors, `pressureFloorBytes` (50 MiB) and `gridPressureFloorBytes` (16 MiB). Without them, enough warnings would round a limit down to 0, which `NSCache` treats as no limit at all. Recovery recalculates instead of multiplying back, so this cannot drift permanently.

Critical handling sets both live limits to those same floors: 50 MiB for the preview cache and 16 MiB for the grid cache. A later `.normal` event calls `refreshConfig()`, re-runs the adaptive calculation using current memory and saved settings, restores both live limits, and clears the UI warning. Recovery does not repopulate either cache; normal demand and preload work warm them again.

## Why Pressure State Is Lock-Backed

`currentPressureLevel` is read by the UI without `await`. The value is stored in an `OSAllocatedUnfairLock`, which makes the read/write contract explicit while avoiding a main-actor or cache-actor hop during frequent sampling.

Cache accounting uses a different lock: each `TrackedThumbnailCache` owns one
`NSRecursiveLock` covering its private `NSCache`, metadata, and stored cost.
Insertion, replacement, clearing, limit changes, and eviction callbacks are
serialized together. Recursive locking permits a synchronous eviction callback
to reenter while an insertion or limit change holds the lock. No lock is held
across `await`.

The synchronous surface is deliberately narrow: pressure snapshots and the
wrapper's thumbnail and accounting APIs. Configuration, disk-cache access,
monitoring setup, and handler ownership remain actor-isolated or explicitly run
in detached tasks. `NSCache`'s thread safety alone would not protect a sequence
of storage mutations and separate accounting updates.

## Runtime Observability

`MemoryTab` refreshes `MemoryViewModel` once per second while the settings view is active. It displays total physical memory, the app's definition of used system memory, the RawCull process footprint, the informational 85-percent threshold, and the kernel-reported pressure level.

`SharedMemoryCache` forwards current cost and item-count reads to the preview
and grid `TrackedThumbnailCache` wrappers. Each wrapper owns its eviction
delegate and subtracts an evicted entry only when its UUID matches the currently
registered entry. This protects a replacement from an older entry's callback.
Clearing storage also clears accounting in the same locked operation.

These byte costs estimate cached image storage; they are not the process
footprint measured above. Separate count and cost reads are separate observations
while writers are active. There are no pressure-event counters, eviction-history
ring, or memory-diagnostics TSV export in the current implementation. See
[Synchronizing Cache Storage and Accounting]({{< relref "/docs/speed/cache-accounting.md" >}})
for the implementation walkthrough.

## Validation When Limits Change

Run the cache-policy tests in [RawCullTests/ThumbnailProviderTests.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCullTests/ThumbnailProviderTests.swift). They currently cover the production/testing relationship, explicit `CacheConfig` values, the 16 GB baseline, expansion and tier caps, user maxima, and warning-state rounding. Add fixtures for every new RAM tier, clamp, rounding rule, or pressure branch.

Retain [RawCullTests/CacheAccountingConcurrencyTests.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCullTests/CacheAccountingConcurrencyTests.swift) for concurrent
replacement, clear/insert races, and eviction accounting in an isolated owner.
Each test covers both preview and grid caches. The eviction test compares
accounting with actual surviving entries rather than assuming a particular
`NSCache` eviction order.

Also retain the concurrency test in [RawCullVerifyTestsDataRaceDetectionTests.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCullTests/RawCullVerifyTestsDataRaceDetectionTests.swift), which samples `currentPressureLevel` concurrently.

For an operational limit change, capture a diagnostics session with the same representative catalog and workflow before and after the change:

1. Record idle, initial grid population, sustained scrolling, loupe/preview use, and recovery after induced or observed pressure.
2. Compare peak process footprint, preview/grid cost and item counts, live limits, and time to first usable grid using Instruments or temporary development instrumentation.
3. Confirm warning shrinks both live caches without deleting disk data.
4. Confirm critical clears both RAM caches, preview falls to the 50 MiB cap and grid to 16 MiB, repeated warnings stop at those floors, and `.normal` restores adaptive limits.
   Observe the pressure state directly; there is no production pressure-event counter.
5. Reject a larger limit if it only raises footprint without improving reuse; reject a smaller limit if it creates repeated cold extraction or visible grid/preview churn.

## What To Check When Changing This Area

- Memory sampling should stay off the main actor; Mach calls run in `Task.detached`.
- Do not rely only on the 85 percent UI threshold; the real emergency signal is the kernel pressure event.
- If cache limits look strange, inspect both user settings and the adaptive tier caps.
- Treat preview and grid limits separately; a healthy total can hide churn in one cache.
- The settings display samples state; use Instruments or signposts when a change needs event-level evidence.
- Critical pressure should free RAM quickly and should not delete disk caches.
- After recovery, verify both live limits were recalculated from current settings and memory, not merely reset to hard-coded values.

## Interpret samples in workload context

The October 23 cache-preserved source-switch/reload session fell from a
4,836.9 MiB footprint peak to 692.9 MiB. A separate fresh-process load peaked
near 990 MiB and ended near its peak. Neither establishes a leak, long-term
stability or a speedup over a different workload. The fresh load recorded zero
process disk writes, so it did not stress bounded preload saves. See
[Performance Measurement]({{< relref "/docs/speed/performance.md" >}}) for trace failures,
source-build identity and measurement limits.

## October 31 integration

Warning/critical events now also clear `RAWPreviewRenderer.shared`, releasing its completed-pixel LRU and active source/context. Its 256 MiB cache budget excludes the active RAW graph, Core Image/framework allocations and other app caches. Closing ZoomView releases the graph but retains completed previews; see [cache ownership]({{< relref "/docs/speed/cache.md" >}}).

## Close-ups is outside the thumbnail cache budget

Manual Close-ups retains bounded crop/overview artifacts while cards are visible;
its host can still decode a full-size source transiently. Its renderer serializes
its own requests but does not impose a process-wide limit on the main burst stage,
ZoomView or other loaders. Existing thumbnail pressure actions and RAW preview
cache clearing do not explicitly clear PhotoEvidenceKit's card state.

Do not infer a new memory measurement from these ownership rules. Qualify several
visible cards, source toggles, retained references and rapid navigation as a
separate workload. No Close-ups memory-pressure benchmark was run in this pass.

---

← Previous: [Synchronizing Cache Storage and Accounting]({{< relref "/docs/speed/cache-accounting.md" >}}) · Next: [Synchronous Code]({{< relref "/docs/speed/heavy.md" >}}) →
