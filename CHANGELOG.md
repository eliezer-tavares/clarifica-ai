# Changelog — Clarifica.ai

Histórico resumido por versão. O registro detalhado (o que foi planejado e
entregue em cada etapa, com o roadmap) está em [`VERSOES.md`](VERSOES.md);
o espelho em inglês deste arquivo é [`CHANGELOG_EN.md`](CHANGELOG_EN.md).

## v2.1.0 — 23/12/2026

- **Daltonização compensatória plena** (ADR 0001): matrizes de
  protanopia/deuteranopia/tritanopia remapeiam as cores confundidas para os
  eixos preservados (azul, amarelo, vermelho e luminância), substituindo as
  matrizes de atenuação/simulação da v2.0.0. Separação vermelho/verde em
  azul e luminância provada em teste; branco, preto e cinzas preservados.
- **QA em português** (ADR 0002): com o idioma de saída em português, a
  resposta extrativa é traduzida pelo opus-mt já fixado no registry (sem
  modelo novo, sem download novo) e o trecho original da página fica visível
  rotulado para conferência. Falha de tradução devolve o original.
- **Contraste do painel de auditoria WCAG** (ADR 0003): fundo opaco (sem
  vazamento da página subjacente) e todos os textos em AAA (≥ 7:1),
  provados por cálculo de razão de contraste em teste.
- Versão 2.1.0 nos manifestos Chromium (MV3) e Firefox (MV2); documentação
  bilíngue atualizada e pasta de ADRs criada em [`docs/adr/`](docs/adr/README.md).
- Suíte: 204 testes unitários + 25 E2E (23 padrão + 2 opt-in de IA real).
- Fora do escopo: publicação nas lojas oficiais (conta e revisão das lojas).

## v2.0.0 — 12/11/2026

Versão final do Projeto Integrador VI: QA extrativo local, saída em português
para resumo e descrição de imagens, Português Claro assistido por modelo,
painel de auditoria WCAG em tempo real, sincronização de perfis/filtros,
suporte a Firefox e camada acadêmica (paper + CITATION.cff). Detalhes em
[`VERSOES.md`](VERSOES.md).

## v1.4.0 — 10/11/2026 · v1.3.0 — 09/11/2026 · v1.2.0 — 08/11/2026 · v1.1.0 — 07/11/2026 · v1.0.0 — 06/11/2026

Legendas ao vivo e bilinguismo; áudio e multimodal; perfis neurodivergentes;
estabilidade e configuração; entrega inicial. Detalhes em
[`VERSOES.md`](VERSOES.md).
