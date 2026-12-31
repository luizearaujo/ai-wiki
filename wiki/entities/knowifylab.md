---
type: entity
kind: org
url: https://github.com/KnowifyLab
created: 2026-12-31
updated: 2026-12-31
tags: [grafo-de-conhecimento, codebase, agent-skills]
---

# KnowifyLab

> Organização que mantém o Understand Anything desde cerca de 2026-12-15, depois de uma transferência de propriedade a partir de `Egonex-AI` (organização que o mantinha até a ingestão anterior desta wiki, em 2026-10-19).

## O que é

KnowifyLab é uma organização GitHub criada em 2026-12-15 — poucos dias antes desta ingestão —, descrita pela própria API do GitHub como "Makers of Understand Anything: turn any codebase into an interactive knowledge graph you can explore, search, and ask questions about." Mantém hoje um único repositório público: `KnowifyLab/Understand-Anything`.

A confirmação de que se trata do mesmo projeto antes mantido por `Egonex-AI` vem da API do GitHub: o id do repositório (`1182081931`) e a data de criação (`2026-03-15`) são idênticos sob os dois nomes de owner — uma transferência de propriedade, não um fork nem um relançamento. O README não explica a transferência, e não há, nesta ingestão, confirmação de que há sobreposição de equipe entre `Egonex-AI` e `KnowifyLab`; `Egonex-AI` continua existindo como organização no GitHub, só não é mais a dona deste repositório.

## Repositórios e projetos

- [KnowifyLab/Understand-Anything](../repos/github.com/knowifylab/understand-anything.md) — plugin de skills e CLI que gera um grafo de conhecimento interativo de código, domínio de negócio ou wiki; MIT; ~98,5 mil stars em 2026-12-31.
- [Skill understand](../skills/github.com/knowifylab/understand-anything/understand.md) — análise em sete fases, grafo persistente, dashboard e atualização incremental.
- Site: [understand-anything.com](https://understand-anything.com/).

## Relevância no ecossistema

Mesma relevância já registrada para o projeto antes da transferência: ocupa o mesmo espaço que o Graphify e o CBM — dar ao agente um mapa estrutural consultável em vez de leitura arquivo por arquivo —, diferenciado pelo empacotamento como **plugin de skills com subagentes e dashboard** e, desde esta reingestão, por uma camada paga (Understand Anything Cloud) para publicar e compartilhar grafos.

## Relações

- Mantém: [KnowifyLab/Understand-Anything](../repos/github.com/knowifylab/understand-anything.md).
- Sucede, na propriedade do mesmo repositório: `Egonex-AI` (organização que mantinha o projeto até 2026-10-19, conforme a ingestão anterior desta wiki; entidade removida desta wiki após a transferência ser confirmada).
- Associado a: Claude Code, Codex, Cursor, Copilot, Gemini CLI, Devin (novo) e demais plataformas suportadas pelo plugin.
- Concorre com: [Graphify-Labs/graphify](../repos/github.com/graphify-labs/graphify.md) e [DeusData/codebase-memory-mcp](../repos/github.com/deusdata/codebase-memory-mcp.md).

## Fontes

- Metadados da API do GitHub: `api.github.com/orgs/KnowifyLab` e `api.github.com/repositories/1182081931`, consultados em 2026-12-31.
- README de `KnowifyLab/Understand-Anything`, commit `c52a8315e7e6df3c56cac6313a3d3dd9cbd7900a` (consultado em 2026-12-31).
