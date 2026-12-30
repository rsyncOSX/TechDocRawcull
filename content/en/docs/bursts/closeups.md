+++
aliases = ["/docs/closeups/"]
weight = 40
title = "Close Up"
linkTitle = "Close Up"
description = "Compare detail across frames using manual regions, pinned references, recorded autofocus points and detected crops."
reviewed_commit = "de69823f0732a976e574f6198c9cd54f6dad11fb"
reviewed_version = "3.5.6"
reviewed_build = 499
reviewed_on = "2026-12-30"
review_scope = "Read in full against the source at 3.5.6 build 499 and rewritten as a learning chapter. Earlier reviews are in the review record."
lastmod = "2026-12-30"
+++

**You will learn** how to compare the same detail in several frames, what the values on each card mean, and how the panel avoids misleading you.

**Read these files in order:** [BurstCloseUpsView.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Views/ComparisonGridView/BurstCloseUpsView.swift), [BurstCloseUpEvidence.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Views/ComparisonGridView/BurstCloseUpEvidence.swift), [BurstEvidenceComparability.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Intelligence/BurstAnalysis/BurstEvidenceComparability.swift), [BurstDetectedFacesView.swift](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCull/Views/ComparisonGridView/BurstDetectedFacesView.swift). The cards come from the package [PhotoEvidenceKit]({{< relref "/docs/reference/packages/photoevidencekit.md" >}}).

## Compare two frames

1. Open a burst. **⌘-click** two frames in the filmstrip. **⇧-click** selects a range.
2. Click **Close-ups**. A panel floats over the right side of the photo, with one card for each frame.
3. Click the bird's eye in the small overview on each card. The crop above shows that place.
4. Turn on **Link**. Now all crops move and zoom together, each around its own eye.
5. Rate the winner.

With no selection, the panel follows the frame you are looking at.

**Example.** The kingfisher sits still in 0418, and has turned in 0419. The eye is in different places. Without your own region per frame, the crops would show an eye in one and a branch in the other. RawCull does *not* follow the subject from frame to frame. You choose, and **Link** keeps the distance from there.

### Keep one as a reference

Choose **Pin reference** in a card's menu, and that frame stays while you go through the others. Compare each new one with the *same* photo. Memory is a poor judge of sharpness.

The menu also has **Show image**, which opens the frame large, and **Reset view**. A new burst starts with a clean panel. The regions you chose are remembered, tied to the file's version.

## Fit or pixels

| Choice | Shows | Use it for |
| --- | --- | --- |
| **Fit** | The whole region in the card | Pose, expression, framing |
| **Pixels** | One photo pixel on one screen pixel | Sharpness |

*Pixels* counts real pixels on a Retina display too. If a photo pixel covered four screen pixels, everything would look softer than it is.

The source is chosen in **Display → Close-up Source**: JPG or RAW. The camera sharpens its JPG, and RAW shows less, but more honest detail. The line under the crop tells which you see and its size. Never compare a JPG in one card with a RAW in another.

If there is no JPG preview, the photo area offers **Try RAW**.

## The values on a card

Under the name is one line: `100% · #1 of 2`. This frame is as sharp as the burst's sharpest, and number 1 of 2. Open **Scoring** for more:

| Row | Meaning |
| --- | --- |
| **Sharpness** | Share of the burst's sharpest frame, and where it was measured |
| **Burst-relative** | Position between the softest (0 %) and the sharpest (100 %) |
| **Ranking score** | The total from the [ranking formula]({{< relref "/docs/bursts/grouping.md" >}}#ranking-formula), and the lead |
| **AF point** | Whether the camera recorded one |
| **Why** | The reason for the suggestion, and one warning |

**None of this is measured in your crop.** Sharpness was measured around the focus point, or inside the animal's outline in a [checked burst]({{< relref "/docs/bursts/checks.md" >}}). If the crop looks soft while the number is high, trust the crop: perhaps the camera focused on the wing.

**AF point: Recorded** says that the camera focused *somewhere*. It doesn't say that it hit.

### When there is no value

| Shown | Meaning |
| --- | --- |
| *Measuring…* | Work is in progress |
| *Out of date* | Scored with other settings than now |
| *Not scored* | No sharpness for this frame |
| *Burst not analysed* | No ranking for this frame |
| *Not comparable* | The value exists, but may not be compared with the others here |

The last one is the most interesting. `BurstEvidenceComparability` hides values when the frames come from different bursts or were scored in different ways.

**Example.** You have a reference from burst 2 with sharpness 100 %, and look at a frame from burst 5 with 80 %. Is the reference sharper? Nobody knows. 100 % means "the best of burst 2". Two numbers side by side invite a comparison, so the panel shows no number rather than a misleading one.

## The way of a crop

1. The card asks for a crop: file, region, source.
2. `BurstCloseUpRenderer` waits for its turn. [Only one is made at a time]({{< relref "/docs/speed/concurrency.md" >}}#an-actor-that-must-take-one-at-a-time).
3. It notes the file's version, decodes the photo, cuts out the crop, and checks the version *again*. If the file was replaced meanwhile, the result is thrown away.
4. The crop is drawn into its own small bitmap.
5. The card checks that this is still the crop it wants.

Step 4 has a trap. `cropping(to:)` gives an image that still *refers to* the whole photo. A 300-pixel crop would keep 200 MB in memory. Drawing it again lets go of the large one.

## Faces and animals

If RawCull finds a face or an animal's head in the compared frames, crops appear above the cards. With one frame, the section stays hidden until something is found, so the panel doesn't jump.

| Crop | Use |
| --- | --- |
| A human face, with an eye badge | Look for blinks |
| An animal's head | Pose and visibility |
| An animal's eye | A quick look; choose RAW and *Pixels* in a card to judge |

They come from the embedded preview at up to 1,600 px. The animal detector is Apple's, made for cats and dogs. For birds and deer it may find nothing. That says nothing about your photo.

### Eye state on human faces

The badge says **Eyes open**, **Eyes closed** or **Eyes unclear**. There are two methods.

**The shape of the eye.** Vision gives the outline of each eye:

```text
opening = height between the eyelids / width of the eye
```

| Opening | Result |
| --- | --- |
| Below 0.13 | Closed |
| 0.17 or more | Open |
| Between, or the eye is under 8 pixels wide, or the head is turned far | Unclear |

It is a ratio, so it works for near and distant faces, and for a tilted head.

**Ask a model.** If Qwen is installed and *Check eyes with Qwen* is on, it gets a crop of the eyes and answers *open* or *closed*. A clear answer decides. Otherwise the shape does.

A face counts as closed when *either* eye is closed: a wink is not what you want either.

How good is it? On 75 marked faces, 19 of them with closed eyes:

| | Closed found | Open wrongly called closed |
| --- | ---: | ---: |
| Shape only | 9 of 19 | 1 |
| With Qwen | 10 of 19 | 0 |

So about half of the closed eyes are **missed**. The badge is right when it warns, but its silence is no guarantee.

Results are kept for 30 days. If Qwen was busy, the answer from the shape is shown but not stored, so that Qwen is asked next time.

## Rules to keep

- Say what a value was measured *on*.
- Hide a value that can't be compared.
- Never compare different sources.
- Copy a crop; don't keep the whole photo.
- Check the file's version before and after.

## Try it

Select one frame from this burst, and use one from another burst as reference. Which rows are hidden, and on which card? Look up the rule in `BurstEvidenceComparability`.

**Tests:** [BurstCloseUpTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/BurstCloseUpTests.swift), [BurstEvidenceComparabilityTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/BurstEvidenceComparabilityTests.swift), [BurstRecommendationExplanationTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/BurstRecommendationExplanationTests.swift), [EyeStateTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/EyeStateTests.swift), [FaceEvidenceCacheTests](https://github.com/rsyncOSX/RawCull/blob/de69823f0732a976e574f6198c9cd54f6dad11fb/RawCullTests/FaceEvidenceCacheTests.swift).

---

← Previous: [Burst Checks and Soft Frames]({{< relref "/docs/bursts/checks.md" >}}) · Next: [AI Models in RawCull]({{< relref "/docs/ai/aiinrawcull.md" >}}) →
