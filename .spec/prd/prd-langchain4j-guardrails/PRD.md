# PRD: Guardrails de input/output no turno langchain4j

## 1. Cabeçalho

- Status: approved
- Decisor: owner do produto Hive
- Aprovador: owner humano (E1/E2 e aprovação explícita em 2026-11-29)
- Data: 2026-11-29
- Release alvo: a definir após RESEARCH/ADR
- Fontes: afirmações E1/E2 do owner em 2026-11-29; evidências locais em §4; fontes externas a consolidar no RESEARCH

## 2. Contexto e objetivo

O turno do Hive classifica `ANSWERED`, `EMPTY_RESPONSE` e `FAILED` (`backend/ai/api/.../domain/TurnReply.java:45-60`), mas não distingue violação de política de falha de provider. A trace registra tamanhos, tokens e falha, sem estágio nem ID de política (`backend/assistant/api/.../diagnostics/ChatTrace.java:45-64`). O owner afirmou que os afetados são o usuário do chat e o cliente da API pública (E1), e que o escopo cobre input e output (E2). Categorias e semântica de bloqueio foram respondidas em §9/§14; o texto exato da mensagem genérica segue com UX antes do ADR que o definir.

- Métrica de sucesso: cobertura de vereditos de guardrail por turno, de 0% inferido em 2026-11-29 para 100% em 7 dias após rollout; taxa de violação por estágio/política passa a ter baseline em 7 dias de sombra; 0 bloqueios indevidos confirmados em canário.
- Sinal de rollback: qualquer bloqueio indevido confirmado em canário, ou ausência do sinal de violação em 2 turnos consecutivos de teste; desligar a política e voltar ao comportamento atual sem deploy, com prazo imediato.

## 3. Não-goals e fora de escopo

- Não criar categorias além das duas aprovadas em §9/§14; limiares e texto exato da mensagem ficam para ADR/SPEC.
- Não atualizar LangChain4j, adicionar starter, criar contrato HTTP, tocar MFA, introduzir RAG/tools ou reescrever prompt.
- Não renomear `ChatTurnGateway`, `TurnReply` ou `AssistantDefault`; não mudar `seedMemory`, lock por sessão ou medição de prompt sem ADR.
- Não enviar texto do usuário a moderação externa sem HITL específico.
- Reconsiderar quando §9 for respondido ou quando RESEARCH mostrar que 1.19.0 não cobre a política sem upgrade.

## 4. Evidência e oportunidade-alvo

Oportunidade-alvo: OPERADOR E USUÁRIO precisam distinguir recusa por política de falha de provider, sem ler a conversa.

| Oportunidade | Fonte | Data | Sinal observado |
|---|---|---|---|
| Veredito explícito de input/output | `backend/assistant/impl/.../AssistantTurnGateway.java:170-175` | 2026-11-29 | Builder atual só liga `chatModel` e `chatMemoryProvider` |
| Bloqueio distinto de falha | `backend/ai/api/.../domain/TurnReply.java:45-60` | 2026-11-29 | Estados existentes não incluem violação de política |
| Sinal auditável sem texto bruto | `backend/assistant/api/.../diagnostics/ChatTrace.java:45-64` | 2026-11-29 | Trace não tem estágio nem ID de política |
| Compatibilidade com os dois chamadores | `.spec/adr/ADR-020-aiservice-migration/ADR.md:106-115` | 2026-11-21 | Porta e envelope congelados |
| API pinada sem starter | `backend/provider/langchain4j/pom.xml:38-57` | 2026-11-29 | Dependências 1.19.0 fixadas no reactor |
| Separação de validação de contrato e política | `backend/publicapi/impl/.../PublicChatServiceImpl.java:77-79` | 2026-11-29 | API pública já valida `role=system` e tamanho |

## 5. Premissas e testes

| ID | Premissa | Categoria | Teste | Critério de parada | Responsável | Status |
|---|---|---|---|---|---|---|
| PRE-01 | Bloqueio de input/output é desejado para usuário do chat e API pública | desejabilidade | Confirmação E1/E2 do owner | Owner retira um dos afetados ou o bloqueio | owner | validada |
| PRE-02 | LangChain4j 1.19.0 cobre a política sem upgrade | técnica | Spike de 90 min com `ChatModel` falso | API exige upgrade ou exceção incompatível | engineer | aberta |
| PRE-03 | Sinal sem texto bruto basta para triagem | privacidade | Revisão de segurança e formato da telemetria | Operador exige payload bruto sem redação aprovada | security-engineer | aberta |
| PRE-04 | Chat humano e API pública devem convergir no veredito | negócio | Mapa dos dois chamadores + RF-04 | Owner exclui um dos fluxos | product-manager | aberta |
| PRE-05 | Falsos positivos são toleráveis em sombra | negócio | 7 dias em sombra com canário | Bloqueio indevido confirmado | QA + product-manager | aberta |
| PRE-06 | A política pode ser desligada sem deploy | operacional | Exercício de rollback RF-07 | Rollback depende de deploy | operação | aberta |

## 6. Requisitos

| ID | História | Critério observável | Prioridade | Motivo | Origem | Risco |
|---|---|---|---|---|---|---|
| RF-01 | Usuário do chat precisa que input proibido não chegue ao modelo | Texto que viola input policy gera veredito de bloqueio e nenhuma resposta do modelo | alta | E2 | E1/E2 + `RESEARCH.md:92` | Falso positivo |
| RF-02 | Cliente da API pública precisa que output proibido não seja entregue | Output que viola policy gera veredito de bloqueio e não é entregue | alta | E2 | E1/E2 + `RESEARCH.md:92` | Bloqueio de resposta válida |
| RF-03 | Operador precisa classificar bloqueio sem ler conversa | Telemetria traz estágio, ID da política e correlação com sessão/turno | alta | Dor observada | `TurnReply.java:45-60`, `ChatTrace.java:45-64` | Taxonomia sem aprovação |
| RF-04 | Os dois chamadores precisam do mesmo veredito | Chat humano e API pública produzem veredito equivalente, sem contrato HTTP novo | alta | E1 | `ADR.md:106-115`, `PublicChatServiceImpl.java:167-170` | Divergência entre chamadores |
| RF-05 | Segurança precisa que o sinal não exponha conteúdo | Nenhum sinal/log traz prompt, output bruto ou payload do provider | alta | Privacidade | `TurnReply.java:90-112` | Perda de triagem |
| RF-06 | Time precisa manter a plataforma pinada | Versão permanece 1.19.0 e nenhum starter é adicionado | alta | Restrição aprovada | `pom.xml:38-57`, `ADR.md:33,114` | Inviabilidade sem upgrade |
| RF-07 | Operação precisa desligar a política sem deploy | Política desativada faz novos turnos voltarem ao comportamento atual | média | Rollback | PRE-06 | Rollback custoso |

Decisões de produto que não viraram requisito: Q-01..Q-05 foram respondidas em §9/§14 e registradas como decisão humana, sem criar RF novo; limiares e detalhes de mensagem ficam para ADR/SPEC.

## 7. UX/design

- Sem tela nesta rodada.
- Texto de bloqueio e tom dependem de decisão com dono em §9; se virarem mudança visível, exige parecer de UX antes do ADR que os definir.

## 8. Dependências, desvios e ADRs

Dependências: LangChain4j 1.19.0 pinado, `AssistantDefault`, `AbstractLangChain4jTurnGateway`, telemetria existente, dois chamadores (`ChatServiceImpl` e `PublicChatServiceImpl`), ADR-020 e ADR-021.

ADRs relacionados: ADR-020, ADR-021 e três ADRs candidatos deste PRD (catálogo, ponto de aplicação, representação do bloqueio).

### Desvios

Nenhum desvio.

## 9. Perguntas abertas

| ID | Pergunta | Dono | Prazo | Resposta | Data |
|---|---|---|---|---|---|
| Q-01 | Quais categorias entram na primeira fatia? | product-manager + security-engineer | antes do ADR do catálogo | Primeira fatia: `GR-IN-INJECTION-01` (injeção no input) e `GR-OUT-PII-01` (PII/segredo no output); sem categoria configurável por tenant. | 2026-11-29 |
| Q-02 | Bloqueio, reescrita ou apenas sinalização? | owner | antes do ADR do bloqueio | Bloquear com veredito tipado; sem reescrita e sem reprompt na primeira fatia. | 2026-11-29 |
| Q-03 | Quem vê o motivo e com que texto? | product-manager | antes do ADR do bloqueio | Operação vê `stage + ruleId + reasonCode` sem texto bruto; usuário/API recebem mensagem genérica de bloqueio, sem detalhe da política. | 2026-11-29 |
| Q-04 | API de guardrails 1.19.0 é aceitável sendo experimental? | owner + engineer | antes do ADR do ponto de aplicação | Aceitar API experimental 1.19.0 somente com pin, builder na classe concreta, sem anotações em `ai/api`, `maxRetries(0)` e IT de caracterização; upgrade exige novo ADR. | 2026-11-29 |
| Q-05 | Texto do usuário pode sair para moderação externa? | owner + security-engineer | somente se alternativa C for considerada | Não enviar texto do usuário a moderação externa nesta fatia. | 2026-11-29 |

## 10. Aprovação

- Aprovado por: owner humano
- Data: 2026-11-29

## 11. Histórias de usuário

- Usuário do chat: **Dado** input ou output que viola política, **Quando** envia/recebe o turno, **Então** não recebe conteúdo proibido e o desfecho é observável.
- Cliente da API pública: **Dado** a mesma violação, **Quando** chama `complete`, **Então** obtém o mesmo veredito do fluxo humano, sem contrato HTTP novo.
- Operador/segurança: **Dado** um turno bloqueado, **Quando** consulta a telemetria, **Então** vê estágio e política sem ler a conversa.

## 12. Segurança

RF-05 veda prompt, output bruto e payload do provider no sinal. Preservar rejeição de `role=system` e não tocar MFA. Envio a serviço externo exige HITL. Revisão de segurança deve cobrir fail-open/fail-close do moderador se alternativa C entrar.

## 13. Riscos e mitigação

| Risco | Mitigação |
|---|---|
| Métrica de prompt descrever prompt antigo após reescrita | Spike K-G1 + IT de paridade |
| Violação rotulada como falha de provider | Veredito tipado em ADR próprio |
| Retries aninhados | `maxRetries(0)` inicial + IT de contagem de chamadas |
| Divergência entre chamadores | RF-04 + IT de caracterização |
| Exposição de texto bruto | RF-05 |

## 14. ADRs candidatos

- C1: fonte e autoridade do catálogo de regras de política.
- C2: ponto de aplicação da política no turno; há conflito entre hooks nativos e fronteira do turno a resolver no ADR.
- C3: representação do bloqueio no contrato do turno, distinta de `FAILED` e `EMPTY_RESPONSE`.

Respostas do owner aceitas em 2026-11-29, consolidadas aqui e na tabela de §9; não viraram RF novo e não alteraram o PICCO em §15.

| ID | Resposta | Data |
|---|---|---|
| Q-01 | Primeira fatia: `GR-IN-INJECTION-01` (injeção no input) e `GR-OUT-PII-01` (PII/segredo no output); sem categoria configurável por tenant. | 2026-11-29 |
| Q-02 | Bloquear com veredito tipado; sem reescrita e sem reprompt na primeira fatia. | 2026-11-29 |
| Q-03 | Operação vê `stage + ruleId + reasonCode` sem texto bruto; usuário/API recebem mensagem genérica de bloqueio, sem detalhe da política. | 2026-11-29 |
| Q-04 | Aceitar API experimental 1.19.0 somente com pin, builder na classe concreta, sem anotações em `ai/api`, `maxRetries(0)` e IT de caracterização; upgrade exige novo ADR. | 2026-11-29 |
| Q-05 | Não enviar texto do usuário a moderação externa nesta fatia. | 2026-11-29 |

## 15. PICCO (prompt da demanda)

<task>Desenvolver guardrails de input e output no turno langchain4j do Hive, com sinal de violação observável para usuário do chat e API pública, sem upgrade de plataforma.</task>
<context>E1 = usuário do chat e API pública; E2 = input e output; código em backend/ai, backend/assistant e backend/publicapi; ADR-020/021 congelam a porta e a fronteira de módulos.</context>
<constraints>Sem upgrade, starter, contrato HTTP novo, MFA, RAG/tools ou exposição de texto bruto; uma decisão por ADR; SPEC como dono executável.</constraints>
<acceptance>RF-01..RF-07 verificáveis; spike de 90 min; RESEARCH com parecer; ADR-INDEX e ADRs; SPEC/TASKS por ADR; VERIFY antes de archive.</acceptance>
<open_questions></open_questions>

## 16. Aprovação [obrigatória]

- **Veredito**: Aprovado
- Aprovado por: owner humano (E1/E2 e aprovação explícita em conversa)
- Data: 2026-11-29
- **Portão**: P0 → P1 — RESEARCH e spike de 90 min liberados; ADRs condicionados a RESEARCH + ADR-INDEX
- Reservas: Q-01..Q-05 respondidas pelo owner em 2026-11-29 (§9 e §14); nenhuma resposta virou RF novo nem reabriu a aprovação; limiares e detalhes de implementação seguem para ADR/SPEC.
> ❓ Validação: o owner aprovou antes de qualquer ADR? Sim — veredito e data registrados em 2026-11-29.
