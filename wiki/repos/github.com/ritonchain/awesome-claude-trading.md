---
type: repo
url: https://github.com/RitOnchain/awesome-claude-trading
host: github.com
owner: RitOnchain
repo: awesome-claude-trading
commit: 4c1ddb2f9cc33f467e179cd5efd3461968863919
license: MIT (código) + CC BY 4.0 (conteúdo escrito), conforme o README; a API do GitHub reporta apenas "other"/NOASSERTION
language: Python
status: active
created: 2026-12-13
ingested: 2026-12-13
updated: 2026-12-13
tags: [trading, claude, educacao, mcp, agentes]
---

# RitOnchain/awesome-claude-trading

> Curso gratuito e open-source de trading quantitativo "do zero", estruturado como repositório GitHub navegável, com o Claude disponível um clique à frente em cada página.

## O que é

Combina (1) um mapa de aprendizado em 7 estágios com plano de 30 dias, (2) uma biblioteca de 44 estratégias de pesquisa publicada reescrita em linguagem simples (ideia → por quê → regras → como falha → paper original), (3) 13 backtests em Python executáveis sem look-ahead, com custos reais e hold-out, (4) material específico sobre usar o Claude para trading (prompts, workflows, setup do Claude Code, MCP servers, skills, agentes e guardrails), (5) conteúdo sobre backtesting honesto e risco, e (6) quant on-chain/cripto. Resolve o problema de quem quer aprender quant trading mas não sabe por onde começar, oferecendo uma trilha com checkpoints e um "tutor" de IA (Claude) embutido no fluxo.

## Como funciona

Estrutura em pastas temáticas com README próprio por seção (`learning-map/`, `strategies/`, `code/`, `claude/`, `backtesting/`, `onchain/`, `interview-prep/`, `risk/`, `foundations/`, `tools/`, `glossary.md`). Botões "Ask Claude" abrem claude.ai com um prompt pré-pronto; botões "Open in Claude Code" abrem o repositório inteiro no Claude Code com uma tarefa pré-preenchida. Ao abrir o repositório no Claude Code, comandos slash próprios ficam disponíveis: `/learn`, `/explain`, `/backtest`, `/quiz`, `/critique`. O projeto também aponta para dois sites companheiros fora do repositório: **hft.md** (curso interativo de matemática quant em 3D, banco de fórmulas e perguntas de entrevista) e **quants.md** (biblioteca de componentes do Claude Code para traders: MCP servers, skills, agentes e hooks, cada um marcado conforme pode ou não tocar dinheiro real).

## Instalação e uso rápido

Não há instalação de pacote: é consumido como repositório GitHub. O README indica três pontos de entrada conforme o perfil do leitor — iniciante total (`learning-map/README.md`), programador novo em mercados (`foundations/README.md`), trader novo em quant (`strategies/README.md`), e especificamente "aqui pelo Claude + trading" (`claude/README.md` e `claude/getting-started.md`). Rodar os backtests requer Python (linguagem principal do repositório, segundo a API do GitHub); o README cita que eles "rodam até offline", mas não lista comandos de instalação de dependências — **a verificar**.

## Exemplos de uso

- Abrir o repositório no Claude Code e pedir para executar `code/strategies/time_series_momentum.py --synthetic`, com o Claude explicando o código linha a linha como tutor pessoal (exemplo do próprio README, via botão "Open in Claude Code").
- Usar o botão "Ask Claude" para que o Claude leia o README e o mapa de aprendizado, faça 4 perguntas (nível de matemática, de código, mercados de interesse, horas por semana) e monte um plano de estudo semanal personalizado linkado às páginas do repositório e às lições do hft.md.

## Quando usar (e quando não usar)

- **Use quando:** quiser uma trilha estruturada e gratuita para aprender trading quantitativo com apoio do Claude, incluindo código de backtest executável e material específico sobre ferramentas de Claude Code aplicadas a trading.
- **Evite quando:** procurar um framework de execução ao vivo ou um produto de trading pronto para produção — o README o descreve como curso/toolkit educacional, não afirma execução ao vivo com dinheiro real, e explicitamente diz que nada ali é aconselhamento financeiro.

## Limitações e cuidados

- Projeto comunitário não oficial: o próprio README declara "Unofficial community project. Not affiliated with or endorsed by Anthropic. Claude and the Claude logo are trademarks of Anthropic, PBC."
- Disclaimer explícito: "Nothing here is financial advice. Trading involves risk of loss; paper-trade first."
- A API do GitHub reporta `license: other / NOASSERTION`, divergindo do que o README afirma (MIT para código, CC BY 4.0 para conteúdo escrito); **a verificar** no arquivo `LICENSE` do repositório, não lido nesta ingestão.
- Repositório muito recente (criado em 2026-12-08 segundo a API do GitHub); conteúdo interno das 44 estratégias, dos 13 backtests e dos materiais de `claude/` não foi verificado — somente o README raiz foi lido, conforme a regra de ingestão da wiki.
- README também existe em chinês simplificado e japonês (`README.zh-CN.md`, `README.ja.md`), não consultados.

## Estado e adoção

- Releases citadas no README: nenhuma versão ou release é mencionada.
- Atividade e popularidade observadas em 2026-12-13: 4.451 estrelas, 657 forks, 15 issues abertas, criado em 2026-12-08, último push em 2026-12-09 (API do GitHub).
- Licença: ver nota em "Limitações e cuidados" — divergência entre README e metadados da API.

## Relações

- Mantido por: [RitOnchain](../../../entities/ritonchain.md) (perfil "Venus" no GitHub, @RitOnchain no X).
- Conceitos: [Análise financeira multiagente](../../../concepts/analise-financeira-multiagente.md) (tema correlato, não central a este repositório), [Model Context Protocol (MCP)](../../../concepts/model-context-protocol.md), [Agent skills](../../../concepts/agent-skills.md).
- Alternativas (mesma categoria temática na wiki): [TauricResearch/TradingAgents](../tauricresearch/tradingagents.md), [HKUDS/Vibe-Trading](../hkuds/vibe-trading.md), [Jakeschincariol/trader-skill](../jakeschincariol/trader-skill.md), [himself65/trade-skills](../himself65/trade-skills.md), [Fincept-Corporation/FinceptTerminal](../fincept-corporation/finceptterminal.md).

## Perguntas abertas

- O conteúdo de `claude/mcp-skills-agents.md` descreve MCP servers, skills e agentes próprios ou apenas cataloga/aponta para o site companheiro quants.md? Não verificado, pois exigiria ler além do README.
- Os 13 backtests têm testes automatizados ou CI, ou dependem de execução manual?
- Qual é o texto exato do arquivo `LICENSE`, dado o conflito entre o que o README afirma e o que a API do GitHub reporta?

## Fontes

- README: https://raw.githubusercontent.com/RitOnchain/awesome-claude-trading/4c1ddb2f9cc33f467e179cd5efd3461968863919/README.md (commit `4c1ddb2f9cc33f467e179cd5efd3461968863919`, consultado em 2026-12-13). Somente o README foi lido; os demais arquivos do repositório não foram consultados.
- Metadados: https://api.github.com/repos/RitOnchain/awesome-claude-trading (consultado em 2026-12-13).
