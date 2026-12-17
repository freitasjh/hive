---
status: proposed
date: 2026-11-29
decision-makers: architect (proposta); owner (Q-01 e Q-05 aceitas em 2026-11-29)
consulted: engineer; product-manager; security-engineer; sdd-architecture-board (lente read-only)
informed: owner; backend-engineer; qa-engineer
confidence: alta para a primeira fatia; média para qualquer extensão do catálogo
prd: .spec/prd/prd-langchain4j-guardrails/PRD.md, §16 aprovado pelo owner em 2026-11-29
origin: PRD §4, §6, §9 (Q-01 e Q-05) e §14 (C1)
approved-by: ""
approved-at: ""
superseded-by: ""
---

# ADR-001: Catálogo fechado de regras como autoridade da política

## 1. Context and Problem Statement

O turno do Hive classifica `ANSWERED`, `EMPTY_RESPONSE` e `FAILED`, mas não tem um
veredito de política, e a trace não registra estágio nem ID de regra
(`backend/ai/api/src/main/java/br/com/systec/hive/ai/api/domain/TurnReply.java:45-60`,
`backend/assistant/api/src/main/java/br/com/systec/hive/assistant/api/diagnostics/ChatTrace.java:45-64`).
Os dois chamadores convergem na mesma porta (`ADR-020-aiservice-migration/ADR.md:106-115`),
então uma política nomeada de forma diferente em cada fluxo quebraria a triagem sem
contrato HTTP novo. O owner fixou a primeira fatia em duas regras e recusou categoria
configurável por tenant e moderação externa (Q-01 e Q-05). Sem uma fonte única e fechada,
cada implementação poderia inventar um ID ou um limite e o sinal de operação deixaria de
ser comparável entre chat humano e API pública.

## 2. Decision Drivers

- Autoridade única para os dois chamadores, sem contrato HTTP novo.
- Identificadores estáveis para triagem sem leitura da conversa.
- Fatia mínima aceita pelo owner: nenhuma categoria por tenant e nenhum serviço externo.
- Reversibilidade: desligar a política não pode exigir mudança de contrato.

## 3. Considered Options

- Catálogo fechado em `assistant/impl`, com as duas regras nomeadas pelo owner (escolhida).
- Catálogo configurável por tenant, com categorias e limiares por cliente.
- Regras implícitas no código do gateway, sem ID público estável.
- Moderação externa, com categorias e decisão fornecidas por terceiro.

Q-01 eliminou a configuração por tenant e Q-05 eliminou a moderação externa nesta fatia.
Regras implícitas foram descartadas porque não oferecem `ruleId` estável para a trace.

## 4. Decision Outcome

Adotamos o catálogo fechado como única autoridade da política: `GR-IN-INJECTION-01` no
estágio de input e `GR-OUT-PII-01` no estágio de output, com `ruleId` e `reasonCode`
estáveis, porque essa é a fatia aceita pelo owner e a única forma de os dois chamadores
produzirem o mesmo sinal sem expor conteúdo. Nenhuma categoria é configurável por tenant
e nenhum texto é enviado a moderador externo nesta decisão.

## 5. Consequences

- Good, because a política tem uma fonte nomeada e auditável, compartilhada por chat e API.
- Good, because a ausência de configuração por tenant remove divergência de categorias entre clientes.
- Bad, because inclusão de categoria, ajuste de limite ou troca de regra exige novo ADR em vez de configuração.
- Bad, because a cobertura da fatia é deliberadamente estreita: vetores fora das duas regras não são tratados aqui.

## 6. Pros and Cons of the Options

### Catálogo fechado em `assistant/impl`

- Good, because fixa ID, estágio e código de motivo em um único lugar observável.
- Bad, because toda extensão passa por decisão arquitetural, não por painel de configuração.

### Catálogo configurável por tenant

- Good, because permitiria categorias diferentes por cliente sem código novo.
- Bad, because Q-01 recusou essa flexibilidade e ela tornaria o `ruleId` incoerente entre tenants.
- Bad, because traria limiares e texto por cliente para dentro da fronteira congelada do turno.

### Regras implícitas no código do gateway

- Good, because seria a menor mudança inicial.
- Bad, because não há `ruleId` nem `reasonCode` estáveis para a operação correlacionar.
- Bad, because duplicaria a política se um segundo proxy aparecesse fora do gateway.

### Moderação externa

- Good, because ampliaria categorias sem manter catálogo interno.
- Bad, because Q-05 não autorizou envio de texto a terceiro nesta fatia.
- Bad, porque acrescenta latência, cota, failover e risco de exposição já registrados no parecer técnico.

## 7. Confirmation

Revisão de arquitetura do catálogo e checagem observável em nível de decisão: toda
recusa por política aponta para um dos dois IDs com o estágio correspondente, nenhum
outro ID ou categoria por tenant aparece no sinal e nenhum texto segue para serviço
externo. A verificação executável, com seus casos e contagens, pertence à SPEC derivada,
não a este registro.

## 8. Implicações para desenvolvimento

- depende-de: PRD §16 aprovado; Q-01 e Q-05 aceitas pelo owner; RESEARCH §4 a §6; ADR-002 e ADR-003.
- Interface congelada: `GR-IN-INJECTION-01` pertence ao estágio `input`; `GR-OUT-PII-01` pertence ao estágio `output`; `ruleId` e `reasonCode` são imutáveis; o catálogo contém somente essas duas regras; não há categoria configurável por tenant; não há envio de prompt, output ou payload a moderador externo. Inclusão, renomeação ou alteração de regra exige novo ADR.
- Dev respeitar: o catálogo é a autoridade consultada pelos dois chamadores; identificadores de regra não podem ser derivados de texto do turno.
- Fora desta decisão: detecção, limiares, mensagem ao usuário, mapeamento de veredito e checagens executáveis ficam nos artefatos derivados; ponto de aplicação em ADR-002; representação em ADR-003.

## 9. Rastreabilidade

- PRD: `.spec/prd/prd-langchain4j-guardrails/PRD.md` (§16 aprovado em 2026-11-29).
- PRD §16: owner humano, 2026-11-29; reservas do §9 respondidas por Q-01 e Q-05.
- Handoff: `.spec/prd/prd-langchain4j-guardrails/ADR-HANDOFF.md:3-8`.
- Requisito ou seção de origem: PRD §4, §6, §9 (Q-01 e Q-05) e §14 (C1).

## 10. Desvio do PRD

Nenhum desvio. As perguntas que antes estavam abertas foram respondidas pelo owner e não alteraram o escopo aprovado.

## 11. Perguntas abertas

Nenhuma pergunta aberta. Nova categoria, limiar ou regra entra por novo ADR, não por decisão pendente neste registro.

## 12. More Information

- Origem e aprovação: `.spec/prd/prd-langchain4j-guardrails/PRD.md:5-8` e `:129-136`.
- Handoff e parecer: `.spec/prd/prd-langchain4j-guardrails/ADR-HANDOFF.md:14-16` e `:36-43`.
- Alternativas e riscos: `.spec/prd/prd-langchain4j-guardrails/RESEARCH.md:153-169` e `:189-220`.
- Leitura do código atual: `.spec/prd/prd-langchain4j-guardrails/RESEARCH.md:44-63`.
- Documentação oficial, seção Tutorial de Guardrails, não versionada, consultada em 2026-11-29; URL e data registrados em `.spec/prd/prd-langchain4j-guardrails/RESEARCH.md:27`. Sem reconsulta neste turno.
- Fontes fixadas na tag 1.19.0, classes `InputGuardrail`, `AiServices` e `GuardrailServiceBuilder`, com URL e data em `.spec/prd/prd-langchain4j-guardrails/RESEARCH.md:28-31`; nenhuma assinatura foi assumida de memória.
