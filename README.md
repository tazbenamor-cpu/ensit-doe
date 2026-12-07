# ENSIT — Full Factorial Design of Experiments (DOE) Lab

*Prepared by: Ben Amor Moetaz.* An **offline educational lab** on the design and analysis of full factorial experiments, for engineering students, engineers and engineering professionals. ENSIT is the academic context of the project; **no official ENSIT approval or endorsement is claimed**. Learner-facing engineering examples use **injection molding**.

## Launch (offline)
1. Unzip the package into any folder.
2. Open `index.html` in a current Chrome or Edge window (double-click, or File > Open).

No installation, no server and no internet connection are needed. A Content-Security-Policy forbids every network connection; nothing is sent anywhere. Progress and settings are kept only in the browser on that device. Chrome and Edge are the intended browsers. Automated tests ran in Chromium on Linux only; Firefox, Safari, phones and tablets as real devices, screen readers and genuine Windows High Contrast have not been tested.

## What it contains
- **Course:** seven modules with **31 core lessons** (progress is counted out of 31). Each lesson has objectives, explanation, equations, a worked example, a summary, sources and a knowledge check with feedback. Module 7 holds practice sets, guided analysis sessions and a 36-item final assessment (a self-check, not a secure exam).
- **Optional content, counted separately:** lesson L5.6 (centre points and curvature) is written and available from Module 5. Six other optional lessons (L6.7, L6.8, GF.1 to GF.4) are listed as "In development" and have no text yet. Optional lessons never change the core count.
- **Advanced learning sections:** *Mixed-level DOE* (a 3 x 3 x 2 x 2 design) and *Response surface* (face-centred central composite design, quadratic model, optimisation and three simulated confirmation runs per material). They follow Module 6 and are not part of the two-level factorial core.
- **Case study:** ten scenes on one simulated molded part. It is a presentation page, not a lesson, and is not tracked as progress.
- **Engineering Video Capsules (`#/videos`):** eight original video capsules (about 13 minutes in total), one per topic: introduction to DOE, full factorial design, main and interaction effects, ANOVA, the injection molding process, mixed-level designs, response surface methodology, and shrinkage and cycle-time optimisation. Each is an animation drawn from the course's own simulated data with a synthetic English voice, synchronized English captions and a transcript, and plays from files in `media/capsules/` (MP4 and WebM, plus WebVTT and SRT captions). The page has Play/Pause, Replay, a timeline, caption and sound switches and a completion state. All data are simulated; the molding wording has not been reviewed by a molding expert. The Content-Security-Policy gained exactly one directive, `media-src 'self'`, to allow this; see `docs/final-delivery/VIDEO-CAPSULES-PRODUCTION-REPORT.md`. Rebuild with `node tools/video/export-course-numbers.js && python3 tools/video/build.py`.
- **Home page:** ENSIT identity, a hero section and navigation cards to the course modules, interactive lessons, the case study, Mixed-level DOE, RSM and the Video Capsules.
- **Visual media, study cards (31 QR cards with short plain-text content, no web addresses), glossary, settings.**

## Look and feel
The platform uses a "digital lab bench" visual identity: a dark instrument header, a banner and accent colour for each section, an animated injection molding cycle, an interactive workflow and factorial cube on the home page, and a poster strip for the eight video capsules. Motion is explanatory only, can be paused, and is off by default when the system asks for reduced motion. See `docs/final-delivery/DESIGN-DIRECTION-CR11.md`.

## Languages (English, French, German)
Settings → Language switches the interface and content between English (original, default), Français and Deutsch, without reloading; the choice is saved in this browser. **Translation is complete as measured (CR-12):** every route, lesson, exercise, the Final Assessment, practice sets, interactive feedback, charts, the case study, Mixed-Level, Response surface, glossary, settings and the video page are translated; no English text was found in any state reached by the crawls. Intentional exceptions: equations and identifiers, QR-code payloads, the words drawn inside the video pictures and the English video narration (French and German exist as subtitles and transcripts only). The translations have not been reviewed by native speakers or domain experts. See `docs/final-delivery/CR12-REPORT.md` and `TRANSLATION-COVERAGE-REPORT.md`.

## Data and status
- All educational datasets are **simulated** (illustrative, not measured, not recommended industrial settings). Two small published examples from D. C. Montgomery, *Design and Analysis of Experiments*, 8th ed., are used with attribution (see `NOTICE-DATA.md`).
- **No industrial validation has been performed.** The simulated confirmation runs (DS-SIM-23) on the Response surface page are not industrial validation, and the IM-2 case study has no confirmation runs.
- The content has not been reviewed by a subject expert or tested with learners. Passing automated tests is not pedagogical validation.
- PM1 remains `IMPLEMENTED — NOT ACCEPTED, AWAITING OWNER DECISION`.
- Two internal benchmark pages (`#/benchmark`, `#/benchmark-charts`) are kept only to check the calculation core and are not learner content.

## Release documents
`docs/final-delivery/` holds the delivery record, the release readiness report (`RELEASE-READINESS.md`), the source-reference record, the DS-SIM-23 provenance record and the revision reports. `docs/CHANGE-LOG.md` is append-only. This file supersedes `README-PROTOTYPE.md`, which is kept unchanged as a historical record.

## For developers (optional)
`node --test tests/unit/*.test.js` (Node 20 or later) and `node tools/lint-content.js`. Browser tests in `tests/e2e/*.e2e.js` need Playwright and Chromium; run them on a copy and point each `*_OUT` variable to a scratch folder.

Licences: code MIT (`LICENSE`); original content CC BY 4.0 (`LICENSE-CONTENT.md`); KaTeX MIT (`vendor/`).
