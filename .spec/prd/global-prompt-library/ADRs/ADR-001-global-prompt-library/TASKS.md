<!-- scope: adr/ADR-001 -->

# TASKS — ADR-001: Biblioteca global de prompts (super tenant)

## 1. Traceability Context
- Source ADR/SPEC: `.spec/prd/global-prompt-library/ADRs/ADR-001-global-prompt-library/ADR.md` + `SPEC.md`
- Goal: implementar prompts globais via tenant canônico, fallback tenant→global, listagem unificada, gestão por platform admin.

## 2. Sprint Summary
| Phase | Task ID | Type | Priority | Risk | Complexity | Status |
|-------|---------|------|----------|------|------------|--------|
| Phase 1 | GPT-01 | Infra | P0 | Low | 2 | Todo |
| Phase 1 | GPT-02 | Infra | P0 | Low | 2 | Todo |
| Phase 2 | GPT-03 | Domain | P1 | Med | 3 | Todo |
| Phase 2 | GPT-04 | API | P1 | Med | 3 | Todo |
| Phase 2 | GPT-05 | Security | P0 | High | 3 | Todo |
| Phase 3 | GPT-06 | API | P1 | Med | 3 | Todo |
| Phase 3 | GPT-07 | API | P1 | Med | 3 | Todo |
| Phase 3 | GPT-08 | API | P2 | Low | 2 | Todo |
| Phase 4 | GPT-09 | API | P1 | Med | 3 | Todo |
| Phase 4 | GPT-10 | Frontend | P2 | Low | 2 | Todo |
| Phase 5 | GPT-11 | Test | P0 | High | 4 | Todo |
| Phase 5 | GPT-12 | Security | P1 | Med | 2 | Todo |

## 3. Dependency Graph
```mermaid
graph TD
    GPT-01 --> GPT-02
    GPT-01 --> GPT-03
    GPT-03 --> GPT-04
    GPT-04 --> GPT-05
    GPT-04 --> GPT-06
    GPT-04 --> GPT-07
    GPT-04 --> GPT-09
    GPT-09 --> GPT-10
    GPT-06 --> GPT-11
    GPT-07 --> GPT-11
    GPT-09 --> GPT-11
    GPT-05 --> GPT-12
```

## 4. Task Backlog

### Task GPT-01 — Constante global e migration do tenant canônico
- **Constraint Ref**: ADR D1, D5
- **Depends on (PLAN)**: —
- **Dependency Type**: Hard
- **Layer**: backend/tenant
- **Task Type**: Infra
- **Priority**: P0
- **Risk Level**: Low
- **Parallelizable**: No
- **Artifact**: `GlobalTenantConstants.java`, `V4__seed_global_tenant.sql`
- **Framework Detail**: Spring/Java, Flyway

#### 📝 Context & Domain Impact
- **Description**: Criar constante `GlobalTenantConstants.GLOBAL_TENANT_ID` (UUID fixo `f6ba88bf-1de2-35af-8c1e-d47e7f56e1c0`) e migration idempotente que insere tenant global (self-owned, active).
- **Domain Impact**: Fonte única do tenant global para todo o sistema.

#### 🛡️ Technical Enforcement (DO NOT IGNORE)
- **Rule**: UUID literal idêntico na constante e na migration; `ON CONFLICT (id) DO NOTHING`.
- **Failure Mode**: Divergência de UUID quebra fallback e isolamento.

#### ✅ Acceptance Criteria (BDD)
- **Scenario 1 (Success)**: Migration aplicada em banco limpo cria tenant global.
  - **Given** banco sem tenant global
  - **When** Flyway roda V4
  - **Then** tenant global existe com id fixo, active=true, owner_id=self.
- **Scenario 2 (Failure Mode - Re-run)**: Migration reexecutada não duplica.
  - **Given** tenant global já existe
  - **When** Flyway re-roda
  - **Then** sem erro e sem duplicata.
- **Scenario 3 (Edge Case - Idempotência)**: Dois boots concorrentes não quebram.
  - **Given** dois processos
  - **When** ambos executam V4
  - **Then** um vence, outro ignora.

#### 🛠️ Implementation Steps (TDD - Test First)
- [ ] `backend/tenant/impl/.../GlobalTenantConstants.java`: constante UUID.
- [ ] `backend/tenant/dbupdate/.../V4__seed_global_tenant.sql`: INSERT idempotente.
- [ ] Teste unitário da constante (valor esperado).

#### 🏁 Definition of Done (DoD)
- [ ] Constante e migration com mesmo UUID literal.
- [ ] Testes passando.

---

### Task GPT-02 — Seed global de system_fallback
- **Constraint Ref**: ADR D4, D5
- **Depends on (PLAN)**: GPT-01
- **Dependency Type**: Hard
- **Layer**: backend/assistant
- **Task Type**: Infra
- **Priority**: P0
- **Risk Level**: Low
- **Parallelizable**: No
- **Artifact**: `V9__seed_global_system_fallback.sql`
- **Framework Detail**: Flyway (agent_db)

#### 📝 Context & Domain Impact
- **Description**: Migration idempotente que insere `system_fallback` ativo para tenant global, reusando padrão V8.
- **Domain Impact**: Fallback de chat funciona para tenants novos.

#### 🛡️ Technical Enforcement (DO NOT IGNORE)
- **Rule**: Guard `to_regclass('public.tenant')`; `NOT EXISTS`; `ON CONFLICT DO NOTHING`.
- **Failure Mode**: Boot quebra se agent migrar antes do tenant.

#### ✅ Acceptance Criteria (BDD)
- **Scenario 1 (Success)**: Seed global cria system_fallback ativo.
- **Scenario 2 (Failure Mode - Ordem)**: Agent migra antes de tenant sem quebrar (guard).
- **Scenario 3 (Edge Case - Idempotência)**: Reexecução não duplica.

#### 🛠️ Implementation Steps (TDD - Test First)
- [ ] `backend/assistant/dbupdate/.../V9__seed_global_system_fallback.sql`.
- [ ] IT `PromptSeedIT` adaptado (global).

#### 🏁 Definition of Done (DoD)
- [ ] IT verde.

---

### Task GPT-03 — Leitura global via runWithTenant
- **Constraint Ref**: ADR D2, NFR-01
- **Depends on (PLAN)**: GPT-01
- **Dependency Type**: Hard
- **Layer**: backend/assistant
- **Task Type**: Domain
- **Priority**: P1
- **Risk Level**: Medium
- **Parallelizable**: No
- **Artifact**: `PromptTemplateServiceImpl` (helpers)
- **Framework Detail**: Spring, ScopedValue

#### 📝 Context & Domain Impact
- **Description**: Implementar leitura de prompt global usando `TenantContext.runWithTenant(GLOBAL_TENANT_ID, …)` em `findActiveByCode` e `findByCodeAndVersion`.
- **Domain Impact**: Base do fallback e listagem.

#### 🛡️ Technical Enforcement (DO NOT IGNORE)
- **Rule**: Toda leitura global dentro de runWithTenant; nunca desligar @Filter sem contexto.
- **Failure Mode**: Vazamento cross-tenant.

#### ✅ Acceptance Criteria (BDD)
- **Scenario 1 (Success)**: Tenant sem prompt resolve global.
- **Scenario 2 (Failure Mode - Ambos ausentes)**: Lança PromptTemplateNotFoundException.
- **Scenario 3 (Edge Case - Tenant vence)**: Se tenant tem prompt, global não é usado.

#### 🛠️ Implementation Steps (TDD - Test First)
- [ ] Testes unitários em `PromptTemplateServiceImplTest`.
- [ ] Implementar fallback em `findActiveByCode`/`findByCodeAndVersion`.

#### 🏁 Definition of Done (DoD)
- [ ] Testes verdes.

---

### Task GPT-04 — Fallback de chat system_fallback
- **Constraint Ref**: ADR D2, RF-06
- **Depends on (PLAN)**: GPT-03
- **Dependency Type**: Hard
- **Layer**: backend/assistant
- **Task Type**: API
- **Priority**: P1
- **Risk Level**: Medium
- **Parallelizable**: No
- **Artifact**: `ChatServiceImpl`
- **Framework Detail**: Spring

#### 📝 Context & Domain Impact
- **Description**: Cadeia de fallback para `system_fallback`: tenant → global → ensure local.
- **Domain Impact**: Chat de tenant novo funciona.

#### 🛡️ Technical Enforcement (DO NOT IGNORE)
- **Rule**: "Tenant vence global"; logar fallback.
- **Failure Mode**: Uso de global quando tenant tem próprio.

#### ✅ Acceptance Criteria (BDD)
- **Scenario 1 (Success)**: Tenant sem system_fallback usa global.
- **Scenario 2 (Failure Mode - Global ausente)**: Cria local técnico.
- **Scenario 3 (Edge Case - Tenant vence)**: Tenant com system_fallback não usa global.

#### 🛠️ Implementation Steps (TDD - Test First)
- [ ] Testes em `ChatServiceImplTest`.
- [ ] Implementar cadeia + métrica/log.

#### 🏁 Definition of Done (DoD)
- [ ] Testes verdes.

---

### Task GPT-05 — Guard de escrita global
- **Constraint Ref**: ADR D3, RF-10, NFR-05
- **Depends on (PLAN)**: GPT-03
- **Dependency Type**: Hard
- **Layer**: backend/assistant
- **Task Type**: Security
- **Priority**: P0
- **Risk Level**: High
- **Parallelizable**: No
- **Artifact**: `PromptTemplateServiceImpl` (create/update/delete)
- **Framework Detail**: Spring Security

#### 📝 Context & Domain Impact
- **Description**: Bloquear escrita global se não for `PROMPT_ADMIN` + tenant global.
- **Domain Impact**: Governança de prompts globais.

#### 🛡️ Technical Enforcement (DO NOT IGNORE)
- **Rule**: Guard server-side em create/update/delete.
- **Failure Mode**: Tenant comum edita global.

#### ✅ Acceptance Criteria (BDD)
- **Scenario 1 (Success)**: Platform admin cria global.
- **Scenario 2 (Failure Mode - Sem permissão)**: 403.
- **Scenario 3 (Edge Case - Admin em tenant comum)**: 403 (tenant != global).

#### 🛠️ Implementation Steps (TDD - Test First)
- [ ] Testes unitários de guard.
- [ ] Implementar guard.

#### 🏁 Definition of Done (DoD)
- [ ] Testes verdes.

---

### Task GPT-06 — ChatSession aceitar prompt global
- **Constraint Ref**: ADR D2, RF-07, RF-08
- **Depends on (PLAN)**: GPT-03
- **Dependency Type**: Hard
- **Layer**: backend/assistant
- **Task Type**: API
- **Priority**: P1
- **Risk Level**: Medium
- **Parallelizable**: Yes
- **Artifact**: `ChatSessionServiceImpl`
- **Framework Detail**: Spring

#### 📝 Context & Domain Impact
- **Description**: Validar prompt existente no tenant OU global; resolvePromptTemplate com fallback por id.
- **Domain Impact**: Sessões podem usar prompts globais.

#### 🛡️ Technical Enforcement (DO NOT IGNORE)
- **Rule**: Validação em dois passos; sem cross-tenant write.
- **Failure Mode**: Sessão perde prompt global.

#### ✅ Acceptance Criteria (BDD)
- **Scenario 1 (Success)**: Sessão criada com prompt global.
- **Scenario 2 (Failure Mode - Prompt inexistente)**: Erro.
- **Scenario 3 (Edge Case - Prompt de outro tenant)**: Rejeitado.

#### 🛠️ Implementation Steps (TDD - Test First)
- [ ] Testes em `ChatSessionServiceImplTest`.
- [ ] Implementar validação + resolve.

#### 🏁 Definition of Done (DoD)
- [ ] Testes verdes.

---

### Task GPT-07 — PromptGrantResolver herdar fallback
- **Constraint Ref**: ADR D2, RF-09
- **Depends on (PLAN)**: GPT-03
- **Dependency Type**: Soft
- **Layer**: backend/publicapi
- **Task Type**: API
- **Priority**: P2
- **Risk Level**: Low
- **Parallelizable**: Yes
- **Artifact**: `PromptGrantResolver`
- **Framework Detail**: Spring

#### 📝 Context & Domain Impact
- **Description**: Garantir que resolução de prompt na API pública herde fallback (serviço já implementa).
- **Domain Impact**: Cliente API pode usar prompts globais no allowlist.

#### 🛡️ Technical Enforcement (DO NOT IGNORE)
- **Rule**: Sem mudança de assinatura; tenant context preservado.
- **Failure Mode**: Global não resolvido na API.

#### ✅ Acceptance Criteria (BDD)
- **Scenario 1 (Success)**: Cliente com global no allowlist resolve prompt global.
- **Scenario 2 (Failure Mode - Global não no allowlist)**: Não resolve.
- **Scenario 3 (Edge Case - Tenant vence)**: Se tenant tem mesmo code, usa tenant.

#### 🛠️ Implementation Steps (TDD - Test First)
- [ ] Testes em `PromptGrantResolver`/`PublicChatServiceImpl`.
- [ ] Ajustes mínimos se necessário.

#### 🏁 Definition of Done (DoD)
- [ ] Testes verdes.

---

### Task GPT-08 — Listagem unificada backend
- **Constraint Ref**: ADR D6, RF-11, RF-12
- **Depends on (PLAN)**: GPT-03
- **Dependency Type**: Hard
- **Layer**: backend/assistant
- **Task Type**: API
- **Priority**: P1
- **Risk Level**: Medium
- **Parallelizable**: No
- **Artifact**: `PromptTemplateServiceImpl`, `PromptTemplateRepository`, `PromptTemplateDTO`
- **Framework Detail**: Spring Data JPA

#### 📝 Context & Domain Impact
- **Description**: Query unificada `tenant_id IN (atual, global)` ordenada por createAt desc; campo `global` derivado no DTO.
- **Domain Impact**: UI pode exibir badge.

#### 🛡️ Technical Enforcement (DO NOT IGNORE)
- **Rule**: Paginação server-side; não desligar @Filter sem contexto explícito (usar runWithTenant ou query nativa).
- **Failure Mode**: Vazamento ou duplicação.

#### ✅ Acceptance Criteria (BDD)
- **Scenario 1 (Success)**: Listagem retorna tenant + global com global=true para globais.
- **Scenario 2 (Failure Mode - Sem contexto)**: Falha fechada.
- **Scenario 3 (Edge Case - Paginação)**: Ordem e totais corretos.

#### 🛠️ Implementation Steps (TDD - Test First)
- [ ] Testes de repositório/serviço.
- [ ] Implementar query + DTO.

#### 🏁 Definition of Done (DoD)
- [ ] Testes verdes.

---

### Task GPT-09 — Frontend badge global
- **Constraint Ref**: ADR D6, RF-14, RF-15
- **Depends on (PLAN)**: GPT-08
- **Dependency Type**: Hard
- **Layer**: frontend
- **Task Type**: UI
- **Priority**: P2
- **Risk Level**: Low
- **Parallelizable**: Yes
- **Artifact**: `admin.types.ts`, `PromptsContainer.tsx`, `PromptsView.tsx`
- **Framework Detail**: React/TS

#### 📝 Context & Domain Impact
- **Description**: Adicionar campo `global` ao tipo TS; badge "Global"; desabilitar editar/excluir em globais para não-admin.
- **Domain Impact**: Transparência e governança na UI.

#### 🛡️ Technical Enforcement (DO NOT IGNORE)
- **Rule**: Backend é fonte de verdade; UI apenas reflete.
- **Failure Mode**: Admin não-admin edita global via UI.

#### ✅ Acceptance Criteria (BDD)
- **Scenario 1 (Success)**: Badge renderizado para globais.
- **Scenario 2 (Failure Mode - Não-admin)**: Ações desabilitadas.
- **Scenario 3 (Edge Case - Filtro)**: Filtro opcional funciona.

#### 🛠️ Implementation Steps (TDD - Test First)
- [ ] Testes de componente.
- [ ] Implementar badge e desabilitação.

#### 🏁 Definition of Done (DoD)
- [ ] Testes verdes.

---

### Task GPT-10 — Testes de integração
- **Constraint Ref**: SPEC §5
- **Depends on (PLAN)**: GPT-04, GPT-06, GPT-08
- **Dependency Type**: Hard
- **Layer**: backend/integration-test
- **Task Type**: Test
- **Priority**: P0
- **Risk Level**: High
- **Parallelizable**: No
- **Artifact**: `ChatFallbackIT`, `PromptSeedIT`, novos ITs
- **Framework Detail**: Testcontainers

#### 📝 Context & Domain Impact
- **Description**: Cobrir fallback global, isolamento, listagem unificada, guard de escrita.
- **Domain Impact**: Prova de aceite.

#### 🛡️ Technical Enforcement (DO NOT IGNORE)
- **Rule**: Suite completa verde.
- **Failure Mode**: Regressão não detectada.

#### ✅ Acceptance Criteria (BDD)
- **Scenario 1 (Success)**: Tenant novo resolve global.
- **Scenario 2 (Failure Mode - Isolamento)**: Tenant A não vê B.
- **Scenario 3 (Edge Case - Guard)**: 403 para não-admin.

#### 🛠️ Implementation Steps (TDD - Test First)
- [ ] Criar/atualizar ITs.
- [ ] Rodar suite.

#### 🏁 Definition of Done (DoD)
- [ ] ITs verdes.

---

### Task GPT-11 — Segurança: PROMPT_ADMIN
- **Constraint Ref**: ADR D3, NFR-05
- **Depends on (PLAN)**: GPT-05
- **Dependency Type**: Soft
- **Layer**: backend/security
- **Task Type**: Security
- **Priority**: P1
- **Risk Level**: Medium
- **Parallelizable**: Yes
- **Artifact**: `SecurityTokenServiceImpl` (opcional) + guard
- **Framework Detail**: Spring Security

#### 📝 Context & Domain Impact
- **Description**: Avaliar remoção de `PROMPT_ADMIN` do token default para não-global; manter guard server-side.
- **Domain Impact**: Reduz superfície de permissão.

#### 🛡️ Technical Enforcement (DO NOT IGNORE)
- **Rule**: Guard permanece mesmo se permissão concedida.
- **Failure Mode**: Bypass se permissão for suficiente.

#### ✅ Acceptance Criteria (BDD)
- **Scenario 1 (Success)**: Guard bloqueia mesmo com PROMPT_ADMIN em tenant comum.
- **Scenario 2 (Failure Mode - Token antigo)**: Guard ainda bloqueia.
- **Scenario 3 (Edge Case - Platform admin)**: Permitido.

#### 🛠️ Implementation Steps (TDD - Test First)
- [ ] Testes de guard.
- [ ] Ajuste opcional no token service.

#### 🏁 Definition of Done (DoD)
- [ ] Guard testado.

## 5. Coverage Validation
- [ ] Todos os RF mapeados para tasks.
- [ ] Sem dependências circulares.
- [ ] Sem tasks órfãs.

## 6. Plan Feedback
- SPEC delega paginação unificada (query IN) e localização da constante; tasks cobrem.
- Auditoria detalhada não bloqueante (fora do escopo).
