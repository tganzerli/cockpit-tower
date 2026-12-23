---
title: 2026-12-23 — Atualização da metodologia para o kit 78387fd
type: plan
work_id: 2026-12-23_methodology-upgrade-78387fd
scope:
  area: [methodology, tooling]
status: approved
risk: medium
updated: 2026-12-23
summary: Mesclar o diff do kit 5cff64d..78387fd nos arquivos instalados, atualizar o carimbo e registrar a medição de antes.
topic: [methodology, tooling]
related:
  - work/tasks/2026-12-23_methodology-upgrade-78387fd
---

# Plano — Atualização da metodologia para o kit 78387fd

> Cobre [[work/tasks/2026-12-23_methodology-upgrade-78387fd]].
> Aprovação: o dono aprovou em 2026-12-23, na sessão do kit, a proposta comum aos seis projetos ("sim pode"; "pode"):
> tarefa, plano, branch, commit, push e PR em cada um, sem merge.

## §4.0. Análises prévias

`analyses: not needed`: a lista vem da comparação com o kit e de uma mesclagem de três vias em um clone separado.

## §4.1. Resumo e entendimento

1. Cada passo do plano diz quem executa: `[main]`, `[implementer]`, `[mechanic]` ou `[planner]`.
2. Entra o papel `implementer`, que escreve um passo de código já definido.
3. O `mechanic` ganha `Edit`/`Write`, e assim as edições dele passam pela trava do plano.
4. O agente sugere `/clear` ao fechar um trabalho ou depois de aprovar um plano grande. Quem decide é o dono.
5. `/work-audit --sessions` mede o consumo.

## §4.2. Arquivos afetados

- `.agents/KIT_VERSION` (UPDATE)
- `.agents/METHODOLOGY.md` (UPDATE)
- `.agents/llm/claude.md` (UPDATE)
- `.agents/llm/gemini.md` (UPDATE)
- `.agents/rules/mandatory_planning_rule.md` (UPDATE)
- `.claude/agents/implementer.md` (CREATE)
- `.claude/agents/mechanic.md` (UPDATE)
- `.claude/agents/planner.md` (UPDATE)
- `.claude/skills/_index.md` (UPDATE)
- `.claude/skills/work-audit/SKILL.md` (UPDATE)
- `.claude/skills/work-audit/sessions.py` (CREATE)
- `.claude/skills/work-cycle/SKILL.md` (UPDATE)
- `cockpit_tower_wiki/work/executions/_template.md` (UPDATE)
- `cockpit_tower_wiki/work/plans/_template.md` (UPDATE)
- `cockpit_tower_wiki/_meta/log.md` (APPEND) e `cockpit_tower_wiki/work/_index.md` (regenerado)

## §4.3. Mudanças e justificativa

Mesclagem de três vias por arquivo (base = kit em `5cff64d`, um lado = instalado, outro = kit em `78387fd`), para manter as
adaptações locais. Conflito é resolvido à mão: entra só o que mudou no kit.

**Ajustes locais e o que ficou de fora:**

- Nenhum conflito. Mantidos: `GUARDED` da trava do plano e as adaptações do adaptador do Gemini.

Planos já aprovados não são reescritos; o executor por passo vale para planos novos.

## §4.4. Riscos e impacto

1. **Qualidade cair com código escrito em modelo menor.** Mitigação: só passos fechados vão para o `implementer`; o agente
   principal lê o diff e o teste antes de marcar o passo.
2. **Perder uma adaptação local.** Mitigação: mesclagem de três vias e revisão do diff com contexto limpo.
3. **O consumo não cair.** Mitigação: comparar com a medição de antes e reverter se não compensar.

**Risk tier:** `medium` — texto de instrução e um script de leitura; nenhum código de produto, hook ou CI.

**Verification:** nenhum marcador de conflito; `git diff --check` limpo; verificador do wiki sem falha nova;
`sessions.py` roda; nenhum caminho de código de produto no diff.

**Revert:** reverter o merge do PR. Nada fica fora do git.

## §4.5. Passos de execução

- [ ] (1) [main] Criar `chore/2026-12-23_methodology-upgrade-78387fd__methodology` a partir de `origin/dev`.
- [ ] (2) [main] Mesclar o diff do kit e resolver os conflitos.
- [ ] (3) [main] Atualizar o carimbo, o log e o índice; registrar a medição de antes.
- [ ] (4) [main] Rodar as verificações.
- [ ] (5) [main] Revisão com contexto limpo e tratamento dos achados.
- [ ] (6) [main] Commit, push e PR. O merge espera o OK do dono.

## §4.6. Escopo

**Area(s) affected:** `[methodology, tooling]`

## §4.7. Impacto no wiki

- `cockpit_tower_wiki/_meta/log.md` (APPEND) — entrada `methodology-update`, feita no passo 3. Nenhuma página de conhecimento muda.
