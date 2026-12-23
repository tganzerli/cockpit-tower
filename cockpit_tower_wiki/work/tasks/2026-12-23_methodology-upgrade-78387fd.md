---
title: 2026-12-23 — Atualização da metodologia para o kit 78387fd
type: task
work_id: 2026-12-23_methodology-upgrade-78387fd
scope:
  area: [methodology, tooling]
status: in_progress
updated: 2026-12-23
summary: Trazer do kit o executor por passo, o papel implementer e a regra de um trabalho por sessão, mantendo as adaptações locais.
topic: [methodology, tooling]
related: []
---

# Atualização da metodologia para o kit 78387fd

## Context

O dono percebeu que os agentes fazem quase tudo no agente principal, em vez de dividir a tarefa entre subagentes com o
modelo certo. O kit `agent-dev-methodology` mudou para tratar disso (PRs #34, #35 e #36). O dono pediu para atualizar
todos os projetos que usam a metodologia (2026-12-23). O ganho de consumo ainda não está provado.

## Acceptance criteria

- [ ] As mudanças do kit entre `5cff64d` e `78387fd` estão instaladas, com as adaptações locais preservadas.
- [ ] `.agents/KIT_VERSION` aponta para `78387fd` e registra o que não foi adotado.
- [ ] A medição de antes está na execução, com o comando para repetir.

## Declared scope

**Area(s) affected:** `[methodology, tooling]`. Nenhum código de produto.
