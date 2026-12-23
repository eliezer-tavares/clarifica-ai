# ADR 0002 — QA answer translated to Portuguese, with the original excerpt visible

- **Status:** accepted (v2.1.0, 2026-12-23)
- **Context:** in v2.0.0 the "AI response language" selector applied to
  summaries and image descriptions but **not** to the question assistant: the
  extractive answer always came back in the page's language (usually
  English), even with the selector set to Portuguese. Limitation recorded in
  the Projeto Integrador VI report (sections 3.2.6 and 3.6).

## Decision

Extend to QA the same model→model chain already used for summaries and
descriptions, **with no new model and no new download**:

1. The popup now sends the language option in the question flow as well
   (`perguntar` → injected function → worker, `opcoes.idioma`).
2. In the worker, with `opcoes.idioma = 'pt'`, the excerpt extracted by
   distilbert-squad is translated by the **opus-mt-en-ROMANCE already pinned
   in the registry** (same revision/SHA, `>>pt<< ` prefix), in the same
   worker.
3. The worker returns the translation **and** the original excerpt
   (`answer`, `answerOriginal`, `translated`). The popup shows the Portuguese
   answer first and, right below it, the labeled original excerpt — checking
   the source stays possible, because extractiveness is the feature's
   no-hallucination guarantee.
4. If translation fails (for example, the translation model has not been
   downloaded yet and there is no network), the worker returns the original
   excerpt with `translated: false` instead of failing the whole question:
   the extracted answer is never lost because of translation.
5. With the selector on "English (models' original)", behavior is exactly
   v2.0.0's.

## Alternatives considered

- **Replace the QA model with a multilingual/Portuguese model:** rejected for
  this release — it would be a new model (download, registry, quality
  evaluation), against the zero-cost principle and the rule of no new weights
  without proven need. It remains a future possibility in the roadmap.
- **Also translate the question (PT→EN) before QA:** not feasible with what
  is already in the extension — the pinned opus-mt translates from English
  into Romance languages, not the other way around. Without a new model,
  there is no question translation.

## Consequences and honest limits

- The **answer** now comes out in Portuguese when the selector is set to
  Portuguese; **extraction quality** is still that of the English-trained
  model: English questions and pages get the best excerpts, and excerpts from
  Portuguese pages remain less reliable. This stays declared in the
  limitations (`docs/LIMITATIONS.md`) — v2.1.0 improves the output; it does
  not pretend the model became multilingual.
- Anyone who has never used translation/Portuguese summaries downloads
  opus-mt (~115 MB) on the first question with Portuguese output — the same
  model already used by the other features, downloaded once and cached.
- Translating a short excerpt can be imperfect; that is why the original
  always stays visible next to it, labeled.
