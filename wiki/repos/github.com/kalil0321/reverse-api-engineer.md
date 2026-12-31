---
type: repo
url: https://github.com/kalil0321/reverse-api-engineer
host: github.com
owner: kalil0321
repo: reverse-api-engineer
commit: dca472c9d3ac82ec568c71670dd68b83a2abfd19
license: MIT
language: Python
status: active
created: 2026-10-26
ingested: 2026-12-31
updated: 2026-12-31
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

**Mudança grande desde a ingestão anterior (commit `2fdabfae9f`, 2026-12-24):** o README no commit atual (`dca472c9`) foi reduzido de ~125 linhas detalhadas para uma landing minimalista de 24 linhas. O projeto agora se apresenta como "rae" e empurra toda a documentação operacional — quick start, modos, configuração, segredos — para o site `reverseapi.dev/docs/`, fora do escopo desta ingestão (só o README é lido). Mudanças visíveis diretamente no novo README:

- Traduções para chinês simplificado e turco (`README.zh.md`, `README.tr.md`) — sinal de internacionalização.
- Credenciais reconhecidas agora são ocultadas do modelo **por padrão** (antes dependia de configuração explícita, pelo que a ingestão anterior documentava do modo `isolated`).
- Novo comando `purge` para remover gravações e conversas salvas.
- Nova "versão hospedada" (cloud) em avaliação, com waitlist linkada no README.
- Instalação simplificada para `uv tool install reverse-api-engineer`, sem menção ao extra `[manual]` ou ao `pip install` alternativo no bloco principal (ambos continuam documentados abaixo, como registrados na ingestão anterior).

## Quatro modos de operação

> **A verificar:** as seções "Quatro modos de operação" até "Comparação com ferramentas similares" abaixo vêm do README no commit `2fdabfae9f` (ingestão de 2026-12-24) e não são mais confirmáveis no README atual, que não documenta esses mecanismos diretamente — a documentação foi movida para `reverseapi.dev/docs/`, não lida nesta reingestão. Mantidas como registro do que o projeto documentava publicamente até pouco antes desta ingestão; provavelmente ainda descrevem o comportamento real, mas isso não está mais verificado na fonte permitida pelo schema (só README).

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
reverse-api-engineer
# modo manual (Playwright local, registrado na ingestão anterior):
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

Distingue-se pelo foco em **gerar código de cliente**, não em extrair dados ou analisar binários. O HAR torna a captura reproduzível: é possível regerar o cliente em outra linguagem sem navegar novamente (`engineer` mode, quando o provedor gravou HAR). O modo `collector` é complementar: em vez de um cliente de API, entrega dados estruturados — ao menos no que a ingestão de 2026-12-24 documentou; ver nota de "A verificar" na seção anterior. Entre a ingestão original (commit `b933703`, 2026-10-26) e a de 2026-12-24, o projeto cresceu de uma CLI single-SDK para uma plataforma com múltiplos backends de agente, modo isolado local, geração opcional de CLI/MCP, distribuição como skill e uma interface desktop (RAE Desktop). Entre 2026-12-24 e esta reingestão (2026-12-31), a mudança mais visível não é de mecanismo, mas de **documentação**: o README passou a ser uma landing minimalista que aponta para `reverseapi.dev/docs/`, sinal de que o projeto amadureceu o suficiente para separar marketing de documentação técnica — mas isso também significa que esta página da wiki não pode mais confirmar os detalhes de mecanismo a partir do README sozinho.

**A verificar:** sem informações sobre taxa de sucesso em sites com proteção anti-bot agressiva, nem sobre suporte a captura de tráfego fora de HTTP (ex.: WebSockets). A tabela de comparação com ferramentas similares (`mimic`, `Scrapling`) não está no README desde a ingestão de 2026-12-24; mantida acima como registro editorial da wiki, não como afirmação do projeto. Somente o README foi lido; nem `skills/reverse-api-engineer/SKILL.md` nem `reverseapi.dev/docs/` foram abertos.

## Estado e adoção

- Observado em 2026-12-31 (API do GitHub): 16.877 estrelas (era 8.639 em 2026-12-24; 1.940 em 2026-10-26), 1.565 forks (era 858; 210), 27 issues abertas (era 7). Quase dobrou em estrelas na última semana.
- Homepage declarada: `reverseapi.dev`.
- Licença: MIT (README e API do GitHub concordam).

## Fontes

- README no commit `dca472c9d3ac82ec568c71670dd68b83a2abfd19` (consultado em 2026-12-31). Somente o README foi lido.
- README no commit `2fdabfae9fa7bd3ac85d8f502f8a91ac22ffc639` (ingestão anterior, 2026-12-24), para comparação do que mudou — fonte dos detalhes de mecanismo (modos, SDKs, execução isolada) preservados acima mas não mais confirmáveis no README atual.
- README no commit `b9337039bb68aeb59e652aca00ce42d241d33211` (ingestão original, 2026-10-26).
- Metadados: https://api.github.com/repos/kalil0321/reverse-api-engineer (consultado em 2026-12-31).
