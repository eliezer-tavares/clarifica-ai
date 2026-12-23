# ADR 0001 — Daltonização compensatória plena nas três matrizes

- **Estado:** aceita (v2.1.0, 23/12/2026)
- **Contexto:** as matrizes da v2.0.0 eram matrizes clássicas de
  atenuação/simulação cromática: reduziam os canais afetados e dessaturavam
  vermelhos e verdes, em vez de separar as cores confundidas. A limitação foi
  registrada no relatório do Projeto Integrador VI (seção 3.2.1) como backlog
  da v2.1.0.

## Decisão

Substituir as três matrizes `feColorMatrix` por matrizes de **daltonização
compensatória**: o eixo confundido é remapeado para o eixo preservado e para
a luminância.

- **Protanopia e deuteranopia** (confusão vermelho–verde; eixo azul–amarelo
  preservado): a diferença `d = R − G` é deslocada para o canal azul
  (`B' = B + 0,55·d` na protanopia, `B' = B + 0,60·d` na deuteranopia) e para
  a luminância (vermelho escurece e ganha azul; verde clareia e perde azul,
  ficando mais amarelo).
- **Tritanopia** (confusão azul–amarelo; eixo vermelho–verde preservado): a
  diferença `d = B − G` é deslocada para o canal vermelho
  (`R' = R + 0,45·d`) e para a luminância (azul escurece e ganha vermelho;
  verde clareia).

Propriedades mantidas por construção e provadas em
`clarifica-ai/tests/css-filters.test.js`:

- cada linha RGB soma 1 — branco, preto e cinzas são preservados exatamente;
- o canal alfa é intocado e a interpolação de intensidade (0–100%) continua
  linear entre a identidade e a matriz cheia;
- vermelho puro e verde puro, que a simulação aproxima, saem separados em
  canal azul (≥ 0,55) e em luminância (≥ 0,16) na protanopia/deuteranopia;
  azul puro e verde puro saem separados em canal vermelho (0,45) e em
  luminância (≥ 0,24) na tritanopia.

As duas cópias da lógica (popup e service worker, para sincronização entre
abas) foram atualizadas juntas; a paridade continua provada por
`tests/sincronizacao.test.js`.

## Alternativas consideradas

- **Manter as matrizes de simulação:** rejeitada — simular a deficiência não
  ajuda quem a tem a distinguir as cores; era exatamente o defeito apontado.
- **Daltonização por pixel com erro de simulação** (algoritmo iterativo
  clássico: simular, calcular o erro e deslocá-lo): rejeitada nesta versão —
  exige processamento de imagem por pixel, incompatível com o filtro CSS
  `feColorMatrix` aplicado à página inteira sem custo de desempenho nem
  permissão nova. A matriz linear captura o mesmo princípio (deslocar o eixo
  confundido para o eixo preservado) em uma única operação da GPU.

## Consequências e limites honestos

- As cores mudam de forma mais visível do que na v2.0.0 (é o objetivo:
  separar o que se confundia). Quem preferir um efeito mais suave reduz a
  intensidade no controle existente.
- Coeficientes fora de [0, 1] fazem canais saturarem nos extremos (o
  `feColorMatrix` limita a saída), o que faz parte do remapeamento.
- A validação desta versão é **matemática** (separação sob as matrizes de
  simulação e preservação de neutros, em teste automatizado). **Não houve
  validação clínica nem teste com usuários daltônicos nesta entrega** — esse
  é o próximo passo registrado no roadmap (`VERSOES.md`), e os coeficientes
  podem ser ajustados a partir desse retorno sem mudar a arquitetura.
