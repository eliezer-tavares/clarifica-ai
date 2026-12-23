# ADR 0003 — Opaque WCAG audit panel with AAA contrast

- **Status:** accepted (v2.1.0, 2026-12-23)
- **Context:** in v2.0.0 the audit panel injected into the page had a
  semi-transparent background (`rgba(2, 6, 23, 0.94)`): dark elements of the
  underlying page leaked visually through the summary strip, and the footer
  text (`#94a3b8`, 0.72rem) had insufficient contrast over leaked light
  backgrounds. Defect identified in the visual inspection of the Projeto
  Integrador VI report (section 3.2.2) and mapped to the next release.

## Decision

- Panel background **fully opaque** (`#020617`), with a visible border
  (`2px solid #94a3b8`) delimiting the panel over any page.
- Every panel text in pairs with contrast ratio **≥ 7:1** (WCAG 1.4.6 AAA
  for normal text), computed with the official formula: title and list
  `#ffffff` on `#020617` (20.17:1), summary `#e2e8f0` (16.36:1), footer
  `#cbd5e1` (13.59:1) and close button `#ffffff` on `#1e293b` (14.63:1).
- The close button's border (`#94a3b8`) keeps ≥ 3:1 against the button
  background (5.71:1) and against the panel background (7.87:1), meeting
  user-interface component contrast (WCAG 1.4.11).
- The proof is automated: `clarifica-ai/tests/auditoria.test.js` opens the
  real panel in jsdom, reads the applied styles and computes the ratios with
  the suite's contrast function — a translucent background or a pair below
  the threshold breaks the test.

## Alternatives considered

- **Raise opacity to 0.98:** rejected — it would still depend on the
  underlying page; guaranteed contrast requires a known background, i.e. an
  opaque one.
- **Light panel theme:** rejected — the opaque dark panel contrasts with most
  pages and keeps v2.0.0's visual identity; changing the theme alone would
  not fix the leak.

## Consequences

- The panel covers the page behind it (it used to let 6% show through): that
  is the expected behavior of an audit dialog and what guarantees readability
  over any background, light or dark.
- No behavior change: same criteria, counts, live region, focus, Esc and
  real-time updates.
