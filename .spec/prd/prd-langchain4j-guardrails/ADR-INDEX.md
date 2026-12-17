# ADR-INDEX — prd-langchain4j-guardrails

> Ledger 1:1 com `ADRs/**`: uma linha por ADR; a ordem é a de merge.
> Contrato das colunas: `order` inteiro ≥1 · `status` ∈ todo|in-progress|merged|dropped ·
> `depends_on` declarado (`—` quando não há) · `dir` = `ADRs/ADR-00N-{slug}/` ·
> `branch` = `adr/{prd-id}/{nn}-{slug}` · `merge` preenchido somente quando
> `status=merged` · `unit` ∈ `adr`|`legacy`.
>
> Linhas `todo`, decisões `proposed`. Nenhuma branch, PR, commit, `SPEC.md` ou
> `TASKS.md` foi criado: `sdd-compiler` produz os artefatos do ciclo e o merge é humano.
> Os três diretórios abaixo existem no disco com seu `ADR.md`.

| order | id | title | status | depends_on | dir | branch | merge | unit |
|---|---|---|---|---|---|---|---|---|
| 1 | ADR-001 | Catálogo fechado de regras como autoridade da política | todo | — | ADRs/ADR-001-catalogo-regras-politica/ | adr/prd-langchain4j-guardrails/01-catalogo-regras-politica | — | adr |
| 2 | ADR-002 | Fronteira do turno como dono do ponto, com guardrail nativo subordinado | todo | ADR-001, ADR-003 | ADRs/ADR-002-ponto-aplicacao-politica/ | adr/prd-langchain4j-guardrails/02-ponto-aplicacao-politica | — | adr |
| 3 | ADR-003 | Veredito tipado de bloqueio, distinto de falha e resposta vazia | todo | ADR-001 | ADRs/ADR-003-representacao-bloqueio/ | adr/prd-langchain4j-guardrails/03-representacao-bloqueio | — | adr |
