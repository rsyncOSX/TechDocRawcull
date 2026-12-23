+++
title = "Copy, JPG Export and XMP"
weight = 60
reviewed_commit = "d899e03620a101804e97788cdf5141a64b5f1d4d"
reviewed_version = "3.5.5"
reviewed_build = 495
reviewed_on = "2026-12-23"
+++

**You will learn** the three ways a decision leaves RawCull: copying RAW files, exporting JPG files and
exchanging ratings as XMP sidecars.

## Copy RAW files

**Read in order:**
[CopyFilesView.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Views/CopyFiles/CopyFilesView.swift),
[ExecuteCopyFiles.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Model/ParametersRsync/ExecuteCopyFiles.swift),
[CopyDataResult.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Model/ParametersRsync/CopyDataResult.swift).

`ExecuteCopyFiles.startCopyFiles()` runs `/usr/bin/rsync`:

1. **Choose names.** Keepers (rating 0 or higher), or files with at least the chosen number of stars.
2. **Get source access.** Add the names of existing XMP sidecars when **Copy XMP sidecars** is on.
3. **Check the names.** `CopySourceCheck` leaves out files that are no longer in the folder.
4. **Write the list.** A NUL-terminated file under `Application Support/RawCull/CopyLists/`.
5. **Build the arguments.** `ArgumentsSynchronize` provides the base arguments, then `--from0`,
   `--files-from`, `--itemize-changes` and `--update` are added. `--update` skips files that are
   newer at the destination.
6. **Get destination access** from the saved bookmark.
7. **Run.** `RsyncProcess` streams progress. A `dryrun` shows what would happen and copies nothing.
8. **Finish.** `CopyOutcome` is `success`, `failed` or `cancelled`. The statistics summary is removed
   from the output, and error text is shown separately.

A successful real copy is recorded with `recordCopy`, which the next-step bar uses.

The details are in
[the rsync workflow]({{< relref "/docs/basics/filereadandwrite.md" >}}#rsync-copy-workflow).

## Export JPG files

**Read in order:**
[FileOperationsModel.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Model/ViewModels/FileOperationsModel.swift),
[ExtractAndSaveJPGs.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Actors/ExtractAndSaveJPGs.swift),
[SaveJPGImage.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Actors/SaveJPGImage.swift).

`startSelectedJPGExtraction(destination:exportMode:)` exports the selection, or the active catalog
files.

| Mode | Source of the pixels | Output name |
| --- | --- | --- |
| Embedded JPG | The JPG the camera stored in the RAW file, from `EmbeddedJPGExportLoader` | `name.jpg` |
| Demosaiced RAW | A full-size render of the RAW data | `name_demosaic.jpg` |

- Only a limited number of files run at once (`batchExtractionLimit`).
- An existing file is never overwritten; `name (1).jpg` and so on is used.
- One failed file does not stop the others. The alert names the first failure and the count.

`startScanAndExtractJPGs()` is different: it fills the full-size JPG **cache** and writes nothing to a
folder you chose.

## Exchange ratings as XMP

**Read in order:**
[XMPExchangeAdapter.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Model/XMP/XMPExchangeAdapter.swift),
[XMPExchangeController.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Model/XMP/XMPExchangeController.swift),
[XMPExchangeSheet.swift](https://github.com/rsyncOSX/RawCull/blob/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCull/Views/XMP/XMPExchangeSheet.swift).

| RawCull | Written `xmp:Rating` | Read back as |
| --- | --- | --- |
| none | `0`, only when a rating was cleared since the last exchange | none |
| `-1` | `-1` | `-1` |
| `0` | `1` | `0` |
| `2` to `5` | the same | the same |

Export and import both **plan first, then apply**. `plan(_:folder:)` returns what would change and
which files conflict; the sheet shows it; `apply(_:resolutions:)` carries it out.

Importing has an order that matters. `storeImported` puts the ratings in `CullingModel`, saves them,
and only then records them in the exchange state. If saving fails, the next import offers them again.

After a catalog loads, `checkSidecars(in:)` plans an import in the background and shows a banner when
there is something to import. It changes nothing.

Before a copy, `writeSidecarsBeforeCopy` creates or updates sidecars without asking. A conflict or a
newer sidecar stops it before anything is written.

The sidecar format itself belongs to
[XMPSidecarKit]({{< relref "/docs/reference/packages/xmpsidecarkit.md" >}}).

## Rules to keep

- A copy that left a file out is never a success.
- Never overwrite a RAW file or an exported JPG.
- Plan an XMP exchange before writing, and save ratings before recording them.

**Tests:** `CopyCompletionTests`, `ItemizedOutputTests` and the XMP tests in
[RawCullTests](https://github.com/rsyncOSX/RawCull/tree/d899e03620a101804e97788cdf5141a64b5f1d4d/RawCullTests).

---

← Previous: [Rating, Filtering and Saving]({{< relref "/docs/basics/rating-and-saving.md" >}}) · Next: [File Read and Write Reference]({{< relref "/docs/basics/filereadandwrite.md" >}}) →
