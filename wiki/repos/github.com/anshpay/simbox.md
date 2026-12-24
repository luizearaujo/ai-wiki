---
type: repo
url: https://github.com/anshpay/simbox
host: github.com
owner: anshpay
repo: simbox
commit: a899e7098e8c3fa84e5801e71cde467ba0b1e273
license: MIT (código; nome, logo e marca ficam fora da licença — ver Limitações)
language: Python
status: active
created: 2026-12-24
ingested: 2026-12-24
updated: 2026-12-24
tags: [agentes, mcp, verificacao, mobile, ios, android, chaos-engineering, cli]
---

# anshpay/simbox

> Dá ao agente de codificação uma forma segura e repetível de reproduzir bugs, injetar falhas de rede, comparar estado de SQLite/JSON/plist e rodar simuladores iOS/Android/macOS a partir de uma única CLI e um servidor MCP.

## O que é

Simbox combina duas coisas: **(1)** um motor de verificação pensado para agentes de IA — servidor MCP nativo (`simbox mcp`) com 19 ferramentas que tiram snapshot de um diretório pausado, bifurcam cópias isoladas, injetam falhas HTTP via loopback, comparam bancos/JSON/plist entre versões e checam regras `.simspec` contra um digest SHA-256 — e **(2)** uma CLI única para simuladores Apple sem Mac (iPhone, iPad, Watch, TV, iPhone Duo dobrável) rodando em Linux x86-64 via x86Sim, VMs macOS 26/27 via QEMU + reims-vgpu, builds Android, e coordenação com um Mac de equipe pareado. O próprio README resume o ciclo central como "Test → Break → Replay → Prove" (`snap`, `fork`, `chaos`/`fault_arm`, `diff`/`equiv`, `verify`, `shrink`, `bisect`).

## Como funciona

A engine Tier 0 é escrita em Rust (`crates/simbox-cli`, binário `simbox-v2` quando compilado à parte) e roda só com permissões normais de usuário — sem sandbox do SO. As 19 ferramentas MCP (`simbox_discover`, `world_snap`, `world_fork`, `fault_arm`, `clock_advance`, `fault_events`, `fault_replay`, `fault_stop`, `simbox_diff`, `simbox_verify`, `simbox_equiv`, `simbox_shrink`, `simbox_bisect`, `driver_route`, `driver_devices`, `driver_capture`, `driver_restore`, `driver_teardown`, `driver_reconcile`) ficam disponíveis via `simbox mcp` em distribuições com wheel nativo (Linux x86-64/ARM64 glibc 2.17+/musl 1.1+, macOS Apple Silicon/Intel); em outras plataformas só a CLI Python funciona, e o engine nativo precisa ser compilado com Cargo. O lado mobile usa três projetos de terceiros: [x86Sim](https://github.com/x86sim/x86sim) (tradução de binário ARM64, runtime Metal-sobre-Vulkan, simuladores Apple 27.2 sem VM), [reims-vgpu](https://github.com/steelbrain/reims-vgpu) (GPU Vulkan/Metal paravirtualizada para VMs macOS via QEMU) e [xtool](https://github.com/xtool-org/xtool) (toolchain Swift/Darwin cross-platform). Configuração declarativa em `simbox.toml` define dispositivos, nós (incluindo um Mac de equipe pareado via `simbox join`), política de quais etapas exigem hardware Apple (assinatura, archive, release, link Kotlin/Native, compilação de assets Xcode) e sweeps visuais comparando aparência/postura entre dispositivos.

## Instalação

```bash
# via uv (Python 3.12+); inclui engine Rust nativo em plataformas suportadas
uv tool install simbox==0.5.0

# instalar só o engine nativo (Linux/macOS)
curl -fsSL https://raw.githubusercontent.com/anshpay/simbox/main/install.sh -o install.sh
# inspecionar e então: sh install.sh

# registrar o servidor MCP (Claude Code)
claude mcp add simbox -- simbox mcp
```

Em hosts sem wheel nativo, `simbox-v2` precisa ser compilado com `cargo install --path crates/simbox-cli --locked --bin simbox-v2`. O simulador Linux de Apple pede ~45 GB livres e recomenda GPU Vulkan (com fallback de CPU); `simbox setup --dev` instala Swift/xtool/SDK iOS.

## Exemplos de uso

- Loop de verificação para um agente: `snap` tira o snapshot de um diretório pausado com SQLite, `fork` bifurca uma cópia isolada, `chaos`/`fault_arm` derruba uma resposta HTTP via `SIMBOX_PROXY`, `diff`/`equiv` comparam o código antigo e o novo na mesma seed, `verify` checa asserções `.simspec` contra um digest protegido, e `shrink`/`bisect` reduzem o traço de falha a um reprodutor mínimo. O README documenta esse fluxo pegando um bug real de cobrança duplicada numa migração SQLite offline.
- `simbox native snapshot iphone --text` rotula botões e campos como texto estruturado para o agente tocar/digitar sem adivinhar coordenadas de pixel; `simbox turbo net mock-add iphone <url> --status 500` simula falha de API; `simbox turbo freeze/thaw iphone` pausa/retoma o simulador em memória.
- `simbox verify --platform android --backend android --app ./app.apk --console-url ... --json` compara uma build Android entre pelo menos dois nós Android elegíveis.

## Quando usar (e quando não usar)

- **Use quando:** quiser dar a um agente de codificação um loop fechado de reprodução/correção de bug (banco, HTTP, estado) com evidência verificável, ou precisar rodar/testar apps Apple a partir de Linux sem comprar um Mac para cada etapa que não exija assinatura.
- **Evite quando:** precisar de assinatura, archive, release ou compilação de assets Xcode — o próprio Simbox roteia essas etapas só para hardware Apple real, e os comandos `simbox dev` que assinam em Linux são explicitamente experimentais e por conta e risco do usuário. Evite também se não aceitar o risco contratual descrito abaixo.

## Limitações e cuidados

- **Risco contratual com a Apple, sinalizado pelo próprio projeto:** a Apple restringe o uso de Xcode/SDKs a hardware Apple rodando macOS e proíbe rodar macOS em hosts não Apple, mesmo para testes locais; o README avisa que isso pode colocar em risco a aprovação do app e a licença do time no Apple Developer Program, incluindo revogação de certificado e término de associação.
- **Licença dividida:** o código-fonte é MIT, mas o nome `simbox`, logos e marca ficam fora da licença; forks precisam usar branding próprio e deixar claro que não são oficiais, sob pena de ação legal segundo o `TRADEMARK.md` do projeto.
- Sem sandbox do SO: comandos de verificação e o servidor MCP rodam com permissões normais do usuário; `chaos` roda seu cliente no diretório de trabalho atual — o README recomenda usar um diretório descartável.
- Cobertura de verificação ao vivo é parcial: o engine Rust Tier 0 e o driver Android estão verificados ao vivo desde a v0.3.0; os drivers `mac-native` e `linux-x86sim` e o iPhone físico ainda não têm esse sign-off, segundo a matriz de capacidades do projeto (`docs/PARITY.md`, não lida nesta ingestão).
- Deploy em nuvem está em teste inicial, segundo o próprio README.
- Repositório muito recente (criado em 2026-12-08, 16 dias antes desta ingestão) com a versão 0.5.0 lançada no mesmo dia desta consulta (2026-12-24); crescimento rápido de estrelas para a idade. Somente o `README.md` foi lido — `docs/`, `crates/`, código Python/Rust, `CHANGELOG.md`, `ARCHITECTURE.md` e `NOTICE.md` não foram consultados.

## Estado e adoção

- Observado em 2026-12-24 (API do GitHub): 3.766 estrelas, 341 forks, 3 issues abertas; criado em 2026-12-08, último push em 2026-12-24 (mesmo dia desta ingestão).
- Release corrente citada no README: v0.5.0 (2026-12-24), que adiciona replay de movimento gravado em emulador Android/simulador iPhone e passa a bloquear builds de loja/notarizadas fora de hardware Apple por padrão.
- Licença: MIT para o código-fonte (README e API do GitHub concordam); marca registrada separadamente, não coberta pela licença.

## Relações

- Mantido por: [anshpay](../../../entities/anshpay.md) (Ansh).
- Conceitos: toca [Model Context Protocol (MCP)](../../../concepts/model-context-protocol.md) como mecanismo de exposição das 19 ferramentas de verificação a agentes; o ciclo snapshot/fork/fault/diff/verify é um caso de verificação automatizada aplicada a bugs de integração (SQLite + HTTP), próximo em espírito a [TDD para agentes](../../../concepts/tdd-para-agentes.md), mas focado em reprodução e replay de falhas reais, não em testes escritos antes do código.
- Construído sobre projetos de terceiros citados no README: [x86sim/x86sim](https://github.com/x86sim/x86sim), [steelbrain/reims-vgpu](https://github.com/steelbrain/reims-vgpu), [xtool-org/xtool](https://github.com/xtool-org/xtool), [joshuaswarren/omarchy-apple-dev](https://github.com/joshuaswarren/omarchy-apple-dev), Darling e QEMU.

## Perguntas abertas

- Qual é a cobertura real de testes e a maturidade dos drivers `mac-native` e `linux-x86sim` fora do que a matriz de capacidades do projeto declara?
- Como a Apple historicamente reagiu (ou reagiria) ao uso de ferramentas como esta para desenvolvimento/teste, além do aviso contratual que o próprio README já sinaliza?
- Qual a adoção real do servidor MCP de verificação isoladamente, fora do pacote de simuladores mobile?

## Fontes

- README: https://raw.githubusercontent.com/anshpay/simbox/a899e7098e8c3fa84e5801e71cde467ba0b1e273/README.md (commit `a899e7098e8c3fa84e5801e71cde467ba0b1e273`, consultado em 2026-12-24). Somente o README foi lido.
- Metadados: https://api.github.com/repos/anshpay/simbox e https://api.github.com/users/anshpay (consultados em 2026-12-24).
