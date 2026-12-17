# Respostas a ameaças — backend do assistente Hive

Fase 3 do plano (`.spec/security/threat-model-plan.md:36-42`). Dono da fase: a definir (usuário). Escopo: `assistant`, `publicapi`, `history`, `ai`, `security`. Data: 2026-11-29.

## Como ler
- Cada linha corresponde a uma ameaça da lista anterior; nada aqui foi decidido.
- **A decidir:** você ainda não escolheu o que fazer; não é plano nem ordem de trabalho.
- Quando houver decisão, ela entra como: mitigar, eliminar, transferir ou aceitar.
- Colunas: parte do mapa · tipo de problema · risco · resposta · dono · motivo e fonte.


## Atores

| Nó do DFD | STRIDE | Risco | Resposta | Dono | Motivo / fonte |
|---|---|---|---|---|---|
| Cliente da API pública | S | m | a decidir | a definir (usuário) | chave/JWT pode ser roubada — `dfd-backend.md:12` |
| Cliente da API pública | T | b | a decidir | a definir (usuário) | `messages[]` é dado do chamador — `dfd-backend.md:12` |
| Cliente da API pública | R | b | a decidir | a definir (usuário) | trace associa ao cliente — `dfd-backend.md:12` |
| Cliente da API pública | I | m | a decidir | a definir (usuário) | pode pedir o template de volta — `dfd-backend.md:12` |
| Cliente da API pública | D | b | a decidir | a definir (usuário) | limites e cota em `:121` — `dfd-backend.md:12` |
| Cliente da API pública | E | b | a decidir | a definir (usuário) | role system rejeitada; allowlist em `:153` — `dfd-backend.md:12` |
| Usuário interno autenticado | S | m | a decidir | a definir (usuário) | sessão pode ser sequestrada — `dfd-backend.md:13` |
| Usuário interno autenticado | T | m | a decidir | a definir (usuário) | escreve histórico persistido — `dfd-backend.md:13` |
| Usuário interno autenticado | R | b | a decidir | a definir (usuário) | trace registra o turno — `dfd-backend.md:13` |
| Usuário interno autenticado | I | m | a decidir | a definir (usuário) | mesmo vazamento de template — `dfd-backend.md:13` |
| Usuário interno autenticado | D | b | a decidir | a definir (usuário) | janela de 20 mensagens — `dfd-backend.md:13` |
| Usuário interno autenticado | E | b | a decidir | a definir (usuário) | sessão filtrada por tenant e usuário — `dfd-backend.md:13` |
| Administrador de template | S | m | a decidir | a definir (usuário) | conta admin é alvo — `dfd-backend.md:14` |
| Administrador de template | T | a | a decidir | a definir (usuário) | conteúdo vira instrução; CRUD valida só não vazio em `PromptTemplateServiceImpl.java:44` — `dfd-backend.md:14` |
| Administrador de template | R | b | a decidir | a definir (usuário) | CRUD rastreável — `dfd-backend.md:14` |
| Administrador de template | I | a | a decidir | a definir (usuário) | segredo inserido no template vaza — `dfd-backend.md:14` |
| Administrador de template | E | m | a decidir | a definir (usuário) | define instrução para todos os clientes do tenant — `dfd-backend.md:14` |
| Provedor de LLM externo | S | m | a decidir | a definir (usuário) | endpoint/baseUrl configurável — `dfd-backend.md:15` |
| Provedor de LLM externo | T | b | a decidir | a definir (usuário) | resposta é texto — `dfd-backend.md:15` |
| Provedor de LLM externo | R | b | a decidir | a definir (usuário) | trace registra a resposta — `dfd-backend.md:15` |
| Provedor de LLM externo | I | m | a decidir | a definir (usuário) | prompt sai do backend — `dfd-backend.md:15` |
| Provedor de LLM externo | D | b | a decidir | a definir (usuário) | turno tem limite de tempo — `dfd-backend.md:15` |

## Processos

| Nó do DFD | STRIDE | Risco | Resposta | Dono | Motivo / fonte |
|---|---|---|---|---|---|
| Filtro de segurança da API pública | S | m | a decidir | a definir (usuário) | autentica chave/JWT — `dfd-backend.md:21` |
| Filtro de segurança da API pública | T | b | a decidir | a definir (usuário) | atributos vêm do token verificados em `PublicApiSecurityFilter.java:91-97` — `dfd-backend.md:21` |
| Filtro de segurança da API pública | R | b | a decidir | a definir (usuário) | clientId registrado — `dfd-backend.md:21` |
| Filtro de segurança da API pública | I | m | a decidir | a definir (usuário) | atributos de prompt param no request — `dfd-backend.md:21` |
| Filtro de segurança da API pública | D | b | a decidir | a definir (usuário) | rejeição antes do turno — `dfd-backend.md:21` |
| Filtro de segurança da API pública | E | m | a decidir | a definir (usuário) | tenant vem do claim em `:142-143` — `dfd-backend.md:21` |
| Controller de completions | S | b | a decidir | a definir (usuário) | herda autenticação do filtro — `dfd-backend.md:22` |
| Controller de completions | T | b | a decidir | a definir (usuário) | body validado por anotação — `dfd-backend.md:22` |
| Controller de completions | R | b | a decidir | a definir (usuário) | sem escrita própria — `dfd-backend.md:22` |
| Controller de completions | I | b | a decidir | a definir (usuário) | não expõe template — `dfd-backend.md:22` |
| Controller de completions | D | b | a decidir | a definir (usuário) | request pequeno — `dfd-backend.md:22` |
| Serviço de chat público | S | b | a decidir | a definir (usuário) | clientId do contexto — `dfd-backend.md:23` |
| Serviço de chat público | T | m | a decidir | a definir (usuário) | `messages[]` influencia a resposta — `dfd-backend.md:23` |
| Serviço de chat público | R | b | a decidir | a definir (usuário) | trace com turnId — `dfd-backend.md:23` |
| Serviço de chat público | I | m | a decidir | a definir (usuário) | template na resposta — `dfd-backend.md:23` |
| Serviço de chat público | D | m | a decidir | a definir (usuário) | limites e cota em `:121`, `:144-145` — `dfd-backend.md:23` |
| Serviço de chat público | E | m | a decidir | a definir (usuário) | allowlist e versão fixada em `:153` — `dfd-backend.md:23` |
| Resolvedor de grant do prompt | S | b | a decidir | a definir (usuário) | sem credencial própria — `dfd-backend.md:24` |
| Resolvedor de grant do prompt | T | m | a decidir | a definir (usuário) | versão fixada ou status ativo — `dfd-backend.md:24` |
| Resolvedor de grant do prompt | R | b | a decidir | a definir (usuário) | decisão rastreável por metadata — `dfd-backend.md:24` |
| Resolvedor de grant do prompt | I | b | a decidir | a definir (usuário) | só código/versão — `dfd-backend.md:24` |
| Resolvedor de grant do prompt | E | m | a decidir | a definir (usuário) | allowlist em `PromptGrantResolver.java:25-55` — `dfd-backend.md:24` |
| Resolvedor de provider/modelo | S | b | a decidir | a definir (usuário) | sem credencial própria — `dfd-backend.md:25` |
| Resolvedor de provider/modelo | T | b | a decidir | a definir (usuário) | catálogo valida antes da credencial — `dfd-backend.md:25` |
| Resolvedor de provider/modelo | R | b | a decidir | a definir (usuário) | provider efetivo na resposta — `dfd-backend.md:25` |
| Resolvedor de provider/modelo | I | m | a decidir | a definir (usuário) | escolha de provider/baseUrl — `dfd-backend.md:25` |
| Resolvedor de provider/modelo | E | b | a decidir | a definir (usuário) | override inválido é 400 — `dfd-backend.md:25` |
| Serviço de chat interno | S | m | a decidir | a definir (usuário) | sessão do usuário — `dfd-backend.md:26` |
| Serviço de chat interno | T | m | a decidir | a definir (usuário) | histórico de 20 mensagens reentra — `dfd-backend.md:26` |
| Serviço de chat interno | R | b | a decidir | a definir (usuário) | trace do turno — `dfd-backend.md:26` |
| Serviço de chat interno | I | m | a decidir | a definir (usuário) | template na resposta — `dfd-backend.md:26` |
| Serviço de chat interno | D | b | a decidir | a definir (usuário) | janela limita duração — `dfd-backend.md:26` |
| Serviço de chat interno | E | b | a decidir | a definir (usuário) | escopo por tenant e usuário — `dfd-backend.md:26` |
| Gateway de turno | S | b | a decidir | a definir (usuário) | credencial resolvida pelo tenant — `dfd-backend.md:27` |
| Gateway de turno | T | m | a decidir | a definir (usuário) | system-first em `AbstractLangChain4jTurnGateway.java:118` — `dfd-backend.md:27` |
| Gateway de turno | R | b | a decidir | a definir (usuário) | prompt medido, nunca logado — `dfd-backend.md:27` |
| Gateway de turno | I | a | a decidir | a definir (usuário) | prompt e credencial saem para o provedor — `dfd-backend.md:27` |
| Gateway de turno | D | b | a decidir | a definir (usuário) | MEMORY limitada a 64 mensagens — `dfd-backend.md:27` |
| Gateway de turno | E | m | a decidir | a definir (usuário) | role SYSTEM preservado em `ProviderMessages.java:57` — `dfd-backend.md:27` |
| Mapeador de desfecho | T | m | a decidir | a definir (usuário) | trace pode ser alterado sem integridade observada — `dfd-backend.md:28` |
| Mapeador de desfecho | R | a | a decidir | a definir (usuário) | sem assinatura ou append-only observado — `dfd-backend.md:28` |
| Mapeador de desfecho | I | b | a decidir | a definir (usuário) | metadados contados (tamanhos, contagens e `finishReason`), sem texto do modelo — `dfd-backend.md:28`; `TurnOutcomeMapper.java:185-205` |
| Mapeador de desfecho | D | b | a decidir | a definir (usuário) | falha aborta o turno — `dfd-backend.md:28` |
| Guarda de cota | S | b | a decidir | a definir (usuário) | chave identificada no request — `dfd-backend.md:29` |
| Guarda de cota | T | m | a decidir | a definir (usuário) | contador em Redis pode ser alterado — `dfd-backend.md:29` |
| Guarda de cota | R | b | a decidir | a definir (usuário) | decisão exposta em headers — `dfd-backend.md:29` |
| Guarda de cota | I | b | a decidir | a definir (usuário) | sem dado sensível — `dfd-backend.md:29` |
| Guarda de cota | D | m | a decidir | a definir (usuário) | contagem é o próprio controle — `dfd-backend.md:29` |

## Fluxos

| Nó do DFD | STRIDE | Risco | Resposta | Dono | Motivo / fonte |
|---|---|---|---|---|---|
| F1 cliente → filtro | S | m | a decidir | a definir (usuário) | chave/JWT falsificada — `dfd-backend.md:35` |
| F1 cliente → filtro | T | b | a decidir | a definir (usuário) | canais autenticados — `dfd-backend.md:35` |
| F1 cliente → filtro | R | b | a decidir | a definir (usuário) | clientId no trace — `dfd-backend.md:35` |
| F1 cliente → filtro | I | m | a decidir | a definir (usuário) | claims de prompt viajam — `dfd-backend.md:35` |
| F1 cliente → filtro | D | b | a decidir | a definir (usuário) | rejeição imediata — `dfd-backend.md:35` |
| F1 cliente → filtro | E | m | a decidir | a definir (usuário) | tenant do claim — `dfd-backend.md:35` |
| F2 filtro → serviço público | S | b | a decidir | a definir (usuário) | atributos do filtro — `dfd-backend.md:36` |
| F2 filtro → serviço público | T | m | a decidir | a definir (usuário) | `messages[]` controlado pelo chamador — `dfd-backend.md:36` |
| F2 filtro → serviço público | R | b | a decidir | a definir (usuário) | request ligado ao cliente — `dfd-backend.md:36` |
| F2 filtro → serviço público | I | m | a decidir | a definir (usuário) | `prompt_code` e allowlist — `dfd-backend.md:36` |
| F2 filtro → serviço público | D | b | a decidir | a definir (usuário) | `:121` — `dfd-backend.md:36` |
| F2 filtro → serviço público | E | m | a decidir | a definir (usuário) | role system rejeitada em `:78` — `dfd-backend.md:36` |
| F3 serviço → resolvedor de grant | S | b | a decidir | a definir (usuário) | sem autenticação nova — `dfd-backend.md:37` |
| F3 serviço → resolvedor de grant | T | m | a decidir | a definir (usuário) | pinned/active alterável no store — `dfd-backend.md:37` |
| F3 serviço → resolvedor de grant | R | b | a decidir | a definir (usuário) | versão na metadata — `dfd-backend.md:37` |
| F3 serviço → resolvedor de grant | I | b | a decidir | a definir (usuário) | só código e versão — `dfd-backend.md:37` |
| F3 serviço → resolvedor de grant | E | m | a decidir | a definir (usuário) | allowlist em `:153` — `dfd-backend.md:37` |
| F4 serviço → resolvedor de provider | S | b | a decidir | a definir (usuário) | tenant do contexto — `dfd-backend.md:38` |
| F4 serviço → resolvedor de provider | T | b | a decidir | a definir (usuário) | catálogo valida — `dfd-backend.md:38` |
| F4 serviço → resolvedor de provider | R | b | a decidir | a definir (usuário) | provider efetivo na resposta — `dfd-backend.md:38` |
| F4 serviço → resolvedor de provider | I | m | a decidir | a definir (usuário) | baseUrl do tenant — `dfd-backend.md:38` |
| F4 serviço → resolvedor de provider | E | b | a decidir | a definir (usuário) | catálogo valida antes da credencial — `dfd-backend.md:38` |
| F5 serviço → gateway | S | b | a decidir | a definir (usuário) | credencial resolvida — `dfd-backend.md:39` |
| F5 serviço → gateway | T | m | a decidir | a definir (usuário) | conversa do request influencia o prompt — `dfd-backend.md:39` |
| F5 serviço → gateway | R | b | a decidir | a definir (usuário) | turnId — `dfd-backend.md:39` |
| F5 serviço → gateway | I | a | a decidir | a definir (usuário) | template e credencial no `TurnRequest` — `dfd-backend.md:39` |
| F5 serviço → gateway | D | b | a decidir | a definir (usuário) | chamada síncrona — `dfd-backend.md:39` |
| F5 serviço → gateway | E | m | a decidir | a definir (usuário) | role system vem só do template — `dfd-backend.md:39` |
| F6 interno → gateway | S | m | a decidir | a definir (usuário) | sessão — `dfd-backend.md:40` |
| F6 interno → gateway | T | m | a decidir | a definir (usuário) | histórico persistido — `dfd-backend.md:40` |
| F6 interno → gateway | R | b | a decidir | a definir (usuário) | trace da sessão — `dfd-backend.md:40` |
| F6 interno → gateway | I | m | a decidir | a definir (usuário) | histórico + template — `dfd-backend.md:40` |
| F6 interno → gateway | D | b | a decidir | a definir (usuário) | janela de 20 — `dfd-backend.md:40` |
| F6 interno → gateway | E | m | a decidir | a definir (usuário) | SYSTEM preservado em `ProviderMessages.java:57` — `dfd-backend.md:40` |
| F7 gateway → provedor → gateway | S | m | a decidir | a definir (usuário) | endpoint externo — `dfd-backend.md:41` |
| F7 gateway → provedor → gateway | T | b | a decidir | a definir (usuário) | resposta texto — `dfd-backend.md:41` |
| F7 gateway → provedor → gateway | R | b | a decidir | a definir (usuário) | trace registra — `dfd-backend.md:41` |
| F7 gateway → provedor → gateway | I | a | a decidir | a definir (usuário) | prompt e chave saem do backend — `dfd-backend.md:41` |
| F7 gateway → provedor → gateway | D | b | a decidir | a definir (usuário) | timeout de turno — `dfd-backend.md:41` |
| F8 serviço → guarda de cota | S | b | a decidir | a definir (usuário) | keyId do request — `dfd-backend.md:42` |
| F8 serviço → guarda de cota | T | m | a decidir | a definir (usuário) | contador Redis — `dfd-backend.md:42` |
| F8 serviço → guarda de cota | R | b | a decidir | a definir (usuário) | limites em headers — `dfd-backend.md:42` |
| F8 serviço → guarda de cota | I | b | a decidir | a definir (usuário) | sem dado sensível — `dfd-backend.md:42` |
| F8 serviço → guarda de cota | D | m | a decidir | a definir (usuário) | cota é o controle — `dfd-backend.md:42` |
| F9 serviço → mapeador | T | m | a decidir | a definir (usuário) | trace pode ser contaminado — `dfd-backend.md:43` |
| F9 serviço → mapeador | R | a | a decidir | a definir (usuário) | sem integridade observada — `dfd-backend.md:43` |
| F9 serviço → mapeador | I | b | a decidir | a definir (usuário) | metadados contados (tamanhos, contagens e `finishReason`), sem texto do modelo — `dfd-backend.md:43`; `TurnOutcomeMapper.java:185-205` |
| F9 serviço → mapeador | D | b | a decidir | a definir (usuário) | erro aborta — `dfd-backend.md:43` |

## Stores

| Nó do DFD | STRIDE | Risco | Resposta | Dono | Motivo / fonte |
|---|---|---|---|---|---|
| Template de prompt | S | b | a decidir | a definir (usuário) | escrita por admin autenticado — `dfd-backend.md:49` |
| Template de prompt | T | a | a decidir | a definir (usuário) | conteúdo vira system instruction — `dfd-backend.md:49` |
| Template de prompt | R | b | a decidir | a definir (usuário) | versão incrementada no CRUD — `dfd-backend.md:49` |
| Template de prompt | I | a | a decidir | a definir (usuário) | segredo no template vaza ao chamador — `dfd-backend.md:49` |
| Template de prompt | E | m | a decidir | a definir (usuário) | define comportamento para o tenant — `dfd-backend.md:49` |
| Histórico de mensagens | S | b | a decidir | a definir (usuário) | escopo por sessão/tenant — `dfd-backend.md:50` |
| Histórico de mensagens | T | m | a decidir | a definir (usuário) | dado reinserido no prompt — `dfd-backend.md:50` |
| Histórico de mensagens | R | b | a decidir | a definir (usuário) | timestamp de criação — `dfd-backend.md:50` |
| Histórico de mensagens | I | m | a decidir | a definir (usuário) | conteúdo antigo influencia respostas — `dfd-backend.md:50` |
| Histórico de mensagens | D | b | a decidir | a definir (usuário) | janela de 20 mensagens — `dfd-backend.md:50` |
| Histórico de mensagens | E | m | a decidir | a definir (usuário) | role SYSTEM preservado — `dfd-backend.md:50` |
| Sessão de chat | S | m | a decidir | a definir (usuário) | sessionId como segredo de acesso — `dfd-backend.md:51` |
| Sessão de chat | T | b | a decidir | a definir (usuário) | verificação em `ChatMessageServiceImpl.java:59` — `dfd-backend.md:51` |
| Sessão de chat | R | b | a decidir | a definir (usuário) | vínculo com usuário — `dfd-backend.md:51` |
| Sessão de chat | I | b | a decidir | a definir (usuário) | metadados da sessão — `dfd-backend.md:51` |
| Sessão de chat | E | b | a decidir | a definir (usuário) | filtro tenant/usuário — `dfd-backend.md:51` |
| Credencial de provider | S | m | a decidir | a definir (usuário) | chave mestra como alvo — `dfd-backend.md:52` |
| Credencial de provider | T | b | a decidir | a definir (usuário) | cifra AES-256-GCM em `AesGcmAttributeConverter.java:31` — `dfd-backend.md:52` |
| Credencial de provider | R | b | a decidir | a definir (usuário) | rotação registrada — `dfd-backend.md:52` |
| Credencial de provider | I | a | a decidir | a definir (usuário) | chave em claro se vazada — `dfd-backend.md:52` |
| Credencial de provider | E | a | a decidir | a definir (usuário) | acesso à credencial é privilégio alto — `dfd-backend.md:52` |
| Contador de cota | S | b | a decidir | a definir (usuário) | chave do Redis — `dfd-backend.md:53` |
| Contador de cota | T | m | a decidir | a definir (usuário) | contador manipulável — `dfd-backend.md:53` |
| Contador de cota | R | b | a decidir | a definir (usuário) | janela de tempo — `dfd-backend.md:53` |
| Contador de cota | I | b | a decidir | a definir (usuário) | sem dado sensível — `dfd-backend.md:53` |
| Contador de cota | D | m | a decidir | a definir (usuário) | esgotar cota é o controle — `dfd-backend.md:53` |

## Fronteiras de confiança

| Nó do DFD | STRIDE | Risco | Resposta | Dono | Motivo / fonte |
|---|---|---|---|---|---|
| Externo → backend | S | m | a decidir | a definir (usuário) | autenticação em `PublicApiSecurityFilter.java:91-97` — `dfd-backend.md:59` |
| Externo → backend | T | m | a decidir | a definir (usuário) | `messages[]` — `dfd-backend.md:59` |
| Externo → backend | R | b | a decidir | a definir (usuário) | cliente no trace — `dfd-backend.md:59` |
| Externo → backend | I | m | a decidir | a definir (usuário) | allowlist e limites — `dfd-backend.md:59` |
| Externo → backend | D | m | a decidir | a definir (usuário) | `:121` — `dfd-backend.md:59` |
| Externo → backend | E | m | a decidir | a definir (usuário) | role system rejeitada em `:78` — `dfd-backend.md:59` |
| Backend → template | S | b | a decidir | a definir (usuário) | template é do tenant — `dfd-backend.md:60` |
| Backend → template | T | a | a decidir | a definir (usuário) | conteúdo é instrução — `dfd-backend.md:60` |
| Backend → template | R | b | a decidir | a definir (usuário) | versão na metadata — `dfd-backend.md:60` |
| Backend → template | I | m | a decidir | a definir (usuário) | vazamento do template — `dfd-backend.md:60` |
| Backend → template | E | m | a decidir | a definir (usuário) | grant em `PromptGrantResolver.java:25-55` — `dfd-backend.md:60` |
| Backend → histórico | S | m | a decidir | a definir (usuário) | sessão — `dfd-backend.md:61` |
| Backend → histórico | T | m | a decidir | a definir (usuário) | dado reentrante — `dfd-backend.md:61` |
| Backend → histórico | R | b | a decidir | a definir (usuário) | timestamp — `dfd-backend.md:61` |
| Backend → histórico | I | m | a decidir | a definir (usuário) | conteúdo antigo — `dfd-backend.md:61` |
| Backend → histórico | D | b | a decidir | a definir (usuário) | janela de 20 — `dfd-backend.md:61` |
| Backend → histórico | E | m | a decidir | a definir (usuário) | SYSTEM em `ProviderMessages.java:57` — `dfd-backend.md:61` |
| Backend → provedor externo | S | m | a decidir | a definir (usuário) | baseUrl — `dfd-backend.md:62` |
| Backend → provedor externo | T | b | a decidir | a definir (usuário) | resposta texto — `dfd-backend.md:62` |
| Backend → provedor externo | R | b | a decidir | a definir (usuário) | trace — `dfd-backend.md:62` |
| Backend → provedor externo | I | a | a decidir | a definir (usuário) | prompt e credencial saem — `dfd-backend.md:62` |
| Backend → provedor externo | D | b | a decidir | a definir (usuário) | system-first em `:118` — `dfd-backend.md:62` |
| Turno público → sessão | S | b | a decidir | a definir (usuário) | sem sessão no request — `dfd-backend.md:63` |
| Turno público → sessão | T | b | a decidir | a definir (usuário) | conversa isolada por request — `dfd-backend.md:63` |
| Turno público → sessão | R | b | a decidir | a definir (usuário) | trace sem sessionId — `dfd-backend.md:63` |
| Turno público → sessão | I | b | a decidir | a definir (usuário) | sem histórico persistido — `dfd-backend.md:63` |
| Turno público → sessão | D | b | a decidir | a definir (usuário) | request descartado — `dfd-backend.md:63` |

## Limites

Nenhuma linha afirma bloqueio ou escolhe destino de risco. As respostas viram decisão quando o usuário escolher `mitigate`, `eliminate`, `transfer` ou `accept` por ameaça; a Fase 4 (revisão) verifica se as decisões e os motivos estão completos.
