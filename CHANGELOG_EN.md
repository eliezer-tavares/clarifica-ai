# Changelog — Clarifica.ai

Summary history by version. The detailed record (what was planned and
delivered at each stage, with the roadmap) is in [`VERSIONS.md`](VERSIONS.md);
the Portuguese mirror of this file is [`CHANGELOG.md`](CHANGELOG.md).

## v2.1.0 — 2026-12-23

- **Full compensatory daltonization** (ADR 0001): the
  protanopia/deuteranopia/tritanopia matrices remap confused colors onto the
  preserved axes (blue, yellow, red and luminance), replacing v2.0.0's
  attenuation/simulation matrices. Red/green separation in blue and luminance
  proven by test; white, black and grays preserved.
- **Portuguese QA** (ADR 0002): with the output language set to Portuguese,
  the extractive answer is translated by the opus-mt already pinned in the
  registry (no new model, no new download) and the original page excerpt
  stays visible and labeled for checking. A translation failure returns the
  original.
- **WCAG audit panel contrast** (ADR 0003): opaque background (no leak from
  the underlying page) and every text at AAA (≥ 7:1), proven by
  contrast-ratio calculation in tests.
- Version 2.1.0 in the Chromium (MV3) and Firefox (MV2) manifests; bilingual
  documentation updated and ADR folder created in
  [`docs/adr/`](docs/adr/README.md).
- Suite: 204 unit tests + 25 E2E (23 standard + 2 real-AI opt-ins).
- Out of scope: official store publication (store account and review).

## v2.0.0 — 2026-11-12

Final release of Projeto Integrador VI: local extractive QA, Portuguese
output for summaries and image descriptions, model-assisted Plain Portuguese,
real-time WCAG audit panel, profile/filter synchronization, Firefox support
and the academic layer (paper + CITATION.cff). Details in
[`VERSIONS.md`](VERSIONS.md).

## v1.4.0 — 2026-11-10 · v1.3.0 — 2026-11-09 · v1.2.0 — 2026-11-08 · v1.1.0 — 2026-11-07 · v1.0.0 — 2026-11-06

Live captions and bilingualism; audio and multimodal; neurodivergent
profiles; stability and settings; initial delivery. Details in
[`VERSIONS.md`](VERSIONS.md).
