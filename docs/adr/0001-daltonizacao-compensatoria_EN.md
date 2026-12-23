# ADR 0001 — Full compensatory daltonization in all three matrices

- **Status:** accepted (v2.1.0, 2026-12-23)
- **Context:** the v2.0.0 matrices were classic chromatic
  attenuation/simulation matrices: they reduced the affected channels and
  desaturated reds and greens instead of separating the confused colors. The
  limitation was recorded in the Projeto Integrador VI report (section 3.2.1)
  as v2.1.0 backlog.

## Decision

Replace the three `feColorMatrix` matrices with **compensatory daltonization**
matrices: the confused axis is remapped onto the preserved axis and onto
luminance.

- **Protanopia and deuteranopia** (red–green confusion; blue–yellow axis
  preserved): the difference `d = R − G` is shifted into the blue channel
  (`B' = B + 0.55·d` for protanopia, `B' = B + 0.60·d` for deuteranopia) and
  into luminance (red gets darker and bluer; green gets brighter and less
  blue, i.e. more yellow).
- **Tritanopia** (blue–yellow confusion; red–green axis preserved): the
  difference `d = B − G` is shifted into the red channel (`R' = R + 0.45·d`)
  and into luminance (blue gets darker and redder; green gets brighter).

Properties kept by construction and proven in
`clarifica-ai/tests/css-filters.test.js`:

- every RGB row sums to 1 — white, black and grays are preserved exactly;
- the alpha channel is untouched and the intensity interpolation (0–100%)
  stays linear between identity and the full matrix;
- pure red and pure green, which simulation brings together, come out
  separated in the blue channel (≥ 0.55) and in luminance (≥ 0.16) for
  protanopia/deuteranopia; pure blue and pure green come out separated in
  the red channel (0.45) and in luminance (≥ 0.24) for tritanopia.

Both copies of the logic (popup and service worker, for tab synchronization)
were updated together; parity is still proven by
`tests/sincronizacao.test.js`.

## Alternatives considered

- **Keep the simulation matrices:** rejected — simulating the deficiency does
  not help the person who has it tell colors apart; that was exactly the
  reported defect.
- **Per-pixel daltonization with simulation error** (the classic iterative
  algorithm: simulate, compute the error, shift it): rejected for this
  release — it requires per-pixel image processing, incompatible with a CSS
  `feColorMatrix` filter applied to the whole page at no performance cost and
  with no new permission. The linear matrix captures the same principle
  (shift the confused axis onto the preserved axis) in a single GPU
  operation.

## Consequences and honest limits

- Colors change more visibly than in v2.0.0 (that is the point: separating
  what was confused). Anyone preferring a subtler effect can lower the
  existing intensity control.
- Coefficients outside [0, 1] make channels saturate at the extremes
  (`feColorMatrix` clamps its output), which is part of the remapping.
- Validation in this release is **mathematical** (separation under the
  simulation matrices and neutral preservation, in automated tests). **There
  was no clinical validation and no testing with color-blind users in this
  delivery** — that is the next step recorded in the roadmap (`VERSIONS.md`),
  and the coefficients can be tuned from that feedback without changing the
  architecture.
