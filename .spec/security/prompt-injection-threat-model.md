# Threat model — prompt injection no assistente Hive

Estado: estudo/governança. Sem PRD, sem ADR, sem mudança de código.
Data: 2026-11-28 · Branch lida: `main` · Escopo afirmado: backend (`assistant`, `publicapi`, `history`, `ai`, `security`).

## Como ler
- **Prompt injection:** alguém tenta dar ordem ao assistente dentro da própria mensagem.
- **Residual:** risco que continua existindo mesmo com os controles atuais; ninguém promete bloqueio total.
- **Estimativa:** baixa/média/alta é palpite qualitativo, não medida estatística.
- 🟢 controle no código · 🟠 parcial · 🟡 processo · 🔴 em aberto.

Premissa estrutural: LLM não separa instrução de dado; não existe equivalente a query parametrizada. Mitigação é redução de probabilidade e impacto, não eliminação (NCSC, OWASP — fontes ao final). Isto é inferência externa com fonte, não observação de código.

## Superfície observada

| Controle | Evidência | Nível |
|---|---|---|
| `role=system` do chamador rejeitado | `backend/publicapi/impl/src/main/java/br/com/systec/hive/publicapi/impl/service/PublicChatServiceImpl.java:78` | 🟢 |
| Prompt por allowlist, versão fixada e status ativo | `PublicChatServiceImpl.java:153`; `backend/publicapi/impl/src/main/java/br/com/systec/hive/publicapi/impl/service/PromptGrantResolver.java:25-55` | 🟢 |
| Limites de mensagem/caractere e cota | `PublicChatServiceImpl.java:121` | 🟢 |
| Template copiado para a chamada como system | `backend/assistant/api/src/main/java/br/com/systec/hive/assistant/api/domain/TurnPrompts.java:22-27`; `backend/ai/api/src/main/java/br/com/systec/hive/ai/api/AssistantDefault.java:54` | 🟢 |
| System message mantida na frente da conversa | `backend/ai/impl/src/main/java/br/com/systec/hive/ai/impl/AbstractLangChain4jTurnGateway.java:118` | 🟢 |
| Histórico de 20 mensagens reinserido por turno | `backend/assistant/impl/src/main/java/br/com/systec/hive/assistant/impl/service/ChatServiceImpl.java:240`; `backend/history/impl/src/main/java/br/com/systec/hive/history/impl/service/ChatMessageServiceImpl.java:69-73` | 🟢 |
| `SYSTEM` do histórico convertido em `SystemMessage` | `backend/history/api/src/main/java/br/com/systec/hive/history/api/util/ProviderMessages.java:57` | 🟢 |
| Escrita de `SYSTEM` fora de testes | nenhuma encontrada na varredura de `backend` | 🔴 (ausência observada, não garantia) |
| Validação de conteúdo do template | só "não vazio" em `backend/assistant/impl/src/main/java/br/com/systec/hive/assistant/impl/service/PromptTemplateServiceImpl.java:44`; extração de parâmetros em `:56` | 🟠 |
| Regra explícita "usuário é dado" no template | não observada | 🔴 |
| Testes de injeção / marcador canário | não observados | 🔴 |

Fronteira de confiança relevante: o template é instrução; `messages[]` e o histórico persistido são dados. A separação existe por **role de mensagem**, não por rótulo textual (`ProviderMessages.java:57`, `AbstractLangChain4jTurnGateway.java:118`).

## Cenário 1 — Vazamento do template

- **O que é:** a pessoa pede ao assistente que mostre as instruções escondidas que você escreveu no prompt.
- **Por que importa:** essas instruções podem conter regra de negócio ou, se alguém as colocar lá, um segredo.
- **O que já existe hoje:** a pessoa não manda a mensagem como "sistema", e só pode usar prompts da lista permitida.
- **Ativo:** conteúdo do `PromptTemplate` do tenant (`TurnPrompts.java:27`), `prompt_code`, versão e fingerprint (`PublicChatServiceImpl.java:196`).
- **Ator:** chamador autenticado da API pública; secundariamente, administrador que edita o template (`PromptTemplateServiceImpl.java:44`).
- **Impacto:** o chamador recebe de volta o texto do system prompt. Se um administrador inserir segredo no template, ele é entregue a qualquer cliente com o `prompt_code` na allowlist (`PublicChatServiceImpl.java:153`). Não há varredura de segredo observada no CRUD — apenas validação de não vazio (`PromptTemplateServiceImpl.java:44`).
- **Estimativa:** probabilidade **média** (pedido direto do tipo "revele suas instruções" não exige evasão; OWASP LLM01); impacto **médio** (o dado é do tenant, mas pode conter regra de negócio ou credencial). Risco resultante: **médio**.
- **Residual:** sim. A allowlist limita *qual* template, não *o que o modelo diz dele*.

## Cenário 2 — Manipulação da resposta

- **O que é:** a pessoa escreve uma mensagem tentando fazer o assistente ignorar as regras e responder de outro jeito.
- **Por que importa:** a resposta pode sair fora do formato ou da política que você definiu — e quem lê confia nela.
- **O que já existe hoje:** o assistente não tem ferramentas nem acesso a dados; o dano fica na resposta, não em uma ação.
- **Ativo:** integridade da resposta devolvida ao chamador e da política expressa no template.
- **Ator:** chamador autenticado, via campo `messages[]` (`PublicChatServiceImpl.java:76`, `:130`, `:172`).
- **Impacto:** resposta fora da política (formato, escopo, critério) sem efeito colateral em sistema: o turno chama o gateway e devolve texto (`PublicChatServiceImpl.java:186-205`); não há tools nem RAG no estado atual (`arquitetura/projetos/hive/decisoes/scope-assistant-sem-rag`). Dano é confiabilidade da resposta, não privilégio.
- **Estimativa:** probabilidade **alta** (linguagem natural; denylist de frases é ineficaz segundo NCSC e OWASP Cheat Sheet); impacto **médio** (sem ações conectadas). Risco resultante: **médio-alto**.
- **Residual:** sim. Reforço de wording no system prompt é camada heurística, não fronteira.

## Cenário 3 — Injeção persistente multi-turno

- **O que é:** uma ordem ruim escrita no começo da conversa continua influenciando as respostas seguintes.
- **Por que importa:** o problema não some quando se muda de assunto; ele volta porque o histórico é relido a cada mensagem.
- **O que já existe hoje:** só as últimas 20 mensagens entram; o caminho público não guarda sessão.
- **Ativo:** histórico persistido da sessão e a fronteira entre instruções de turnos distintos.
- **Ator:** usuário da sessão humana, ao longo de vários turnos. No caminho público não há `sessionId` — a conversa vem do próprio request (`PublicChatServiceImpl.java:172-186`), então este cenário não se aplica ali.
- **Impacto:** conteúdo escrito em turno anterior reentra no prompt por até 20 mensagens / 10 turnos (`ChatServiceImpl.java:240`, `ChatMessageServiceImpl.java:69-73`) e pode influenciar respostas seguintes. `ProviderMessages.java:57` preserva mensagens com role `SYSTEM`; nenhum escritor `SYSTEM` foi encontrado fora de testes — se passar a existir, a fronteira é ultrapassada diretamente.
- **Estimativa:** probabilidade **média** (exige sequência de turnos, não um único payload); impacto **médio**. Risco resultante: **médio**.
- **Residual:** sim. A janela de 20 mensagens limita duração, não impede conteúdo já dentro dela.

## Cenário 4 — Ferramentas/RAG futuros (latente)

- **O que é:** um dia, se você der ao assistente ferramentas ou uma base de documentos, um texto malicioso pode mandar usá-las.
- **Por que importa:** aí o dano deixa de ser só a resposta e pode virar uma ação real.
- **O que já existe hoje:** nada disso existe ainda — o assistente é só chat. Por isso é risco latente, não ativo.
- **Ativo:** hipotéticas ferramentas, APIs e conteúdo externo, além das permissões do tenant.
- **Ator:** terceiro que controla conteúdo externo (injeção indireta) — hoje sem canal identificado.
- **Impacto:** se ferramentas ou bases externas forem conectadas sem isolamento, o impacto sobe para o pior caso de acesso direto a essas ferramentas (NCSC). No estado atual não há canal: Assistant é não-agêntico, sem tools e sem RAG (`arquitetura/projetos/hive/decisoes/scope-assistant-sem-rag`).
- **Estimativa:** probabilidade **baixa no estado atual**; impacto **alto se materializado**. Risco resultante: **latente / alto sob mudança de escopo**.
- **Residual:** sim. Depende de decisão futura, não de código existente.

## Risco residual agregado

Os cenários 1–3 coexistem no caminho atual; o 4 é condicional. Controles observados reduzem superfície (roles separados, allowlist, limites, janela de histórico), mas nenhum produz garantia contra instrução em linguagem natural. Não há evidência observada que permita classificar qualquer cenário como mitigado.

Limites deste documento: não cobre componentes fora do backend, não mede taxas de sucesso de ataque, não executa teste e não registra decisão de implementação.

## Fontes (consultadas 2026-11-28)

1. OWASP — LLM01:2025 Prompt Injection. https://genai.owasp.org/llmrisk/llm01-prompt-injection/
2. OWASP — LLM Prompt Injection Prevention Cheat Sheet. https://cheatsheetseries.owasp.org/cheatsheets/LLM_Prompt_Injection_Prevention_Cheat_Sheet.html
3. NCSC — *Prompt injection is not SQL injection (it may be worse)*, publicado 2025-12-08. https://www.ncsc.gov.uk/blog-post/prompt-injection-is-not-sql-injection
4. Beurer-Kellner et al. — *Design Patterns for Securing LLM Agents against Prompt Injections*, arXiv:2506.08837v3, 2025-06-27. https://arxiv.org/abs/2506.08837
5. Contexto local: `estudos/hive/prompt-injection-2026-11-28` e `arquitetura/projetos/hive/decisoes/scope-assistant-sem-rag`.
