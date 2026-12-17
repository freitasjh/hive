# Revisão Fase 4 — threat model do assistente Hive (backend)

Data: 2026-11-29 · Dono da fase: a definir (usuário) · Escopo: `assistant`, `publicapi`, `history`, `ai`, `security` (M1 resolvido por D1).

Parecer é contribuição, não veredito. Bloqueio/aprovação pertence ao portão, não ao revisor. Nenhuma decisão de negócio foi tomada aqui; tudo que depende de escolha está marcado "a decidir (usuário)".

Três contribuições separadas: checagem estrutural do orchestrator, parecer de `security-engineer`, parecer de `architect`. Os dois revisores rodaram como agentes distintos; o parecer arquitetural derivou a lente de segurança dos artefatos e não reconsultou o revisor de segurança — as duas lentes abaixo foram mantidas separadas.

## Como ler
- **Parecer:** opinião de revisão; não aprova nem bloqueia nada sozinho.
- **Achado:** ponto que merece atenção, com severidade baixa, média ou alta.
- **F1, F2...:** número do achado; "resolvido" significa que já foi corrigido.
- **A decidir (usuário):** escolha sua ainda pendente; ninguém decidiu por você.

## 1. Checklist da Fase 4 — item a item

Base: `.spec/security/threat-model-plan.md:50-57`.

| Item | Resultado | Evidência |
|---|---|---|
| DFD reflete o backend real? | **parcial** — nós e citações conferem; faltam fluxos de escrita do template e de entrega da resposta, além de estado volátil sem nó | `dfd-backend.md:33-43`, `:45-53`; M1, M2, F1 |
| Todas as ameaças aplicáveis identificadas? | **parcial** — 171 células cobrem os 32 nós declarados; nós ausentes reduzem a cobertura efetiva | `stride-matrix-backend.md:9-62`; M2 |
| Cada ameaça tem resposta acordada ou "a decidir"? | **ok no segundo caso** — 171/171 "a decidir", dono "a definir (usuário)" | `threat-response-backend.md:5`, `:14-204` |
| Mitigação desejada tem requisito testável? | **não verificável** — nenhuma mitigação escolhida | `threat-response-backend.md:5`; M4 |
| Ameaça aceita tem motivo do aceite? | **não verificável** — zero `accept` registrado | `threat-response-backend.md:5`; M4 |
| Artefato em local acessível? | **sim localmente** — 5 arquivos em `.spec/security/`; untracked, sem commit | `git status --short` → `?? .spec/security/`; B4 |
| Nenhuma resposta promete bloqueio garantido? | **ok** — zero afirmação de garantia nas respostas | `threat-response-backend.md:5`, `:208` |

## 2. Checagem estrutural (orchestrator)

- 5 artefatos presentes: threat model (74 linhas), DFD (69), matriz (83), respostas (208), plano (86).
- 32 nós do DFD = 4 atores + 9 processos + 9 fluxos + 5 stores + 5 fronteiras (`dfd-backend.md:8-63`).
- 171 células `A(b)/A(m)/A(a)` na matriz = 171 linhas de resposta. Distribuição no momento da revisão: 90 baixo / 68 médio / 13 alto, idêntica nos dois artefatos. Após a correção de F1 em 2026-11-29: 92 baixo / 66 médio / 13 alto (duas células `I` de `m` para `b`), também idêntica.
- 4 cenários de injeção presentes (`prompt-injection-threat-model.md:30-62`).
- Zero trecho de código, diff ou pseudocódigo nos 5 artefatos.
- `git status --short`: só `?? .spec/security/`.
- 27 citações usam somente o basename (por exemplo `PublicChatServiceImpl.java:78`), não caminho resolvível da raiz — lacuna de rastreabilidade (B5).

Conteúdo gerado por script a partir da matriz STRIDE e copiado ao caminho autorizado; contagens conferidas após a escrita.

## 3. Parecer — security-engineer

- Estrutura íntegra; divergência é substantiva, não numérica.
- **Média** — afirmação de dado no trace contradiz código: matriz e respostas dizem "prompt/resposta no trace" (`stride-matrix-backend.md:27`, `:42`; `threat-response-backend.md:82`, `:140`; origem `dfd-backend.md:43`), mas `TurnOutcomeMapper.java:185-205` registra contagens, tamanhos e `finishReason` — o texto do modelo não entra. Risco `I` superestimado.
- **Média** — fluxos ausentes: administrador → store de template e gateway → chamador; Cenários 1 e 2 ficam sem rastro contínuo.
- **Baixa** — escopo declarado mais estreito que os módulos modelados (`security`, `ai`).
- **Baixa** — citação de autorização do histórico imprecisa: `ChatMessageServiceImpl.java:59` é endpoint de leitura com `userId`; o caminho do prompt é `findLast20` em `:69`, com vínculo em `ChatServiceImpl.java:201`.
- **Baixa** — versão LLM01:2025 citada; índice oficial agora lista também LLM Top 10 for 2026 — revalidar na Fase 5.
- Riscos residuais que exigem decisão: template como instrução e segredo no template; prompt/credencial egressando ao provedor; integridade do trace; tools/RAG latentes. Ausência de marcador canário e de regra "usuário é dado" no template impede requisito testável.

Validação do orchestrator sobre o achado do trace: confirmada por leitura direta de `TurnOutcomeMapper.java:185-205`. Achado procede.

## 4. Parecer — architect

- Decisão não-agêntica respeitada (`arquitetura/projetos/hive/decisoes/scope-assistant-sem-rag`); `NA` sem ferramentas em `stride-matrix-backend.md:14`, `:61`. Sem deriva agentiva.
- Nenhum componente fora do backend incluído, com a ressalva M1 sobre o rótulo de escopo.
- **M1 (média)** — escopo nominal divergente da evidência: `threat-model-plan.md:4`, `dfd-backend.md:4`, `stride-matrix-backend.md:3`, `threat-response-backend.md:3` nomeiam `assistant, publicapi, history`, mas o DFD apoia nós em `PublicApiSecurityFilter.java:12,21`, `AbstractLangChain4jTurnGateway.java:27` e `TurnRequest.java:46`.
- **M2 (média)** — estado volátil sem nó no DFD: locks por sessão (`AbstractLangChain4jTurnGateway.java:50`), store em memória (`:110`), janela de 64 e system-first (`:116-118`), re-seed por turno (`:91-95`). A matriz cita "MEMORY limitada a 64 mensagens" em `stride-matrix-backend.md:78` sem nó correspondente. Trace também não tem store no DFD.
- **M3 (média)** — redação atenua ameaça alta: `dfd-backend.md:62` diz credencial "nunca renderizada" com base em `TurnRequest.java:41`, `:74`; o campo `apiKey` existe em claro no record (`:46`) e `:74` só mascara a representação textual. A matriz classifica corretamente `A(a)` em `stride-matrix-backend.md:38`, `:40`, `:77`, `:119`, `:131`.
- **M4 (média)** — Fase 4 não fecha sem decisão: 171 respostas "a decidir" (`threat-response-backend.md:5`, `:14-204`); itens 4 e 5 do checklist ficam `N/A` até decisão.
- **B1 (baixa)** — citação de system-first incompleta: `dfd-backend.md:27`, `:62` apontam só `AbstractLangChain4jTurnGateway.java:118`; a construção explícita da mensagem de sistema está em `:67-72`.
- **B2 (baixa)** — fluxo de resposta ao chamador não numerado; Cenário 2 mapeia só F2/F5 (`stride-matrix-backend.md:69`).
- **B3 (baixa)** — `NA` possivelmente subestimado: `stride-matrix-backend.md:48`, `:59` marcam `D=NA` no store/fronteira de template embora o template seja carregado por turno em `PublicChatServiceImpl.java:158`; `:13` marca admin fora do turno enquanto `:60` marca a instrução como `A(a)`.
- **B4 (baixa)** — artefatos untracked; acessíveis localmente, não versionados.
- **B5 (baixa, orchestrator)** — citações por basename não resolvíveis da raiz.

Validação do orchestrator sobre M2 e M3: confirmadas por leitura direta de `AbstractLangChain4jTurnGateway.java:50`, `:91-95`, `:110-118` e `TurnRequest.java:46`, `:74`.

## 5. Achados consolidados

Nenhum achado de severidade **alta** no estudo. Risco alto existe apenas sob mudança de escopo (Cenário 4, `prompt-injection-threat-model.md:54-60`), não como defeito dos artefatos.

| ID | Severidade | Achado | Origem |
|---|---|---|---|
| F1 | média | Afirmação "prompt/resposta no trace" contradiz `TurnOutcomeMapper.java:185-205`; risco `I` superestimado — **corrigido em 2026-11-29** em DFD, matriz e respostas (`A(b)`, sem texto do modelo) | security-engineer |
| F2 | média | Fluxos ausentes: admin → store de template, gateway → chamador, store de credencial → gateway | security-engineer + architect B2 |
| F3 | média | Escopo nominal `assistant, publicapi, history` vs módulos `ai`/`security` efetivamente modelados — **resolvido em 2026-11-29 (D1)**: rótulo atualizado nos 5 artefatos | security-engineer + architect M1 |
| F4 | média | Estado volátil (locks, store em memória, janela 64) sem nó no DFD | architect M2 |
| F5 | média | Redação do DFD atenua exposição da credencial no `TurnRequest` | architect M3 |
| F6 | média | Checklist itens 4 e 5 não fecham sem decisão de resposta | architect M4 |
| F7 | baixa | Citação de autorização do histórico imprecisa (`ChatMessageServiceImpl.java:59` vs `:69`) | security-engineer |
| F8 | baixa | Versão LLM01:2025 a revalidar na Fase 5 | security-engineer |
| F9 | baixa | Citação de system-first incompleta (`:118` vs `:67-72`) | architect B1 |
| F10 | baixa | `NA` subestimado em store/fronteira de template e no ator administrador | architect B3 |
| F11 | baixa | Rótulo "histórico é dado" é categórico; `ProviderMessages.java:57` promove `SYSTEM` a instrução | architect (inconsistência 4) |
| F12 | baixa | Citações por basename não resolvíveis da raiz | orchestrator |
| F13 | baixa | Artefatos untracked | orchestrator + architect B4 |

Contagens não divergem entre pareceres: 32 nós, 171 ameaças, 171 respostas, 4 cenários. O parecer de segurança sinalizou F1; o parecer arquitetural não a listou, mas também não a contradisse.

## 6. Decisões pendentes — a decidir (usuário)

- D1 — `ai` e `security` entram no escopo nomeado ou ficam como dependências de infraestrutura fora dele (F3).
- D2 — destino das 171 ameaças: `mitigate`, `eliminate`, `transfer` ou `accept`, priorizando as 13 `A(a)`.
- D3 — se ferramentas/RAG entrarem, reabrir Fases 1–3 antes de qualquer especificação; gatilho em `threat-model-plan.md:65`.
- D4 — memória volátil e locks por sessão viram nó do DFD? Relevância em multi-instância (F4).
- D5 — periodicidade da revisão (`threat-model-plan.md:69`).
- D6 — corrigir a fonte do achado F1 (matriz e respostas), não apenas registrar no parecer.
- D7 — versionar os artefatos (commit) ou mantê-los locais (F13).

## 7. Fontes

1. OWASP — Threat Modeling Cheat Sheet. https://cheatsheetseries.owasp.org/cheatsheets/Threat_Modeling_Cheat_Sheet.html — consultado 2026-11-29.
2. OWASP — LLM01:2025 Prompt Injection. https://genai.owasp.org/llmrisk/llm01-prompt-injection/ — citado no threat model, consultado 2026-11-28; revalidar versão na Fase 5 (F8).
3. NCSC — *Prompt injection is not SQL injection*. https://www.ncsc.gov.uk/blog-post/prompt-injection-is-not-sql-injection — citado no threat model, consultado 2026-11-28.

Pareceres não reconsultaram fontes externas além das citadas nos artefatos; NCSC e arXiv:2506.08837v3 ficam como referência herdada.
