+++
author = "Thomas Evensen"
title = "RawCull Features and Competition"
linkTitle = "Features and Competition"
date = "2026-09-01"
lastmod = "2026-12-16"
description = "What RawCull 3.5.4 does today, how it compares with the most popular culling applications, and which features to build next, ranked and explained."
tags = ["roadmap", "features", "culling", "ai", "competition", "xmp", "faces", "mcp"]
categories = ["technical details"]
weight = 55
aliases = ["/docs/newfeatures/newfeatures/"]

reviewed_commit = "61b8a2b988a0b93b04563c383cb3c7d792b6e435"
reviewed_version = "3.5.4"
reviewed_build = 485
reviewed_on = "2026-12-16"
review_scope = "Delta-verified against 3.5.4 build 485 at 61b8a2b9 (re-ranking after Re-score): nothing this page describes changed. Before that: Checked against 3.5.4 build 484 at 562f4350: measured soft-frame ranking added. Before that: Checked against 3.5.4 build 483 at ea6a14db: burst labels; measured burst-pick agreement and a new ranking. Before that: Checked against 3.5.4 build 482 at 02d117d4: People Ranking for groups; eye state as reviewed at build 481 (aae5c498); the rest as reviewed at 2c0c483b."
+++

# RawCull Features and Competition

RawCull's strongest position is **local, evidence-based selection for RAW
photographers who want to understand and control the decision**. It combines
fast preview review, camera autofocus evidence, burst ranking with a burst map,
face and animal close-ups with an eye state per face, semantic search, a single AI **Review** with three
presets, and an MCP server for desktop AI clients. Ratings and rejects reach
editors through XMP sidecars.

**What to do next changed on 15 December 2026.** RawCull's burst picks were compared
with the photographer's own choices for the first time, and they matched no more
often than chance. Sharpness finds technically good frames; it does not predict the
favourite among them. The next headline is therefore a **guided burst cull** that
sets soft frames aside and lets the photographer choose the moment, not more
automatic picking and not a longer feature list. See
[Measured burst-pick agreement](#measured-burst-pick-agreement) and the
[ranked list](#ranked-next-features).

**Eye state per face**, the largest gap of the previous review, has a first version
since build 481, and build 482 extends People Ranking to groups. It called no open
face closed on a labelled set with Qwen, but found only about half of the closed
faces. Improving it moves to rank 3, because it matters most for portraits, where
Capture One, Lightroom Classic and Narrative are strongest, and least for the
wildlife and action bursts where RawCull's AF evidence counts.

## Baseline and evidence

| Item | Value |
| --- | --- |
| Application source | [`562f4350`](https://github.com/rsyncOSX/RawCull/commit/562f43507ce57f9fa89abcb019c54e71f85c15c6), **3.5.4 build 484**. The tag `v3.5.4-484` is on its merge to `main`, [b1e405da](https://github.com/rsyncOSX/RawCull/commit/b1e405da077bb71c05cacf60c4017492a9591170), with the same source. It adds optional outline sharpness. Build 483 was [`ea6a14db`](https://github.com/rsyncOSX/RawCull/commit/ea6a14dbc8503a2a4872335c68d6d29846cde760). The tag `v3.5.4-483` is on its merge to `main`, [0f1f206e](https://github.com/rsyncOSX/RawCull/commit/0f1f206e3ff728fc7c5d0308fcf234b2623e967f), with the same source. Build 482 ([`02d117d4`](https://github.com/rsyncOSX/RawCull/commit/02d117d44d9714f5e1459c3e272daf5f31052637)) added People Ranking for groups. Build 481 ([`aae5c498`](https://github.com/rsyncOSX/RawCull/commit/aae5c4984f588307ccf343646d443260034a54fc)) added eye state, review fixes and a `SimilarityScoringModel` refactor that changes nothing visible; the rest of this page was reviewed at 3.5.3 build 480 ([`40a6dbf0`](https://github.com/rsyncOSX/RawCull/commit/40a6dbf0221913a52bdd5af257f68cc77a2a9a4c)). Build 483 adds four changes: burst labels that say *sharpest* instead of *best*, sharpness at 1,024 px ([c7944f78](https://github.com/rsyncOSX/RawCull/commit/c7944f78082c06371aaac473b077f29dca82d680)), one-click actions that no longer reject ([f035eb92](https://github.com/rsyncOSX/RawCull/commit/f035eb92d2000e66927657d273bd94d941eda7a0)) and saved review marks ([5fe2e055](https://github.com/rsyncOSX/RawCull/commit/5fe2e055175885cb57bd5b0ca54bdf229540ce48)). Changes per release are in the [documentation index]({{< relref "_index.md" >}}#what-is-new-in-354) |
| Distribution | App Store only. App Store availability was outside this source review |
| Platform | Apple silicon, macOS 27 |
| Competitor evidence | Vendor pages checked **12 December 2026** for Aftershoot, Capture One, Narrative and FilterPixel. Adobe's and Capture One's support pages refused automated reading; those rows rest on the **5 November 2026** check plus the vendors' release pages |

Competitor facts describe advertised capabilities, not independently measured
accuracy, latency, market share or customer satisfaction. Recommendations are
product judgments based on those capabilities and RawCull's implementation. No
hands-on comparative benchmark was performed. Availability can vary by plan,
platform and release. Check prices and minimum OS versions before purchase.

## What RawCull provides

| Area | Capability | Boundary that matters |
| --- | --- | --- |
| RAW browsing | Dedicated ARW, NEF and DNG paths, embedded previews, cached thumbnails, viewport-sized and full-resolution developed-RAW display | Generic formats use macOS decoding; extension recognition is not a tested camera-support guarantee |
| Broader format admission | Canon CR2/CR3/CRW, Fujifilm RAF, Olympus ORF, Panasonic RW2, Pentax PEF and other registered RAW extensions | Camera, compression and OS support still need qualification; generic admission adds no vendor AF parsing |
| Focus inspection | Sony and Nikon AF points rotated into the upright frame, focus masks, full-frame, salient-subject and AF-region sharpness. Ranking uses the gain-invariant focus ratio, compared within each burst, or since build 484 optionally the detail inside the subject's outline (SAM 3) | A recorded AF location is not proof that the intended subject is sharp; scores depend on the analyzed render and do not compare across bursts |
| Burst review | Similarity grouping, ranked candidates with confidence and cautions, comparison, review/defer state, a bar that names the measured, ranked and AI best frames when they differ. **Previous/Next Burst** visit only open bursts, **Mark Reviewed** moves on, and the **Burst Map** shows every burst's state and AI assessment | Grouping and ranking assist the photographer; they do not establish a universally best photograph. Reviewed and deferred marks are saved with the ratings since build 483. High confidence is shown as **Clearly sharpest**, because it does not mean best photograph |
| Close Up | Manual crop comparison across frames with pinned references, saved regions, linked pan/zoom, JPG or developed-RAW source and **Use AF point**. In a burst, each card shows the burst evidence (sharpness, burst rank, ranking score, AF point, score source) and the recommended frame explains itself; values that do not compare are withheld with a reason | Linked pan/zoom copies inspection state; it does not track the same subject across frames. Sharpness is measured around the AF point or on the main subject, never on the card's manual region |
| Faces and animals | Automatic strip with human face crops and a local preview detail value, plus animal head and eye crops from Vision landmarks. Since build 481 each face shows **Eyes open / closed / unclear**, from eye-contour aperture and, when installed, a one-word Qwen check of the eye line. **People Ranking** reorders a burst by face evidence and moves frames where any face has closed eyes last. Since build 482 it also ranks groups: faces are matched frame to frame by overlap and each frame scores by its least detailed face | Eye state is conservative: with Qwen, on 75 labelled faces, it found 10 of 19 closed faces and called no open face closed (contours alone: 9 found, 1 open face called closed). It affects People Ranking only, not the burst ranking, the burst AI assessment, Review, MCP or XMP. Group matching uses an experimental overlap tolerance, not yet measured on labelled group bursts, and a face seen in only some frames (a passer-by, a missed profile) stops the ranking. Apple documents cat and dog support; birds and other wildlife are unvalidated |
| Similarity and search | Optional DataComp CLIP similarity and natural-language search; Vision similarity fallback | Text search requires CLIP; the Vision fallback is not semantic search |
| Review (single AI entry point) | **Focus check** (SAM 3 masks, subject focus measurement, CLIP; no Qwen), **Describe** (one Qwen assessment) and **Full** (all stages, per-object crops, written report) for 1–8 selected or tagged images. Focus point, focus mask and magnifier on the Review photo. Results offer Tag and Rate for eligible catalog files, plus Mark Reviewed for an unambiguous burst | Bounded shortlist review, not whole-catalog culling. Qwen output is advisory. Describe and Full need 16 GB of unified memory, 32 GB recommended |
| Burst AI assessment | Local Qwen assessment of the recommended and alternate frame of every burst (**Assess All Bursts**) or only of the close calls (**Assess Closest Calls**), with progress and cancel. A cancelled or interrupted run offers **Continue (N left)** and keeps its results. AI top, Sharpest and Ranked first marks appear in both filmstrips; **Previous/Next Assessment** skip closed bursts | Up to two distinct ranked frames per eligible burst. Results last for the app session. Disagreement is shown, never merged or rated automatically |
| MCP server | Bundled local helper: catalog queries while RawCull is closed, approved catalog setup, burst analysis, ranked recommendations and optional Qwen photo assessments from a desktop AI client | Authorization can be one-time or remembered. The AI client may send returned results to its own model provider. Review presets are not exposed |
| Decisions and handoff | Batch tag/reject/rating, saved decisions, JPEG export and rsync copying of tagged or minimum-rated RAW files with live progress | Embedded-JPEG export is ARW/NEF/DNG-specific |
| XMP exchange | **Export Ratings to XMP…** (⇧⌘E) and **Import Ratings from XMP…** (⇧⌘I) with a per-file preview, conflict choice and result list; an import check when a catalog opens; sidecars copied with the RAW files and changed ratings written before copying. Built on [XMPSidecarKit]({{< relref "/docs/packages/xmpsidecarkit.md" >}}) 1.0.0 | Star ratings and reject only: no pick flags, colour labels, keywords or AI findings. Round trip qualified with DxO PhotoLab 9; Lightroom Classic checked through a real Adobe Bridge sidecar (same Adobe XMP Core 7.0). Capture One still uses a reconstructed fixture |
| Exposure inspection | Temporary EV/tone inspection, histogram and clipping overlays in zoom | Display-referred; not a sensor-domain RAW histogram, persistent edit or export adjustment |
| Model management | Optional download, validation, licence presentation and resource controls for CLIP, SAM 3 and Qwen3-VL-2B | Local analysis still costs setup time, storage and memory |

The macOS 27 and Apple silicon baseline is an adoption constraint compared with
most competitors. Communicate it clearly rather than treating every Mac owner as
an eligible user.

Detailed behavior: [RAW Formats and Exposure Inspection]({{< relref "/docs/raw-inspection.md" >}}),
[Close Up]({{< relref "/docs/closeups.md" >}}),
[Burst Groups]({{< relref "/docs/burstgroup.md" >}}),
[RawCull MCP]({{< relref "/docs/mcp.md" >}}) and
[AI Models in RawCull]({{< relref "/docs/ai/aiinrawcull.md" >}}). Source
boundaries:
[model choices](https://github.com/rsyncOSX/RawCull/blob/40a6dbf0221913a52bdd5af257f68cc77a2a9a4c/RawCull/Intelligence/Contracts/RawCullAIModels.swift),
[decision persistence](https://github.com/rsyncOSX/RawCull/blob/40a6dbf0221913a52bdd5af257f68cc77a2a9a4c/RawCull/Model/JSON/WriteSavedFilesJSON.swift),
[Review](https://github.com/rsyncOSX/RawCull/blob/40a6dbf0221913a52bdd5af257f68cc77a2a9a4c/RawCull/Intelligence/CombinedReview/CombinedReviewFeature.swift),
[eye state](https://github.com/rsyncOSX/RawCull/blob/2c0c483bf71b993bab795ca8f0f1bd955261b425/RawCull/Intelligence/EyeState)
and [build settings](https://github.com/rsyncOSX/RawCull/blob/40a6dbf0221913a52bdd5af257f68cc77a2a9a4c/RawCull.xcodeproj/project.pbxproj).

## Where RawCull stands

A condensed view of the capabilities that decide adoption. "Common" means
several of the products in the [competitive landscape](#competitive-landscape)
document it.

| Capability | RawCull | Competitors | Assessment |
| --- | --- | --- | --- |
| Closed-eye / eye-sharpness assessment | Partial (eye state per face on the face strip and in People Ranking since build 481; conservative, about half of closed faces found; no eye sharpness) | Lightroom Classic, Capture One (per face since October 2026), Narrative, Aftershoot, FilterPixel | **Gap narrowed**: shown where competitors show it, but recall and reach still trail |
| Whole-shoot first pass / target count | Partial (burst AI assessment of two frames, for every burst or only the close calls, now resumable) | Aftershoot (Cull to Target, September 2026), FilterPixel, Imagen, Lightroom Classic | **Gap** |
| Decisions reach the editor (XMP or catalog) | Yes (ratings and reject via XMP sidecars, both directions, with conflict detection) | Common | Parity for DxO PhotoLab and Lightroom Classic; Capture One still to qualify; no pick flags or colour labels |
| Ingest, renaming, metadata templates | No (rsync copy only) | Photo Mechanic | Gap, lower priority |
| Windows / Linux | No | Most | Structural; XMP sidecars let mixed-OS users carry ratings to an editor elsewhere |
| Burst grouping and best-frame ranking | Yes, with confidence, cautions and a burst map | Common | Parity |
| Subject-mask focus measurement | Yes (Focus check) | Subject sharpness in Lightroom Classic; key-element focus in Narrative | Parity on intent, stronger on inspectability |
| Local, offline analysis | Yes | Aftershoot, Narrative (culling on local GPU), Excire, digiKam; not FilterPixel ("works offline? No") or Imagen | Shared strength |
| Natural-language search | Yes (CLIP) | Excire, digiKam | Shared strength |
| Camera AF point shown with sharpness evidence | Yes (Sony, Nikon) | Rare among cullers; FastRawViewer for inspection | Differentiator |
| Explained, inspectable AI findings | Yes (Review drill-down with regions and provenance; explained burst recommendation) | Explanations in FilterPixel, reasons in Lightroom | Differentiator in depth, not in kind |
| AI-agent access (MCP) | Yes | None documented | Unique, niche audience |

In short: RawCull leads on **inspectable evidence** (AF points, masks, regions,
explained recommendations) and on **local AI-agent access**. It matches the
field on burst ranking, local analysis, semantic search and editor handoff. It
trails on **whole-shoot automation**, which every major competitor now offers,
and its new **eye-state check** still misses about half of closed eyes and is
used only by People Ranking.

## Competitive landscape

The comparison covers the most popular direct AI cullers, fast manual review
tools and editors that can absorb the culling step. Linux alternatives show how
much local functionality is available without a commercial cloud workflow. Do
not assume that desktop capability exists in a vendor's mobile app.

| Application | Desktop platforms | Main reason to choose it | Implication for RawCull |
| --- | --- | --- | --- |
| Aftershoot | macOS, Windows | Automated/assisted/manual culling, duplicate groups, blur and closed-eye checks, Cull to Target, editing, retouching and galleries | Moving to a whole-workflow platform; RawCull should not follow into editing, but must match the automated first pass [A] |
| Narrative | macOS, Windows | Per-face close-ups with eye and focus assessments, key-element focus when no face is present, local GPU culling | Leads on eye assessment and on fewer zoom actions; contests wildlife too [N] |
| Lightroom Classic | macOS, Windows | Assisted Culling inside the catalog, with subject/eye criteria and face scores | RawCull must save time or give more evidence than an AI first pass the customer already owns [L] |
| Capture One | macOS, Windows | Cull view plus Assisted Review: closed eyes and sharpness per face in the Viewer, also while tethering | Studio and portrait displacement is a hard target; complement it on difficult technical comparisons [C] |
| Imagen | macOS, Windows | Best-of-group or requested-count culling connected to editing | Local analysis is an alternative to its upload-based workflow; its editing integration remains a strength [I] |
| FilterPixel DeepCull | macOS, Windows | Genre criteria, explanations, best-of-burst, blink detection, exact keeper count | Cloud scoring, no offline mode; RawCull's local, inspectable evidence is the contrast [F] |
| Photo Mechanic | macOS, Windows | Fast manual review, multi-card ingest, renaming and metadata workflows | Responsiveness and dependable ingest can matter more than another AI score [P] |
| FastRawViewer | macOS, Windows | RAW rendering, RAW histogram/statistics, exposure and focus inspection | Technical RAW evaluation is established; keep RawCull's render semantics explicit [R] |
| Excire Foto 2027 | macOS, Windows | Local search, people/content organization, grouping and quality-assisted selection | Local semantic search and privacy are shared strengths, not exclusive advantages [E] |
| digiKam | macOS, Windows, Linux | Open-source DAM, optional local AI, face recognition, duplicates and quality labels | Free local AI is a credible alternative; a focused, efficient review must earn adoption [D] |
| darktable | macOS, Windows, Linux | Open-source RAW editor with side-by-side culling and synchronized inspection | Manual culling plus editing is available without buying a specialist culler [T] |

### Direct AI culling competitors

**Aftershoot** offers automatic, assisted and manual modes with blur and
closed-eye checks, duplicate grouping and key faces. Version 2.23.3
(21 September 2026) added **Cull to Target**, People Filters and improved
Highlights; the October release (2.25.0) was retouching only. Aftershoot is
growing into editing, retouching, tethering and client galleries. RawCull's
opportunity is a more inspectable technical comparison for difficult bursts;
its gaps against Aftershoot are the automated first pass and a closed-eye check
that is not yet as complete.
[Aftershoot changelog](https://aftershoot.com/changelog/),
[culling guide](https://support.aftershoot.com/en/articles/5223473-get-started-with-aftershoot-culling),
[offline/platform FAQ](https://aftershoot.com/culling-faq/),
[workflow platform (May 2026)](https://www.slrlounge.com/aftershoot-complete-photographer-workflow-platform-from-culling-to-client-galleries/) [A].

**Narrative** reduces close inspection effort with a Close-Ups panel that shows
every face with eye and focus assessments. Its 2026 updates added Smarter
Ranking and Key Element Detection, which check focus on the main subject when
there is no face, so non-portrait subjects are contested too. Culling runs on
the local GPU; macOS and Windows are supported. RawCull's automatic face and
animal tiles follow the same design lesson: fewer manual zoom and pan actions.
[Narrative Select](https://narrative.so/select),
[2026 review and features](https://narrative.so/blog/narrative-review),
[platform support](https://help.narrative.so/en/articles/7337410-can-i-use-narrative-on-windows) [N].

**Imagen** selects the best photographs in a group or a requested number, lets
the user review the choices and continues into editing. Its FAQ describes
uploading low-resolution files for culling and editing. RawCull can appeal to
users with unreliable connectivity or who keep analysis on their own machine.
That does not establish better selection quality.
[Culling workflow](https://support.imagen-ai.com/hc/en-us/articles/17225669268253-Get-started-with-AI-culling),
[upload behavior](https://imagen-ai.com/faq/),
[desktop requirements](https://support.imagen-ai.com/hc/en-us/articles/4445860985361-Minimum-hardware-and-software-requirements-and-supported-file-formats) [I].

**FilterPixel DeepCull** advertises genre-dependent criteria, explanations,
best-of-burst detection, blink detection and an exact keeper count ("2,345
photos → 150 selects"), with Lightroom Classic export of star ratings. Its page
says **cloud AI scoring** while original RAWs stay local, and its FAQ answers
"Does DeepCull work offline?" with no. RawCull's advantage is local, inspectable
region evidence.
[DeepCull specifications](https://filterpixel.com/deepcull) [F].

### Editors that reduce the need for a separate culler

**Lightroom Classic** documents subject sharpness, eye sharpness and eye-open
criteria, per-face scores, reviewable selection reasons and batch actions.
Its customers already have an AI first pass in their catalog. RawCull needs a
demonstrable benefit on difficult shortlists and a reliable return path for
decisions, which XMP now gives. Adobe's pages could not be read on 12 December;
this paragraph rests on the 5 November check.
[Adobe Assisted Culling](https://helpx.adobe.com/lightroom-classic/desktop/organize-photos-in-lightroom-classic/assisted-culling.html) [L].

**Capture One** offers grouped review and Assisted Review for closed eyes,
missed focus and exposure problems. September 2026 brought it to tethered
shooting; the **October 2026** release shows "sharpness and closed eyes for each
face, marked right in the Viewer". The release index still labels Assisted
Review as Beta. This makes studio and portrait displacement a hard target;
RawCull can instead complement the editor for difficult technical comparisons,
which first needs a real Capture One XMP round trip.
[Cull workflow](https://learn.captureone.com/page/17/),
[October 2026 release](https://www.captureone.com/en/explore-features/whats-new/16-9),
[release overview](https://www.captureone.com/en/explore-features/whats-new) [C].

### Manual review, RAW inspection and local library tools

**Photo Mechanic** is the benchmark for working while ingest continues,
multi-card copying, metadata templates, renaming and fast preview review.
Measure RawCull's basic browsing and handoff against it before adding analysis
to every image. **FastRawViewer** emphasizes RAW-based exposure statistics,
focus inspection and converter handoff. RawCull must keep its temporary
rendered exposure view distinct from those RAW-data measurements.
[Photo Mechanic tour](https://home.camerabits.com/tour-photo-mechanic/),
[platform requirements](https://docs.camerabits.com/support/solutions/articles/48001080502-system-recommendations-compatibility) [P];
[FastRawViewer features and platforms](https://www.fastrawviewer.com/) [R].

**Excire Foto 2027** combines local semantic search, people and content
organization, scene grouping and image-quality selection. That overlaps
directly with RawCull's CLIP search and local AI pitch. RawCull's better
opportunity is focused selection with camera and region evidence, not a general
photo library.
[Excire Foto](https://excire.com/en/excire-foto/),
[platforms and current products](https://excire.com/en/) [E].

**digiKam** documents optional on-device models, face recognition, similarity
search and quality-based pick labels. Face recognition identifies people; it is
not blink or eye-sharpness assessment. **darktable** offers side-by-side culling
with zoom and pan, integrated with RAW editing. Both are real choices on Linux,
Mac and Windows, but neither documents the automatic best-of-burst workflow of
the specialist products.
[digiKam features](https://www.digikam.org/about/features/),
[platform documentation](https://www.digikam.org/documentation/faq/) [D];
[darktable culling](https://docs.darktable.org/usermanual/development/en/lighttable/lighttable-modes/culling/),
[downloads/platforms](https://www.darktable.org/install/) [T].

### Bird and wildlife cullers

A group of small, local, bird-focused cullers has appeared in RawCull's most
natural audience. **BurstPick** groups a shoot into bursts and ranks each on
subject focus and bird-eye visibility, with XMP export and no deletion, and
admits that small eyes, flight poses and busy backgrounds still challenge
detection. **Project Kestrel** is free and open source, sorts bird photos by
quality with a keep-per-scene limit and moves rejects to a folder instead of
deleting them. **BirdCull** and the open-source **BirdSorter** advertise
subject-aware sharpness, burst ranking and XMP ratings. These are vendor
descriptions, not tested results, but they show that **bird-eye detection and
subject-aware burst ranking** are becoming the entry ticket for wildlife work.
[BurstPick](https://burstpick.com/),
[Project Kestrel](https://projectkestrel.org/culling/),
[BirdCull](https://birdcull.site/),
[BirdSorter](https://github.com/GreenMashedPotato/BirdSorter) [B].

## What reviewers say matters most

Public reviews were read on 12 December 2026 to learn which functions
photographers and reviewers weigh most when choosing a culler. Most culling
"reviews" are published by vendors or carry affiliate links; the table marks
this. Measured numbers come from one reviewer's shoot each and are not
comparable with each other.

| Source | Publisher's interest | Shoot and method |
| --- | --- | --- |
| [The M Frames, 11 Sep 2026](https://themframes.com/features/the-best-photo-culling-software/) [V1] | Affiliate links, no own product | 589 RAW portraits, agreement with the reviewer's own keepers |
| [Excire, 25 Nov 2025](https://excire.com/en/lightroom-classic-ai-culling-vs-excire-search-plugin/) [V2] | Sells Excire (competitor) | 879 portraits and 1,986 bird images, Lightroom Classic vs Excire, scored 1–5 |
| [PhotoWorkout, updated 10 Dec 2026](https://www.photoworkout.com/best-ai-culling-software/) [V3] | Affiliate links, no own product | Seven tools, quality, workflow fit, privacy and real cost |
| [The Photo Testers, updated 9 Dec 2026](https://www.thephototesters.com/best-photo-culling-software) [V4] | Affiliate links, no own product | Feature and price survey; declines to publish speed rankings |
| [Adventure Wedding Academy](https://adventureweddingacademy.com/culling-software-for-photographers/) [V5] | Affiliate codes, no own product | Wedding photographer's hands-on tests of FilterPixel, Aftershoot, Narrative, Photo Mechanic |

The criteria that recur across these reviews, most frequent first, and where
RawCull stands on each:

| What reviewers weigh | What the reviews report | RawCull today | Verdict |
| --- | --- | --- | --- |
| **Agreement with the photographer's own picks** | Imagen 90 %, Narrative 79 %, Lightroom 65 % on one portrait shoot [V1]. Excire scored Lightroom 2.5/5 and itself 4/5 for accuracy [V2]. Creative and posed closed-eye frames are the common misses [V1][V5] | Makes no automatic picks; recommends a frame per burst with confidence, cautions and a Why. First measurement: the pick matched an exported frame in 36 % of 133 bursts, 38 % by chance, on an archive whose rejects were mostly gone | **No better than chance among good frames.** Do not claim pick quality; test finding soft frames instead → rank 1 ([measurement](#measured-burst-pick-agreement)) |
| **Time from import to finished cull** | Manual 15 min vs 3–5 min with AI for 589 images [V1]; Lightroom about 13–15 min per 1,000 images to analyse, Excire about 4 min per 1,000 after setup [V2]; fast preview rendering is the first wish in wedding work [V5] | Embedded previews and cached thumbnails make browsing fast; analysis is opt-in. No published per-1,000-image timing | **Likely strong on browsing, unproven end to end** → rank 6 |
| **Closed eyes and expressions** | Expected for portraits and weddings [V4][V5]; Lightroom's eye-open detection called inconsistent [V2] | Eye state per face (build 481) on the face strip, with closed-eye frames moved last in People Ranking, groups included since build 482. No false closed on the labelled set, but about half of closed faces missed; no expression check | **Partial** → rank 3 |
| **Control: count, overrides, nothing decided for me** | Lightroom criticised for no control over the number of selects (265 of 589 kept) [V1] and scored 2/5 on control [V2]; reviewers lose confidence when AI rejects creative shots [V5] | Strong: nothing is rated automatically, disagreement is shown, every value is inspectable. No target count | **Strength**, with target count missing → rank 1 |
| **Burst and duplicate grouping** | Lightroom criticised for lacking burst grouping [V3]; equally sharp frames scored identically, "effectively a coin toss" [V3] | Similarity bursts, ranked frames, confidence that flags close calls, Assess Closest Calls, burst map | **Strength**: RawCull says when a burst is a close call instead of hiding it |
| **Local vs cloud, privacy, offline** | A central criterion in [V3] and [V4]; FilterPixel needs a good connection [V4] | All analysis local, models optional | **Strength** |
| **Genre fit, especially wildlife** | Lightroom found no bird eyes and rejected sharp bird frames [V2]; bird cullers sell on bird-eye detection [B] | AF point, subject mask and burst ranking; no bird-eye detection, but **Use AF point** shows the eye when the camera locked on it | **Partial** → rank 2; rank 4 deferred until the AF-miss rate is measured |
| **Pricing model and hardware** | "Volume decides" [V3]; per-photo and per-shoot pricing criticised; Aftershoot wants 8 GB, 16 GB more comfortable [V4] | No per-image cloud charge, since analysis is local (App Store price outside this review). Needs Apple silicon and macOS 27; 16 GB for Describe and Full | **Mixed**: cost scales well, hardware gate is narrow |
| **Safe handoff, never delete** | XMP export without deleting [B]; rejects moved, not deleted [B]; editor export in every roundup | Originals never modified; XMP ratings and reject both ways | **Strength** (Capture One still to qualify) |
| **Ingest, rename, backup** | Missed in Narrative by wedding shooters [V5]; Photo Mechanic's strength | rsync copy only | **Gap, lower priority** |

What this means: reviewers reward a culler that **agrees with them, saves
measurable time and leaves them in control**. RawCull already scores on control,
privacy, burst handling and safe handoff, which the reviews treat as
differentiators. Of the two numbers every review leads with, agreement is now
measured and does not support a claim, and time per shoot is still missing. Its
new eye-state check, which portrait reviewers test first, needs higher recall and qualification before it can be compared.

## Measured burst-pick agreement

RawCull-test's `make burst-agreement` ([guide](https://github.com/rsyncOSX/RawCull-test/blob/main/Docs/BurstMeasurements.md)) runs RawCull's own scoring, grouping and ranking
with the default settings and compares the picks with frames the photographer had
already chosen in DxO PhotoLab: exported from DxO, or tagged with the keyword *web*.
Only bursts where some frames were chosen and others were not can be compared. One
photographer's archive, 163 folders and 2,123 photos, 15 December 2026,
scored at the 512 px default of that time:

| Choice | Bursts | RawCull's pick was a chosen frame | 95 % range | By chance |
| --- | ---: | ---: | ---: | ---: |
| Exported from DxO | 133 | 36 % | 28–45 % | 38 % |
| Exported, high confidence only | 11 | 36 % | 15–65 % | 31 % |
| Tagged *web* | 29 | 38 % | 23–56 % | 28 % |

At 1,024 px the exported agreement was 33 %, and at 2,048 px 38 %: more resolution
makes the pick stable, not closer to the photographer's taste.

- **What it shows.** Among good frames, sharpness does not predict the favourite. In
  the high-confidence misses that were looked at, the choice followed pose and whether
  the head was visible.
- **What it does not show.** Most rejects seem to have been deleted before the test, so
  it says nothing about how well RawCull finds *soft* frames. `make soft-frames` in
  RawCull-test measures that on a full card with the rejects still there; the
  [guide](https://github.com/rsyncOSX/RawCull-test/blob/main/Docs/BurstMeasurements.md#find-soft-frames) explains how to prepare one.
- **Confidence was too generous.** At 512 px, only 49 % of the high-confidence picks
  were still the pick at 2,048 px. At 1,024 px, now the default, 97 % were. Even then
  18 of 29 led the next frame by less than 5 %. See
  [Detailed Sharpness Scoring]({{< relref "/docs/detailsharpnessscoring.md" >}}#preset-and-quality).

## Measured soft-frame ranking

On 15 and 16 December 2026 the second question was measured too: does the score put *soft*
frames below sharp ones? With the focus ratio it often does not. On 408 unseen photos with
small birds and detailed backgrounds the order was right 45 % of the time, no better than
chance; on one puffin card it was 82 %. Measured inside the subject's outline at full size it
was 98 % on both. The numbers, and why they are still thin, are in
[Detailed Sharpness Scoring]({{< relref "/docs/detailsharpnessscoring.md" >}}#11-optional-outline-score).

For the guided burst cull this means:

- soft frames can be **pointed out** for a glance, which build 484 does with **Possibly soft**;
- they should **not be set aside automatically** yet. A cutoff that loses no good frame found
  most soft frames on one card and few on the other;
- the standard score should not be used for it on small subjects;
- time matters: 2–3 seconds per photo is about 45 minutes for 1,000 photos on an M4.

## Ranked next features

These are recommendations, not release commitments. The order weighs four
things: how many photographers the gap turns away (measured by how many popular
competitors already ship it), what the [public reviews](#what-reviewers-say-matters-most)
weigh most, what RawCull's own [measurement](#measured-burst-pick-agreement)
supports, how much RawCull already has to build on, and qualification risk. Effort is relative and includes qualification, not only
implementation.

### Gate before new features: make decisions dependable

Not a feature, but every feature below depends on it. 3.5.2 and 3.5.3 are
tagged, so the old "release 3.5.2" item is closed; what remains of it is
qualification debt:

- **A real Capture One XMP round trip** replacing the reconstructed fixture.
  Capture One is where Assisted Review users are; without it, eye state cannot
  win them.
- ✅ **RC-02**: fixed in build 483 ([5fe2e055](https://github.com/rsyncOSX/RawCull/commit/5fe2e055175885cb57bd5b0ca54bdf229540ce48)). Reviewed and deferred marks are saved with
  the ratings and survive long catalog paths, **Delete Cache** and reindexing.
- **CI and the lint baseline** (no workflow and no `lint` target exist at build
  481), the Vision regression test, and a photographic check of the three
  Review presets on 20 real photos.

Details: [Open Tasks]({{< relref "/docs/open-tasks.md" >}}) and
[open source findings]({{< relref "/docs/update.md" >}}#open-source-findings).

### The ranking

| Rank | Feature | Why this rank | Who already ships it | Effort | Done when |
| --- | --- | --- | --- | --- | --- |
| **1** | **Guided burst cull**: prepare a shoot in one step, set soft frames aside for a glance, walk the remaining bursts one at a time with AF crops side by side, then XMP and copy. A whole-shoot Keep / Review / Likely Reject summary follows; **Cull to Target** only if the soft-frame test supports it | Whole-shoot help is the headline of Aftershoot, FilterPixel and Imagen, and almost every part exists: ranking, burst map, Close Up, AF evidence, XMP. The [measurement](#measured-burst-pick-agreement) says RawCull must not choose the favourite, so the photographer picks and RawCull removes the work around it. Wildlife and action bursts come first, where the AF point beside measured sharpness is rare among cullers | [Aftershoot Cull to Target](https://aftershoot.com/changelog/) [A], [FilterPixel exact keeper count](https://filterpixel.com/deepcull) [F], [Imagen requested count](https://support.imagen-ai.com/hc/en-us/articles/17225669268253-Get-started-with-AI-culling) [I], [Lightroom Assisted Culling](https://helpx.adobe.com/lightroom-classic/desktop/organize-photos-in-lightroom-classic/assisted-culling.html) [L] | Medium–large | **First:** on a full card with the rejects still there, soft frames are found with few good frames among them. **Then:** a real shoot takes less total time with the guided cull than without it; nothing is rejected without the photographer |
| **2** | **Finish the explained burst decision**: subject region proposals in Close Up, a Close Up shortlist sent to Review with frozen inputs, and the bird-burst trial | This is where RawCull already leads (AF point, masks, explained recommendation). Steps 1–2 are done; steps 3–4 turn evidence into a faster decision on the hardest bursts. Narrative's key-element focus and FilterPixel's wildlife criteria mean the lead must be shown, not assumed | [Narrative key-element focus](https://narrative.so/blog/narrative-review) [N], [FilterPixel genre criteria](https://filterpixel.com/deepcull) [F]; none shows the camera AF point beside the measurement | Medium | A bird burst with a sharp background and a soft bird is decided faster in a photographer trial, with the measured region visible; see [scope](#scope-for-rank-2-unified-burst-evidence) |
| **3** | **Finish eye state**: raise closed-eye recall, qualify it, and use it beyond People Ranking (burst-ranking cautions, a closed-eye filter, the burst AI assessment and Review) | Moved from rank 1: it matters most for portraits and little for wildlife bursts. The first version shipped in build 481 ([below](#shipped-eye-state)). Every major competitor reports closed eyes, and a check that finds only about half of them still lets blinks through to the editor. The labelled set, the calibration script and an opt-in Qwen accuracy check now exist in RawCull-test, so improving it is measurable. Build 482 brought groups into People Ranking, and `EvaluatePeopleRanking.py --group` in RawCull-test now measures its automatic face matching against labelled tracks | [Capture One per face](https://www.captureone.com/en/explore-features/whats-new/16-9) [C], [Lightroom eye-open criterion](https://helpx.adobe.com/lightroom-classic/desktop/organize-photos-in-lightroom-classic/assisted-culling.html) [L], [Narrative Close-Ups](https://narrative.so/blog/narrative-review) [N], [Aftershoot closed-eye check](https://support.aftershoot.com/en/articles/5223473-get-started-with-aftershoot-culling) [A], [FilterPixel blink](https://filterpixel.com/deepcull) [F] | Small–medium | Closed-eye recall and false-closed rate reported per condition (glasses, profiles, small faces, low light, groups) on a larger labelled set; a closed face cautions the burst recommendation; `unknown` still shown rather than guessed |
| 4 | **Bird and wildlife eye detection**: *deferred*; first measure how often the AF point misses the eye (birds, deer) | Apple's animal body pose covers cats and dogs only, so RawCull finds no bird eyes today. In practice **Close Up › Use AF point** already covers most of the need: bodies with bird-eye AF put the AF point on the eye, RawCull crops and measures sharpness there, and the photographer sees the eye. A bird-eye detector adds value only where the AF point is not on the eye (locked on wing, body or branch, where a sharp AF region can hide a soft eye), where no AF point is available, or for unattended ranking, which RawCull does not aim for. Bird cullers sell on it and a review found Lightroom detected no bird eyes, but that is a competitive argument, not a measured gap in RawCull's workflow. Lowered to deferred from active rank 4 in this review | [BurstPick bird-eye model](https://burstpick.com/) [B], [Excire bird test of Lightroom](https://excire.com/en/lightroom-classic-ai-culling-vs-excire-search-plugin/) [V2], [Narrative animal faces](https://narrative.so/blog/narrative-review) [N], [FilterPixel wildlife criteria](https://filterpixel.com/deepcull) [F] | Small to measure; medium to build (a Create ML head and eye detector run on the AF or subject crop) | Decided by a count on real bird bursts: the share of keepable frames whose AF point is not on the eye. If rare, close this item. If common, first add a cheaper "AF point not on the head" caution, and build eye detection only if that is not enough |
| 5 | **XMP follow-ups**: pick flags and colour labels where editors agree, import of the `rdf:parseType="Resource"` rating form, state-file pruning for moved folders | Narrows the remaining handoff differences at low risk; colour labels are how many Lightroom and Photo Mechanic users mark selects | [Photo Mechanic metadata workflows](https://home.camerabits.com/tour-photo-mechanic/) [P], [FilterPixel Lightroom export](https://filterpixel.com/deepcull) [F] | Small–medium | Each addition has real editor fixtures and a round trip |
| 6 | **Camera qualification table and performance baseline** | Time per shoot is the second number every review leads with; Photo Mechanic and FastRawViewer win on trust and speed, not AI | [Photo Mechanic](https://home.camerabits.com/tour-photo-mechanic/) [P], [FastRawViewer](https://www.fastrawviewer.com/) [R], [review timings](https://excire.com/en/lightroom-classic-ai-culling-vs-excire-search-plugin/) [V2] | Ongoing, start small | Published per-camera matrix; cold/warm latency and peak memory for 500, 2,000 and 10,000 images; minutes per 1,000 images reported the way reviewers report them |
| 7 | **Review presets over MCP**; shared MCP IPC module | Extends the one capability no competitor documents, once the in-app presets are qualified. Niche audience, so last | None documented | Small–medium | MCP clients can request Focus check; one shared module replaces duplicated helper sources |

**Recommended scope for the next version:** the remaining gate items and rank 1, starting
with more soft frames marked by photographers. The first
[soft-frame test](#measured-soft-frame-ranking) supports pointing them out, not setting them aside. Watch two or three photographers cull a real card
before building the full flow.
The rest of rank 2 fits alongside, since the guided cull shows the same evidence. Rank 4
is deferred: its only next step is counting, in the bird bursts of the rank 2 trial, how
often the AF point misses the eye. Ranks 3 and 5–7 wait unless users ask for them.

### Scope for rank 2: unified burst evidence

1. ✅ Project existing AF and detail measurements onto the selected Close Up frames
   with region, render and algorithm revision, and show missing, loading, failed
   and stale states. Done in 3.5.2: `BurstFrameEvidence` and the
   PhotoEvidenceKit 1.1.6 evidence slot. `failed` is defined but unused until the
   coordinator reports per-burst failures.
2. ✅ Define when two values are comparable (metric version, preprocessing, source
   class, region). Withhold incomparable values from ranking and say why. Done:
   `BurstEvidenceComparability` withholds across bursts, for a reference outside
   the burst and across scoring signatures; `BurstRecommendationExplanation`
   writes the Why. The file-changed-after-scoring rule needs a per-file scoring
   revision before it can fire. See [Close Up]({{< relref "/docs/closeups.md#read-the-burst-evidence-on-each-card" >}}).
3. Offer a subject-derived region from existing segmentation that the
   photographer can confirm or correct. A correction invalidates dependent
   evidence.
4. Only then send a Close Up shortlist to Review with frozen inputs, and mark the
   report stale when those inputs change.

### Shipped: eye state

| In 3.5.4 builds 481 and 482 | Still open |
| --- | --- |
| **Eyes open / closed / unclear** badge under every human face crop in Close Up, with the per-eye measurement in its help | Eye sharpness (in focus versus open) |
| Eye-contour aperture from Vision landmarks, thresholds calibrated on 150 labelled eyes; small eyes and turned heads are unclear, not guessed | Closed-eye recall: 10 of 19 closed faces found with Qwen on the labelled set, 9 with contours alone |
| A one-word Qwen check of the eye-line crop when Qwen is installed (**Settings › AI › Check eyes with Qwen**, on by default); paused while another AI task holds the lease | Use in the burst ranking, the burst AI assessment, Review, MCP and XMP |
| People Ranking moves frames where any face has closed eyes last; since build 482 it also ranks groups (faces matched frame to frame by overlap, each frame scored by its least detailed face) | Group matching measured on labelled group bursts (the evaluation script is ready, the labelled set is not); faces seen in only some frames stop the ranking instead of being set aside |
| Results cached on disk per file, thresholds, landmarks revision and model | Animal and bird eyes (rank 4, deferred) |

A wink or half blink counts as closed. No rating or reject is set from eye state.
Details: [Close Up]({{< relref "/docs/closeups.md#eye-state-on-human-faces" >}}) and
[People Ranking]({{< relref "/docs/burstgroup.md#people-ranking-in-the-comparison-workspace" >}}).

### Shipped: XMP exchange

| In 3.5.2 | Still deferred |
| --- | --- |
| Export ratings and reject state to XMP sidecars beside the originals, with a preview of every file and value | Writing metadata into RAW files |
| Read existing sidecars when a catalog opens (banner) or on request, with an import preview | Background two-way sync and folder watching |
| Preserve unrelated XMP, including editor adjustments, through minimal text patches | RAW development settings exchange |
| Detect changes since the last exchange and show conflicts; never resolve by newest timestamp | Pick flags and colour labels (rank 5) |
| Copy RAW plus sidecar together in the rsync handoff, writing changed ratings first | Burst winners, AI findings and caches in XMP |
| Editor procedures recorded in the RawCullXMP test plan; DxO PhotoLab 9 qualified | Editing editor databases directly |

No AI recommendation becomes a rating because export was opened. A failed write
stays retryable and is never reported as handed off. A written sidecar does not
mean an open editor catalog has re-read it; each editor's read step is
documented. Editors differ on reject: DxO PhotoLab 9 shows `-1` as 0 stars. The
package and the app changes are in
[XMPSidecarKit Architecture]({{< relref "/docs/packages/xmpsidecarkit.md" >}}).

### Not planned now

Full RAW editing, retouching, client galleries, cloud delivery, a model
marketplace and new or alternative segmentation models. Aftershoot's move into
editing and galleries is a different product; RawCull's place is the decision
before the editor. A new model is worth adding only for a measured gain in
quality, latency or memory over the current SAM 3 and non-model baselines.
Ingest backups, renaming and metadata templates remain a later
professional-workflow item. A Windows or Linux port would be far larger than any
item here because the app depends on Apple frameworks; XMP sidecars already
serve mixed-OS workflows.

## How to test the comparison

Use the same labelled shoots in RawCull and selected competitors: birds and
wildlife, sports, portraits and groups, landscapes and low light. Test supported
camera and compression combinations, embedded versus developed renders,
difficult subjects and intentional creative blur. Let photographers record
acceptable alternatives rather than forcing one winner.

Measure end-to-end time from opening a shoot to accepted editor handoff,
including setup, uploads where applicable, review and corrections. Report
first-use model preparation separately from warm use. Run 500-, 2,000- and
10,000-image catalogs and record hardware, storage, app versions, settings,
failures, peak memory and tail latency.

For selection quality, measure missed keepers, preferred-frame agreement, manual
overrides and time spent inspecting faces or subject crops. For eye state,
compare false-closed and false-open rates per face against Capture One and
Lightroom Classic on the same group shots, with and without Qwen, and report
RawCull's unclear rate beside them. For group People Ranking, label each person's
face across the burst and run `EvaluatePeopleRanking.py --group` in RawCull-test:
it reports keeper agreement and how often the automatic face matching disagrees
with the labels. Audit every Likely Reject in the
labelled sample. For Review, separate valid structured output from visually
correct observations and useful comparisons. For handoff, check ratings and
unrelated metadata after a round trip through each target editor.

The commercial hypothesis is that photographers will adopt RawCull when it
**reduces difficult review time while preserving control and dependable editor
handoff**. Local processing supports that promise; it does not replace measured
workflow value.
