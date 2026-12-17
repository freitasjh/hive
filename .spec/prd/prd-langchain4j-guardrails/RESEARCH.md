# RESEARCH — Guardrails de input/output no turno langchain4j do Hive

- **Data:** 2026-11-29
- **Autor:** engineer (md-only) — parecer técnico anexo, não aprovação de produto, arquitetura ou aceite
- **PRD de origem:** `.spec/prd/prd-langchain4j-guardrails/PRD.md`, §16 aprovado pelo owner em 2026-11-29
- **Escopo de escrita deste turno:** somente `/tmp/hive-guardrail-research.md`. Nenhum arquivo do Hive foi escrito; nenhum ADR/SPEC/TASKS criado; nenhuma suíte executada; sem rede.
- **Insumos:** parecer P0 (brain `sessoes/hive/2026-11-29-guardrails-parecer-p0`), spike 4/4 validado (`/tmp/hive-guardrail-spike/REPORT.md`), handoff do architect (`/tmp/adr-handoff-guardrails.md`), PRD aprovado, jars 1.19.0 do cache local e fontes do Hive lidas somente leitura.

## 1. Pergunta investigada e escopo

**Pergunta:** como aplicar guardrails de input e output no turno langchain4j do Hive, com sinal de violação observável para o usuário do chat e para o cliente da API pública, mantendo a plataforma pinada em LangChain4j **1.19.0**, sem starter, sem upgrade, sem contrato HTTP novo e sem exposição de texto bruto?

O PRD foi aprovado em 2026-11-29 (§16) e liberou RESEARCH + spike de 90 min; ADRs seguem condicionados a RESEARCH + ADR-INDEX. O escopo cobre input e output (E2) e os dois chamadores (E1). Categorias, limiares, texto de bloqueio e ação final permanecem pendentes em PRD §9 — **não são inventados aqui**.

O handoff do architect propôs três decisões candidatas, uma por ADR: **C1** fonte/autoridade do catálogo, **C2** ponto de aplicação da política no turno (com conflito explícito entre hooks nativos e fronteira do turno), **C3** representação do bloqueio distinta de `FAILED`. Este RESEARCH entrega o parecer técnico que alimenta C2; **não decide C2**.

Fora de escopo, por decisão do PRD: upgrade ou starter, RAG/tools, MFA, reescrita de prompt, contrato HTTP novo, envio de texto a moderação externa sem HITL, mudança de `ChatTurnGateway`, `TurnReply`, `AssistantDefault`, `seedMemory`, lock por sessão ou medição de prompt sem ADR.

## 2. Fontes

### 2.1 Fontes externas (URL + data da consulta)

Convenção: página `docs.langchain4j.dev` é **não versionada**; fontes `raw.githubusercontent.com/.../1.19.0/...` são fixadas na tag. As URLs abaixo foram consultadas no ciclo P0 em 2026-11-29 e **não foram reconsultadas neste turno** (sem rede); o conteúdo de API foi conferido contra os `*-sources.jar` locais da versão exata, abaixo.

| ID | Fonte | URL | Data | Observação |
|---|---|---|---|---|
| S-G1 | Documentação oficial de guardrails (experimental) | `https://docs.langchain4j.dev/tutorials/guardrails/` | 2026-11-29 | Não versionada. Guardrails prontos citados nas docs atuais não existem nos jars 1.19.0; não usar como contrato de versão. |
| S-G2 | Fonte raw 1.19.0 — `InputGuardrail` | `https://raw.githubusercontent.com/langchain4j/langchain4j/1.19.0/langchain4j-core/src/main/java/dev/langchain4j/guardrail/InputGuardrail.java` | 2026-11-29 | `successWith` e `fatal` com assinaturas confirmadas no sources.jar local. |
| S-G3 | Fonte raw 1.19.0 — `AiServices` | `https://raw.githubusercontent.com/langchain4j/langchain4j/1.19.0/langchain4j/src/main/java/dev/langchain4j/service/AiServices.java` | 2026-11-29 | Builder expõe `inputGuardrails(...)`, `outputGuardrails(...)` e configs; não expõe retry de transporte. |
| S-G4 | Fonte raw 1.19.0 — `GuardrailServiceBuilder` | `https://raw.githubusercontent.com/langchain4j/langchain4j/1.19.0/langchain4j/src/main/java/dev/langchain4j/service/guardrail/GuardrailServiceBuilder.java` | 2026-11-29 | Precedência builder > anotação; config e lista de guardrails precisam ser coerentes. |
| S-G5 | Moderação OpenAI (alternativa C) | `https://platform.openai.com/docs/guides/moderation` | 2026-11-29 | Consulta registrada no parecer P0; não reconsultada neste turno. Aplicável somente se Q-05 for respondida por HITL. |

**Inferência explícita:** onde não há fonte executada neste turno, o texto diz "inferência" e não afirma funcionamento. Nada acima autoriza envio de texto do usuário a terceiro.

### 2.2 Fontes locais — jars e checksums (leitura em 2026-11-29)

| Artefato | SHA-256 | Uso |
|---|---|---|
| `~/.m2/repository/dev/langchain4j/langchain4j/1.19.0/langchain4j-1.19.0.jar` | `10daa6e33eb1539cc3687326d0ac36fdaa411147571003e3a42642d7d3278afb` | Ai Services, `GuardrailServiceBuilder` executados no spike |
| `.../langchain4j-1.19.0-sources.jar` | `16e7dd7156c0efc5099fe2f9b9d7488fd0e6c31f58cfe4d9dd36ba0a2238b614` | Assinaturas de API conferidas |
| `~/.m2/repository/dev/langchain4j/langchain4j-core/1.19.0/langchain4j-core-1.19.0.jar` | `316f3d8d547cb11e87fdc00f73058e802454a1cb6acec80296da66486eb6d7d2` | `InputGuardrail`, `GuardrailException`, `OutputGuardrailExecutor` executados |
| `.../langchain4j-core-1.19.0-sources.jar` | `7eb1853f78975866ef914bf7aa141bf659d1afc948e314863fa11ec2d54e5ec0` | Leitura de `InputGuardrail.java:65,103`, `OutputGuardrailExecutor.java:67,78,107`, `OutputGuardrailsConfig.java:18` |

### 2.3 Evidências locais com `arquivo:linha` (somente leitura)

| Evidência | Local | O que mostra |
|---|---|---|
| Versão pinada | `backend/dependencies/pom.xml:37` | Tag `<langchain4j.version>1.19.0</langchain4j.version>` |
| Telemetria calculada antes do proxy | `backend/assistant/impl/.../AssistantTurnGateway.java:137-139` | `telemetryPrompt(...)`, `promptChars` e `promptMessages` derivados do texto original antes do Ai Service |
| Proxy e catch | `backend/assistant/impl/.../AssistantTurnGateway.java:147,163-165` | `proxyFor(...)` dentro do `try`; `catch (Exception e)` devolve `TurnReply.failed(..., e)` sem wrapper novo |
| Builder atual | `backend/assistant/impl/.../AssistantTurnGateway.java:170-175` | Hoje só `chatModel` e `chatMemoryProvider`; nenhum guardrail configurado |
| Memória/lock por sessão | `backend/ai/impl/.../AbstractLangChain4jTurnGateway.java:67-95` | `seedMemory` e `lockFor` permanecem na camada estável |
| Estados do turno | `backend/ai/api/.../domain/TurnReply.java:51-59` | `ANSWERED`, `EMPTY_RESPONSE`, `FAILED`; nenhum veredito de política |
| Trace sem estágio/política | `backend/assistant/api/.../diagnostics/ChatTrace.java:45-64` | Sem campo de estágio nem ID de política |
| Classificador | `backend/assistant/impl/.../diagnostics/FailureClassifier.java:54,104` | `causeCode` não reconhece guardrail; cai em `unexpected` |
| Política de retry do Hive | `backend/provider/langchain4j/.../LlmRetryPolicy.java:72-79,119` | `call` só retenta `isTransient`; `MAX_RETRIES=2` |
| API de guardrails no builder 1.19.0 | `/tmp/hive-guardrail-spike/src/langchain4j-1.19.0/dev/langchain4j/service/AiServices.java:951-963,1050-1051,1185-1186` | Config e listas de input/output guardrails existem na versão pinada |
| Precedência do builder | `/tmp/hive-guardrail-spike/src/langchain4j-1.19.0/dev/langchain4j/service/guardrail/GuardrailServiceBuilder.java:268-273,321-322` | Builder com config + guardrails atalha a anotação |
| `successWith`/`fatal` | `/tmp/hive-guardrail-spike/src/langchain4j-core-1.19.0/dev/langchain4j/guardrail/InputGuardrail.java:65,103` | Reescrita e bloqueio fatal são API da versão pinada |
| Executor de input | `/tmp/hive-guardrail-spike/src/langchain4j-core-1.19.0/dev/langchain4j/guardrail/InputGuardrailExecutor.java:64` | Falha gera `InputGuardrailException` |
| Loop de output | `/tmp/hive-guardrail-spike/src/langchain4j-core-1.19.0/dev/langchain4j/guardrail/OutputGuardrailExecutor.java:67,78,107` | `attempt < maxAttempts`; exceções de fatal e de máximo de retries |
| Default de retry de guardrail | `/tmp/hive-guardrail-spike/src/langchain4j-core-1.19.0/dev/langchain4j/guardrail/config/OutputGuardrailsConfig.java:18` | `MAX_RETRIES_DEFAULT = 2` |
| Handoff do architect | `/tmp/adr-handoff-guardrails.md` | C1/C2/C3, riscos K-G1..K-G7, reversibilidade e ausência de desvio do PRD |

## 3. Spike de 90 min — quatro provas executadas

Fonte integral: `/tmp/hive-guardrail-spike/REPORT.md`. Harness em `/tmp/hive-guardrail-spike/SpikeGuardrails.java`, compilado para `/tmp/hive-guardrail-spike/classes` com as classes reais do Hive `FailureClassifier`, `LlmRetryPolicy` e `ProviderMessages`. `ChatModel` é falso e contador; gateway Spring completo não foi instanciado. Classpath compartilhado (`CP`):

```sh
CP="/tmp/hive-guardrail-spike/classes:/home/joao/.m2/repository/dev/langchain4j/langchain4j/1.19.0/langchain4j-1.19.0.jar:/home/joao/.m2/repository/dev/langchain4j/langchain4j-core/1.19.0/langchain4j-core-1.19.0.jar:/home/joao/.m2/repository/com/fasterxml/jackson/core/jackson-annotations/2.22/jackson-annotations-2.22.jar:/home/joao/.m2/repository/com/fasterxml/jackson/core/jackson-core/2.22.1/jackson-core-2.22.1.jar:/home/joao/.m2/repository/com/fasterxml/jackson/core/jackson-databind/2.22.1/jackson-databind-2.22.1.jar:/home/joao/.m2/repository/org/apache/opennlp/opennlp-tools/2.5.11/opennlp-tools-2.5.11.jar:/home/joao/.m2/repository/org/slf4j/slf4j-api/2.0.18/slf4j-api-2.0.18.jar"
```

Comando de compilação (saída vazia): `javac -cp "$CP" -d /tmp/hive-guardrail-spike/classes /tmp/hive-guardrail-spike/SpikeGuardrails.java <3 fontes do Hive>` — **exit `0`**.

### Prova 1 — input fatal evita `ChatModel`?

- **Comando:** `java -cp "$CP" SpikeGuardrails p1`
- **Exit code:** `0`
- **Saída relevante:**

```text
inputGuardrail.calls=1
chatModel.calls=0
exception.class=dev.langchain4j.guardrail.InputGuardrailException
gateway.catch.classifier=InputGuardrailException:unexpected
```

- **Fato:** guardrail de input registrado via builder e retornando `fatal` executou uma vez; o modelo falso recebeu **zero** chamadas. A exceção foi `InputGuardrailException` e o `FailureClassifier` real devolveu `InputGuardrailException:unexpected`.
- **Inferência:** no gateway, a exceção chega ao `catch` de `AssistantTurnGateway.java:163` sem wrapper novo, pois o proxy usa o mesmo `AiServices.builder`. Não executado de ponta a ponta no Spring.

### Prova 2 — tipo de exceção no catch e classificação

- **Comando:** `java -cp "$CP" SpikeGuardrails p2`
- **Exit code:** `0`
- **Saída relevante:**

```text
outputGuardrail.calls=1
chatModel.calls=1
exception.class=dev.langchain4j.guardrail.OutputGuardrailException
gateway.catch.classifier=OutputGuardrailException:unexpected
```

- **Fato:** output fatal gera `OutputGuardrailException` após uma chamada ao modelo; o classificador do Hive rotula `OutputGuardrailException:unexpected`. Input fatal, na Prova 1, rotula `InputGuardrailException:unexpected`.
- **Inferência:** nenhum mapeamento para `ProviderException`/502 foi observado; isso exigiria código explícito fora do `FailureClassifier`. O mapeamento HTTP downstream não foi executado — não afirmado como fato.

### Prova 3 — `successWith`/rewrite afeta `telemetryPrompt`?

- **Comando:** `java -cp "$CP" SpikeGuardrails p3`
- **Exit code:** `0`
- **Saída relevante:**

```text
gateway.telemetryPromptMessages=2
gateway.telemetryPromptChars=23
model.sentUserMessage=TEXTO REESCRITO PELO GUARDRAIL BEM MAIS LONGO
model.sentPromptChars=51
rewrite.reachedModel=true
rewrite.changedTelemetry=true
result.content=OK
```

- **Fato:** `successWith` de input reescreveu a mensagem enviada ao modelo (51 chars), enquanto o prompt montado no ponto equivalente a `AssistantTurnGateway.java:137-139` permaneceu com 23 chars e o texto original. Medição feita com o `ProviderMessages.totalChars` real do Hive.
- **Inferência:** em produção, `promptMessages`/`promptChars` descreveriam o prompt pré-guardrail se houvesse rewrite de input. Output `successWith` não foi executado como prova separada; por leitura de código altera o conteúdo devolvido, não o `telemetryPrompt` já calculado — fica como inferência até IT específico.

### Prova 4 — `MAX_RETRIES_DEFAULT=2` dentro de `LlmRetryPolicy.call`

- **Comando:** `java -cp "$CP" SpikeGuardrails p4`
- **Exit code:** `0`
- **Saída relevante:**

```text
MAX_RETRIES_DEFAULT=2
llmRetryPolicy.maxRetries=2
llmRetryPolicy.callInvocations=1
outputGuardrail.calls=2
chatModel.calls=2
llmRetryPolicy.isTransient=false
exception.class=dev.langchain4j.guardrail.OutputGuardrailException
gateway.catch.classifier=OutputGuardrailException:unexpected
exception.messageHead=Output validation failed. The guardrails have reached the maximum number of retries. Guard
```

- **Fato:** com output guardrail sempre pedindo retry, `MAX_RETRIES_DEFAULT=2` produziu **2 chamadas ao modelo** (1 inicial + 1 reprompt), não 3. `LlmRetryPolicy.call` foi invocado uma vez e `isTransient(OutputGuardrailException)` é `false`, então a política do Hive não somou retries.
- **Inferência:** o risco P0 de "multiplicação por retryPolicy" **não se confirmou para exceção de guardrail**: a exceção só aparece depois de o executor interno terminar. Erro transitório do provider **dentro** de cada tentativa de guardrail não foi testado; risco residual permanece aberto.

### Limites NÃO EXECUTADOS

Gateway Spring completo, integração HTTP/502, `TurnOutcomeMapper`, concorrência por `@MemoryId`, latência de guardrail externo, output `successWith`, erro transitório do provider dentro do loop de guardrails. Motivo: fora das quatro perguntas autorizadas e sem dependências/serviços adicionais. Nenhum resultado foi inventado para esses itens.

**Conclusão técnica do spike:** PRE-02 é tecnicamente viável em 1.19.0 sem upgrade; a viabilidade de produto depende de Q-04 e das decisões de política. O spike **não** resolve C2.

## 4. Alternativas consideradas (quatro, com os critérios obrigatórios)

Critérios: custo, acoplamento, testabilidade, segurança, reversibilidade e aderência a ADR-020 (porta `ChatTurnGateway` + envelope + dois chamadores) e ADR-021 (`ai/api` folha; política em `assistant/impl`; sem aresta `ai/** → assistant/**`).

| Alternativa | Custo | Acoplamento | Testabilidade | Segurança | Reversibilidade | Aderência ADR-020/021 |
|---|---|---|---|---|---|---|
| **A** — filtro puro antes/depois do proxy | Baixo: duas funções no gateway, sem deps | Baixo: fica em `assistant/impl`; não toca `ai/**` | Alta: tabela de casos e contador de modelo; output testável após `Result` | Input barra a chamada; output vê texto já gerado (não retracta tokens enviados ao provider) | Fácil: ligar/desligar por config | Alta; porém não cobre um proxy futuro criado fora do gateway (inferência) |
| **B** — guardrails nativos 1.19.0 no builder | Médio: implementar guardrails, config, mapear exceção e telemetria | Médio-alto: API experimental e config no builder; implementações podem ficar em `assistant/impl` | Alta: spike mostrou contagem determinística com `ChatModel` falso; falta IT de telemetria/exceção | Input fatal com `chatModel.calls=0` (fato); output fatal após geração; retries internos precisam `maxRetries(0)` | Fácil removendo config do builder; após ADR aceito, exige novo ADR | Alta se confinado a `assistant/impl`; nenhum starter e versão permanece 1.19.0 |
| **C** — moderação externa | Alto: cliente HTTP, cota, latência, failover, redação | Alto: serviço de terceiro e categorias externas; depende de Q-05 | Média: stub de servidor, mas categorias não determinísticas | Texto do usuário sai do limite; PRD veda sem HITL; fail-open/fail-close indefinido | Média/difícil: desligar evita novos envios, mas dado já trafegou | Aderente ao gateway, mas viola não-goal do PRD até HITL (Q-05) |
| **D** — camada de política própria na fronteira do turno (architect) | Médio: catálogo fechado + veredito tipado + estágio/ID na telemetria | Baixo-médio: `assistant/impl` é dono da política; contrato tipado exige C3 | Alta: catálogo determinístico; dois chamadores testados pelo mesmo veredito | Fail-closed explícito; input antes do cliente, output antes da entrega; sem texto bruto no sinal | Média: flag desliga; mudança de contrato exige ADR C3 | Mais alta: um único ponto para os dois chamadores (ADR-020) e política em `assistant/impl` (ADR-021) |

**Notas por alternativa:**

- **A** é o fallback honesto se Q-04 fechar a API nativa. Custo baixo e porta intacta, mas "novos proxies" hoje não existem fora do gateway; a alegação de cobertura futura é inferência, não fato local (`AssistantTurnGateway.java:170-175`).
- **B** funciona tecnicamente: a Prova 1 é evidência de `chatModel.calls=0`. Exige tratar `unexpected` (Prova 2), divergência de `telemetryPrompt` (Prova 3) e retries internos (Prova 4). Configurar lista de guardrails **e** config no builder é o caminho executado; não foi testado outro caminho.
- **C** depende integralmente de HITL (Q-05). A moderação OpenAI (S-G5) é fonte para a alternativa, não autorização de envio.
- **D** é a lente do architect para C2. Ela resolve a convergência dos dois chamadores e a rastreabilidade sem depender da API experimental; exige C3 para o veredito tipado. Não foi executada em spike — sua testabilidade é avaliação de desenho, não evidência de execução.

## 5. Conflito B vs D — recomendação condicionada, sem decisão

B e D **não são mutualmente excludentes na prática**: B é um mecanismo (hooks nativos 1.19.0); D é o ponto de aplicação e a autoridade da política (fronteira do turno, catálogo fechado, veredito tipado). A recomendação técnica do engineer é, portanto, **condicionada e composta**, não um veredito:

> Usar B como mecanismo de barreira **somente se** ele ficar subordinado a D na fronteira do turno, com `maxRetries(0)` para output, sem `successWith` de input e com veredito tipado em C3. Se HITL rejeitar a API experimental (Q-04) ou a telemetria divergente, aplicar A/D sem B. C permanece bloqueada por Q-05.

Critérios observáveis para o ADR C2 (todos verificáveis na SPEC/VERIFY; nenhum foi aprovado aqui):

1. Input que viola política gera `chatModel.calls=0` — **já observado no spike** (Prova 1).
2. Output que viola política não é entregue como `FAILED` comum; veredito distinto em `TurnReply`/trace — **não executado**, depende de C3.
3. Telemetria traz estágio + ID de política e nenhum texto bruto — **não executado**; risco K-G1/G5.
4. `promptChars`/`promptMessages` descrevem o prompt efetivamente enviado — **falha observada se houver rewrite** (Prova 3); critério de aceite exige proibir rewrite de input ou medir depois do guardrail.
5. Contagem de chamadas ao modelo por turno é conhecida e não multiplicada — **2 chamadas com `MAX_RETRIES_DEFAULT=2`** (Prova 4); configurar `maxRetries(0)` para output se a política for `fatal`.
6. Chat humano e API pública produzem o mesmo veredito sem contrato HTTP novo — **não executado**; depende de RF-04 e C3.
7. Política pode ser desligada sem deploy — **não executado**; depende de PRE-06/RF-07.

**Ponto de HITL/ADR C2 permanece em aberto.** Este documento não escolhe entre B e D; apenas fornece evidência e critérios para que architect + owner decidam. Nada aqui assina ADR-INDEX ou ADR.

## 6. Parecer técnico anexo (engineer)

**Status:** parecer técnico anexo; **não aprova** arquitetura, ponto de aplicação, contrato ou aceite. Viabilidade técnica condicionada; viabilidade de produto condicionada a HITL.

**Viabilidade:** PRE-02 confirmada no mecanismo: guardrails 1.19.0 rodam sem upgrade/starter e input fatal barra o modelo (Prova 1). Permanece inviável afirmar entrega completa sem: veredito tipado (C3), classificação de violação no catch, telemetria estágio/ID e política de rewrite definida. Q-04 (API experimental) segue com dono owner + engineer.

**Riscos — K-G1..K-G7 do handoff do architect, com status observado neste RESEARCH:**

| ID | Risco | Status / evidência |
|---|---|---|
| K-G1 | Métrica mentirosa após reescrita | **Confirmado** na Prova 3: 23 vs 51 chars. Mitigação candidata: proibir `successWith` de input ou medir após o guardrail — decisão em C2/ADR, não aqui. |
| K-G2 | Violação rotulada como falha de provider | **Parcialmente confirmado**: `unexpected` no classificador (Provas 1/2). Veredito tipado depende de C3; não executado. |
| K-G3 | Retries aninhados | **Parcialmente refutado**: 2 chamadas e uma invocação de `LlmRetryPolicy.call` (Prova 4). Risco residual: erro transitório do provider dentro do loop não testado. |
| K-G4 | Lock/memória por `@MemoryId` | Não executado. `seedMemory`/`lockFor` permanecem em `AbstractLangChain4jTurnGateway.java:67-95`; concorrência com moderação lenta segue risco. |
| K-G5 | Fronteira de módulos | Config e guardrails devem ficar em `assistant/impl`; `ai/**` continua folha. Sem compilação do reactor neste turno — inferência de leitura. |
| K-G6 | Docs × versão | **Confirmado**: S-G1 é não versionada e cita guardrails prontos ausentes nos jars 1.19.0; S-G2..S-G4 e sources.jar locais são a referência de versão. |
| K-G7 | Fail-open do moderador | Não executado; somente alternativa C. Depende de Q-05 e de política fail-closed explícita. |

**Riscos descobertos no spike e acrescentados:**

| ID | Risco | Evidência |
|---|---|---|
| K-G8 | Exceção de guardrail cai como `unexpected`, sem código fechado útil para triagem | Provas 1 e 2: `InputGuardrailException:unexpected` / `OutputGuardrailException:unexpected` |
| K-G9 | `successWith` de input divergente do prompt medido | Prova 3: `rewrite.changedTelemetry=true` |
| K-G10 | `maxRetries` de guardrail conta tentativas, não retries adicionais; config padrão gera 2 chamadas | Prova 4: `chatModel.calls=2`, `llmRetryPolicy.callInvocations=1` |
| K-G11 | Envio de texto a terceiro sem HITL | PRD §3/§12 e Q-05; nenhuma execução, bloqueio normativo |

**Premissas e HITL:** PRE-01 validada pelo owner; PRE-02 validada tecnicamente, mas Q-04 (aceitar API experimental) em aberto; PRE-03, PRE-04, PRE-05 e PRE-06 abertas. Q-01 (categorias), Q-02 (bloqueio/rewrite/sinalização), Q-03 (motivo e texto), Q-04 e Q-05 (texto a terceiro) exigem decisão humana antes dos ADRs correspondentes. A recomendação condicionada da §5 não substitui nenhuma dessas respostas.

**Fontes:** §2 (URL+data e checksums) e §3 (comandos, exit codes e saídas). Nenhuma afirmação de execução foi tomada de documentação não versionada.

**Reversibilidade:** no mecanismo B, remover as chamadas `inputGuardrails`/`outputGuardrails` do builder e voltar ao estado de `AssistantTurnGateway.java:170-175` é reversível sem deploy de novo contrato; em A, desligar o filtro; em D, desligar a política por config, mas mudar o contrato de `TurnReply` exige ADR C3; em C, desligar novos envios não desfaz dados já enviados. Após ADR `accepted`, qualquer mudança exige novo ADR, conforme o handoff do architect.

## 7. Handoff JSON final

```json
{
  "status": "success",
  "artifacts": [
    "/tmp/hive-guardrail-research.md",
    "/tmp/hive-guardrail-spike/REPORT.md",
    "/tmp/hive-guardrail-spike/HANDOFF.json"
  ],
  "evidence": [
    "PRD aprovado em 2026-11-29 §16; spike 4/4 com exit 0 (Provas 1-4)",
    "sha256 dos jars 1.19.0 locais e fontes raw tag 1.19.0 com URL+data em §2",
    "handoff do architect /tmp/adr-handoff-guardrails.md: C1/C2/C3, K-G1..K-G7",
    "git status do Hive inalterado: apenas os dois untracked do baseline"
  ],
  "decisions": [
    "Parecer técnico anexo, não aprovação: C2 permanece HITL/ADR.",
    "Recomendação condicionada: B como mecanismo subordinado a D, com maxRetries(0) e sem rewrite de input; A como fallback; C bloqueada por Q-05.",
    "PRE-02 tecnicamente validada; K-G1, K-G6, K-G8, K-G9 e K-G10 confirmados/parcialmente confirmados pelo spike."
  ],
  "open_questions": [
    "Q-01 categorias; Q-02 bloqueio/rewrite/sinalização; Q-03 motivo e texto; Q-04 API experimental; Q-05 moderação externa.",
    "C2: ponto de aplicação B vs D; C3: veredito tipado; C1: catálogo.",
    "Não executado: gateway Spring, HTTP/502, TurnOutcomeMapper, concorrência por @MemoryId, output successWith, erro transitório dentro do loop."
  ],
  "next_gate": "P1",
  "brainStore": "sessoes/hive/2026-11-29-guardrails-research-final"
}
```
