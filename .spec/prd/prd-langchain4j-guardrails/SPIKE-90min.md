# Spike guardrails LangChain4j 1.19.0 — Hive (P0, 2026-11-29)

**Resultado:** 4/4 provas EXECUTADAS, todas com `EXIT=0`. Concluído às 2026-11-29T18:45-0300, dentro do timebox de 90 min.
**Escopo de escrita:** somente `/tmp/hive-guardrail-spike/**`. Nenhum arquivo do Hive foi modificado; nenhuma branch, commit, PR, pom, dependência ou estado de workflow tocado. Sem rede, sem `mvn install`.
**Veredito técnico:** este spike não aprova arquitetura, não assina ADR e não substitui RESEARCH/HITL.

## Fontes e método

- Artefatos oficiais locais, sem download: `~/.m2/repository/dev/langchain4j/langchain4j/1.19.0/langchain4j-1.19.0.jar` (`sha256 10daa6e3…3278afb`) e `langchain4j-core-1.19.0.jar` (`sha256 316f3d8d…86eb6d7d2`), ambos com `-sources.jar` correspondentes extraídos em `/tmp/hive-guardrail-spike/src/`. A API foi confirmada no código-fonte desses jars da versão pinada, não em memória nem em docs de versão posterior.
- Contexto documental já consultado no parecer P0 (não re-buscatado neste turno, sem rede): `https://docs.langchain4j.dev/tutorials/guardrails/` — 2026-11-29; fontes da tag `1.19.0` no GitHub raw — 2026-11-29. Nenhuma recomendação de biblioteca é feita aqui.
- Código do Hive usado **somente leitura**: `AssistantTurnGateway.java:135-139` (cálculo de `telemetryPrompt`/`promptChars` antes da chamada ao proxy), `:163` (catch), `AbstractLangChain4jTurnGateway.java:67-95`, `FailureClassifier.java:54`, `LlmRetryPolicy.call`, `ProviderMessages.totalChars`.
- Harness `/tmp/hive-guardrail-spike/SpikeGuardrails.java`: Ai Services montado com `AiServices.builder` (o mesmo desenho de `AssistantTurnGateway.proxyFor`), `ChatModel` falso com contador, memória por `@MemoryId`, e as classes reais do Hive `FailureClassifier`, `LlmRetryPolicy` e `ProviderMessages` compiladas para `/tmp/hive-guardrail-spike/classes`. O gateway Spring completo **não** foi instanciado; o limite está registrado abaixo.

Classpath usado nos comandos (`CP`, idêntico para as quatro provas):

```sh
CP="/tmp/hive-guardrail-spike/classes:/home/joao/.m2/repository/dev/langchain4j/langchain4j/1.19.0/langchain4j-1.19.0.jar:/home/joao/.m2/repository/dev/langchain4j/langchain4j-core/1.19.0/langchain4j-core-1.19.0.jar:/home/joao/.m2/repository/com/fasterxml/jackson/core/jackson-annotations/2.22/jackson-annotations-2.22.jar:/home/joao/.m2/repository/com/fasterxml/jackson/core/jackson-core/2.22.1/jackson-core-2.22.1.jar:/home/joao/.m2/repository/com/fasterxml/jackson/core/jackson-databind/2.22.1/jackson-databind-2.22.1.jar:/home/joao/.m2/repository/org/apache/opennlp/opennlp-tools/2.5.11/opennlp-tools-2.5.11.jar:/home/joao/.m2/repository/org/slf4j/slf4j-api/2.0.18/slf4j-api-2.0.18.jar"
```

Comando de compilação (saída vazia):

```sh
javac -cp "$CP" -d /tmp/hive-guardrail-spike/classes /tmp/hive-guardrail-spike/SpikeGuardrails.java /home/joao/fusionlf/wsProjeto/hive/backend/ai/impl/src/main/java/br/com/systec/hive/ai/impl/util/ProviderMessages.java /home/joao/fusionlf/wsProjeto/hive/backend/assistant/impl/src/main/java/br/com/systec/hive/assistant/impl/diagnostics/FailureClassifier.java /home/joao/fusionlf/wsProjeto/hive/backend/provider/langchain4j/src/main/java/br/com/systec/hive/provider/langchain4j/LlmRetryPolicy.java
EXIT=0
```

---

## Prova 1 — input guardrail `fatal` evita chamada ao `ChatModel`?

**Pergunta:** sim ou não, com evidência observável.

**Comando exato:**

```sh
java -cp "$CP" SpikeGuardrails p1
```

**Exit code:** `0`.

**Saída relevante** (avisos SLF4J/PerfData omitidos):

```text
inputGuardrail.calls=1
chatModel.calls=0
exception.class=dev.langchain4j.guardrail.InputGuardrailException
gateway.catch.classifier=InputGuardrailException:unexpected
```

**Fato observado:** com guardrail de input registrado via builder e retornando `fatal("BLOQUEIO DE TESTE")`, o guardrail executou uma vez e o `ChatModel` falso recebeu **zero** chamadas. A exceção lançada foi `InputGuardrailException`; a classe real do Hive `FailureClassifier` produziu `InputGuardrailException:unexpected`.

**Inferência (não executada de ponta a ponta):** no gateway, a exceção chega ao `catch` de `AssistantTurnGateway.java:163` sem wrapper novo, porque o proxy é construído pelo mesmo `AiServices.builder`. A instanciação completa do gateway Spring não foi executada neste spike.

**Resposta:** **sim** — o input fatal barrou a chamada ao modelo no harness 1.19.0.

---

## Prova 2 — tipo de exceção no catch e classificação do `FailureClassifier`

**Pergunta:** qual tipo chega ao catch do gateway e como `FailureClassifier.java:54` o classifica?

**Comando exato** (output fatal com `maxRetries(0)`, o desenho sugerido no parecer P0):

```sh
java -cp "$CP" SpikeGuardrails p2
```

**Exit code:** `0`.

**Saída relevante:**

```text
outputGuardrail.calls=1
chatModel.calls=1
exception.class=dev.langchain4j.guardrail.OutputGuardrailException
gateway.catch.classifier=OutputGuardrailException:unexpected
```

**Fato observado:** output fatal gera `OutputGuardrailException`, com uma chamada ao modelo (necessária para produzir a saída avaliada). O `FailureClassifier` real rotula `OutputGuardrailException:unexpected`: a exceção não é `TimeoutException`, `RateLimitException`, `AuthenticationException`, `HttpException` etc.; `rootOf` permanece na própria exceção e `causeCode` cai em `unexpected`. O mesmo valeu para o input fatal na Prova 1: `InputGuardrailException:unexpected`.

**Inferência:** nenhum mapeamento para `ProviderException`/502 foi observado; isso exigiria código explícito fora do `FailureClassifier`. O mapeamento HTTP downstream não foi executado neste spike — não o afirmo como fato.

**Resposta:** `InputGuardrailException` (input) e `OutputGuardrailException` (output), ambos classificados como `<Classe>:unexpected`.

---

## Prova 3 — `successWith`/rewrite afeta `telemetryPrompt` do gateway?

**Pergunta:** a reescrita de input afeta `telemetryPrompt` calculado em `AssistantTurnGateway.java:135-139`?

**Comando exato:**

```sh
java -cp "$CP" SpikeGuardrails p3
```

**Exit code:** `0`.

**Saída relevante:**

```text
gateway.telemetryPromptMessages=2
gateway.telemetryPromptChars=23
model.sentUserMessage=TEXTO REESCRITO PELO GUARDRAIL BEM MAIS LONGO
model.sentPromptChars=51
rewrite.reachedModel=true
rewrite.changedTelemetry=true
result.content=OK
```

**Fato observado:** `successWith` do input guardrail reescreveu a mensagem efetivamente enviada ao modelo (51 chars de prompt) enquanto o prompt montado no ponto equivalente a `AssistantTurnGateway.java:135-139` permaneceu com 23 chars e o texto original. As métricas foram calculadas com o `ProviderMessages.totalChars` real do Hive.

**Inferência:** em produção, `promptMessages`/`promptChars` descreverão o prompt **pré-guardrail**, não o prompt que o modelo recebeu, se houver rewrite de input. O `Result.content()` retornado permanece `OK`; não houve efeito observado na resposta. O rewrite de **output** não foi executado como prova separada; por leitura de código ele altera o conteúdo devolvido, não o `telemetryPrompt` já calculado — registrar como inferência até IT específico.

**Resposta:** **não** afeta o `telemetryPrompt` do gateway; **sim**, afeta o prompt enviado ao modelo. Há divergência observável entre telemetria e prompt real.

---

## Prova 4 — chamadas ao modelo com `MAX_RETRIES_DEFAULT=2` dentro de `LlmRetryPolicy.call`

**Pergunta:** quantas chamadas ao modelo ocorrem quando output guardrail sempre pede retry, com config padrão, dentro da política de retry do Hive?

**Comando exato:**

```sh
java -cp "$CP" SpikeGuardrails p4
```

**Exit code:** `0`.

**Saída relevante:**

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

**Fato observado:** `OutputGuardrailsConfig.MAX_RETRIES_DEFAULT=2` produziu **2 chamadas ao modelo** no total (1 inicial + 1 reprompt), não 3. O executor de guardrails trata `maxRetries` como número máximo de tentativas (`attempt < maxAttempts`). `LlmRetryPolicy.call` foi invocado uma única vez: `isTransient(OutputGuardrailException)` é `false`, então a política do Hive não acrescentou retries. A exceção final veio com a mensagem de "maximum number of retries".

**Inferência:** o risco P0 de "multiplicação por retryPolicy" **não se confirmou para exceção de guardrail**: a exceção só aparece depois de o executor interno terminar, e a política a vê como não transitória. Não foi testado o caso de erro transitório do provider **dentro** de cada tentativa de guardrail; esse risco permanece em aberto, sem conclusão.

**Resposta:** **2 chamadas ao modelo** por tentativa de `LlmRetryPolicy.call` nesse cenário.

---

## Limites, premissas não validadas e pontos de HITL

- **NÃO EXECUTADO (fora das quatro provas autorizadas):** gateway Spring completo, integração HTTP/502, `TurnOutcomeMapper`, concorrência com `@MemoryId`, latência de guardrail externo, output `successWith`, erro transitório do provider dentro do loop de guardrails. Motivo: não fazem parte das quatro perguntas do spike e exigiriam dependências/serviços adicionais; nenhum resultado foi inventado para esses itens. As quatro provas exigidas foram executadas com sucesso.
- **Premissas não validadas:** que a política de violação e o sinal ao usuário serão definidos pelo owner; que categorias/limiares de §9 permanecem pendentes; que o ponto de aplicação final será decidido em ADR, não neste relatório.
- **HITL necessário:** definir semântica de violação (bloqueio vs. rewrite vs. reprompt), tratamento de `unexpected` no classificador/mapeamento de resposta e aceitação ou não da divergência entre `telemetryPrompt` e prompt reescrito. Nenhuma dessas decisões foi tomada aqui.

## Integridade do workspace

Comando: `git -C /home/joao/fusionlf/wsProjeto/hive status --short` (antes e depois das provas).
**Exit code:** `0`. **Saída idêntica nos dois momentos:**

```text
?? .spec/prd/prd-langchain4j-guardrails/
?? .spec/security/
```

Ambas já existiam no baseline; nenhuma alteração nova atribuível a este spike.
