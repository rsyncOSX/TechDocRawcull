+++
aliases = ["/docs/cache-accounting/"]
weight = 30
author = "Thomas Evensen"
title = "Synchronizing Cache Storage and Accounting"
date = "2026-10-10"
lastmod = "2026-12-30"
tags = ["cache", "concurrency", "evictions", "swift"]
categories = ["technical details"]
reviewed_commit = "de69823f0732a976e574f6198c9cd54f6dad11fb"
reviewed_version = "3.5.6"
reviewed_build = 499
reviewed_on = "2026-12-30"
review_scope = "Read in full against the source at 3.5.6 build 499 and rewritten as a learning chapter. Earlier reviews are in the review record."
+++

**You will learn** how two correct parts can together be wrong, and how one lock, one owner and one identity solve it. The example is small enough to understand completely.

**Read:** [TrackedThumbnailCache.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Model/Cache/TrackedThumbnailCache.swift). It is about 100 lines.

## The problem

Settings shows how much memory the thumbnails use. `NSCache` is thread-safe and removes entries by itself, but does not tell how many it holds or what they cost. RawCull must count for itself.

The first version had an `NSCache` and two counters, each with its own lock. Every single operation was safe. Look at what two tasks can do when both replace the same photo (old cost 400, new cost 1,600):

| Step | Task A | Task B | Counter | Really stored |
| --- | --- | --- | ---: | ---: |
| 1 | Reads the old cost: 400 | | 400 | 400 |
| 2 | | Reads the old cost: 400 | 400 | 400 |
| 3 | Subtracts 400, stores, adds 1,600 | | 1,600 | 1,600 |
| 4 | | Subtracts 400, stores, adds 1,600 | **2,800** | 1,600 |

There was no data race. The *sequence* "read, subtract, store, add" was not protected as a whole, and the counter is wrong until the cache is emptied.

**The lesson:** a lock protects a rule, not a variable. The rule here is "the counter equals what is stored". Everything that touches the rule needs the *same* lock.

## One object owns all of it

`TrackedThumbnailCache` puts the cache, its bookkeeping and the callback in one class:

```swift
private let lock = NSRecursiveLock()
private let storage = NSCache<NSString, Entry>()
private var entries: [String: (id: UUID, cost: Int)] = [:]
private var storedCost = 0
```

`entries` holds the ID and cost, *not* the image. If it held the image, `NSCache` could remove an entry while the bookkeeping kept it alive, and no memory would be freed.

The class is its own delegate (`storage.delegate = self`), so a message about a removed entry reaches the bookkeeping it belongs to. Earlier, all caches shared one delegate that compared itself with the app's global cache. Caches made in tests were not recognized, and their numbers were wrong.

## Storing an image

```swift
let entry = Entry(key: key as String, thumbnail: thumbnail, cost: max(0, cost))
if let previous = entries[entry.key] {
    storedCost -= previous.cost
}
entries[entry.key] = (entry.id, entry.cost)
storedCost += entry.cost
storage.setObject(entry, forKey: key, cost: entry.cost)
```

**The bookkeeping comes first, storing comes last.** `NSCache` may remove entries *during* `setObject`, perhaps even the one just added. The callback must then find an entry to subtract. In the other order it would find nothing, and the cost added afterwards would never be removed.

## Which entry was removed?

`NSCache` reports removed entries, and also replaced ones. Follow the key `photo`:

| Step | Event | `entries["photo"]` | Cost |
| --- | --- | --- | ---: |
| 1 | Store A, cost 400 | A | 400 |
| 2 | Replace with B, cost 1,600 | B | 1,600 |
| 3 | Callback: "removed: A" | B | 1,600 |

If the callback looked only at the key, it would find B and subtract its cost. The ID prevents that:

```swift
guard entries[entry.key]?.id == entry.id else { return }
entries.removeValue(forKey: entry.key)
storedCost -= entry.cost
```

A's cost was already subtracted in step 2, so ignoring the late message is right. This is the *generation* idea from [Concurrency]({{< relref "/docs/speed/concurrency.md" >}}#sharing-one-job-between-many) once more: a key says *where*, an ID says *which*.

## Why the lock is recursive

The callback can arrive while `setObject` runs, on the *same thread*, which already holds the lock. An ordinary lock would wait for itself forever. A recursive lock lets the thread that holds it enter again.

Recursive locks are often a sign of unclear design. Here there is a good reason: the framework calls back in the middle of our own operation.

## Emptying, limits and goodbye

- `removeAllObjects()` clears the bookkeeping first, then the cache. The callbacks that follow find nothing and do nothing.
- Lowering a limit also removes entries, so the limits are set under the same lock.
- `deinit` sets `storage.delegate = nil`. `NSCache` could otherwise call back into an object that is being destroyed.

## What the promise covers

`currentCount` and `currentCost` are each correct when you read them. Read one after the other, they may describe two different moments, because another task can store something in between. For a display in Settings that is fine. For a decision you would need one function that returns both.

`@unchecked Sendable` means "I have checked this myself". It is true only because all state is private and always used under the lock.

## The tests

[CacheAccountingConcurrencyTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/CacheAccountingConcurrencyTests.swift) runs each test for both caches:

| Test | What it does | What must be true |
| --- | --- | --- |
| Replacing | 16 tasks replace one key 200 times each | One entry, with its own cost |
| Emptying and storing | 12 tasks clear or store 200 times each | Count and cost match the content |
| Removal | 50 entries with a limit of 2, then a cost limit of 1 | Count and cost match those that *survived* |

The last test counts the survivors, and does not say *which* they should be, since `NSCache` promises no order. A test must not demand more than the system promises.

Tests with many tasks can show an error. They can't prove that there is none. The proof is the reasoning above: one rule, one lock.

## Rules to keep

- Find the rule that must hold, and protect the whole sequence.
- Give a callback an owner, not a global search.
- When a message can arrive late, compare identity, not only the key.
- Register before you call something that can call you back.

## Try it

Swap the last two steps of `setObject(_:forKey:cost:)` in a copy, so that `storage.setObject` comes before the bookkeeping. Which test do you expect to fail, and why might it pass most of the time?

---

← Previous: [Memory Cache]({{< relref "/docs/speed/cache.md" >}}) · Next: [Memory Pressure]({{< relref "/docs/speed/memorypressure.md" >}}) →
