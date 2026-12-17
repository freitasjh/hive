# RESEARCH — Biblioteca global de prompts (super tenant)

**Data:** 2026-12-04 · **PRD:** `global-prompt-library` v2 (APROVADO, P0) · **Status:** insumo para decisão; não implementa código.  
**Dono da decisão:** `architect` (ADR) e `product-manager` (escopo/aceite). Este documento consolida análise técnica e alternativas.

---

## 1. Resumo executivo

Recomendação de insumo: **modelar "global" como uma linha canônica de tenant com UUID fixo**, mantendo `prompt_template.tenant_id NOT NULL` e reutilizando toda a infraestrutura existente (índices, filtros Hibernate, RLS lógica por tenant). Não criar tabela paralela nem tornar `tenant_id` nullable.

Consequências diretas:

- `prompt_template` continua isolado por tenant; o tenant global é apenas mais um tenant, com UUID conhecido (`GLOBAL_TENANT_ID`).
- Resolução de chat e da API pública ganha **fallback tenant → global** quando não houver prompt ativo no tenant (inclusive `system_fallback`), com regra explícita "tenant vence global" em colisão de `code`.
- Listagem unificada (tenant + global) com campo derivado `global` (boolean) para badge na UI.
- Escrita global restrita a **platform admin operando no tenant global** (`PROMPT_ADMIN` + `currentTenantId() == GLOBAL_TENANT_ID`), validado no backend.
- Seed idempotente do tenant global (e do seu `system_fallback`) por migration; prompts existentes coexistem sem migração de dados.
- Credenciais (`provider_credential`) e config LLM (`tenant_llm_config`) permanecem por tenant, intocadas.

---

## 2. Estado atual (fonte interna)

### 2.1 Modelagem e persistência

- `backend/assistant/dbupdate/.../agent/V2__create_prompt_template.sql` — tabela `prompt_template`: `tenant_id UUID NOT NULL`; `UNIQUE (tenant_id, code, version)`; índice parcial `uk_prompt_template_active_version (tenant_id, code) WHERE status='ACTIVE'`; índices por tenant.
- `backend/commons/impl/.../security/AbstractEntity.java` — `tenant_id` anotado `nullable=true` no JPA, mas o DDL é `NOT NULL` para `prompt_template`; isolamento real vem do `@Filter tenantFilter` (`tenant_id = :tenantId`).
- `backend/commons/impl/.../security/TenantListener.java` — `@PrePersist/@PreUpdate` preenche `tenantId` a partir de `TenantContext` se não informado.

### 2.2 Serviço de prompts (tenant-scoped)

- `PromptTemplateServiceImpl.java:31-36` — `create` lê `tenantId = TenantContext.getCurrentTenant()`; `existsByTenantIdAndCode`.
- `PromptTemplateServiceImpl.java:54-84` — `update` usa `findByIdAndTenantId`.
- `PromptTemplateServiceImpl.java:92-111` — `createDraft`, `activateVersion`, `deactivateVersion` tenant-scoped.
- `PromptTemplateServiceImpl.java:146-159` — `findActiveByCode`, `findByCodeAndVersion` filtram por tenant atual; lançam `PromptTemplateNotFoundException` se ausente.
- `PromptTemplateServiceImpl.java:196-221` — `findAll` e `findByTenantId` (paginação/busca/status) filtram por tenant.
- `PromptTemplateRepository.java` — todos os métodos recebem `tenantId` explícito; `@Query` filtra `p.tenantId = :tenantId`.

### 2.3 Chat

- `ChatServiceImpl.java:102` — `FALLBACK_PROMPT_CODE = "system_fallback"`.
- `ChatServiceImpl.java:160-190` — em sessão nova sem `promptTemplateId`, chama `findActiveByCode("system_fallback")`; se ausente, `ensureFallbackPromptTemplateId(tenantId)` cria registro técnico idempotente.
- `ChatServiceImpl.java:224` — `resolvePromptTemplate(sessionId, tenantId, userId)` (por id).
- `ChatSessionServiceImpl.java:61` — `create` valida prompt via `findByIdAndTenantId(promptTemplateId, tenantId)` (bloqueia prompt de outro tenant).
- `ChatSessionServiceImpl.java:96-100` — `resolvePromptTemplate` faz `findByIdAndTenantId(session.getPromptTemplateId(), tenantId)` e retorna `null` se ausente.

### 2.4 API pública

- `PromptGrantResolver.java:23-55` — `resolve` chama `findActiveByCode` / `findByCodeAndVersion` (tenant-scoped via `TenantContext`).
- `PublicChatServiceImpl.java:95` — `tenantId = TenantContext.getCurrentTenant()`; `resolve` dentro do contexto.

### 2.5 Controle de acesso

- `SecurityConstants.java:17-18` — `PROMPT_MANAGE`, `PROMPT_ADMIN` declarados.
- `SecurityTokenServiceImpl.java:182` — **todo token** recebe ambas as permissões (incluindo `PROMPT_ADMIN`).
- `PromptTemplateControllerV1.java:53-102` — todos os endpoints exigem apenas `PROMPT_MANAGE`; `PROMPT_ADMIN` não é aplicado em lugar algum.
- `PromptTemplateControllerV1.java:130-145` — `currentTenantId()` deriva do `User`/`TenantContext`.

### 2.6 Frontend

- `frontend/src/services/admin.types.ts:76-90` — `PromptTemplateDTO` sem campo `global`.
- `frontend/src/services/prompt.service.ts` — `list` chama `/prompt-templates` paginado.
- `frontend/src/modules/hive/admin/prompts/PromptsContainer.tsx` — lista, edita, exclui sem distinção de global.

### 2.7 Seed/migração

- `V6__seed_default_prompt.sql` — seed por tenant de `default_general` (limitação: não cobre tenants novos).
- `V8__remove_default_prompt_seed.sql` — remove `default_general`, introduz `system_fallback` por tenant que tinha `default_general`.
- `ChatFallbackIT.java` — prova fallback `system_fallback` e criação técnica idempotente por tenant.

---

## 3. Decisões candidatas para ADR

### D1 — Modelagem: global como tenant canônico (UUID fixo)

- **Decisão proposta:** criar constante `GLOBAL_TENANT_ID` (backend) e linha canônica na tabela `tenant` com esse UUID. Prompts globais são linhas de `prompt_template` com `tenant_id = GLOBAL_TENANT_ID`.
- **Por quê:** reutiliza `NOT NULL`, índices, `@Filter`, constraints e todo o código tenant-scoped; zero mudança de schema em `prompt_template`.
- **UUID:** recomendar `UUID.nameUUIDFromBytes("hive:global-tenant".getBytes(UTF_8))` (determinístico, documentável) ou literal reservado; migration e constante devem usar o **mesmo valor**. Candidato concreto: `3c1bc78b-1136-5847-9e8e-31b9e9ca3281`.
- **owner_id do tenant global:** `NOT NULL` no DDL; usar o próprio `GLOBAL_TENANT_ID` (self-owned) ou um usuário de sistema fixo. Recomendar self-owned para não criar usuário órfão.

### D2 — Resolução com fallback tenant → global

Semântica proposta para os dois chamadores:

1. `PromptTemplateServiceImpl.findActiveByCode(code)`:
   - tenta tenant atual; se ausente, tenta `GLOBAL_TENANT_ID` dentro de `TenantContext.runWithTenant(GLOBAL_TENANT_ID, …)`;
   - se ambos ausentes, lança `PromptTemplateNotFoundException` (comportamento atual preservado).
   - logar/metricar fallback (RNF06).
2. `PromptTemplateServiceImpl.findByCodeAndVersion(code, version)`:
   - mesma cadeia; pinned global resolvido apenas se o tenant não tiver aquela versão.
3. `ChatServiceImpl` (`system_fallback`):
   - tenta ativo no tenant; se ausente, tenta ativo global; se ausente, `ensureFallbackPromptTemplateId(tenantId)` (cria registro técnico local, comportamento atual).
   - "tenant vence global" quando ambos têm `system_fallback` ativo.
4. `PromptGrantResolver.resolve`:
   - inalterado na assinatura; herda fallback via serviço. Global entra no allowlist do cliente se vinculado.
5. `ChatSessionServiceImpl`:
   - `create`: aceitar prompt que exista **no tenant OU no global** (validação em dois passos, sem cross-tenant write).
   - `resolvePromptTemplate`: se `findByIdAndTenantId` no tenant falhar, tentar no global (via contexto) para que sessões que referenciem prompt global continuem resolvendo.

Regra de colisão: **tenant vence global** quando ambos possuem `code` (e/ou versão ativa) — prioridade explícita no serviço, não no banco.

### D3 — Acesso e permissões

- **Leitura/listagem:** tenant vê os próprios + globais (unificado), com `global=true` derivado de `tenant_id == GLOBAL_TENANT_ID`.
- **Escrita global:** permitida apenas se `currentTenantId() == GLOBAL_TENANT_ID` **E** token contém `PROMPT_ADMIN`. Validar no serviço (não só controller/UI), porque `SecurityTokenServiceImpl:182` concede `PROMPT_ADMIN` a todo token hoje.
- **Tenant admin:** mantém CRUD do próprio tenant com `PROMPT_MANAGE`, sem alteração.
- **Frontend:** desabilitar editar/excluir em itens `global` para usuários sem contexto de platform admin; backend é fonte de verdade (RNF05).

### D4 — Seed idempotente

- Tenant global criado por migration (idempotente, `ON CONFLICT (id) DO NOTHING`), sem depender de `tenant` existir (é a própria tabela).
- `system_fallback` do tenant global semeado por migration no módulo `agent`, reusando o SQL idempotente do V8 (guard `to_regclass`, `NOT EXISTS`, `ON CONFLICT`), para que o fallback de chat funcione para tenants novos.
- Prompts de negócio globais são criados pelo platform admin; **não** semear `default_general` nem migrar prompts existentes (fora de escopo).

### D5 — Migração

- `tenant/dbupdate`: nova migration (ex.: `V4__seed_global_tenant.sql`) insere tenant global.
- `assistant/dbupdate`: nova migration (ex.: `V9__seed_global_system_fallback.sql`) insere `system_fallback` para o tenant global.
- Nenhuma alteração de migrations existentes (V2, V6, V8 imutáveis); `tenant_id` permanece `NOT NULL`.

### D6 — Frontend

- Adicionar `global: boolean` ao `PromptTemplateDTO` (backend record + mapper derivado) e ao tipo TS `admin.types.ts`.
- Badge "Global" na listagem; filtro opcional "Somente globais / Somente do tenant".
- Desabilitar ações em globais para não-admin.

### D7 — Observabilidade

- Log estruturado/métrica quando fallback global for usado (chat e API pública), para não mascarar ausência de prompt tenant (risco do PRD §8).

---

## 4. Alternativas descartadas

| Alternativa | Por que descartada |
|---|---|
| `tenant_id` nullable para global | Quebra `NOT NULL`, índices e `@Filter`; exige refatoração de todas as queries; contraria RNF04/PRD RF01. |
| Tabela `global_prompt_template` separada | Duplica schema, versionamento, índices e lógica de resolução; duas fontes de verdade. |
| Replicar prompts globais em cada tenant | Inconsistência, custo de storage/sync, sem fonte única; contradiz objetivo. |
| Leitura global desligando `@Filter` sem contexto | Risco de vazamento cross-tenant; viola RNF01. |
| Delegar `PROMPT_ADMIN` a tenants comuns | Amplia superfície de escrita global; recomendado exclusivo ao super tenant. |
| Excluir global em uso | Viola FK `chat_session.prompt_template_id` (ON DELETE RESTRICT); recomendar bloqueio (`PromptInUseException`, já existente). |
| Versionar ao "excluir" global | Complexidade sem demanda; bloqueio é suficiente e consistente. |

---

## 5. Riscos técnicos

1. **Hibernate `@Filter` bloqueia leitura global em contexto de tenant:** queries com `tenant_id = GLOBAL_TENANT_ID` retornam vazio sob filtro do tenant. Mitigação: usar `TenantContext.runWithTenant(GLOBAL_TENANT_ID, …)` para leituras globais (D2).
2. **`ChatSessionServiceImpl.create` rejeita prompt global:** `findByIdAndTenantId(globalId, tenantId)` falha. Mitigação: validação em dois passos (tenant OU global) (D2).
3. **`resolvePromptTemplate` por id falha para prompt global persistido em sessão de tenant.** Mitigação: fallback para leitura global por id (D2).
4. **Colisão de `code`/versão:** global e tenant podem ter mesmo `code`; índice parcial é por tenant, então coexistem. Mitigação: regra "tenant vence global" explícita no serviço.
5. **`PROMPT_ADMIN` em todo token:** `SecurityTokenServiceImpl.java:182` concede a todos. Mitigação: enforcement adicional por `tenant == GLOBAL_TENANT_ID` no serviço (D3); opcionalmente remover do default para não-global.
6. **Paginação unificada:** mesclar dois streams ordenados por `createAt` com totais separados é não trivial. Mitigação: definir estratégia no ADR (merge em memória por página vs. query com `IN` + desabilitação controlada do filtro).
7. **Concorrência no seed global `system_fallback`:** UNIQUE `(tenant_id, code, version)` + índice parcial. Mitigação: SQL idempotente (V8) + `ON CONFLICT DO NOTHING`.
8. **Deleção de global em uso:** FK RESTRICT. Mitigação: bloquear com `PromptInUseException` (já existente).
9. **Frontend badge dependente de campo novo:** sem `global`, UI não distingue. Mitigação: adicionar campo derivado no DTO (D6).

---

## 6. Implicações de código (módulos/classes/migrations)

### Backend — assistant

- `PromptTemplateServiceImpl`: fallback em `findActiveByCode`, `findByCodeAndVersion`; escrita global guard; listagem unificada.
- `ChatServiceImpl`: cadeia de fallback para `system_fallback` (tenant → global → ensure local); métrica/log.
- `ChatSessionServiceImpl`: validação de prompt (tenant OU global); `resolvePromptTemplate` com fallback por id.
- `PromptTemplateRepository`: possivelmente novos métodos para leitura global (ou reuso via contexto).
- `PromptTemplate` domain/DTO: campo `global` (derivado) ou exposição controlada de `tenantId`.
- `PromptTemplateControllerV1`: permissão `PROMPT_ADMIN` para escrita global (ou manter `PROMPT_MANAGE` + guard no serviço); listagem unificada.

### Backend — publicapi

- `PromptGrantResolver`: herda fallback via serviço; sem mudança de assinatura.
- `PublicChatServiceImpl`: inalterado; resolve dentro de `TenantContext` existente.

### Backend — tenant

- `TenantServiceImpl`/migration: seed do tenant global.

### Frontend

- `admin.types.ts`: `global?: boolean` em `PromptTemplateDTO`.
- `PromptsContainer.tsx` / `PromptsView`: badge e desabilitação de ações.
- `prompt.service.ts`: sem mudança de rota.

### Migrations

- `tenant/dbupdate`: `V4__seed_global_tenant.sql` (ou próxima livre).
- `assistant/dbupdate`: `V9__seed_global_system_fallback.sql` (ou próxima livre).

---

## 7. Perguntas abertas

### Resolvidas (recomendação de insumo)

- **UUID fixo do tenant global:** usar fórmula determinística `nameUUIDFromBytes` ou literal reservado; migration e constante compartilham o valor.
- **Fallback para `system_fallback`:** sim, cadeia tenant → global → criação técnica local.
- **Exclusão de global em uso:** bloquear (`PromptInUseException`).
- **`PROMPT_ADMIN` exclusivo:** sim, apenas super tenant (tenant global).

### Pendentes (decisão de ADR/PM)

- **Paginação unificada:** merge por página em memória vs. query com `IN` e filtro desabilitado controladamente.
- **Delegação de admin global:** permitir `PROMPT_ADMIN` a usuários de outros tenants? Recomendação: não.
- **Auditoria de escrita global:** recomendada (log/audit), não bloqueante para MVP.
- **owner_id do tenant global:** self-owned vs. usuário de sistema.

---

## 8. Fontes

### Internas (arquivo:linha)

- `backend/assistant/impl/.../PromptTemplateServiceImpl.java` (31-36, 54-84, 92-111, 146-159, 196-221)
- `backend/assistant/impl/.../ChatServiceImpl.java` (102, 160-190, 224, 282-320)
- `backend/assistant/impl/.../ChatSessionServiceImpl.java` (61, 96-100)
- `backend/publicapi/impl/.../PromptGrantResolver.java` (23-55)
- `backend/commons/.../security/AbstractEntity.java`, `TenantListener.java`, `TenantContext.java`
- `backend/security/impl/.../SecurityTokenServiceImpl.java:182`
- `backend/commons/api-tools/.../SecurityConstants.java:17-18`
- `backend/assistant/web/.../PromptTemplateControllerV1.java:53-102, 130-145`
- `backend/assistant/dbupdate/.../V2__create_prompt_template.sql`, `V6__seed_default_prompt.sql`, `V8__remove_default_prompt_seed.sql`
- `backend/integration-test/.../ChatFallbackIT.java`
- `frontend/src/services/admin.types.ts:76-90`, `frontend/src/modules/hive/admin/prompts/PromptsContainer.tsx`

### Externas (URL + data da consulta)

1. PostgreSQL `to_regclass` (NULL em vez de erro se relação inexistente) — https://www.postgresql.org/docs/16/functions-info.html — consultado em 2026-12-04.
2. PostgreSQL `INSERT ... ON CONFLICT DO NOTHING` — https://www.postgresql.org/docs/16/sql-insert.html — consultado em 2026-12-04.
3. Hibernate filters / `@FilterDef` — https://docs.jboss.org/hibernate/orm/6.4/userguide/html_single/Hibernate_User_Guide.html#filters — consultado em 2026-12-04.
4. Java `ScopedValue` — https://docs.oracle.com/en/java/21/docs/api/java.base/java/lang/ScopedValue.html — consultado em 2026-12-04.
5. Brain (nota interna): `arquitetura/projetos/hive/agent-v6-seed-default-prompt` — seed V6 e limitação documentada (tenants novos) — consultado em 2026-12-04.

> Afirmações sobre estratégia de paginação unificada e auditoria são inferências locais (sem fonte externa) e estão marcadas como pendentes no §7.
