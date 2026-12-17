---
status: proposed
date: 2026-11-29
decision-makers: architect (proposta); owner (Q-04 aceita em 2026-11-29)
consulted: engineer; product-manager; security-engineer; sdd-architecture-board (lente read-only)
informed: owner; backend-engineer; qa-engineer
confidence: alta para a composição B subordinada a D; média quanto à API experimental
prd: .spec/prd/prd-langchain4j-guardrails/PRD.md, §16 aprovado pelo owner em 2026-11-29
origin: PRD §3, §4, §6, §9 (Q-04 e Q-05) e §14 (C2)
approved-by: ""
approved-at: ""
superseded-by: ""
---

# ADR-002: Fronteira do turno como dono do ponto, com guardrail nativo subordinado

## 1. Context and Problem Statement

O conflito entre B (guardrails nativos 1.19.0 no builder) e D (camada de política na
fronteira do turno) foi registrado no parecer técnico sem decisão
(`RESEARCH.md:171-187`). O builder atual da concreta só liga `chatModel` e
`chatMemoryProvider` (`backend/assistant/impl/src/main/java/br/com/systec/hive/assistant/impl/service/AssistantTurnGateway.java:169-175`)
e o cálculo de telemetria acontece antes do proxy
(`backend/assistant/impl/src/main/java/br/com/systec/hive/assistant/impl/service/AssistantTurnGateway.java:137-139`).
O spike provou que input fatal evita chamada ao modelo, que `successWith` de input
reescreve o prompt enviado sem alterar a telemetria, que o default de retry de output
gera duas chamadas e que as exceções chegam ao classificador como `unexpected`
(`SPIKE-90min.md:44-50`, `:101-115`, `:133-149`). Q-04 aceitou a API experimental com
pin e condições; Q-05 manteve moderação externa fora da fatia.

## 2. Decision Drivers

- Um único ponto de aplicação para os dois chamadores da porta do turno.
- Barreira de input sem chamar o modelo e output sem ser entregue após bloqueio.
- Telemetria coerente com o prompt efetivamente enviado, sem divergência de reescrita.
- Nenhum retry extra de output e nenhuma anotação que invada `ai/api`.
- Versão pinada e reversibilidade sem contrato HTTP novo.

## 3. Considered Options

- D com B subordinado: fronteira do turno decide, builder nativo implementa a barreira (escolhida).
- A: filtro puro antes e depois do proxy, sem API nativa.
- B isolado: guardrails nativos como donos da semântica de violação.
- C: moderação externa na fronteira.
- D isolado: política própria na fronteira, sem guardrail nativo.

A ficou como fallback de desenho para o caso de a API nativa ser rejeitada; com Q-04
aceita, foi descartada porque não usa a barreira de input já provada no spike e deixa
a cobertura de novos proxies como inferência. B isolado foi descartado porque não é
dono da semântica do turno e traz `unexpected`, reescrita e retry padrão sem tratamento.
C foi eliminada por Q-05. D isolado foi descartado porque abre mão do mecanismo que
evitou a chamada ao modelo no input; a solução escolhida mantém D como dono e B como
mecanismo, não como autoridade.

## 4. Decision Outcome

Adotamos D como dono do ponto de aplicação na fronteira do turno, com B como mecanismo
subordinado: a política é avaliada em um único ponto para os dois chamadores, e os
guardrails 1.19.0 são configurados na concreta via builder, sem anotação em `ai/api`,
sem reescrita de input, com `maxRetries(0)` de output e sem moderação externa, porque
essa composição preserva a barreira de input provada no spike e mantém a semântica da
violação na fronteira que já detém memória, lock e telemetria.

## 5. Consequences

- Good, because a decisão de bloquear tem um único dono e os dois chamadores convergem sem contrato novo.
- Good, because input bloqueado não chega ao modelo e a telemetria continua descrevendo o prompt original.
- Bad, because a API experimental fica presa à versão 1.19.0; upgrade exige novo ADR.
- Bad, because output já foi gerado quando é avaliado: tokens enviados ao provider não são retractados.
- Bad, because a validação incorporada ao builder ocorre dentro da seção protegida por lock de sessão.

## 6. Pros and Cons of the Options

### D com B subordinado

- Good, because conjuga o ponto único de D com a barreira de input medida no spike.
- Bad, because depende de API experimental e exige configuração explícita de retry e de reescrita.

### A — filtro puro antes e depois do proxy

- Good, because é de baixo custo e não acrescenta dependência.
- Bad, because output é avaliado depois da geração e não cobre proxy futuro fora do gateway.

### B isolado

- Good, porque executa a barreira de input sem código de filtro próprio.
- Bad, because a exceção é classificada como `unexpected`, a reescrita desalinha a telemetria e o default de retry duplica chamadas.

### C — moderação externa

- Good, because traria categorias prontas de terceiro.
- Bad, because Q-05 não autorizou envio de texto e o dado já enviado não volta.

### D isolado

- Good, because manteria a política na fronteira sem depender de API experimental.
- Bad, because perderia a prova de `chatModel.calls=0` obtida com o guardrail nativo de input.

## 7. Confirmation

Revisão de arquitetura sobre a fronteira do turno e sobre o builder na concreta.
Checagem observável em nível de decisão: a política tem um único ponto para os dois
chamadores; input bloqueado não provoca chamada ao modelo; a telemetria permanece
derivada do texto original; não há reescrita de input nem reprompt de output; nenhuma
anotação de guardrail aparece em `ai/api`; a versão segue pinada. Casos, contagens e
asserções executáveis pertencem à SPEC, não a este registro.

## 8. Implicações para desenvolvimento

- depende-de: PRD §16; Q-04 e Q-05 aceitas pelo owner; ADR-001; ADR-003; ADR-020 e ADR-021; RESEARCH §3 a §6.
- Interface congelada: `AssistantTurnGateway.execute` e `AbstractLangChain4jTurnGateway` permanecem a fronteira do turno; `seedMemory` continua dentro de cada tentativa, `lockFor(sessionId)` continua envolvendo memória e proxy, e `telemetryPrompt` continua calculado do texto original antes do proxy; reescrita de input e reprompt de output são proibidos; `maxRetries` de output é `0`; nenhuma anotação de guardrail em `ai/api`; nenhum starter; versão 1.19.0 pinada; nenhum envio a moderação externa. Mudança de qualquer item exige novo ADR.
- Dev respeitar: configuração de guardrails vive na concreta; a política pertence à fronteira do turno; `ai/**` continua sem dependência de `assistant/**`.
- Fora desta decisão: predicados de detecção, forma da configuração, mensagem de bloqueio, checagens executáveis e tratamento downstream ficam na SPEC; catálogo em ADR-001; veredito em ADR-003.

## 9. Rastreabilidade

- PRD: `.spec/prd/prd-langchain4j-guardrails/PRD.md` (§16 aprovado em 2026-11-29).
- PRD §16: owner humano, 2026-11-29; Q-04 aceita a API experimental com as condições registradas.
- Handoff: `.spec/prd/prd-langchain4j-guardrails/ADR-HANDOFF.md:14-16`.
- Requisito ou seção de origem: PRD §3, §4, §6, §9 (Q-04 e Q-05) e §14 (C2).

## 10. Desvio do PRD

Nenhum desvio. A API experimental foi aceita pelo owner sem upgrade, sem starter e sem contrato HTTP novo; as condições impostas ficam na Interface congelada.

## 11. Perguntas abertas

| ID | Pergunta | Dono |
|---|---|---|
| Q-G-02 | Erro transitório do provider dentro do loop de guardrails segue sem evidência; quem define o tratamento se essa condição entrar no escopo? | engineer |

## 12. More Information

- Builder, telemetria e catch atuais: `backend/assistant/impl/src/main/java/br/com/systec/hive/assistant/impl/service/AssistantTurnGateway.java:128-175`.
- Memória, lock e medição preservadas: `backend/ai/impl/src/main/java/br/com/systec/hive/ai/impl/AbstractLangChain4jTurnGateway.java:67-95`.
- Fronteira e grafo congelados: `.spec/adr/ADR-020-aiservice-migration/ADR.md:106-115` e `.spec/adr/ADR-021-ai-module/ADR.md:96-105`.
- Conflito B versus D e recomendação condicionada: `.spec/prd/prd-langchain4j-guardrails/RESEARCH.md:171-187`.
- Classificação e retry observados: `backend/assistant/impl/src/main/java/br/com/systec/hive/assistant/impl/diagnostics/FailureClassifier.java:54,104` e `backend/provider/langchain4j/src/main/java/br/com/systec/hive/provider/langchain4j/LlmRetryPolicy.java:72-79,119`.
- Quatro provas e limites: `.spec/prd/prd-langchain4j-guardrails/SPIKE-90min.md:44-50`, `:101-115`, `:133-149` e `:153-157`.
- Documentação oficial, seção Tutorial de Guardrails, não versionada, consultada em 2026-11-29; URL e data em `.spec/prd/prd-langchain4j-guardrails/RESEARCH.md:27`. Fontes fixadas na tag 1.19.0, seções de `AiServices` e `GuardrailServiceBuilder`, em `.spec/prd/prd-langchain4j-guardrails/RESEARCH.md:29-30`; assinaturas conferidas nos jars locais, sem reconsulta neste turno.
