# Handoff ADR: guardrails de input/output no turno langchain4j

- PRD de origem: `.spec/prd/prd-langchain4j-guardrails/PRD.md`
- PRD §16: aprovado pelo owner em 2026-11-29
- Seção ou requisito de origem: PRD §4, §6 (RF-01..RF-07), §8, §14
- Status: proposed — parecer técnico do engineer emitido em `RESEARCH.md:189-220` (2026-11-29); Q-01..Q-05 respondidas pelo owner em 2026-11-29 (PRD §9/§14); nenhum ADR aberto. Contexto e desvio abaixo refletem o estado após HITL.
- Decisor técnico: architect, após RESEARCH com parecer do engineer
- Data: 2026-11-29

## Contexto e problema

O turno não distingue bloqueio por política de falha de provider (`TurnReply.java:45-60`) e a trace não tem estágio nem ID de política (`ChatTrace.java:45-64`). E1/E2 aprovam usuário do chat e API pública como afetados, e input/output como escopo. Categorias e ação final foram respondidas em PRD §9/§14; texto exato da mensagem permanece com UX.

## Decisão proposta

Três decisões candidatas, uma por ADR: C1 fonte e autoridade do catálogo de regras; C2 ponto de aplicação da política no turno; C3 representação do bloqueio no contrato do turno. ADRs não conterão RF/NFR, comando ou tarefa; a SPEC derivada será o dono executável.

## Opções consideradas

| Opção | Prós | Contras |
|---|---|---|
| Guardrails nativos 1.19.0 no builder | Sem dependência nova; input barra chamada ao modelo | API experimental; retry e métrica podem divergir; exceção viria como `FAILED` |
| Filtro puro antes/proxy e depois/Result | Simples; porta intacta | Não cobre novos proxies; output vê texto já gerado |
| Moderação externa | Cobertura de categorias | Envio de texto a terceiro, latência, cota e failover |
| Aplicação na fronteira do turno | Ponto único para os dois chamadores; compatível com `seedMemory`/lock | Acoplada ao gateway; sem predicado semântico no gate |

## Consequências

- Boa: veredito de política distinto de falha de provider; dois chamadores convergentes; rastreabilidade de estágio e regra sem texto bruto.
- Ruim: categorias/limiares/texto não aprovados podem atrasar ADR; API nativa é experimental; ponto de aplicação ainda em conflito entre parecer técnico e lente de arquitetura.

## Confirmação

Revisão de architect sobre os três ADRs: um ponto de aplicação por turno, nenhuma dependência de `ai/**` para `assistant/**`, bloqueio representado como valor tipado e nenhum prompt/output bruto no sinal. Verificação executável fica na SPEC/TASKS/VERIFY, não aqui.

## Parecer técnico do engineer (anexo em RESEARCH.md)

- Status: parecer técnico emitido em 2026-11-29 (`RESEARCH.md:189-220`); não aprova arquitetura, ponto de aplicação, contrato ou aceite.
- Viabilidade: PRE-02 validada no mecanismo (`RESEARCH.md:193`; `SPIKE-90min.md:44-54,62-70`); Q-04 aceita com pin 1.19.0, builder na classe concreta, sem anotações em `ai/api`, `maxRetries(0)` e IT de caracterização; upgrade exige novo ADR.
- Riscos: K-G1..K-G7 (`RESEARCH.md:195-205`) e K-G8..K-G11 (`RESEARCH.md:207-214`); primeira fatia sem reescrita/reprompt, com veredito tipado, sem texto bruto no sinal e sem moderação externa.
- Premissas e HITL: PRE-01 validada; PRE-02 validada tecnicamente; Q-01..Q-05 respondidas pelo owner em 2026-11-29 (PRD §9/§14); PRE-03..PRE-06 seguem em verificação.
- Fontes: `RESEARCH.md:189-220` com URL+data em `RESEARCH.md:31`; `SPIKE-90min.md:9-12,44-54,62-70`; nenhuma fonte inventada aqui.
- Reversibilidade: remover config de guardrail e voltar ao builder atual; após `accepted`, mudança exige novo ADR (Q-04: sair do pin 1.19.0 exige novo ADR).

## Desvio do PRD

Nenhum. O catálogo de regras e a ação final não foram definidos aqui; permanecem como perguntas abertas do PRD §14.
