# Matriz STRIDE — backend do assistente Hive

Fase 2 do plano (`.spec/security/threat-model-plan.md:28-34`). Dono da fase: a definir (usuário). Escopo: `assistant`, `publicapi`, `history`, `ai`, `security` — apenas backend. Data: 2026-11-29.

## Como ler
- Cada linha é uma parte do mapa; cada letra S/T/R/I/D/E é um tipo de problema possível.
- `A(b)` risco baixo · `A(m)` médio · `A(a)` alto · `NA` não se aplica, com motivo.
- É estimativa qualitativa, não taxa medida; controle citado é observado, não promessa.
- "STRIDE" é só uma lista de perguntas: trocar identidade, mexer, apagar rastro, vazar, travar, subir de nível.

## Atores

| Nó | S | T | R | I | D | E | Fonte |
|---|---|---|---|---|---|---|---|
| Cliente da API pública | `A(m)` chave/JWT pode ser roubada | `A(b)` `messages[]` é dado do chamador | `A(b)` trace associa ao cliente | `A(m)` pode pedir o template de volta | `A(b)` limites e cota em `:121` | `A(b)` role system rejeitada; allowlist em `:153` | `dfd-backend.md:12` |
| Usuário interno autenticado | `A(m)` sessão pode ser sequestrada | `A(m)` escreve histórico persistido | `A(b)` trace registra o turno | `A(m)` mesmo vazamento de template | `A(b)` janela de 20 mensagens | `A(b)` sessão filtrada por tenant e usuário | `dfd-backend.md:13` |
| Administrador de template | `A(m)` conta admin é alvo | `A(a)` conteúdo vira instrução; CRUD valida só não vazio em `PromptTemplateServiceImpl.java:44` | `A(b)` CRUD rastreável | `A(a)` segredo inserido no template vaza | `NA` não participa do turno | `A(m)` define instrução para todos os clientes do tenant | `dfd-backend.md:14` |
| Provedor de LLM externo | `A(m)` endpoint/baseUrl configurável | `A(b)` resposta é texto | `A(b)` trace registra a resposta | `A(m)` prompt sai do backend | `A(b)` turno tem limite de tempo | `NA` sem ferramentas conectadas hoje | `dfd-backend.md:15` |

## Processos

| Nó | S | T | R | I | D | E | Fonte |
|---|---|---|---|---|---|---|---|
| Filtro de segurança da API pública | `A(m)` autentica chave/JWT | `A(b)` atributos vêm do token verificados em `PublicApiSecurityFilter.java:91-97` | `A(b)` clientId registrado | `A(m)` atributos de prompt param no request | `A(b)` rejeição antes do turno | `A(m)` tenant vem do claim em `:142-143` | `dfd-backend.md:21` |
| Controller de completions | `A(b)` herda autenticação do filtro | `A(b)` body validado por anotação | `A(b)` sem escrita própria | `A(b)` não expõe template | `A(b)` request pequeno | `NA` não decide permissão | `dfd-backend.md:22` |
| Serviço de chat público | `A(b)` clientId do contexto | `A(m)` `messages[]` influencia a resposta | `A(b)` trace com turnId | `A(m)` template na resposta | `A(m)` limites e cota em `:121`, `:144-145` | `A(m)` allowlist e versão fixada em `:153` | `dfd-backend.md:23` |
| Resolvedor de grant do prompt | `A(b)` sem credencial própria | `A(m)` versão fixada ou status ativo | `A(b)` decisão rastreável por metadata | `A(b)` só código/versão | `NA` não consome turno | `A(m)` allowlist em `PromptGrantResolver.java:25-55` | `dfd-backend.md:24` |
| Resolvedor de provider/modelo | `A(b)` sem credencial própria | `A(b)` catálogo valida antes da credencial | `A(b)` provider efetivo na resposta | `A(m)` escolha de provider/baseUrl | `NA` fora do caminho de cota | `A(b)` override inválido é 400 | `dfd-backend.md:25` |
| Serviço de chat interno | `A(m)` sessão do usuário | `A(m)` histórico de 20 mensagens reentra | `A(b)` trace do turno | `A(m)` template na resposta | `A(b)` janela limita duração | `A(b)` escopo por tenant e usuário | `dfd-backend.md:26` |
| Gateway de turno | `A(b)` credencial resolvida pelo tenant | `A(m)` system-first em `AbstractLangChain4jTurnGateway.java:118` | `A(b)` prompt medido, nunca logado | `A(a)` prompt e credencial saem para o provedor | `A(b)` MEMORY limitada a 64 mensagens | `A(m)` role SYSTEM preservado em `ProviderMessages.java:57` | `dfd-backend.md:27` |
| Mapeador de desfecho | `NA` não autentica | `A(m)` trace pode ser alterado sem integridade observada | `A(a)` sem assinatura ou append-only observado | `A(b)` metadados contados (tamanhos, contagens e `finishReason`), sem texto do modelo — `TurnOutcomeMapper.java:185-205` | `A(b)` falha aborta o turno | `NA` não executa ação | `dfd-backend.md:28` |
| Guarda de cota | `A(b)` chave identificada no request | `A(m)` contador em Redis pode ser alterado | `A(b)` decisão exposta em headers | `A(b)` sem dado sensível | `A(m)` contagem é o próprio controle | `NA` não concede privilégio | `dfd-backend.md:29` |

## Fluxos

| Nó | S | T | R | I | D | E | Fonte |
|---|---|---|---|---|---|---|---|
| F1 cliente → filtro | `A(m)` chave/JWT falsificada | `A(b)` canais autenticados | `A(b)` clientId no trace | `A(m)` claims de prompt viajam | `A(b)` rejeição imediata | `A(m)` tenant do claim | `dfd-backend.md:35` |
| F2 filtro → serviço público | `A(b)` atributos do filtro | `A(m)` `messages[]` controlado pelo chamador | `A(b)` request ligado ao cliente | `A(m)` `prompt_code` e allowlist | `A(b)` `:121` | `A(m)` role system rejeitada em `:78` | `dfd-backend.md:36` |
| F3 serviço → resolvedor de grant | `A(b)` sem autenticação nova | `A(m)` pinned/active alterável no store | `A(b)` versão na metadata | `A(b)` só código e versão | `NA` fora do limite de requisição | `A(m)` allowlist em `:153` | `dfd-backend.md:37` |
| F4 serviço → resolvedor de provider | `A(b)` tenant do contexto | `A(b)` catálogo valida | `A(b)` provider efetivo na resposta | `A(m)` baseUrl do tenant | `NA` sem cota aqui | `A(b)` catálogo valida antes da credencial | `dfd-backend.md:38` |
| F5 serviço → gateway | `A(b)` credencial resolvida | `A(m)` conversa do request influencia o prompt | `A(b)` turnId | `A(a)` template e credencial no `TurnRequest` | `A(b)` chamada síncrona | `A(m)` role system vem só do template | `dfd-backend.md:39` |
| F6 interno → gateway | `A(m)` sessão | `A(m)` histórico persistido | `A(b)` trace da sessão | `A(m)` histórico + template | `A(b)` janela de 20 | `A(m)` SYSTEM preservado em `ProviderMessages.java:57` | `dfd-backend.md:40` |
| F7 gateway → provedor → gateway | `A(m)` endpoint externo | `A(b)` resposta texto | `A(b)` trace registra | `A(a)` prompt e chave saem do backend | `A(b)` timeout de turno | `NA` provedor não chama ferramentas do Hive | `dfd-backend.md:41` |
| F8 serviço → guarda de cota | `A(b)` keyId do request | `A(m)` contador Redis | `A(b)` limites em headers | `A(b)` sem dado sensível | `A(m)` cota é o controle | `NA` não altera permissão | `dfd-backend.md:42` |
| F9 serviço → mapeador | `NA` não autentica | `A(m)` trace pode ser contaminado | `A(a)` sem integridade observada | `A(b)` metadados contados (tamanhos, contagens e `finishReason`), sem texto do modelo — `TurnOutcomeMapper.java:185-205` | `A(b)` erro aborta | `NA` sem ação subsequente | `dfd-backend.md:43` |

## Stores

| Nó | S | T | R | I | D | E | Fonte |
|---|---|---|---|---|---|---|---|
| Template de prompt | `A(b)` escrita por admin autenticado | `A(a)` conteúdo vira system instruction | `A(b)` versão incrementada no CRUD | `A(a)` segredo no template vaza ao chamador | `NA` store não atende requisição direta | `A(m)` define comportamento para o tenant | `dfd-backend.md:49` |
| Histórico de mensagens | `A(b)` escopo por sessão/tenant | `A(m)` dado reinserido no prompt | `A(b)` timestamp de criação | `A(m)` conteúdo antigo influencia respostas | `A(b)` janela de 20 mensagens | `A(m)` role SYSTEM preservado | `dfd-backend.md:50` |
| Sessão de chat | `A(m)` sessionId como segredo de acesso | `A(b)` verificação em `ChatMessageServiceImpl.java:59` | `A(b)` vínculo com usuário | `A(b)` metadados da sessão | `NA` sem custo por sessão | `A(b)` filtro tenant/usuário | `dfd-backend.md:51` |
| Credencial de provider | `A(m)` chave mestra como alvo | `A(b)` cifra AES-256-GCM em `AesGcmAttributeConverter.java:31` | `A(b)` rotação registrada | `A(a)` chave em claro se vazada | `NA` sem cota neste store | `A(a)` acesso à credencial é privilégio alto | `dfd-backend.md:52` |
| Contador de cota | `A(b)` chave do Redis | `A(m)` contador manipulável | `A(b)` janela de tempo | `A(b)` sem dado sensível | `A(m)` esgotar cota é o controle | `NA` não eleva privilégio | `dfd-backend.md:53` |

## Fronteiras de confiança

| Nó | S | T | R | I | D | E | Fonte |
|---|---|---|---|---|---|---|---|
| Externo → backend | `A(m)` autenticação em `PublicApiSecurityFilter.java:91-97` | `A(m)` `messages[]` | `A(b)` cliente no trace | `A(m)` allowlist e limites | `A(m)` `:121` | `A(m)` role system rejeitada em `:78` | `dfd-backend.md:59` |
| Backend → template | `A(b)` template é do tenant | `A(a)` conteúdo é instrução | `A(b)` versão na metadata | `A(m)` vazamento do template | `NA` fora do caminho de requisição | `A(m)` grant em `PromptGrantResolver.java:25-55` | `dfd-backend.md:60` |
| Backend → histórico | `A(m)` sessão | `A(m)` dado reentrante | `A(b)` timestamp | `A(m)` conteúdo antigo | `A(b)` janela de 20 | `A(m)` SYSTEM em `ProviderMessages.java:57` | `dfd-backend.md:61` |
| Backend → provedor externo | `A(m)` baseUrl | `A(b)` resposta texto | `A(b)` trace | `A(a)` prompt e credencial saem | `A(b)` system-first em `:118` | `NA` sem ferramentas hoje | `dfd-backend.md:62` |
| Turno público → sessão | `A(b)` sem sessão no request | `A(b)` conversa isolada por request | `A(b)` trace sem sessionId | `A(b)` sem histórico persistido | `A(b)` request descartado | `NA` não cria vínculo de sessão | `dfd-backend.md:63` |

## Mapeamento dos 4 cenários de injeção

| Cenário | Nós do DFD | STRIDE primário | Risco | Evidência |
|---|---|---|---|---|
| 1 — vazamento do template | Serviço público, gateway, store template, fronteira backend→template | `I` | médio | `dfd-backend.md:23`, `:27`, `:49`, `:60` |
| 2 — manipulação da resposta | fluxos F2/F5, serviço público, gateway | `T` | médio-alto | `dfd-backend.md:36`, `:39`, `:23`, `:27` |
| 3 — injeção multi-turno | Serviço interno, store histórico, fronteira backend→histórico | `T`, `I` | médio | `dfd-backend.md:26`, `:50`, `:61` |
| 4 — ferramentas/RAG futuros | Gateway, store credencial, fronteira backend→provedor | `E` | latente / alto se introduzido | `dfd-backend.md:27`, `:52`, `:62` |

## Ameaças adicionais identificadas pela matriz

| Ameaça | Nó | STRIDE | Risco | Evidência |
|---|---|---|---|---|
| Chave/JWT falsificada ou tenant forjado | F1, filtro | `S`, `E` | médio | `dfd-backend.md:35`, `:21` |
| Contador de cota manipulado | F8, store cota | `T`, `D` | médio | `dfd-backend.md:42`, `:53` |
| Trace sem integridade observada | F9, mapeador | `T`, `R` | médio-alto | `dfd-backend.md:43`, `:28` |

## Limites

Matriz de estudo: não registra resposta (`mitigate`/`eliminate`/`transfer`/`accept`) — isso é Fase 3 (`.spec/security/threat-model-plan.md:36`). Nenhuma linha afirma que a ameaça está bloqueada. Dono da fase permanece "a definir (usuário)".
