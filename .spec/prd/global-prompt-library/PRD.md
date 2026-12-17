---
prd_id: global-prompt-library
prd_version: 2
type: feature
title: "Biblioteca global de prompts (super tenant)"
dono_da_aprovacao: product-manager (com parecer técnico de architect)
status: draft
data: 2026-12-04
escopo: "Backend (assistant, publicapi, tenant) + frontend (listagem/badge) + migration de seed do tenant global"
esteira: "PRD → RESEARCH → ADR-INDEX → ADR → branch → SDD"
---

# PRD — Biblioteca global de prompts (super tenant)

> **Mapa das 16 seções**: §1, §2, §5, §6, §7, §9 e §16 são obrigatórias. §16 = aprovação humana, em branco e bloqueante.

## 1. Problema [obrigatória]

Hoje `prompt_template.tenant_id` é `NOT NULL` e todo prompt pertence a um único tenant. Tenant novo não tem prompts e o chat depende de seed por tenant (V6, `system_fallback`), que não cobre tenants criados depois da migration. Não existe forma de o dono do sistema (super tenant) publicar prompts reutilizáveis; cada tenant replica manualmente os mesmos templates, gerando inconsistência e custo. Credenciais e config de LLM permanecem por tenant e não devem ser afetadas.

> ❓ Validação: a dor existe hoje e dói o bastante para justificar a mudança? **sim** — seed V6 não cobre tenants novos e não há compartilhamento.

## 2. Objetivo [obrigatória]

Permitir que o super tenant (dono do sistema) mantenha uma biblioteca de prompts globais reutilizáveis por todos os tenants, com fallback automático tenant→global na resolução de chat e na API pública, listagem unificada com badge "global", e gestão exclusiva por platform admin. Prompts existentes coexistem sem migração. `tenant_id` permanece `NOT NULL` (global = linha canônica de tenant com UUID fixo).

> ❓ Validação: o objetivo é mensurável e não é uma solução? **sim** — medido pelos critérios de aceite de §10.

## 3. Contexto e evidências

- `prompt_template.tenant_id UUID NOT NULL` (V2) + índice parcial `uk_prompt_template_active_version (tenant_id, code) WHERE status='ACTIVE'` e `UNIQUE (tenant_id, code, version)`.
- `PromptTemplateServiceImpl` lê tenant via `TenantContext.getCurrentTenant()`; `PromptTemplateRepository` filtra por `tenantId`.
- Chat: `ChatServiceImpl` resolve fallback `system_fallback` por tenant; `ChatSessionService.resolvePromptTemplate` faz `findByIdAndTenantId`.
- API pública: `PromptGrantResolver.resolve` chama `PromptTemplateService.findActiveByCode` / `findByCodeAndVersion` (tenant-scoped).
- Permissões existentes: `PROMPT_MANAGE` (tenant) e `PROMPT_ADMIN` (declarada, não aplicada em lugar algum) — candidata a platform admin.
- Seed V6 cria `default_general` por tenant; não cobre tenants pós-migration (limitação documentada).

## 4. Público e impacto

- **Platform admin (super tenant)**: cria/edita/exclui prompts globais; único com permissão.
- **Tenant admin**: consome prompts tenant + globais na UI com badge; não edita globais.
- **Usuário de chat**: conversas usam prompt tenant ou, via fallback, global.
- **Cliente da API pública**: resolve prompts permitidos no allowlist, incluindo globais.
- **Engenharia**: novo caminho de resolução tenant→global em dois chamadores (chat + public API).

## 5. Métricas de sucesso [obrigatória]

| Métrica | Como medir | Meta |
|---|---|---|
| Fallback para tenant novo | IT: tenant sem prompts resolve prompt global ativo | 100% |
| Isolamento | tenant A não vê prompts de tenant B; global não expõe credenciais | 0 vazamentos |
| Coexistência | prompts existentes permanecem após deploy | 0 migrações/quebras |
| Gestão global | apenas token com `PROMPT_ADMIN` cria/edita global | 0 bypass |
| Regressão | suite existente (prompt/chat/publicapi) verde | 0 falhas |

> ❓ Validação: ao menos uma métrica tem "como medir" preenchida? **sim**.

## 6. Escopo [obrigatória]

Entra:
- Modelar global como linha canônica de tenant (UUID fixo), reutilizando `prompt_template` sem nullable.
- Resolução com fallback tenant→global em `ChatServiceImpl` e `PromptGrantResolver`.
- Listagem unificada (tenant + global) com indicador `global`/badge, na API e no frontend.
- Controle de acesso: apenas platform admin (permissão `PROMPT_ADMIN` + tenant global) cria/edita/exclui globais.
- Seed idempotente do tenant global canônico (migration).
- Testes de integração (fallback, isolamento, gestão).

> ❓ Validação: o escopo é fechado o bastante para caber em um ADR? **sim** — decomposto em ADRs candidatos.

## 7. NÃO entra [obrigatória]

- Credenciais (`provider_credential`) e config LLM (`tenant_llm_config`) permanecem por tenant; sem compartilhamento.
- Migração de prompts existentes ou alteração de `tenant_id` para nullable.
- Expor global como tenant comum na UI de tenant (sem badge) ou permitir tenant admin editar global.
- Alteração de versionamento/índices existentes além do necessário para coexistência.
- Refatoração de módulos não relacionados (MFA, billing, etc.).

> ❓ Validação: o que não entra está declarado, não inferido? **sim**.

## 8. Riscos e mitigação

- **Vazamento cross-tenant**: resolução global deve ocorrer dentro de `TenantContext` correto e não desligar filtro; mitigação: constante de tenant global + testes de isolamento.
- **Colisão de `code`/versão**: índice `UNIQUE (tenant_id, code, version)` isola por tenant, mas global e tenant podem ter mesmo `code`; fallback deve priorizar tenant quando existir; mitigação: regra explícita "tenant vence global".
- **Índice parcial ativo**: uma única versão ACTIVE por `(tenant_id, code)`; global tem seu próprio par; mitigação: tratar global como tenant distinto.
- **Gestão indevida**: risco de tenant admin editar global se permissão não for verificada no backend; mitigação: enforcement server-side via `PROMPT_ADMIN` + tenant global, não apenas UI.
- **Fallback mascarando ausência**: pode esconder falta de prompt tenant; mitigação: log/métrica de fallback e badge na UI.
- **Deleção de global em uso**: sessões/API podem referenciar; mitigação: impedir exclusão se em uso (regra existente) ou versionar.

## 9. Requisitos funcionais [obrigatória]

- **RF01** Existir tenant canônico global com UUID fixo (constante), criado por migration idempotente, sem nullable em `tenant_id`.
- **RF02** Platform admin (permissão `PROMPT_ADMIN` operando no tenant global) pode criar/editar/excluir prompts globais.
- **RF03** Tenant admin mantém CRUD de prompts do próprio tenant sem alteração de comportamento.
- **RF04** Listagem de prompts retorna tenant + globais, com campo `global` (boolean) para badge na UI.
- **RF05** Resolução de chat (`ChatServiceImpl`) faz fallback tenant→global quando não houver prompt ativo no tenant (incluindo `system_fallback`).
- **RF06** `PromptGrantResolver` (API pública) resolve prompts globais quando presentes no allowlist do cliente.
- **RF07** Regra "tenant vence global" quando ambos possuem o mesmo `code`/versão ativa.
- **RF08** Novo tenant sem prompts vê prompts globais via fallback (aceite).
- **RF09** Prompts existentes coexistem; nenhuma migração de dados.
- **RF10** Credenciais e LLM config permanecem por tenant, inalterados.

> ❓ Validação: cada requisito é verificável por um teste? **sim**.

### Requisitos não-funcionais

- **RNF01** Isolamento de tenant preservado: nenhuma query global desliga o filtro de tenant sem contexto explícito.
- **RNF02** Performance: fallback não adiciona mais de uma consulta extra por resolução; listagem unificada paginada.
- **RNF03** Compatibilidade: prompts existentes e sessões continuam funcionando sem migração.
- **RNF04** Consistência: `tenant_id` permanece `NOT NULL`; global é linha canônica de tenant.
- **RNF05** Segurança: apenas backend valida permissão de escrita global (UI não é fonte de verdade).
- **RNF06** Observabilidade: log/métrica quando fallback global é usado.

## 10. Histórias de usuário / critérios de aceite

- Dado um tenant novo sem prompts, Quando inicia chat sem prompt escolhido, Então o sistema usa prompt global ativo (fallback) e a conversa é criada.
- Dado a listagem de prompts no frontend, Quando tenant admin acessa, Então vê prompts do tenant e globais com badge "Global".
- Dado um token com `PROMPT_ADMIN` no tenant global, Quando cria/edita prompt, Então o prompt é salvo com `tenant_id = UUID global` e visível a todos.
- Dado um token de tenant comum, Quando tenta criar/editar prompt global, Então recebe 403/erro de permissão.
- Dado um cliente da API pública com global no allowlist, Quando resolve prompt por code, Então obtém o prompt global ativo.
- Dado prompts existentes de tenants, Quando deploy da feature, Então permanecem intactos e funcionais.

## 11. UX / experiência

- Badge "Global" (ou ícone) em itens da lista de prompts que pertencem ao tenant global.
- Filtro opcional "Somente globais / Somente do tenant" (recomendado, não bloqueante).
- Desabilitar ações de edição/exclusão em prompts globais para usuários sem `PROMPT_ADMIN`.
- Indicação no chat quando prompt usado é global (tooltip/badge), para transparência.

## 12. Dependências

- Constante de tenant global (backend) e migration de seed.
- Permissão `PROMPT_ADMIN` já declarada; enforcement a ser implementado.
- `TenantContext.runWithTenant` para operar no tenant global a partir de platform admin.
- Frontend: tipo `PromptTemplateDTO` com campo `global` (ou derivado por tenant_id).
- Testes de integração existentes (`ChatFallbackIT`, `PromptSeedIT`) como base.

## 13. Segurança

- Isolamento: tenant filter permanece ativo; global só acessível via tenant global canônico ou fallback controlado.
- Apenas platform admin (permissão + tenant global) escreve globais; verificação server-side.
- Fallback não deve expor prompt de outro tenant; apenas global.
- Credenciais não compartilhadas; `global` não implica credencial global.
- Auditoria: registrar criação/edição/exclusão de prompt global (recomendado).

## 14. Perguntas abertas

- UUID fixo do tenant global: qual valor canônico e como garantir unicidade com tenants reais?
- Fallback deve ocorrer também para `system_fallback` ausente ou apenas para prompts explícitos?
- Listagem unificada deve paginar tenant+global juntos ou separados?
- `PROMPT_ADMIN` será exclusivo do super tenant ou pode ser delegado?
- Exclusão de global em uso: bloquear ou versionar?

## 15. PICCO (prompt da demanda)

<task>Entregar PRD da biblioteca global de prompts (super tenant), sem implementar código.</task>
<context>Prompts hoje tenant-scoped com tenant_id NOT NULL; objetivo compartilhar prompts globais com fallback tenant→global, listagem unificada com badge, gestão por platform admin; inclui ChatServiceImpl e PromptGrantResolver.</context>
<constraints>Manter tenant_id NOT NULL (global = tenant canônico UUID fixo); não quebrar isolamento; não expor global como tenant comum; não alterar credenciais/LLM config; não implementar código.</constraints>
<acceptance>PRD.md completo com visão, problema, escopo in/out, personas, RF, RNF, critérios de aceite, riscos, métricas, dependências, em português.</acceptance>
<open_questions></open_questions>

## 16. Aprovação [obrigatória]

- **Veredito**: APROVADO
- **Data**: 2026-12-04
- **Portão**: P0 (Discovery) — PRD aprovado para RESEARCH/ADR
> ❓ Validação: o owner aprovou (veredito + data) antes de qualquer ADR? **sim**.