# Full Factorial DOE Lab: injection-molding learning application (final release)

**To run:** unzip the folder, then double-click `index.html`. No installation, no server, no internet. A Content-Security-Policy forbids every network connection; nothing is sent anywhere. Progress is kept in the browser only.
Intended target browsers: current Chrome and Edge; these are targets, not verified browsers. Automated browser testing was performed only in Chromium (the Playwright build) on Linux. Firefox, Safari, real devices, screen readers and genuine Windows High Contrast have not been tested.

## What it is
An offline course on the design and analysis of full factorial experiments, set in **injection molding**. It has seven modules with 31 written core lessons (the 8 optional lessons are not written), a 36-item final assessment (a self-check, not a secure exam), and these supplementary pages: Case study (ten scenes on one molded part), Mixed-level DOE, Response surface, and Visual media (captioned scripted animations, simulations and interactive explorers; no video files because the CSP forbids media loads).

## Data
All data shown to learners are labelled *simulated* (illustrative, not measured, not recommended industrial settings) or *published* with attribution. The published sets are from D. C. Montgomery, *Design and Analysis of Experiments*, 8th ed. (chemical process and Figure 5.1). No data, reference or validation result has been invented.

## Internal benchmark, not learner content
The earlier prototype used a plasma etching experiment (Montgomery, Example 6.1, dataset DS-PUB-01). It is **not** a case study or teaching example of this course. It remains only as an internal validation benchmark for the calculation core: two pages reachable from About (`#/benchmark`, `#/benchmark-charts`, each marked "Internal benchmark page, not learner content"), the dataset file, its validation fixtures, tests, and historical documents under `docs/`.

## Status and limits
PM1 is **implemented, not accepted; awaiting the owner's decision.** Automated tests passing is not pedagogical validation: the lessons have not been reviewed by a subject expert or tested with learners, and the application is not claimed to be validated for teaching or production use. See `docs/final-delivery/` (delivery record, lesson completion table, media inventory, presentation guide).

## For developers (optional)
`node --test tests/unit/*.test.js` (Node 20 or later; a glob is needed). Browser tests in `tests/e2e/*.e2e.js` need Playwright and Chromium and should be run on a copy of the folder; set the `*_OUT` environment variable of each suite to a scratch directory. `node tools/lint-content.js` runs the content linter. SciPy is needed only to regenerate reference fixtures (`tools/*.py`), never to run the app.

Licences: code MIT (`LICENSE`); original content CC BY 4.0 (`LICENSE-CONTENT.md`); KaTeX MIT (`vendor/`); Montgomery data attribution in `NOTICE-DATA.md`.
