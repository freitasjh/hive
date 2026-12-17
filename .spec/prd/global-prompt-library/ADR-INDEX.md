---
prd_id: global-prompt-library
prd_version: 2
type: feature
title: "Índice de ADRs — biblioteca global de prompts (super tenant)"
status: decision-only
data: 2026-12-04
esteira: "PRD (§16 aprovado em 2026-12-04) → RESEARCH → ADR-INDEX → ADR (decision-only) → branch → SDD"
---

# ADR-INDEX — global-prompt-library

> Ledger 1:1 com `ADRs/**`: uma linha por ADR; a ordem é a de merge.
> **Modo deste lote: decision-only.** Toda linha `status: todo`, `unit: legacy`
> (`.agents/rules/prd-adr-pipeline.md:51-54` — ADR decision-only = `unit: legacy` +
> `status: todo`), `merge` vazio (`—` = não preenchido; merge é humano, sem `gh`).
> Não há branch real, push nem URL de compare — apenas os nomes declarados abaixo.
> **Sem `SPEC.md`/`TASKS.md`/`VERIFY.md`:** `unit: legacy` exige só `ADR.md`.
> Se o ADR entrar em execução, converter a linha para `unit: adr` e criar
> SPEC/TASKS/VERIFY conforme o portão. Nenhuma implementação autorizada neste turno.

| order | id | title | status | depends_on | dir | branch | merge | unit |
|---|---|---|---|---|---|---|---|---|
| 1 | ADR-001 | Biblioteca global de prompts via tenant canônico (UUID fixo), fallback tenant→global e gestão por platform admin | todo | — | ADRs/ADR-001-global-prompt-library/ | adr/global-prompt-library/01-global-prompt-library | — | adr |

> Contrato das colunas (`.agents/rules/prd-adr-pipeline.md:18-39`): `order` inteiro ≥1 e
> sem pulo · `id` único · `status` ∈ todo|in-progress|merged|dropped · `depends_on`
> declarado (`—` quando não há) · `dir` = `ADRs/ADR-00N-{slug}/` · `branch` =
> `adr/{prd-id}/{nn}-{slug}` · `merge` preenchido quando `status=merged` · `unit` ∈
> `adr`|`legacy` (enum estrito em minúsculas). Teto de 5 ADRs por PRD respeitado
> (`.agents/rules/prd-adr-pipeline.md:46`).

## Vereditos das perguntas abertas (PRD §14, RESEARCH §7)

Encaminhamento: arquitetura (#1–#6) ao `architect`; produto/ambas (#7–#10)
respondidas aqui com fonte. Respostas detalhadas no ADR-001.

- **UUID fixo do tenant global** → ADR-001 §4 (D1): `UUID.nameUUIDFromBytes("hive:global-tenant")` = `f6ba88bf-1de2-35af-8c1e-d47e7f56e1c0`, constante `GlobalTenantConstants.GLOBAL_TENANT_ID`; migration e constante compartilham o valor.
- **Fallback para `system_fallback`** → ADR-001 §4 (D2): cadeia tenant → global → criação técnica local (`ensureFallbackPromptTemplateId`), "tenant vence global".
- **Exclusão de global em uso** → ADR-001 §4 (D2/D4): bloquear com `PromptInUseException` (já existente), sem versionamento.
- **`PROMPT_ADMIN` exclusivo** → ADR-001 §4 (D3): sim, apenas super tenant (tenant global); enforcement server-side por `currentTenantId() == GLOBAL_TENANT_ID` **E** permissão.
- **Paginação unificada** → ADR-001 §4 (D2/D6): query unificada com `tenant_id IN (atual, global)` ordenada por `create_at DESC`, campo `global` derivado; sem mesclagem por página.
- **Delegação de admin global** → ADR-001 §4 (D3): não delegável nesta decisão.
- **Auditoria de escrita global** → ADR-001 §4 (D7): recomendada (log estruturado), não bloqueante para MVP.
- **owner_id do tenant global** → ADR-001 §4 (D1): self-owned (`owner_id = GLOBAL_TENANT_ID`).

## Confirmação MFA / segurança

Confirmado: nenhuma decisão deste índice toca `security/**/Mfa*` nem `identity/**/Mfa*`.
Restrição registrada em PRD.md §13 e RESEARCH §5. Verificação futura: `git diff` com zero linhas nesses paths (gate H6).
Credenciais (`provider_credential`) e config LLM (`tenant_llm_config`) permanecem por tenant, intocadas (PRD §7).
