# ADR 0002 — Resposta do QA traduzida para português, com o trecho original visível

- **Estado:** aceita (v2.1.0, 23/12/2026)
- **Contexto:** na v2.0.0 o seletor "Idioma da resposta da IA" valia para o
  resumo e para a descrição de imagens, mas **não** para o assistente de
  perguntas: a resposta extrativa voltava sempre no idioma da página (em
  geral inglês), mesmo com o seletor em português. Limitação registrada no
  relatório do Projeto Integrador VI (seções 3.2.6 e 3.6).

## Decisão

Estender ao QA a mesma cadeia modelo→modelo já usada no resumo e na
descrição, **sem nenhum modelo novo e sem download novo**:

1. O popup passa a enviar a opção de idioma também no fluxo de perguntas
   (`perguntar` → função injetada → worker, `opcoes.idioma`).
2. No worker, com `opcoes.idioma = 'pt'`, o trecho extraído pelo
   distilbert-squad é traduzido pelo **opus-mt-en-ROMANCE já fixado no
   registry** (mesma revisão/SHA, prefixo `>>pt<< `), no mesmo worker.
3. O worker devolve a tradução **e** o trecho original
   (`answer`, `answerOriginal`, `translated`). O popup exibe primeiro a
   resposta em português e, logo abaixo, o trecho original rotulado —
   a conferência da fonte continua possível, porque a extratividade é a
   garantia contra alucinação do recurso.
4. Se a tradução falhar (por exemplo, o modelo de tradução ainda não foi
   baixado e não há rede), o worker devolve o trecho original com
   `translated: false` em vez de falhar a pergunta inteira: a resposta
   extraída nunca se perde por causa da tradução.
5. Com o seletor em "Inglês (original dos modelos)", o comportamento é
   exatamente o da v2.0.0.

## Alternativas consideradas

- **Trocar o modelo de QA por um modelo multilíngue/português:** rejeitada
  nesta versão — seria um modelo novo (download, registry, avaliação de
  qualidade), contra o princípio de gasto zero e de nenhum peso novo sem
  necessidade provada. Fica como possibilidade futura registrada no roadmap.
- **Traduzir também a pergunta (PT→EN) antes do QA:** inviável com o que já
  está na extensão — o opus-mt fixado traduz de inglês para línguas
  românicas, não o caminho inverso. Sem modelo novo, não há tradução da
  pergunta.

## Consequências e limites honestos

- A **resposta** passa a sair em português quando o seletor está em
  português; a **qualidade da extração** continua sendo a do modelo treinado
  em inglês: perguntas e páginas em inglês têm os melhores recortes, e em
  páginas em português os recortes seguem menos confiáveis. Isso continua
  declarado nas limitações (`docs/LIMITACOES.md`) — a v2.1.0 melhora a saída,
  não finge que o modelo virou multilíngue.
- Quem nunca usou tradução/resumo em português baixa o opus-mt (~115 MB) na
  primeira pergunta com saída em português — é o mesmo modelo já usado pelos
  outros recursos, baixado uma única vez e cacheado.
- A tradução de um trecho curto pode ser imperfeita; por isso o original
  fica sempre visível ao lado, rotulado.
