---
type: repo
url: https://github.com/lymvista/DeskDive
host: github.com
owner: lymvista
repo: DeskDive
commit: 0baa3fe55e14b1707b11973ef3cca96ea41c6b5a
license: MIT OR Apache-2.0 (README); API do GitHub detecta apenas Apache-2.0
language: Rust
status: active
created: 2026-12-24
ingested: 2026-12-24
updated: 2026-12-24
tags: [computer-use, gui-agent, desktop-automation, mcp, voz, multimodelo]
---

# lymvista/DeskDive

> Controle de desktop nativo em Rust para Linux, macOS e Windows: dá a qualquer modelo (ou agente de código existente) observação de tela de baixa latência, controle de ponteiro/teclado e overlays click-through, com confirmação local que clientes MCP externos não conseguem aprovar nem contornar.

## O que é

DeskDive se apresenta como alternativa nativa e open source ao OpenAI Skydive: em vez de um app Electron amarrado a modelos da OpenAI, é um binário único de ~10–14 MB sem shell Electron e sem exigência de CUDA, que funciona com qualquer modelo (local via Ollama, DeepSeek, APIs compatíveis com OpenAI/Anthropic, ou voz+tela ao vivo via Gemini Live/Qwen Omni) em quatro backends de desktop unificados (X11, Wayland, macOS, Windows).

## Como funciona

A arquitetura tem quatro camadas: pontos de entrada (`ui`, `cli`, `mcp`, `uplink`, HUD/tray nativos), um daemon residente single-writer com gating de segurança local, um roteador de inferência de 5 papéis (`Speech`, `Brain`, `Decide`, `Motor`, `Verify` — só `Brain` é obrigatório; motor/verify padrão rodam sem CUDA) e os quatro backends de desktop. Entrada física (mover o mouse além de uma zona morta ou apertar qualquer tecla) pausa a automação imediatamente e libera inputs retidos; duplo `Escape` ou clique no `Stop` do HUD encerra a sessão na hora; ações arriscadas esperam um clique `Confirm` no overlay local do desktop, que chamadores MCP e eventos sintéticos não conseguem aprovar — quando um backend de ponteiro Wayland não consegue verificar a origem física do input, a confirmação retorna `Unavailable` em vez de aprovar. O HUD próprio é excluído dos frames capturados.

Três modos de uso: **standalone** (`deskdive ui`/`run --text-only`, wizard de primeira execução, TUI em 8 idiomas); **MCP para agente de código** (`deskdive connect claude-code|codex|opencode|cursor|antigravity|github-copilot`, registra 6 ferramentas: `desktop_observe`, `desktop_act`, `overlay_annotate`, `session_status`, `session_resume`, `session_stop`); e **CLI/ACP local** (19 comandos com `--json`, mais uplinks ACP locais para `qwen`, `gemini`, `claude-agent-acp`, `codex-acp`, `qodercli`).

## Instalação

```bash
# Linux/macOS
curl -fsSL https://raw.githubusercontent.com/lymvista/DeskDive/main/scripts/install.sh | sh

# a partir do código-fonte (Rust 1.89+; --features wayland no Linux)
cargo install --locked --git https://github.com/lymvista/DeskDive

# registrar com um agente de código
deskdive connect claude-code
```

Binários pré-compilados e `SHA256SUMS` só são oficiais em GitHub Releases; o README recomenda verificar o checksum antes de rodar binários de sites de terceiros. No Windows os binários ainda não são assinados (Authenticode); no macOS é preciso limpar a quarentena e conceder Gravação de Tela e Acessibilidade.

## Exemplos de uso

- `deskdive doctor --json` / `deskdive self-check` para inspecionar a máquina sem precisar de chaves de API.
- Um agente de código registrado via `deskdive connect claude-code` chama `desktop_observe` para ver a tela e `desktop_act` para mover/clicar/digitar, com o `Confirm` local como freio para ações arriscadas.
- `npx skills add lymvista/DeskDive` instala a skill (`skills/deskdive/SKILL.md`) para que o próprio agente configure o DeskDive sozinho.

## Quando usar (e quando não usar)

- **Use quando:** quiser controle de desktop (não só navegador) para um agente, com qualquer modelo — incluindo 100% local via Ollama — e precisar de um freio físico real contra ações automatizadas descontroladas.
- **Evite quando:** precisar de confirmação local confiável em Wayland com alguns compositores — o próprio projeto documenta que a verificação de origem física do input pode não estar disponível, falhando para "indisponível" em vez de aprovar; ou quando o modo de voz/tela ao vivo é usado, já que esse modo envia áudio de microfone e frames periódicos a uma API de terceiros.

## Limitações e cuidados

- Binários Windows ainda não são assinados (Authenticode); o SmartScreen pode alertar.
- O gate de confirmação local depende de verificar a origem física do evento de input; em certos backends Wayland isso não é possível e a confirmação retorna "indisponível" em vez de aprovar — comportamento fail-closed, mas que limita o uso nesses ambientes.
- Divergência de licença: o README e o badge declaram `MIT OR Apache-2.0`, mas a API do GitHub só detecta a licença Apache-2.0 no repositório.
- Fronteira de dados por modo: modos locais (`doctor`, Ollama+Whisper) não enviam dados para fora da máquina; APIs de turno (DeepSeek, compatíveis OpenAI/Anthropic) enviam screenshots com HUD excluído e texto de prompt; modos de voz ao vivo (Gemini 4 Live, Qwen Omni) enviam áudio de microfone e frames periódicos — distinção relevante para quem avalia privacidade antes de escolher o provedor.
- A tabela comparativa com o OpenAI Skydive é do próprio projeto, datada pelo README em 20 de dezembro de 2026; tratar como posicionamento do autor, não como benchmark independente.
- Repositório muito recente (criado em 2026-12-15, 9 dias antes desta ingestão) com crescimento rápido; somente o `README.md` foi lido — `docs/architecture.md`, `docs/benchmarks.md` e o código Rust não foram consultados. Os números de latência (captura, confirmação, cancelamento) citados no README não foram reproduzidos nesta ingestão.

## Estado e adoção

- Observado em 2026-12-24 (API do GitHub): 5.940 estrelas, 673 forks, 55 issues abertas; criado em 2026-12-15, último push em 2026-12-23.
- Release corrente citada no README: v0.4.2; nota de migração/arquitetura para quem vem da v0.3 disponível nas Discussions do repositório.
- Licença: `MIT OR Apache-2.0` segundo o README; a API do GitHub reporta apenas Apache-2.0 (ver Limitações).

## Relações

- Mantido por: [lymvista](../../../entities/lymvista.md).
- Conceitos: toca [Model Context Protocol (MCP)](../../../concepts/model-context-protocol.md) como uma das três formas de integração (junto de ACP local e CLI/`--json`); é um exemplo de automação de GUI por agente complementar ao [google/artemis](../google/artemis.md) (automação Android via MCP) — DeskDive cobre desktop (Linux/macOS/Windows), Artemis cobre Android.
- Citado no próprio README como alternativa nativa, multi-modelo e open source ao OpenAI Skydive (produto proprietário, não documentado nesta wiki).

## Perguntas abertas

- Qual a cobertura real de testes e a maturidade de cada um dos quatro backends de desktop além dos números de benchmark citados pelo próprio projeto?
- Como o gate de confirmação local se comporta sob diferentes compositores Wayland na prática, além do caso "indisponível" documentado?
- Qual é a adoção real da integração MCP com cada agente de código suportado (Claude Code, Codex, OpenCode, Cursor, Antigravity, GitHub Copilot)?

## Fontes

- README: https://raw.githubusercontent.com/lymvista/DeskDive/0baa3fe55e14b1707b11973ef3cca96ea41c6b5a/README.md (commit `0baa3fe55e14b1707b11973ef3cca96ea41c6b5a`, consultado em 2026-12-24). Somente o README foi lido.
- Metadados: https://api.github.com/repos/lymvista/DeskDive e https://api.github.com/users/lymvista (consultados em 2026-12-24).
