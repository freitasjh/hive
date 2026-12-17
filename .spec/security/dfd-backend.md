# DFD textual — backend do assistente Hive

Fase 1 do plano de threat modeling (`.spec/security/threat-model-plan.md:20`).
Data: 2026-11-29 · Dono da fase: a definir (usuário) · Escopo: `assistant`, `publicapi`, `history`, `ai`, `security` (backend). Módulos `ai` e `security` incluídos conforme D1: `AbstractLangChain4jTurnGateway.java:27`, `PublicApiSecurityFilter.java:12,21`. Componentes fora do backend não são modelados — fora do escopo afirmado.

Mapa do sistema: atores em desenho, processos, fluxos, stores e fronteiras. Cada nó tem sua evidência mais adiante. Controles citados são **observados**, não promessa de bloqueio.

## Como ler
- **Caixa:** alguém ou alguma parte do sistema; **seta:** informação que passa de um para outro.
- **Store:** onde algo fica guardado (template, histórico, credencial, cota).
- **Fronteira:** ponto onde o dado muda de confiança.
- `arquivo:linha` é a prova no código; "a definir (usuário)" é decisão pendente.

## Atores

```mermaid
flowchart LR
    C[Cliente da API pública] -->|chave ou JWT| F[Filtro de segurança]
    U[Usuário autenticado] -->|sessão| CI[Serviço de chat interno]
    AD[Administrador de template] -->|cria ou edita| T[(Template de prompt)]
    F --> P[Serviço de chat público]
    P --> T
    P --> G[Gateway de turno]
    CI --> G
    CI --> H[(Histórico de mensagens)]
    G --> H
    G --> CR[(Credencial de provider)]
    G --> E[Provedor de LLM externo]
    P --> Q[(Cota em Redis)]
    P --> O[Mapeador de desfecho]
```

Legenda dos atores (evidência curta):
- Cliente da API pública — `PublicApiSecurityFilter.java:80-97`.
- Usuário autenticado interno — `ChatControllerV1.java:41`.
- Administrador de template — `PromptTemplateControllerV1.java:51`.
- Provedor de LLM externo — `TurnRequest.java:46`.

## Processos

| Processo | O que faz | Evidência |
|---|---|---|
| Filtro de segurança da API pública | Autentica, resolve tenant e grava atributos da requisição | `PublicApiSecurityFilter.java:91-97`, `:142-143` |
| Controller de completions | Recebe o request e chama o serviço | `backend/publicapi/web/internal/v1/src/main/java/br/com/systec/hive/publicapi/web/internal/v1/controller/PublicChatControllerV1.java:66-69` |
| Serviço de chat público | Valida role, limites e allowlist; aplica cota; monta conversa; chama o gateway | `backend/publicapi/impl/src/main/java/br/com/systec/hive/publicapi/impl/service/PublicChatServiceImpl.java:71`, `:78`, `:121`, `:153`, `:144-145`, `:172-186` |
| Resolvedor de grant do prompt | Escolhe template por allowlist, versão fixada ou ativo | `backend/publicapi/impl/src/main/java/br/com/systec/hive/publicapi/impl/service/PromptGrantResolver.java:25-55` |
| Resolvedor de provider/módelo | Resolve provider e modelo do tenant | `backend/publicapi/impl/src/main/java/br/com/systec/hive/publicapi/impl/service/PublicChatServiceImpl.java:161`; `backend/assistant/api/src/main/java/br/com/systec/hive/assistant/api/service/TurnPolicyResolver.java:13` |
| Serviço de chat interno | Busca histórico e chama o gateway na sessão do usuário | `backend/assistant/impl/src/main/java/br/com/systec/hive/assistant/impl/service/ChatServiceImpl.java:240-242` |
| Gateway de turno | Monta prompt com system primeiro e chama o modelo | `backend/ai/impl/src/main/java/br/com/systec/hive/ai/impl/AbstractLangChain4jTurnGateway.java:69`, `:118`; `backend/ai/api/src/main/java/br/com/systec/hive/ai/api/port/ChatTurnGateway.java:36` |
| Mapeador de desfecho | Registra trace do turno | `backend/assistant/impl/src/main/java/br/com/systec/hive/assistant/impl/service/TurnOutcomeMapper.java:115` |
| Guarda de cota | Conta requisições por chave ou tenant | `backend/publicapi/impl/src/main/java/br/com/systec/hive/publicapi/impl/quota/RedisQuotaGuard.java:168`, `:178` |

## Fluxos

| # | De → Para | Dado | Evidência |
|---|---|---|---|
| F1 | Cliente público → filtro | Chave/JWT, `pcode`, `plock`, `plim` | `PublicApiSecurityFilter.java:91-97` |
| F2 | Filtro → serviço de chat público | `messages[]`, `prompt_code`, tenant, atributos | `PublicChatServiceImpl.java:76`, `:98-118`, `:141` |
| F3 | Serviço público → resolvedor de grant | `prompt_code` + allowlist + versão fixada | `PublicChatServiceImpl.java:153`; `PromptGrantResolver.java:25-55` |
| F4 | Serviço público → resolvedor de provider | `tenantId` | `PublicChatServiceImpl.java:161` |
| F5 | Serviço público → gateway | `TurnRequest`: template, credencial, conversa do request | `PublicChatServiceImpl.java:172-186`; `TurnRequest.java:46` |
| F6 | Usuário interno → serviço interno → gateway | sessão, histórico, template | `ChatControllerV1.java:41`; `ChatServiceImpl.java:240-242` |
| F7 | Gateway → provedor externo → gateway | prompt e resposta em texto | `ChatTurnGateway.java:36`; `TurnRequest.java:46` |
| F8 | Serviço → guarda de cota | `keyId` ou `tenantId` e limite | `PublicChatServiceImpl.java:144-145` |
| F9 | Serviço → mapeador de desfecho | trace do turno: metadados contados (tamanhos, contagens e `finishReason`), sem texto do modelo | `PublicChatServiceImpl.java:192-193`; `TurnOutcomeMapper.java:115`, `:185-205` |

## Stores

| Store | Natureza | Evidência |
|---|---|---|
| Template de prompt | Persistido por tenant; conteúdo vira system message | `backend/assistant/impl/src/main/java/br/com/systec/hive/assistant/impl/service/PromptTemplateServiceImpl.java:36-56`; `backend/assistant/api/src/main/java/br/com/systec/hive/assistant/api/domain/TurnPrompts.java:27` |
| Histórico de mensagens | Persistido por sessão e tenant; janela de 20 mensagens | `backend/history/impl/src/main/java/br/com/systec/hive/history/impl/service/ChatMessageServiceImpl.java:69-73` |
| Sessão de chat | Verificada por sessão, tenant e usuário | `backend/history/impl/src/main/java/br/com/systec/hive/history/impl/service/ChatMessageServiceImpl.java:59` |
| Credencial de provider | Cifrada em repouso com AES-256-GCM | `backend/assistant/impl/src/main/java/br/com/systec/hive/assistant/impl/converter/AesGcmAttributeConverter.java:31`; `backend/assistant/impl/src/main/java/br/com/systec/hive/assistant/impl/security/ProviderMasterKey.java:12` |
| Contador de cota | Redis, por chave ou tenant | `RedisQuotaGuard.java:168`, `:178` |

## Fronteiras de confiança

| Fronteira | Travessia | Controle observado |
|---|---|---|
| Externo → backend | F1, F2 | Autenticação e atributos em `PublicApiSecurityFilter.java:91-97`; role `system` rejeitada em `PublicChatServiceImpl.java:78`; limites em `:121` |
| Backend → template | F3 | Allowlist, versão fixada e status ativo em `PromptGrantResolver.java:25-55` — template é **instrução** |
| Backend → histórico | F6 | Escopo por sessão e tenant em `ChatMessageServiceImpl.java:59`, `:69-73`; conversa reconstruída em `ProviderMessages.java:57` — histórico é **dado** |
| Backend → provedor externo | F7 | System message na frente em `AbstractLangChain4jTurnGateway.java:118`; credencial cifrada no store, nunca renderizada em `TurnRequest.java:41`, `:74` |
| Turno público → sessão | F5 | Conversa vem do próprio request; serviço público não cria sessão (`PublicChatServiceImpl.java:172-186`) |

## Notas para a Fase 2

- O DFD mostra duas entradas de dado não confiável: `messages[]` no caminho público e histórico persistido no caminho interno.
- Os quatro cenários do threat model atual se encaixam nestas travessias; a matriz STRIDE deve cobrir também F1 (autenticação), F8 (cota) e F9 (trace).
- Nenhum nó aqui afirma que um controle bloqueia prompt injection; apenas registra onde o controle existe.
