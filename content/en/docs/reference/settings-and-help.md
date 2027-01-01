+++
title = "Settings and Help"
weight = 30
reviewed_commit = "de69823f0732a976e574f6198c9cd54f6dad11fb"
reviewed_version = "3.5.6"
reviewed_build = 499
reviewed_on = "2026-12-30"
review_scope = "Read in full against the source at 3.5.6 build 499 and rewritten as a learning chapter. Earlier reviews are in the review record."
+++

**You will learn** where each setting lives, how settings survive a restart and a damaged file, and how Help chooses a page.

**Read these files in order:** [SettingsView.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Views/Settings/SettingsView.swift), [SettingsViewModel.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Model/ViewModels/SettingsViewModel.swift), [HelpTopic.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Views/Help/HelpTopic.swift). Each tab has its own file in [Views/Settings](https://github.com/rsyncOSX/RawCull/tree/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Views/Settings).

## The Settings window

| Tab | Contains | Explained in |
| --- | --- | --- |
| Cache | Cache sizes on disk, saved burst evidence, delete caches, delete saved files | [Memory cache]({{< relref "/docs/speed/cache.md" >}}) |
| Thumbnails | Grid and preview sizes, zoom sharpening | [Thumbnails]({{< relref "/docs/basics/thumbnail.md" >}}) |
| Focus | Focus mask values | [Focus mask]({{< relref "/docs/analysis/focusmask.md" >}}) |
| AI | Model choice and status, downloads, **Check eyes with Qwen**, readiness | [AI Runtime]({{< relref "/docs/ai/airuntime.md" >}}) |
| Memory | Memory use and system pressure | [Memory pressure]({{< relref "/docs/speed/memorypressure.md" >}}) |
| MCP | Catalog authorization, analysis and photo assessments, the last shared result | [Connect an AI client]({{< relref "/docs/mcp/connect.md" >}}) |

The two delete actions look alike and are not.

| Action | Removes | Keeps |
| --- | --- | --- |
| **All Cache Data** | Things that can be made again, also AI comments and saved Reviews | Ratings and scores |
| **Saved Files** | Catalog records, ratings and analysis results | Caches |

Neither touches your photos. See [Two delete buttons in Settings]({{< relref "/docs/basics/filereadandwrite.md" >}}#two-delete-buttons-in-settings).

## How a setting is saved

**The problem.** Views need live values. Background code needs values too, but must not read a main-actor object while the user moves a slider. And if the file is damaged, the app must start anyway, without destroying the damaged file.

`SettingsViewModel` is one shared `@Observable` object. Its file is `Application Support/RawCull/settings.json`.

| Need | Solution |
| --- | --- |
| Load once, however many ask | `ensureLoaded()` |
| A safe copy for background code | `asyncgetsettings()` returns a `SavedSettings` value |
| Tell the user about a failure | `persistenceFailure`, and the window offers **Retry** |
| Keep a damaged file | It is copied to `settings-corrupt-<time>.json` before the next save replaces it |

### Worked example: a damaged file

1. The app starts and `ensureLoaded()` cannot decode `settings.json`.
2. The default values are used and `persistenceFailure` is set. You can go on culling.
3. You change the thumbnail size. `saveSettings()` must now write a file.
4. The old file is copied first. Then the new one replaces it.

Step 4 is the important one. Without the copy, the first small change would destroy whatever could still be rescued.

A few switches, such as **Check eyes with Qwen**, are in `UserDefaults` instead. They are single values that no background snapshot needs together with others.

## How Help chooses a page

Help follows what you are looking at, until you choose for yourself.

```mermaid
flowchart LR
  View["Current view"] --> Context["HelpContext"]
  Context --> Topic["topic"]
  Chosen["A topic you chose"] --> Page["Help page"]
  Topic -->|"nothing chosen"| Page
```

| You are in | Topic |
| --- | --- |
| Loupe, Grid or Rated, or a comparison you picked by hand | Sharpness and Similarity |
| Bursts | Burst Groups and Checks |
| Bursts, with a search | Semantic Search |
| An open burst | Reviewing a Burst |
| AI Comments | Burst Groups and Checks |
| AI Review | AI Review |

The sixth topic, AI Models, is only opened by choosing it.

`HelpContext` is a small value with four fields, and `topic` is calculated from it. A test can therefore check the whole table without opening a window. `HelpNavigation.topic(for:)` is one line: `chosenTopic ?? context.topic`. ⌘? calls `followCurrentView()`, which sets the choice back to nil.

Each topic tells which models it uses and whether they are available on this Mac, and links to the online user guide. The text is in [HelpContent.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Views/Help/HelpContent.swift).

## Rules to keep

1. **Copy before you replace something you could not read.**
2. **Give background code a value, not the object.**
3. **Change `HelpContent.swift` in the same commit** as the button or shortcut it describes.

## Try it

Add a seventh main view in your head. Which `switch` statements would stop compiling until you decided on a Help topic? That is why `topic` has no `default`.

**Tests:** [HelpTopicTests.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/HelpTopicTests.swift).

