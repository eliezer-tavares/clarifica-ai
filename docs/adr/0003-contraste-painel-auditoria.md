# ADR 0003 — Painel de auditoria WCAG opaco e com contraste AAA

- **Estado:** aceita (v2.1.0, 23/12/2026)
- **Contexto:** na v2.0.0 o painel de auditoria injetado na página tinha
  fundo semitransparente (`rgba(2, 6, 23, 0.94)`): elementos escuros da
  página subjacente vazavam visualmente pela faixa de resumo, e o texto do
  rodapé (`#94a3b8`, 0,72rem) tinha contraste insuficiente sobre fundos
  claros vazados. Defeito identificado na inspeção visual do relatório do
  Projeto Integrador VI (seção 3.2.2) e mapeado para a versão seguinte.

## Decisão

- Fundo do painel **totalmente opaco** (`#020617`), com borda visível
  (`2px solid #94a3b8`) para delimitar o painel sobre qualquer página.
- Todos os textos do painel em pares com razão de contraste **≥ 7:1**
  (WCAG 1.4.6 AAA para texto normal), calculada pela fórmula oficial:
  título e lista `#ffffff` sobre `#020617` (20,17:1), resumo `#e2e8f0`
  (16,36:1), rodapé `#cbd5e1` (13,59:1) e botão fechar `#ffffff` sobre
  `#1e293b` (14,63:1).
- A borda do botão fechar (`#94a3b8`) mantém ≥ 3:1 contra o fundo do botão
  (5,71:1) e contra o fundo do painel (7,87:1), atendendo ao contraste de
  componentes de interface (WCAG 1.4.11).
- A prova é automatizada: `clarifica-ai/tests/auditoria.test.js` abre o
  painel real no jsdom, lê os estilos aplicados e calcula as razões com a
  mesma função de contraste da suíte — fundo translúcido ou par abaixo do
  limiar quebra o teste.

## Alternativas consideradas

- **Aumentar a opacidade para 0,98:** rejeitada — continuaria dependendo da
  página subjacente; contraste garantido exige fundo conhecido, ou seja,
  opaco.
- **Tema claro do painel:** rejeitada — o painel escuro opaco contrasta com
  a maioria das páginas e mantém a identidade visual da v2.0.0; trocar o
  tema não resolveria o vazamento por si só.

## Consequências

- O painel cobre a página atrás dele (antes deixava entrever 6% dela): é o
  comportamento esperado de um diálogo de auditoria e o que garante a
  legibilidade sobre qualquer fundo, claro ou escuro.
- Nenhuma mudança de comportamento: mesmos critérios, contagens, região viva,
  foco, Esc e atualização em tempo real.
