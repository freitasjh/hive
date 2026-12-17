<!-- scope: adr/ADR-001 -->

# SPEC — ADR-001: Biblioteca global de prompts (super tenant)

**PRD:** `.spec/prd/global-prompt-library/PRD.md` (v2, §16 aprovado 2026-12-04)
**ADR:** `.spec/prd/global-prompt-library/ADRs/ADR-001-global-prompt-library/ADR.md` (status: approved)
**RESEARCH:** `.spec/prd/global-prompt-library/RESEARCH.md`

## 1. Referência da decisão

- ADR-001 §4 D1–D7 (modelagem, resolução, acesso, seed, migração, frontend, observabilidade).
- Interface congelada: `GlobalTenantConstants.GLOBAL_TENANT_ID = f6ba88bf-1de2-35af-8c1e-d47e7f56e1c0`.
- `tenant_id` permanece `NOT NULL`; global = linha canônica de tenant.

## 2. Requisitos funcionais (RF)

| ID | Requisito | Origem ADR |
|---|---|---|
| RF-01 | Existir constante `GlobalTenantConstants.GLOBAL_TENANT_ID` (UUID fixo `f6ba88bf-1de2-35af-8c1e-d47e7f56e1c0`). | D1 |
| RF-02 | Migration `V4__seed_global_tenant.sql` (tenant_db) insere tenant global idempotente (`ON CONFLICT (id) DO NOTHING`), `owner_id = GLOBAL_TENANT_ID`, `name = "Global"`, `active = true`. | D1, D5 |
| RF-03 | Migration `V9__seed_global_system_fallback.sql` (agent) insere `system_fallback` ativo para tenant global, idempotente (guard `to_regclass`, `NOT EXISTS`, `ON CONFLICT`). | D4, D5 |
| RF-04 | `PromptTemplateServiceImpl.findActiveByCode(code)` resolve tenant primeiro; se ausente, global via `TenantContext.runWithTenant(GLOBAL_TENANT_ID, …)`; se ambos ausentes, `PromptTemplateNotFoundException`. | D2 |
| RF-05 | `PromptTemplateServiceImpl.findByCodeAndVersion(code, version)` mesma cadeia (tenant → global). | D2 |
| RF-06 | `ChatServiceImpl` fallback `system_fallback`: tenant → global → `ensureFallbackPromptTemplateId(tenantId)` (local). "Tenant vence global". | D2 |
| RF-07 | `ChatSessionServiceImpl.create`: aceitar prompt existente no tenant OU no global (validação em dois passos, sem cross-tenant write). | D2 |
| RF-08 | `ChatSessionServiceImpl.resolvePromptTemplate`: tenant primeiro; se ausente, tentar global por id via `runWithTenant`. | D2 |
| RF-09 | `PromptGrantResolver.resolve` herda fallback via serviço (sem mudança de assinatura); global entra no allowlist do cliente se vinculado. | D2 |
| RF-10 | Escrita global (create/update/delete) permitida apenas se `TenantContext.getCurrentTenant().equals(GLOBAL_TENANT_ID)` E token contém `PROMPT_ADMIN`; caso contrário erro de permissão (403). | D3 |
| RF-11 | Listagem unificada retorna prompts do tenant + globais, com campo `global: boolean` derivado de `tenantId == GLOBAL_TENANT_ID`. | D3, D6 |
| RF-12 | Listagem unificada via query única `tenant_id IN (atual, global)` ordenada por `create_at DESC`, paginação server-side. | D6 |
| RF-13 | Exclusão de prompt global em uso bloqueada com `PromptInUseException` (regra existente). | D4 |
| RF-14 | `PromptTemplateDTO` ganha campo `global: boolean` (backend record + mapper + tipo TS `admin.types.ts`). | D6 |
| RF-15 | Frontend badge "Global" na listagem; desabilitar editar/excluir em globais para não-admin. | D6 |
| RF-16 | Log/métrica quando fallback global for usado (chat e API pública). | D7 |
| RF-17 | Prompts existentes coexistem; nenhuma migração de dados (V2/V6/V8 imutáveis). | D5 |

## 3. Requisitos não funcionais (NFR)

| ID | Requisito | Origem |
|---|---|---|
| NFR-01 | Isolamento: nenhuma leitura global fora de `runWithTenant`; nenhuma query global desliga filtro sem contexto explícito. | PRD RNF01 |
| NFR-02 | Performance: fallback não adiciona mais de uma consulta extra por resolução; listagem paginada server-side. | PRD RNF02 |
| NFR-03 | Compatibilidade: prompts existentes e sessões continuam funcionando sem migração. | PRD RNF03 |
| NFR-04 | Consistência: `tenant_id` permanece `NOT NULL`; global é linha canônica de tenant. | PRD RNF04 |
| NFR-05 | Segurança: apenas backend valida permissão de escrita global. | PRD RNF05 |
| NFR-06 | Observabilidade: log/métrica de fallback. | PRD RNF06 |

## 4. Invariantes

- I1: `prompt_template.tenant_id` é `NOT NULL` em todo momento.
- I2: "tenant vence global" quando ambos possuem mesmo `code`/versão ativa.
- I3: Escrita global exige `currentTenant == GLOBAL_TENANT_ID` E `PROMPT_ADMIN`.
- I4: Nenhuma leitura global fora de `runWithTenant(GLOBAL_TENANT_ID)`.
- I5: Credenciais e LLM config não são afetados (por tenant).
- I6: Exclusão de global em uso é bloqueada.

## 5. Estratégia de testes

- Unit: `PromptTemplateServiceImpl` fallback (tenant ausente → global; ambos ausentes → exception; "tenant vence global").
- Unit: guard de escrita global (403 se não admin/global).
- IT: `ChatFallbackIT` estendido para fallback global + criação técnica local.
- IT: `PromptSeedIT` adaptado para seed global.
- IT: isolamento (tenant A não vê prompts de tenant B; global visível a todos).
- IT: listagem unificada (campo `global`, ordenação, paginação).
- Frontend: badge e desabilitação de ações (component tests).

## 6. Delta (docs vivos)

- MODIFIED: `admin.types.ts` (campo `global`).
- ADDED: constante `GlobalTenantConstants`.
- ADDED: migrations `V4__seed_global_tenant.sql`, `V9__seed_global_system_fallback.sql`.
- MODIFIED: serviços listados em ADR §8.

## 7. Critérios de aceite executáveis

- `mvn -f backend/pom.xml test` verde (backend).
- `npm test` verde (frontend).
- IT: tenant novo sem prompts resolve prompt global ativo via fallback (chat).
- IT: listagem unificada retorna tenant + global com `global=true` para globais.
- IT: token sem `PROMPT_ADMIN`/tenant comum recebe 403 ao tentar escrever global.
- IT: prompts existentes permanecem após deploy (regressão).
- Frontend: badge "Global" renderizado; ações desabilitadas para não-admin.

## 8. Fora desta SPEC

- Credenciais/LLM config compartilhadas (PRD §7).
- Migração de prompts existentes.
- Auditoria detalhada (recomendada, não bloqueante).
- Nova tabela paralela ou `tenant_id` nullable.
