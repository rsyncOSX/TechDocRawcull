+++
title = "Copy, JPG Export and XMP"
weight = 60
reviewed_commit = "de69823f0732a976e574f6198c9cd54f6dad11fb"
reviewed_version = "3.5.6"
reviewed_build = 499
reviewed_on = "2026-12-30"
review_scope = "Read in full against the source at 3.5.6 build 499 and rewritten as a learning chapter. Earlier reviews are in the review record."
+++

**You will learn** the three ways a decision leaves RawCull: copying RAW files, exporting JPG files and exchanging ratings as XMP sidecars. All three are careful in the same way: they check first, never overwrite silently, and report what was left out.

## Copy RAW files

**Read in order:** [CopyFilesView.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Views/CopyFiles/CopyFilesView.swift), [ExecuteCopyFiles.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Model/ParametersRsync/ExecuteCopyFiles.swift), [CopyDataResult.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Model/ParametersRsync/CopyDataResult.swift).

RawCull does not copy bytes itself. It starts `/usr/bin/rsync`, a proven tool that skips files that are already copied, so running it again after an interruption copies only the rest. The app's job is to choose the files, open the folders and explain the result.

`ExecuteCopyFiles.startCopyFiles()`:

1. **Choose names.** Keepers (rating 0 or higher), or files with at least the chosen number of stars.
2. **Get access to the source folder.** With **Copy XMP sidecars** on, the names of existing sidecars are added.
3. **Check the names.** `CopySourceCheck` separates files that are no longer in the folder.
4. **Write the list** to a file in `Application Support/RawCull/CopyLists/`.
5. **Complete the arguments** (below).
6. **Get access to the destination** from its saved bookmark.
7. **Run** rsync, and stream progress.
8. **Finish** with a `CopyOutcome`: `success`, `failed` or `cancelled`.

### Worked example

You kept `DSC0417.ARW` and `DSC0419.ARW`, and chose a dry run. The arguments RawCull adds are:

```text
--from0
--files-from=.../CopyLists/copyfilelist-<UUID>.list0
--itemize-changes
--update
/Users/me/Pictures/Saturday Shoot/
/Volumes/Backup/Keepers/
```

| Argument | Why |
| --- | --- |
| `--files-from` | Thousands of names don't fit on a command line |
| `--from0` | Names end with a zero byte. A filename can contain a space or even a line break, but never a zero byte. |
| `--itemize-changes` | One readable line per file for the result view |
| `--update` | A file that is newer at the destination is left alone |

The list's name has a `UUID`, so two copies can't use each other's list.

Before the paths are added, `ArgumentsSynchronize` checks that the last two arguments are *empty* placeholders. If they were not, rsync could be sent to a folder that RawCull did not choose, so the copy is refused.

### A copy that left something out is not a success

The rsync that comes with macOS copies nothing listed after a missing name, so one deleted file could leave out many others. RawCull therefore removes missing names first, copies the rest, and then reports:

```text
Missing from the source folder and not copied (1):
DSC0417.ARW
```

The outcome is `.failed` even though rsync was happy. Cancelling is the exception: a cancelled run is reported as cancelled.

### Cancelling

`close()` asks rsync to stop, but folder access is kept until the process has *really* ended, because it may still be writing. The object keeps itself alive with `untilProcessEnds = self` until then.

A successful real copy is recorded with `recordCopy`, and the next-step bar uses that. A dry run is not recorded. The [file reference]({{< relref "/docs/basics/filereadandwrite.md" >}}#rsync-copy-workflow) has the full list of failures and cleanup.

## Export JPG files

**Read in order:** [FileOperationsModel.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Model/ViewModels/FileOperationsModel.swift), [ExtractAndSaveJPGs.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Actors/ExtractAndSaveJPGs.swift), [EmbeddedJPGExportLoader.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Model/EmbeddedJPGExportLoader.swift), [SaveJPGImage.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Actors/SaveJPGImage.swift).

| Mode | Where the pixels come from | `DSC0419.ARW` becomes |
| --- | --- | --- |
| Embedded JPG | The JPG the camera stored in the RAW file | `DSC0419.jpg` |
| Demosaiced RAW | The sensor data, developed at full size | `DSC0419_demosaic.jpg` |

**Embedded export prefers the camera's own bytes.** Encoding a JPG again always loses a little. RawCull does it only when the JPG depends on the RAW file to know which way is up, because the exported file must stand on its own. This mode exists for ARW, NEF and DNG.

**Nothing is overwritten.** The code does not ask "does this file exist?" and then write, because another program could create the file in between. It writes with `.withoutOverwriting`, and lets the file system refuse:

```swift
do {
    try jpegData.write(to: candidate, options: .withoutOverwriting)
    break
} catch CocoaError.fileWriteFileExists {
    candidate = ... // DSC0419 (1).jpg, then (2)
    suffix += 1
}
```

**One bad file does not stop the rest.** Failures are collected. The alert gives the count and the first reason, for example "2 of 40 JPG files could not be saved."

At most two files per processor core are in progress. The number is higher than for thumbnails because you are waiting for this job, and it is the only thing running.

> `startScanAndExtractJPGs()` sounds similar but only fills RawCull's own full-size cache. It writes nothing to your folders.

## Exchange ratings as XMP

**Read in order:** [XMPExchangeAdapter.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Model/XMP/XMPExchangeAdapter.swift), [XMPExchangeController.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Model/XMP/XMPExchangeController.swift), [XMPExchangeSheet.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Views/XMP/XMPExchangeSheet.swift).

An XMP sidecar is a small text file beside the photo, `DSC0419.xmp`, that Lightroom, Capture One and others can read. RawCull changes only the rating in it, and leaves everything else as it was.

### Translating between two scales

In XMP, `0` means "no rating". In RawCull, `0` means "picked". They can't both be written as 0:

| RawCull | Written | Read back as |
| --- | --- | --- |
| none | Nothing. If you cleared an earlier rating: `0` | none |
| `-1` rejected | `-1` | `-1` |
| `0` picked | `1` | `0` |
| `2` to `5` | The same | The same |

Rating 1, which RawCull doesn't use itself, carries "picked". Each value survives a round trip.

### Plan, then apply

Both directions work in two steps. `plan(_:folder:)` compares every file and changes nothing. The sheet shows the plan, you decide the conflicts, and `apply(_:resolutions:)` carries it out.

**A conflict:** you exported three stars for `DSC0419`. Later you gave it four in RawCull and somebody gave it five in Lightroom. Both sides changed since the last exchange, and only you know which is right. To notice this, RawCull remembers the last exchanged values in `xmp-exchange.json`.

### Record last

Importing stores the ratings in `CullingModel`, saves them, and only *then* records "these were imported". In the other order, a failed save would leave a record that says the job is done while the ratings are gone. In this order, the worst case is that the next import offers them again.

**The general rule:** write down that something is finished after it is finished.

### Automatic, but polite

- When a folder has loaded, `checkSidecars(in:)` plans an import in the background and shows a banner if there is something new. It changes nothing.
- Before a copy, `writeSidecarsBeforeCopy` may create and update sidecars without asking. A conflict, or a sidecar that is newer, stops it before anything is written.

The file format belongs to [XMPSidecarKit]({{< relref "/docs/reference/packages/xmpsidecarkit.md" >}}).

## Rules to keep

- A copy that left a file out is never a success.
- Never overwrite a photo or an exported JPG.
- Plan an XMP exchange before writing, and save the ratings before recording them.
- Keep folder access until the last writer has stopped.

## Try it

Delete one of three chosen files in Finder while the copy window is open, and start a dry run. Predict the outcome and the message, then check with [CopyCompletionTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/CopyCompletionTests.swift).

**Tests:** [ExecuteCopyFilesStartupTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/ExecuteCopyFilesStartupTests.swift), [CopyCompletionTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/CopyCompletionTests.swift), [ItemizedOutputTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/ItemizedOutputTests.swift), [ExtractJPGsSelectionTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/ExtractJPGsSelectionTests.swift) and [XMPExchangeAdapterTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/XMPExchangeAdapterTests.swift).

---

← Previous: [Rating, Filtering and Saving]({{< relref "/docs/basics/rating-and-saving.md" >}}) · Next: [File Read and Write Reference]({{< relref "/docs/basics/filereadandwrite.md" >}}) →
