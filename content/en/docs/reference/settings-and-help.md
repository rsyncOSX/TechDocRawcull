+++
title = "Settings and Help"
weight = 30
reviewed_commit = "d899e03620a101804e97788cdf5141a64b5f1d4d"
reviewed_version = "3.5.5"
reviewed_build = 495
reviewed_on = "2026-12-23"
+++

**You will learn** where each setting lives, how settings are saved, and how Help chooses a page.

## Settings window

**Read:** [SettingsView.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Views/Settings/SettingsView.swift), then the file of the tab you need under
[Views/Settings](https://github.com/rsyncOSX/RawCull/tree/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Views/Settings).

| Tab | Contains | Background |
| --- | --- | --- |
| Cache | Cache sizes on disk, saved burst evidence, delete caches, delete saved files | [Memory cache]({{< relref "/docs/speed/cache.md" >}}) |
| Thumbnails | Grid and preview sizes, zoom sharpening | [Thumbnails]({{< relref "/docs/basics/thumbnail.md" >}}) |
| Focus | Focus mask values | [Focus mask]({{< relref "/docs/analysis/focusmask.md" >}}) |
| AI | Model choice and status, downloads, **Check eyes with Qwen**, readiness | [AI Runtime]({{< relref "/docs/ai/airuntime.md" >}}) |
| Memory | Memory use and system pressure | [Memory pressure]({{< relref "/docs/speed/memorypressure.md" >}}) |
| MCP | Catalog authorization, analysis and photo assessments, the last shared result | [MCP]({{< relref "/docs/ai/mcp.md" >}}) |

The two delete actions differ. **All Cache Data** removes things that can be made again, including
AI comments and saved Reviews, and keeps ratings and scores. **Saved Files** removes catalog records,
ratings and analysis results. Neither touches your photos.

## How settings are saved

[SettingsViewModel](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Model/ViewModels/SettingsViewModel.swift) is a shared
`@Observable` object, stored as `Application Support/RawCull/settings.json`.

- `ensureLoaded()` loads once. The window shows progress until it returns.
- Background code reads a value copy with `asyncgetsettings()`.
- A load or save failure sets `persistenceFailure`, and the window offers **Retry**.
- If the stored file could not be read, it is copied to `settings-corrupt-<time>.json` before the next
  save replaces it.

A few switches, such as **Check eyes with Qwen**, are stored in `UserDefaults`.

## Help

**Read:** [HelpTopic.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Views/Help/HelpTopic.swift),
[HelpContent.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Views/Help/HelpContent.swift),
[HelpView.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Views/Help/HelpView.swift).

There are six topics: AI models, sharpness and similarity, burst groups and checks, reviewing a burst,
semantic search, and AI Review.

- `HelpContext.topic` picks one from the current view. ⌘? calls `followCurrentView()`.
- Choosing a topic keeps it until you ask Help to follow again.
- A topic shows which models it uses and whether each is available on this Mac.
- Each topic links to a page of the online user guide.

When you change a button or a shortcut, check `HelpContent.swift` in the same commit.
