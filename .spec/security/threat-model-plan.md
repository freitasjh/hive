# Plano de threat modeling — assistente Hive (backend)

Estado: estudo/governança. Sem código, sem PRD, sem ADR.
Data: 2026-11-29 · Escopo afirmado: apenas backend (`assistant`, `publicapi`, `history`, `ai`, `security`). Fora do escopo: qualquer componente que não seja backend.

O plano responde às quatro perguntas do Threat Modeling Manifesto, na forma de cinco fases. É atividade contínua, não entrega única (OWASP Threat Modeling Cheat Sheet, 2026-11-29).

## Como ler
- **Threat modeling:** pensar antes de programar sobre como alguém pode enganar o sistema.
- **Fase:** um passo do estudo; não é etapa de código.
- **A decidir (usuário):** ninguém escolheu ainda; não é decisão tomada.
- 🟢 controle existe no código · 🟠 parcial · 🟡 processo · 🔴 em aberto.

## Critério de prontidão

Verificação executada após a escrita:

- [x] cinco fases presentes, cada uma com objetivo, entrada, saída e dono;
- [x] dono de cada fase registrado como "a definir (usuário)" — nenhum responsável inventado;
- [x] gatilhos de atualização listados na Fase 5;
- [x] checklist de revisão listado na Fase 4;
- [x] fontes externas com URL e data de consulta;
- [x] nenhum trecho de código, diff ou pseudocódigo;
- [x] nenhum arquivo novo fora de `.spec/security/`.

## Fase 1 — Modelar o sistema

- **Pergunta:** o que estamos fazendo?
- **Entrada:** código backend e o threat model atual (`.spec/security/prompt-injection-threat-model.md`).
- **Saída:** DFD textual com atores, processos, fluxos, stores e fronteiras de confiança. Cada nó citado com `arquivo:linha`.
- **Dono:** a definir (usuário).
- **Estado hoje:** parcial — o documento atual lista controles e fronteiras, mas não tem DFD.

## Fase 2 — Identificar e ranquear ameaças

- **Pergunta:** o que pode dar errado?
- **Entrada:** DFD da Fase 1.
- **Saída:** matriz ameaça × STRIDE × componente/fronteira × risco (probabilidade × impacto, qualitativo). Os quatro cenários de injeção do documento atual entram na matriz; STRIDE é usado como prompt sobre cada componente e travessia de fronteira.
- **Dono:** a definir (usuário).
- **Regra:** registrar por que a técnica cabe; não somar técnicas para parecer completo (OWASP, 2026-11-29).

## Fase 3 — Resposta por ameaça

- **Pergunta:** o que vamos fazer a respeito?
- **Entrada:** matriz da Fase 2.
- **Saída:** para cada ameaça, uma resposta — `mitigate`, `eliminate`, `transfer` ou `accept` — com dono e requisito testável quando houver decisão.
- **Dono:** a definir (usuário).
- **Estado hoje:** sem resposta registrada; como o trabalho é estudo, as respostas ficam marcadas como **a decidir**. Nenhuma mudança de código decorre desta fase.

## Fase 4 — Revisão e validação

- **Pergunta:** fizemos um trabalho bom o suficiente?
- **Entrada:** DFD, matriz e respostas.
- **Saída:** parecer registrado; artefato atualizado com o que a revisão encontrou.
- **Dono:** a definir (usuário); parecer de `security-engineer` e `architect` quando a revisão for acionada.
- **Checklist:**
  - o DFD reflete o backend real?
  - todas as ameaças aplicáveis foram identificadas?
  - cada ameaça tem resposta acordada ou está explicitamente "a decidir"?
  - mitigação desejada tem requisito testável?
  - ameaça aceita tem o motivo do aceite registrado?
  - artefato está armazenado em local acessível a quem precisa dele?
  - nenhuma resposta promete bloqueio garantido?

## Fase 5 — Manutenção

- **Pergunta:** o modelo continua válido?
- **Saída:** revisão do documento quando houver gatilho.
- **Dono:** a definir (usuário).
- **Gatilhos:**
  - entrada de ferramenta, agente ou base externa (hoje ausente no assistente);
  - mudança em prompt template, allowlist ou versão fixada;
  - mudança no caminho público de chat;
  - mudança no histórico de sessão ou na janela de mensagens;
  - revisão periódica — periodicidade a definir (usuário).

## Encaixe no fluxo do projeto

- Artefato vive em `.spec/security/`; parecer de segurança é registrado nos portões do harness quando aplicável.
- Enquanto a rota for estudo, não há PRD, ADR, SPEC, TASKS nem código decorrentes deste plano.
- Qualquer mudança futura de arquitetura de chat dispara a Fase 5 antes de virar especificação.

## O que não medir

Não usar taxa única de "sucesso de ataque" como nota de segurança. Medir por objetivo separado: marcador fictício vazado, ação não autorizada, exfiltração de dado e falsos positivos em pedidos benignos. Contar resultados por objetivo, com número de casos e modelo/versão quando houver teste.

## Fontes (consultadas 2026-11-29)

1. OWASP — Threat Modeling Cheat Sheet. https://cheatsheetseries.owasp.org/cheatsheets/Threat_Modeling_Cheat_Sheet.html
2. Threat Modeling Manifesto (citado pela fonte 1). https://www.threatmodelingmanifesto.org/
3. OWASP GenAI — MAESTRO Quickstart 1.0, uso limitado: Hive não é agente, então camadas de dados, framework de agente e ecossistema ficam como "não aplicável" quando não houver componente. https://agentic-threat-modeling.github.io/MAESTRO/guides/quickstart.html
4. Contexto local: `estudos/hive/threat-model-planejamento-2026-11-29` e `.spec/security/prompt-injection-threat-model.md`.
