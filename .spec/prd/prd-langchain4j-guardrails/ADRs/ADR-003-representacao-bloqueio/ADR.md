---
status: proposed
date: 2026-11-29
decision-makers: architect (proposta); owner (Q-02 e Q-03 aceitas em 2026-11-29)
consulted: engineer; product-manager; security-engineer; sdd-architecture-board (lente read-only)
informed: owner; backend-engineer; qa-engineer
confidence: alta para a separação do veredito; média para o texto exato da mensagem genérica
prd: .spec/prd/prd-langchain4j-guardrails/PRD.md, §16 aprovado pelo owner em 2026-11-29
origin: PRD §2, §4, §6, §7, §9 (Q-02 e Q-03) e §14 (C3)
approved-by: ""
approved-at: ""
superseded-by: ""
---

# ADR-003: Veredito tipado de bloqueio, distinto de falha e resposta vazia

## 1. Context and Problem Statement

`TurnReply.Status` hoje tem apenas `ANSWERED`, `EMPTY_RESPONSE` e `FAILED`
(`backend/ai/api/src/main/java/br/com/systec/hive/ai/api/domain/TurnReply.java:45-60`).
O spike mostrou que `InputGuardrailException` e `OutputGuardrailException` chegam ao
catch como `unexpected` (`SPIKE-90min.md:44-50`, `:72-83`), de modo que um bloqueio por
política seria lido como falha de provider. A trace não tem estágio nem ID de regra
(`backend/assistant/api/src/main/java/br/com/systec/hive/assistant/api/diagnostics/ChatTrace.java:45-64`),
e o classificador só produz códigos de falha de infraestrutura
(`backend/assistant/impl/src/main/java/br/com/systec/hive/assistant/impl/diagnostics/FailureClassifier.java:54-104`).
Q-02 fixou bloqueio com veredito tipado, sem reescrita nem reprompt; Q-03 fixou que a
operação vê `stage`, `ruleId` e `reasonCode` e que usuário e API recebem mensagem
genérica. Os dois chamadores usam a mesma porta
(`backend/assistant/impl/src/main/java/br/com/systec/hive/assistant/impl/service/ChatServiceImpl.java:248`,
`backend/publicapi/impl/src/main/java/br/com/systec/hive/publicapi/impl/service/PublicChatServiceImpl.java:186`),
então um veredito divergente por fluxo quebraria a equivalência entre eles.

## 2. Decision Drivers

- Bloqueio por política não pode ser confundido com falha de provider ou resposta vazia.
- Sinal útil à operação sem prompt, output bruto ou payload do provider.
- Mesmo veredito para chat humano e API pública, sem contrato HTTP novo.
- Sem reescrita, sem reprompt e sem exposição de motivo detalhado ao destinatário final.

## 3. Considered Options

- Veredito tipado `BLOCKED`, com `stage`, `ruleId` e `reasonCode` (escolhida).
- Reaproveitar `FAILED` com um código textual junto da exceção.
- Reaproveitar `EMPTY_RESPONSE` para representar recusa.
- Sinal livre em log, sem tipo no contrato do turno.

`FAILED` foi descartada porque preserva a exceção do provider e o classificador já a
rotula como `unexpected`; `EMPTY_RESPONSE` foi descartada porque descreve resposta 200
sem texto, não decisão de política. Sinal livre foi descartado porque não dá ao
chamador um veredito equivalente e abre espaço para texto bruto no log.

## 4. Decision Outcome

Adotamos o veredito tipado `BLOCKED`, distinto de `FAILED` e `EMPTY_RESPONSE`, para
representar recusa por política nos dois chamadores, com sinal limitado a `stage`,
`ruleId` e `reasonCode` e mensagem genérica para usuário e API, porque essa é a forma
de preservar a triagem sem ler a conversa e sem transformar a recusa em falha de
provider. O veredito carrega o motivo classificado, nunca o texto avaliado.

## 5. Consequences

- Good, because operação e segurança distinguem política de infraestrutura sem ler conversa.
- Good, because os dois chamadores passam a ter o mesmo desfecho observável.
- Bad, because o novo veredito exige tratamento explícito nos dois chamadores e em seus mapeamentos de saída.
- Bad, because a mensagem genérica reduz o contexto entregue a quem foi bloqueado.
- Bad, because um falso positivo passa a aparecer como recusa explícita em vez de resposta comum.

## 6. Pros and Cons of the Options

### Veredito tipado `BLOCKED`

- Good, because separa política de falha e dá à trace campos classificados e estáveis.
- Bad, because amplia o contrato do turno e exige tratamento nos dois chamadores.

### Reaproveitar `FAILED`

- Good, because não exigiria valor novo no contrato.
- Bad, because o bloqueio continuaria rotulado como `unexpected` e a exceção carrega dados do provider.
- Bad, because Q-02 pediu veredito distinto.

### Reaproveitar `EMPTY_RESPONSE`

- Good, porque já existe e não carrega exceção.
- Bad, because descreve ausência de texto do modelo, não recusa por política.
- Bad, porque apagaria a origem da recusa na telemetria.

### Sinal livre em log

- Good, because seria rápido de observar em desenvolvimento.
- Bad, because não é veredito no contrato e diverge entre chamadores.
- Bad, because texto livre pode carregar prompt, output ou payload do provider.

## 7. Confirmation

Revisão de arquitetura sobre o contrato do turno e sobre o tratamento nos dois
chamadores. Checagem observável em nível de decisão: bloqueio por política não aparece
como `FAILED` nem `EMPTY_RESPONSE`; o sinal traz apenas os campos tipados acordados;
nenhum prompt, output bruto, payload do provider ou texto de exceção entra no sinal ou
na mensagem genérica; chat e API produzem o mesmo veredito. Casos e asserções
executáveis pertencem à SPEC, não a este registro.

## 8. Implicações para desenvolvimento

- depende-de: PRD §16; Q-02 e Q-03 aceitas pelo owner; ADR-001; ADR-002; ADR-020 e ADR-021.
- Interface congelada: `BLOCKED` é valor de veredito distinto de `ANSWERED`, `EMPTY_RESPONSE` e `FAILED`; o sinal de bloqueio contém `stage`, `ruleId` e `reasonCode` e nenhum texto bruto; a correlação existente de sessão e turno é preservada; usuário e API recebem somente mensagem genérica; nenhum prompt, output bruto ou payload do provider é exposto; nenhum contrato HTTP novo é introduzido; reescrita de input e reprompt permanecem proibidos. Alteração de qualquer item exige novo ADR.
- Dev respeitar: o tratamento do veredito é único e é aplicado nos dois chamadores da porta; a mensagem genérica não incrementa o sinal com detalhes da regra.
- Fora desta decisão: texto exato da mensagem, forma do mapeamento de saída, campos de telemetria derivados e checagens executáveis ficam na SPEC; catálogo em ADR-001; ponto de aplicação em ADR-002.

## 9. Rastreabilidade

- PRD: `.spec/prd/prd-langchain4j-guardrails/PRD.md` (§16 aprovado em 2026-11-29).
- PRD §16: owner humano, 2026-11-29; Q-02 e Q-03 respondem às reservas de texto e ação final.
- Handoff: `.spec/prd/prd-langchain4j-guardrails/ADR-HANDOFF.md:14-16`.
- Requisito ou seção de origem: PRD §2, §4, §6, §7, §9 (Q-02 e Q-03) e §14 (C3).

## 10. Desvio do PRD

Nenhum desvio. O veredito tipado e a mensagem genérica implementam as respostas do owner sem criar contrato HTTP novo.

## 11. Perguntas abertas

| ID | Pergunta | Dono |
|---|---|---|
| Q-G-03 | O texto exato da mensagem genérica ainda não foi fixado; que redação usar sem tornar a recusa uma mudança visível não avaliada? | product-manager com ux-designer |

## 12. More Information

- Estados e regra de não exposição de falha: `backend/ai/api/src/main/java/br/com/systec/hive/ai/api/domain/TurnReply.java:45-60` e `:89-112`.
- Ausência de estágio e regra na trace: `backend/assistant/api/src/main/java/br/com/systec/hive/assistant/api/diagnostics/ChatTrace.java:45-64`.
- Classificação `unexpected`: `backend/assistant/impl/src/main/java/br/com/systec/hive/assistant/impl/diagnostics/FailureClassifier.java:54-104` e `.spec/prd/prd-langchain4j-guardrails/SPIKE-90min.md:72-83`.
- Contrato de saída congelado: `.spec/adr/ADR-020-aiservice-migration/ADR.md:106-115` e `.spec/adr/ADR-021-ai-module/ADR.md:96-105`.
- Espaço de decisão C3: `.spec/prd/prd-langchain4j-guardrails/PRD.md:115-119` e `.spec/prd/prd-langchain4j-guardrails/ADR-HANDOFF.md:27-34`.
- Documentação oficial, seção Tutorial de Guardrails, não versionada, consultada em 2026-11-29; URL e data em `.spec/prd/prd-langchain4j-guardrails/RESEARCH.md:27`. Nenhuma classe de mensagem de bloqueio foi inferida da documentação; o veredito é contrato do turno, definido aqui.
