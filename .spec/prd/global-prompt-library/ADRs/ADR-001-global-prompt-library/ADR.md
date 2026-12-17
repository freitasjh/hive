---
status: approved
date: 2026-12-04
decision-makers: architect (proposta); product-manager (escopo/aceite); owner (aprovação PRD §16)
consulted: engineer; security-engineer; qa-engineer; sdd-architecture-board (lente read-only)
informed: owner; backend-engineer; frontend-engineer; qa-engineer
confidence: alta para modelagem/fallback/acesso; média para paginação unificada e auditoria (inferências locais)
prd: .spec/prd/global-prompt-library/PRD.md, §16 aprovado em 2026-12-04
origin: PRD §2, §6, §9 (RF01–RF10), §13, §14; RESEARCH §3–§7
approved-by: "owner"
approved-at: "2026-12-04"
superseded-by: ""
---

# ADR-001: Biblioteca global de prompts via tenant canônico (UUID fixo), fallback tenant→global e gestão por platform admin

## 1. Context and Problem Statement

`prompt_template.tenant_id` é `NOT NULL` e todo prompt pertence a um único tenant. Tenant novo não tem prompts e o chat depende de seed por tenant (`system_fallback`, V8), que não cobre tenants criados depois da migration. Não existe forma de o dono do sistema publicar prompts reutilizáveis; cada tenant replica manualmente os mesmos templates. Credenciais e config de LLM permanecem por tenant e não devem ser afetadas.

O objetivo é permitir que o super tenant mantenha uma biblioteca de prompts globais reutilizáveis por todos os tenants, com fallback automático tenant→global na resolução de chat e na API pública, listagem unificada com badge "global", e gestão exclusiva por platform admin. Prompts existentes coexistem sem migração; `tenant_id` permanece `NOT NULL` (global = linha canônica de tenant com UUID fixo).

Fontes internas: `PromptTemplateServiceImpl` (31-36, 54-84, 92-111, 146-159, 196-221), `ChatServiceImpl` (102, 160-190, 224, 277-322), `ChatSessionServiceImpl` (61, 96-100), `PromptGrantResolver` (23-55), `SecurityTokenServiceImpl:182`, `PromptTemplateControllerV1:53-102,130-145`, migrations V2/V6/V8.

## 2. Decision Drivers

- `tenant_id` permanece `NOT NULL`; global é linha canônica de tenant, não nullable nem tabela paralela (RNF04, PRD RF01).
- Reutilizar infraestrutura existente (índices, `@Filter`, constraints) sem refatoração de schema em `prompt_template`.
- Isolamento de tenant preservado: nenhuma query global desliga o filtro sem contexto explícito (RNF01).
- Fallback não adiciona mais de uma consulta extra por resolução (RNF02).
- Prompts existentes e sessões continuam funcionando sem migração (RNF03).
- Apenas backend valida permissão de escrita global (RNF05).
- Observabilidade: log/métrica quando fallback global é usado (RNF06).
- Gestão exclusiva por platform admin; tenant admin não edita global (PRD RF02/RF03).

## 3. Considered Options

- **A. Global como tenant canônico (UUID fixo)** — reutiliza `prompt_template` e toda infra tenant-scoped; zero mudança de schema (escolhida).
- **B. `tenant_id` nullable para global** — quebra `NOT NULL`, índices e `@Filter`; exige refatoração de todas as queries.
- **C. Tabela `global_prompt_template` paralela** — duplica schema, versionamento, índices e lógica de resolução; duas fontes de verdade.
- **D. Replicar prompts globais em cada tenant** — inconsistência, custo de storage/sync, sem fonte única.
- **E. Leitura global desligando `@Filter` sem contexto** — risco de vazamento cross-tenant.
- **F. Delegar `PROMPT_ADMIN` a tenants comuns** — amplia superfície de escrita global.

## 4. Decision Outcome

Adotamos a **Opção A**: "global" é um tenant canônico com UUID fixo (`GLOBAL_TENANT_ID`). Prompts globais são linhas de `prompt_template` com `tenant_id = GLOBAL_TENANT_ID`. A resolução ganha fallback tenant→global com regra "tenant vence global"; a listagem é unificada; a escrita global é restrita a platform admin. Sub-decisões:

### D1 — Modelagem: tenant canônico (UUID fixo)

- Constante backend `GlobalTenantConstants.GLOBAL_TENANT_ID = UUID.nameUUIDFromBytes("hive:global-tenant".getBytes(UTF_8))` = **`f6ba88bf-1de2-35af-8c1e-d47e7f56e1c0`**.
- Migration e constante compartilham o **mesmo valor literal** (não recalcular em runtime no SQL; o SQL usa o literal).
- Linha canônica na tabela `tenant` com esse UUID, criada por migration idempotente (`ON CONFLICT (id) DO NOTHING`).
- `owner_id` do tenant global = **self-owned** (`owner_id = GLOBAL_TENANT_ID`), evitando usuário de sistema órfão.
- `name = "Global"`, `active = true`.
- Nenhuma alteração em `prompt_template`: `tenant_id NOT NULL` preservado; global é apenas mais um tenant.

### D2 — Resolução com fallback tenant → global

Semântica para os dois chamadores:

1. `PromptTemplateServiceImpl.findActiveByCode(code)`:
   - tenta tenant atual; se ausente, tenta `GLOBAL_TENANT_ID` via `TenantContext.runWithTenant(GLOBAL_TENANT_ID, …)`;
   - se ambos ausentes, lança `PromptTemplateNotFoundException` (comportamento atual preservado);
   - logar/metricar fallback (RNF06).
2. `PromptTemplateServiceImpl.findByCodeAndVersion(code, version)`:
   - mesma cadeia; versão pinned global resolvida apenas se o tenant não tiver aquela versão.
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

- Leitura/listagem: tenant vê os próprios + globais (unificado), com `global=true` derivado de `tenant_id == GLOBAL_TENANT_ID`.
- Escrita global: permitida apenas se `currentTenantId() == GLOBAL_TENANT_ID` **E** token contém `PROMPT_ADMIN`. Validar no serviço (não só controller/UI), porque `SecurityTokenServiceImpl:182` concede `PROMPT_ADMIN` a todo token hoje.
- Tenant admin: mantém CRUD do próprio tenant com `PROMPT_MANAGE`, sem alteração.
- `PROMPT_ADMIN` **não delegável** a tenants comuns nesta decisão (exclusivo ao super tenant).
- Frontend: desabilitar editar/excluir em itens `global` para usuários sem contexto de platform admin; backend é fonte de verdade (RNF05).

### D4 — Seed idempotente

- Tenant global criado por migration (idempotente, `ON CONFLICT (id) DO NOTHING`).
- `system_fallback` do tenant global semeado por migration no módulo `agent`, reusando o SQL idempotente do V8 (guard `NOT EXISTS`, `ON CONFLICT`), para que o fallback de chat funcione para tenants novos.
- Prompts de negócio globais são criados pelo platform admin; **não** semear `default_general` nem migrar prompts existentes (fora de escopo).
- Exclusão de global em uso: **bloquear** com `PromptInUseException` (já existente), sem versionamento.

### D5 — Migração

- `tenant/dbupdate`: nova migration `V4__seed_global_tenant.sql` insere tenant global.
- `assistant/dbupdate`: nova migration `V9__seed_global_system_fallback.sql` insere `system_fallback` para o tenant global.
- Nenhuma alteração de migrations existentes (V2, V6, V8 imutáveis); `tenant_id` permanece `NOT NULL`.
- Migration do assistant não depende da tabela `tenant` (sem FK); idempotência via `NOT EXISTS` + `ON CONFLICT`.

### D6 — Frontend e listagem

- Adicionar `global: boolean` ao `PromptTemplateDTO` (backend record + mapper derivado de `tenantId == GLOBAL_TENANT_ID`) e ao tipo TS `admin.types.ts`.
- Badge "Global" na listagem; filtro opcional "Somente globais / Somente do tenant".
- Desabilitar ações em globais para não-admin.
- Listagem unificada via **query única** com `tenant_id IN (atual, global)` ordenada por `create_at DESC`, com `global` derivado; paginação server-side (sem mesclagem por página em memória).

### D7 — Observabilidade

- Log estruturado/métrica quando fallback global for usado (chat e API pública), para não mascarar ausência de prompt tenant (risco PRD §8).
- Auditoria de escrita global: recomendada (log/audit), não bloqueante para MVP.

## 5. Consequences

- Good, because reutiliza `NOT NULL`, índices, `@Filter` e código tenant-scoped; zero mudança de schema em `prompt_template`.
- Good, because tenant novo passa a resolver prompt global ativo via fallback (aceite PRD §10).
- Good, because "tenant vence global" é explícito e evita surpresa em colisão de `code`.
- Good, because escrita global é validada no backend por `PROMPT_ADMIN` + tenant global, não só UI.
- Bad, because `PROMPT_ADMIN` concedido a todo token hoje exige guard adicional por tenant (risco mitigado em D3).
- Bad, because query unificada com `IN` exige método de repositório que não dependa do `@Filter` (native query ou disable controlado) — decisão de implementação na SPEC.
- Bad, because global em uso não pode ser excluído (FK RESTRICT) — bloqueio, não versionamento.
- Neutral, because prompts existentes coexistem sem migração (RNF03).

## 6. Pros and Cons of the Options

### A. Global como tenant canônico (escolhida)
- Good: zero mudança de schema; reuso de índices/constraints/`@Filter`; fonte única.
- Bad: requer constante compartilhada e disciplina de `runWithTenant` para leituras globais.

### B. `tenant_id` nullable
- Good: modelo "global" explícito.
- Bad: quebra `NOT NULL`, índices e `@Filter`; refatoração ampla; contraria RNF04.

### C. Tabela paralela
- Good: isolamento físico.
- Bad: duplica schema/versionamento/índices; duas fontes de verdade.

### D. Replica por tenant
- Good: leitura simples.
- Bad: inconsistência, custo, sem fonte única.

### E. Desligar `@Filter` sem contexto
- Good: leitura global trivial.
- Bad: risco de vazamento cross-tenant; viola RNF01.

### F. Delegar `PROMPT_ADMIN`
- Good: flexibilidade.
- Bad: amplia superfície de escrita global; recomendado exclusivo ao super tenant.

## 7. Confirmation

Revisão de arquitetura: (1) toda leitura global ocorre dentro de `TenantContext.runWithTenant(GLOBAL_TENANT_ID, …)`; (2) "tenant vence global" quando ambos possuem `code`/versão ativa; (3) escrita global exige `currentTenantId() == GLOBAL_TENANT_ID` **E** `PROMPT_ADMIN`; (4) `global` derivado de `tenant_id == GLOBAL_TENANT_ID` no DTO; (5) migration idempotente e prompts existentes intactos. A verificação executável, com casos e contagens, pertence à SPEC derivada, não a este registro.

## 8. Implicações para desenvolvimento

- **depende-de**: PRD §16 aprovado (2026-12-04); RESEARCH §3–§7; `TenantContext.runWithTenant`; constante `GlobalTenantConstants.GLOBAL_TENANT_ID`; migrations V4 (tenant) e V9 (assistant).

- **Interface congelada**:
  - `GlobalTenantConstants.GLOBAL_TENANT_ID = f6ba88bf-1de2-35af-8c1e-d47e7f56e1c0` (UUID), calculado por `UUID.nameUUIDFromBytes("hive:global-tenant".getBytes(UTF_8))`; migration e constante usam o mesmo literal.
  - Tenant global: `id = GLOBAL_TENANT_ID`, `owner_id = GLOBAL_TENANT_ID`, `name = "Global"`, `active = true`; seed idempotente (`ON CONFLICT (id) DO NOTHING`).
  - Fallback de chat: cadeia `findActiveByCode("system_fallback")` tenant → global (via `runWithTenant`) → `ensureFallbackPromptTemplateId(tenantId)` (local); "tenant vence global".
  - `findActiveByCode(code)` e `findByCodeAndVersion(code, version)`: tenant primeiro, global via `runWithTenant` se ausente; `PromptTemplateNotFoundException` se ambos ausentes.
  - Escrita global: guard no serviço — `TenantContext.getCurrentTenant().equals(GLOBAL_TENANT_ID)` **E** permissão `PROMPT_ADMIN`; caso contrário erro de permissão (403).
  - `ChatSessionServiceImpl.create`: aceitar prompt existente no tenant **ou** no global (validação em dois passos).
  - `ChatSessionServiceImpl.resolvePromptTemplate`: tenant primeiro; se ausente, tentar global por id via `runWithTenant`.
  - DTO `PromptTemplateDTO` ganha campo `global: boolean` (derivado de `tenantId == GLOBAL_TENANT_ID`); tipo TS `admin.types.ts` idem.
  - Listagem unificada: query com `tenant_id IN (atual, global)` ordenada por `create_at DESC`, paginação server-side.
  - Migration `V4__seed_global_tenant.sql` (tenant) e `V9__seed_global_system_fallback.sql` (assistant); V2/V6/V8 imutáveis.
  - `tenant_id` permanece `NOT NULL` em `prompt_template`; nenhuma tabela paralela.

- **Dev respeitar**: nenhuma leitura global fora de `runWithTenant`; nenhuma escrita global sem guard server-side; credenciais/LLM config permanecem por tenant; não expor global como tenant comum sem badge.

- **Fora desta decisão**: detecção/limiares de fallback, mensagem ao usuário, mapeamento de veredito e checagens executáveis ficam nos artefatos derivados (SPEC/TASKS); ponto de aplicação em `ChatServiceImpl`/`PromptGrantResolver`; representação de badge no frontend; auditoria detalhada (recomendada, não bloqueante).

## 9. Rastreabilidade

- PRD: `.spec/prd/global-prompt-library/PRD.md` (§16 aprovado em 2026-12-04).
- RESEARCH: `.spec/prd/global-prompt-library/RESEARCH.md` (§3–§7).
- ADR-INDEX: `.spec/prd/global-prompt-library/ADR-INDEX.md`.
- Fontes de código: RESEARCH §8 (arquivo:linha).
- Brain: `arquitetura/projetos/hive/global-prompt-library-research`.

## 10. Desvio do PRD

Nenhum desvio. As perguntas abertas do PRD §14 foram respondidas no ADR (UUID, fallback para `system_fallback`, exclusão, delegação, paginação, auditoria, owner_id) sem alterar escopo aprovado. Inferências locais (paginação unificada via `IN`, auditoria não bloqueante) estão marcadas como tais no RESEARCH §7/§8 e aqui (confidence: média).

## 11. Perguntas abertas

Nenhuma pergunta bloqueante. Itens delegados à SPEC: (a) desabilitar `@Filter` vs. query nativa para a listagem unificada; (b) formato exato da métrica de fallback; (c) localização final da constante `GlobalTenantConstants`. Novas categorias, limiares ou regras entram por novo ADR.

## 12. More Information

- Origem e aprovação: `.spec/prd/global-prompt-library/PRD.md:5-8` e `:161-166`.
- Alternativas e riscos: `.spec/prd/global-prompt-library/RESEARCH.md:135-160`.
- Leitura do código atual: `.spec/prd/global-prompt-library/RESEARCH.md:23-72`.
- Fontes externas (URL + data): RESEARCH §8 (PostgreSQL `to_regclass`, `ON CONFLICT`, Hibernate filters, Java `ScopedValue`).
- Brain (nota interna): `arquitetura/projetos/hive/global-prompt-library-research`.
