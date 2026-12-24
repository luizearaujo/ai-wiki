---
type: repo
url: https://github.com/kalil0321/reverse-api-engineer
host: github.com
owner: kalil0321
repo: reverse-api-engineer
commit: 2fdabfae9fa7bd3ac85d8f502f8a91ac22ffc639
license: MIT
language: Python
status: active
created: 2026-10-26
ingested: 2026-12-24
updated: 2026-12-24
tags: [engenharia-reversa, api, har, navegacao-web, agentes, claude-code, codex, playwright, cli, mcp]
---

# kalil0321/reverse-api-engineer

> Transforma qualquer site em um cliente de API tipado: um agente (ou o próprio usuário) navega no site, o tráfego de rede é capturado em um arquivo HAR e um LLM gera o cliente em até 10 linguagens.

## O que é

Reverse API Engineer automatiza o processo que antes era manual: abrir o DevTools do navegador, copiar requisições cURL e montar um cliente na mão. O fluxo completo é:

1. Você informa um site e um objetivo ("buscar todas as vagas da Apple")
2. Um browser visita o site — conduzido por você ou por um agente de IA
3. O tráfego HTTP é capturado em um arquivo HAR
4. O modelo configurado lê o tráfego e escreve um cliente funcional em Python, JavaScript, TypeScript, Go, Java, C#, PHP, Ruby, C ou PowerShell

**Output:** diretório `./scripts/{nome_descritivo}/` com `api_client.<ext>`, `README.md` e `example_usage.<ext>`. Também existe **RAE Desktop**, uma GUI que grava a sessão de captura (demonstrada transformando uma busca do Airbnb em um cliente Python).

## Quatro modos de operação

| Modo | O que faz |
|---|---|
| `manual` | Você navega; o modelo gera o cliente a partir do tráfego capturado |
| `agent` | Agente de IA navega e captura autonomamente |
| `engineer` | Regera o cliente a partir de uma captura anterior (sem novo browsing); precisa de um HAR, então funciona sobre runs `auto`, `agent-browser` e manuais, não sobre runs `chrome-mcp` |
| `collector` | Agente coleta dados estruturados (JSON/CSV) via busca web + fetch |

Alterna entre modos com **Shift+Tab** dentro da CLI interativa.

## Provedores de agente (modo `agent`)

| Provedor | Como funciona |
|---|---|
| `chrome-mcp` (padrão para configs novas) | Controla o Chrome real do usuário, preservando sessões/cookies; requer Node.js 20.19+ e, para runs com interface, Chrome 146+ com depuração remota habilitada e alguém para aceitar a conexão. Não salva HAR, então `engineer` não funciona sobre esses runs. Suporta Chrome remoto via `chrome_browser_url`. |
| `auto` | Playwright MCP; grava HAR e não precisa de configuração de Chrome |
| `agent-browser` | CLI [Vercel agent-browser](https://github.com/vercel-labs/agent-browser) (não é um servidor MCP do próprio RAE); instalado automaticamente via `npm`/`npx` se não encontrado no `PATH` |

Uma config já existente mantém o provedor anterior; só configs novas passam a usar `chrome-mcp` por padrão (antes era `auto`).

## SDKs, modelos e skill para agentes de código

**SDKs suportados:** `claude` (padrão, Sonnet 5.5/Opus 5.5/Opus 4.6/Haiku 5.5), `opencode` (OpenCode 2, servidor próprio via `npx`), `codex` (home isolado em `~/.reverse-api/codex`, não lê `AGENTS.md`/config pessoal), `cursor`, `copilot` (GitHub Copilot), `hermes` (CLI da Nous Research, roda com `--ignore-rules`), `agy` (Antigravity CLI do Google, custo zero no plano Antigravity) e `antigravity` (SDK do Antigravity com chave Gemini própria).

As sessões Claude rodam isoladas por padrão — sem `CLAUDE.md`, hooks, plugins ou MCP servers pessoais do usuário — a menos que `claude_setting_sources` autorize carregar essas camadas explicitamente.

Instala-se como **skill de agente de código** (`npx skills add kalil0321/reverse-api-engineer`), para que Claude Code, Codex, Cursor e OpenCode saibam invocar a CLI diretamente a partir de um pedido em linguagem natural; a skill vive em `skills/reverse-api-engineer/SKILL.md` no próprio repositório.

Configuração em `~/.reverse-api/config.json` ou via `/settings` na CLI interativa.

## Execução isolada para sites sensíveis

Com `"isolated": true` (ou `--isolated`), o modo `engineer` roda inteiramente local: o HAR é reduzido a estrutura (métodos, rotas, nomes de campo, tipos), credenciais e valores pessoais são substituídos antes de qualquer outra etapa, e a estrutura anonimizada é enviada uma única vez a um modelo local via Ollama (`isolated_model`) — sem agente, sem ferramentas, sem fallback para modelo hospedado; modelos de nuvem do Ollama são recusados. O cliente gerado só é salvo após passar por uma varredura de segredos, em uma pasta separada (`isolated`), e nada é copiado para `./scripts` nem executado automaticamente. `allowed_origins` restringe quais domínios da captura são mantidos. Sob isolamento, captura (agente/manual), resumo de sessão e `rae run` são recusados.

## Geração opcional de CLI e servidor MCP

Com `generate_cli`/`generate_mcp`, um run em Python, JavaScript ou TypeScript também escreve `cli.<ext>` (um subcomando por operação, saída JSON) e `mcp_server.<ext>` (um tool por operação via stdio, usando o SDK oficial do MCP), ambos sobre o cliente gerado; o servidor só lê dados a menos que `<PREFIX>_MCP_ALLOW_WRITES=1` seja definido.

## Instalação

```bash
uv tool install reverse-api-engineer   # ou: pip install reverse-api-engineer
# modo manual (Playwright local):
uv tool install "reverse-api-engineer[manual]"
playwright install chromium
```

Requer Python 3.11+. Modo agent (padrão) usa ferramentas de browser via Node.js, instaladas automaticamente; não precisa do extra `[manual]`. **A verificar/atenção:** a dependência `cryptography` não suporta mais Intel macOS nem Windows 32-bit; plataformas fora de Linux, Apple Silicon macOS e Windows 64-bit podem exigir build não suportado a partir do código-fonte.

## CLI scriptável

```bash
# captura agêntica com saída JSON
reverse-api-engineer agent --prompt "capture public jobs api" \
  --url https://example.com/jobs --json | jq

# listar e inspecionar histórico
reverse-api-engineer list --json
reverse-api-engineer show <run_id> --json

# reexecutar script gerado
reverse-api-engineer run <run_id> --file api_client.py --no-interactive
```

Saída JSON tem schema versionado (`schema_version: 1`) com `status`, `run_id`, `har_path`, `script_path` e `usage` (tokens + custo).

## Comparação com ferramentas similares

| | reverse-api-engineer | [littledivy/mimic](../littledivy/mimic.md) | [D4Vinci/Scrapling](../d4vinci/scrapling.md) |
|---|---|---|---|
| Captura | HAR via Playwright/Chrome MCP/agent-browser | mitmproxy (iOS + web) | Playwright + HTTP direto |
| Geração | cliente em 10 linguagens | cliente Python | dados estruturados |
| Linguagens de saída | 10 | Python | Python |
| SDKs | Claude, OpenCode, Cursor, Copilot | Claude | não gera código |
| Modo agente | sim (navegação autônoma) | não | sim (Agent Skill) |

## Posicionamento

Distingue-se pelo foco em **gerar código de cliente**, não em extrair dados ou analisar binários. O HAR torna a captura reproduzível: é possível regerar o cliente em outra linguagem sem navegar novamente (`engineer` mode, quando o provedor gravou HAR). O modo `collector` é complementar: em vez de um cliente de API, entrega dados estruturados. Desde a ingestão anterior (commit `b933703`, 2026-10-26), o projeto cresceu de uma CLI single-SDK para uma plataforma com múltiplos backends de agente (incluindo CLIs de terceiros como Hermes e Antigravity), um modo de execução totalmente local para dados sensíveis, geração opcional de CLI/MCP a partir do cliente, distribuição como skill de agente de código e uma interface desktop (RAE Desktop).

**A verificar:** sem informações sobre taxa de sucesso em sites com proteção anti-bot agressiva, nem sobre suporte a captura de tráfego fora de HTTP (ex.: WebSockets). A tabela de comparação com ferramentas similares (`mimic`, `Scrapling`) presente na ingestão anterior não está mais no README atual; mantida acima como registro editorial da wiki, não como afirmação do projeto. Somente o README foi lido; `skills/reverse-api-engineer/SKILL.md` não foi aberto.

## Estado e adoção

- Observado em 2026-12-24 (API do GitHub): 8.639 estrelas (era 1.940 em 2026-10-26), 858 forks (era 210), 7 issues abertas. Crescimento de mais de 4× em estrelas em cerca de dois meses.
- Homepage declarada: `reverseapi.dev`.
- Licença: MIT (README e API do GitHub concordam).

## Fontes

- README no commit `2fdabfae9fa7bd3ac85d8f502f8a91ac22ffc639` (consultado em 2026-12-24). Somente o README foi lido.
- README no commit `b9337039bb68aeb59e652aca00ce42d241d33211` (ingestão anterior, 2026-10-26), para comparação do que mudou.
- Metadados: https://api.github.com/repos/kalil0321/reverse-api-engineer (consultado em 2026-12-24).
