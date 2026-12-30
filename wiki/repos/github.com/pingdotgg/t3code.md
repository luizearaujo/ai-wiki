---
type: repo
url: https://github.com/pingdotgg/t3code
host: github.com
owner: pingdotgg
repo: t3code
commit: fb25a70d0cd0a9e3aaa36fc196e77288f325cac8
license: MIT (código; nome "T3 Code", wordmark, logos e ícones ficam fora da licença — ver Limitações)
language: TypeScript
status: active
created: 2026-12-30
ingested: 2026-12-30
updated: 2026-12-30
tags: [agentes, harness, orquestracao-multiagente, acp, mobile, controle-remoto, cli-agent-first]
---

# pingdotgg/t3code

> Control plane open-source que roda agentes de código na máquina do usuário e expõe a mesma thread em desktop, web e celular, com troca de modelo no meio da conversa e aprovação remota de passos.

## O que é

T3 Code (`t3.codes`) resolve o problema de ter um agente de código rodando numa máquina e precisar acompanhar ou aprovar passos de outro lugar — do celular, por exemplo. Em vez de revender tokens, ele controla os agentes aos quais o usuário já está autenticado: Claude Code, Codex, OpenCode, Grok Build, Antigravity, Kiro, Pi, Muse Code, fx, GitHub Copilot e qualquer agente compatível com ACP. Um servidor e múltiplos clientes (desktop, web, iOS, Android) mostram as mesmas threads.

O projeto é da Ping.gg (T3 Tools, Inc.), organização de Theo Browne (t3dotgg); é citado como dependência opcional em [t3dotgg/tstack](../t3dotgg/tstack.md), que usa o recurso `delegate_task` do T3 Code para rodar subagentes em provedores de modelo diferentes do agente principal.

## Como funciona

- **Multi-agente numa thread:** troca de modelo no meio de uma conversa; um agente pode repassar uma tarefa a outro (ex.: Claude para Codex).
- **Git embutido:** cada thread pode rodar no seu próprio worktree; revisão de diff, commit, push e abertura de PR com um botão.
- **Acesso remoto:** rede local, Tailscale ou "T3 Connect" (serviço próprio) para conectar o app de celular à máquina que roda os agentes.
- **ACP como contrato de extensão:** qualquer agente que implemente o Agent Client Protocol pode ser controlado, não só a lista nomeada.
- **Sem revenda de tokens:** depende das assinaturas que o usuário já tem em cada agente/provedor.

## Instalação e uso rápido

App desktop (macOS, Windows, Linux):

```bash
brew install --cask t3-code        # macOS
winget install T3Tools.T3Code      # Windows
scoop install extras/t3code        # Windows (Scoop; exige `scoop bucket add extras`)
yay -S t3code-bin                  # Arch Linux
nix profile add github:NixOS/nixpkgs/nixos-unstable#t3code
```

Linha de comando (instala o comando `t3`, que sobe o servidor e abre a web app):

```bash
curl -fsSL https://t3.codes/install.sh | sh     # macOS/Linux
irm https://t3.codes/install.ps1 | iex           # Windows (PowerShell)
npx t3@latest                                    # testar sem instalar
```

Pré-requisito: pelo menos um agente instalado e autenticado na máquina (ex.: `claude auth login` ou `codex login`). App de celular via App Store/Google Play, conectado pelo fluxo de acesso remoto.

## Exemplos de uso

Exemplo de fluxo descrito no README: iniciar uma thread no desktop, deixá-la rodando, e aprovar o próximo passo (um comando que o agente quer executar) pelo celular quando notificado — sem precisar estar na mesma máquina ou rede.

## Quando usar (e quando não usar)

- **Use quando:** quiser uma interface única para vários agentes de código já instalados, com histórico compartilhado entre desktop, web e celular.
- **Use quando:** precisar aprovar ou acompanhar passos de um agente remotamente, fora da máquina onde ele roda.
- **Evite quando:** quiser revender ou compartilhar limites de uso entre contas — o projeto não gerencia tokens, só controla agentes já autenticados individualmente.
- **Evite quando:** depender de um agente que não implementa ACP e não está na lista nomeada de suportados — não há garantia de compatibilidade.

## Limitações e cuidados

- **Marca separada do código.** A licença MIT cobre só o código-fonte; nome "T3 Code", wordmark, logos e ícones do app permanecem reservados à T3 Tools, Inc. Forks devem trocar a marca e deixar claro que não são oficiais — o README avisa que um fork que sugerir ser a versão oficial será perseguido legalmente.
- **Capacidade de revisão limitada.** O próprio `CONTRIBUTING.md` (não lido nesta ingestão) é citado no README como pré-requisito antes de abrir PRs; funcionalidades novas exigem discussão aprovada antes do código.
- **Somente o `README.md` foi lido.** `docs/`, `CONTRIBUTING.md`, `TRADEMARK.md` e o código-fonte (TypeScript) não foram consultados.
- **A verificar:** detalhes de como o acesso remoto ("T3 Connect") lida com autenticação e criptografia entre celular e máquina — não detalhado no README.

## Estado e adoção

- Observado em 2026-12-30 via API do GitHub: 117.885 estrelas, 19.199 forks, 3.457 issues abertas; criado em 2026-02-08, push mais recente em 2026-12-30 (mesmo dia desta ingestão) — projeto com quase um ano e crescimento muito grande.
- Licença: MIT (código), com marca reservada à T3 Tools, Inc. (ver Limitações).
- Organização mantenedora: Ping.gg (verificada no GitHub), 2.576 seguidores, 19 repositórios públicos, criada em 2021-08-19.

## Relações

- **Mantido por:** [Ping.gg (pingdotgg)](../../../entities/pingdotgg.md), organização de [Theo Browne (t3dotgg)](../../../entities/t3dotgg.md).
- **Usado por:** [t3dotgg/tstack](../t3dotgg/tstack.md) — duas skills (`council`, `sol-loop`) usam o `delegate_task` do T3 Code para subagentes em provedores de modelo diferentes do agente principal, com fallback para harness próprio quando ausente.
- **Comparável a:** [OpenHands/OpenHands](../openhands/openhands.md) — mesmo papel de control center que conecta múltiplos backends de agente via ACP, mas o T3 Code foca em clientes multiplataforma (desktop/web/mobile) em vez de self-hosting de um único produto; [vastsa/PI-Desktop](../vastsa/pi-desktop.md) — workspace desktop com sessões persistentes sobre um único runtime (`pi`), em vez de múltiplos agentes.
- **Conceitos:** [Agent harness](../../../concepts/agent-harness.md), [Orquestração multiagente](../../../concepts/orquestracao-multiagente.md).

## Perguntas abertas

- Como o "T3 Connect" para acesso remoto trata autenticação e criptografia entre celular e máquina?
- Quais agentes ACP de terceiros já foram testados além dos nomeados explicitamente no README?
- Qual é o modelo de negócio da Ping.gg para o T3 Code, já que o projeto não revende tokens?

## Fontes

- README: https://raw.githubusercontent.com/pingdotgg/t3code/fb25a70d0cd0a9e3aaa36fc196e77288f325cac8/README.md (commit `fb25a70d0cd0a9e3aaa36fc196e77288f325cac8`, consultado em 2026-12-30). Somente o README foi lido; `docs/`, `CONTRIBUTING.md`, `TRADEMARK.md` e o código-fonte não foram consultados.
- Metadados do repositório e da organização: API do GitHub, consultados em 2026-12-30.
