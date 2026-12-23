---
title: About
linkTitle: About
menu: {main: {weight: 10}}

reviewed_commit: "d899e03620a101804e97788cdf5141a64b5f1d4d"
reviewed_version: "3.5.5"
reviewed_build: 495
reviewed_on: "2026-12-23"
review_scope: "Checked against 3.5.5 build 495 at d899e036: build 495 changes, names, source links and package versions, and moved into the new structure; not re-read claim by claim. Before that: Delta-verified against 3.5.4 build 492 at 09d7be69 (head-based soft frames, Z in the zoom view): nothing this page describes changed. Before that: Delta-verified against 3.5.4 build 491 at 074359db (next step, Burst checks, ranking by the soft-frame check): nothing this page describes changed. Before that: Delta-verified against 3.5.4 build 487 at 55f630d6 (code review fixes): nothing this page describes changed. Before that: Delta-verified against 3.5.4 build 486 at fff584d1 (soft-frame check, AI assessment card): nothing this page describes changed. Before that: Delta-verified against 3.5.4 build 485 at 61b8a2b9 (re-ranking after Re-score): nothing this page describes changed. Before that: Delta-verified against 3.5.4 build 484 at 562f4350 (optional outline sharpness): nothing this page describes changed. Before that: Delta-verified against 3.5.4 build 483 at ea6a14db (scoring size, review marks, one-click burst actions, burst labels): nothing this page describes changed. Before that: Delta-verified against 3.5.4 build 482 at 02d117d4 (People Ranking for groups): nothing this page describes changed. Before that: Delta-verified against 3.5.4 build 481 at aae5c498 (review fixes and the SimilarityScoringModel refactor): nothing this page describes changed. Before that: Delta-verified against 3.5.4 build 481: the release workflow statement still holds; the README added where the tests live and its pins, and the Makefile now tags each build."
---

{{% blocks/cover title="About" height="auto" %}}

{{% /blocks/cover %}}

{{% blocks/section color="primary" %}}


Hello!

RawCull is a macOS app for culling RAW files fast — built by one developer who needed a better way to sort through thousands of ARW files after a day in the field.

Got ideas, feedback, or a bug to report? I'd love to hear from you at **thomeven@gmail.com**.

Background

I started **RsyncOSX** in August 2016 as a way to learn Swift. After eight years of releases, it was archived in August 2024. **RsyncUI**, built with SwiftUI, began in late 2020 and is still actively developed. **RawCull** is my latest project — a fresh take on building focused macOS apps with modern Swift.

I hold a master's degree in computing science, earned in the early 1990s, back when Linux and the public Internet were just emerging (the Web itself had been invented only a few years earlier, in 1989 at CERN). I'm a solo developer, not a professional UI designer, so I lean heavily on user feedback to shape the interface.

I retired in May 2022 at age 62. Outside of code, I'm an avid [bird photographer](https://birdsofprey.netlify.app) who spends a lot of time in the Norwegian mountains. Grandchildren, photography, and cross-country skiing round out life alongside the coding projects.

{.text-center}

{{% /blocks/section %}}

{{% blocks/section color="white" %}}

Why RawCull exists

Since late 2020 I've been building **RsyncUI**, now in maintenance mode. As a photographer, I needed a fast way to cull ARW files from my Sony A1 Mk II after coming home with several thousand shots from a single outing. That itch — combined with a project idea I'd been sitting on for a while — is what became RawCull.

Development approach

Most of my career was spent in IT management rather than hands-on development. What coding experience I have comes from personal projects — RawCull, RsyncUI, and RsyncOSX. Along the way I've learned a lot from AI tools, documentation, and studying how other developers solve problems.

Build & distribution

RawCull is built with **Swift** and **SwiftUI**, using modern macOS APIs. RawCull’s release workflow uploads the App Store configuration to TestFlight and submits the tested build through App Store Connect. The technical guides explain the application architecture, source boundaries and persistence behavior.

{.text-center}

{{% /blocks/section %}}

{{% blocks/section color="primary" %}}

About this website

This documentation runs on **Hugo**, a fast static site generator, with the **[Docsy](https://github.com/google/docsy)** theme. The source lives on GitHub; Deployment follows the documentation repository. Implementation guides identify the app commits and package revisions they describe; a new source commit does not automatically update their content.

{.text-center}

{{% /blocks/section %}}
