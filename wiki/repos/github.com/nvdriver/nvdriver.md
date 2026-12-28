---
type: repo
url: https://github.com/nvdriver/nvdriver
host: github.com
owner: nvdriver
repo: nvdriver
commit: 778c4ea838021fd9bd080839a2bed1051fd7ec3b
license: MIT
language: Rust
status: active
created: 2026-12-28
ingested: 2026-12-28
updated: 2026-12-28
tags: [infraestrutura, gpu, driver, kernel, rust, cuda, linux, gpu-unlock]
---

# nvdriver/nvdriver

> Driver de kernel Linux clean-room, escrito em Rust `#![no_std]`, que substitui o driver proprietário da NVIDIA mantendo o userspace original — `libcuda.so`, NVML, Vulkan/OpenGL, PyTorch, cuDNN, NCCL e `llama.cpp` — sem travas de software artificiais.

## O que é

O `nvdriver` resolve o problema de depender do driver fechado da NVIDIA para rodar cargas de CUDA, gráficos e inferência local em Linux. Ele constrói `nvidia_rs.ko`, um substituto *drop-in* do módulo de kernel proprietário: o userspace continua o mesmo (a pilha CUDA/NVML/Vulkan não muda), só o driver de kernel troca. O projeto é mantido pela organização GitHub `nvdriver`, com Eric Hartford (QuixiAI) como fundador; há também um repositório irmão para Windows (`nvdriver/nvdriver-windows`, não documentado nesta ingestão).

Cada comportamento do driver é derivado do driver proprietário já lançado pela NVIDIA (versão `580.178.04`, com perfis adicionais para `615.71.09` e posteriores), não reimplementado por suposição — a mesma lógica de "clean-room a partir do binário/fonte aberto oficial" já observada em [Zagitta/gpu-unlock](../zagitta/gpu-unlock.md) e [JustAResearcher/gpu-unlock-ada](../justaresearcher/gpu-unlock-ada.md), mas aqui aplicada a um driver completo, não só a um unlock pontual.

## Como funciona

Duas famílias de caminho de boot, conforme a geração da GPU:

- **Pré-GSP, nativo em Rust:** Maxwell, Pascal e Volta (GV100) — o driver controla o hardware diretamente, sem depender do firmware GSP-RM da NVIDIA.
- **GSP-RM:** Turing até Blackwell e Rubin — o driver inicializa o firmware GSP-RM assinado da própria NVIDIA e opera por cima dele.

O núcleo em Rust (`nv_rs_core`, em `src/nvidia/src/`) liga a um shim fino em C para o kernel Linux; o kernel do usuário **não precisa** de `CONFIG_RUST`. Módulos adicionais cobrem modeset (`nvidia_rs_modeset.ko`), DRM/KMS (`nvidia_rs_drm.ko`) e GPUDirect RDMA (`nvidia_rs_peermem.ko`).

O projeto remove explicitamente travas de software que o README atribui à segmentação de mercado da NVIDIA: P2P e Dynamic BAR1 em GeForce, sessões NVENC ilimitadas, toggle de ECC sem reboot, profiling sem privilégio, compute completo em placas de mineração e tuning de clock/memória — lista completa em `docs/FEATURES.md` (não lido nesta ingestão).

Cobertura por família (segundo `docs/GPU_SUPPORT_MATRIX.md`, resumida no README): Volta (Tesla V100) com paridade 0-diff verificada em silício; Ada (RTX 40, L4/L40) com boot e CUDA verificados em RTX 4060, desktop Stage 2 funcionando; Ampere e Turing verificados pela comunidade em placas específicas; Blackwell 2 (RTX 50) com cobertura parcial (boot/`nvidia-smi`/CUDA verificados, Vulkan e display em desenvolvimento); Pascal e Maxwell com bring-up parcial; Hopper, Blackwell 1 e Rubin só verificados offline, sem silício ainda; Tegra (Jetson AGX Xavier) com HALs offline, bring-up em silício pendente.

## Instalação e uso rápido

Pré-requisitos: Linux x86_64 ou arm64 com headers do kernel instalados, toolchain Rust via `rustup` (o repositório fixa a versão e o target `x86_64-unknown-none`; ARM64 precisa de `aarch64-unknown-none` adicional), e o userspace NVIDIA da versão de driver suportada já instalado (para extração de firmware).

```sh
make modules                      # nvidia_rs.ko + módulos companheiros
ARCH=arm64 make modules           # placas SBC PCIe em ARM64

sh tools/validate_all.sh --offline  # checagens offline do gate (unit, oráculos binários, guest QEMU)

./install.sh                      # firmware, modprobe.d, regras udev, assinatura MOK (Secure Boot)
```

`install.sh` não baixa firmware: ele extrai ou copia os arquivos (`gsp_*.bin` para GSP-RM; pacotes pré-GSP para Maxwell/Pascal/Volta) do pacote oficial da NVIDIA já instalado na máquina.

## Exemplos de uso

Exemplo de instalação completa com auto-tuning desabilitado (derivado do README, não instrução oficial isolada):

```sh
AUTOLOAD=1 AUTO_TUNE=0 ./install.sh
```

## Quando usar (e quando não usar)

- **Use quando:** quiser testar ou contribuir com um driver NVIDIA aberto para CUDA/Vulkan/compute, de preferência começando em uma VM VFIO descartável antes de qualquer hardware real.
- **Use quando:** sua GPU precisa de um recurso bloqueado pelo driver proprietário (P2P em GeForce, NVENC ilimitado, ECC sem reboot) e está na lista de suporte confirmado.
- **Evite quando:** depender de um desktop Linux estável no dia a dia — o próprio README diz que "ainda não é um driver de desktop diário"; display funciona só em parte das placas Ampere/Ada.
- **Evite quando:** não puder testar em máquina descartável ou VM VFIO — o README avisa que um bring-up malsucedido pode travar a máquina ou deixar a GPU inutilizável até um power cycle.

## Limitações e cuidados

- **Risco de hardware explícito no próprio README:** é um driver de kernel em desenvolvimento ativo; falhas de bring-up podem travar a máquina ou inutilizar a GPU até reiniciar fisicamente. O projeto recomenda testar hardware novo em VM VFIO descartável antes de bare-metal.
- **Auto-tuning é arriscado por padrão:** `install.sh` com `AUTOLOAD=1` ativa também `nvdriver-tune.service` a menos que `AUTO_TUNE=0` seja passado; em uma V100 ociosa ele tenta clocks de memória/núcleo mais altos, o que pode gerar pânico ou reset em placas no limite.
- **Nenhuma seção de licença no README.** A licença MIT vem apenas dos metadados da API do GitHub; o texto do README não a declara nem aponta para um arquivo `LICENSE` lido nesta ingestão.
- **Cobertura desigual por geração:** apenas Volta tem paridade 0-diff verificada em silício contra o driver stock; a maioria das demais famílias está em verificação parcial, comunitária ou só offline (Hopper, Blackwell 1, Rubin, Tegra).
- **Crescimento muito rápido para a idade do repositório:** criado em 2026-11-27, já com mais de 10 mil estrelas em 2026-12-28 — cerca de um mês de existência; registrado apenas como observação datada, sem explicação própria do README para o ritmo de adoção.
- **Somente o `README.md` foi lido.** `AGENTS.md`, `CONTRIBUTING.md`, `docs/*`, código-fonte Rust/C e os relatórios de campo não foram consultados.

## Estado e adoção

- Observado em 2026-12-28 via API do GitHub: 10.610 estrelas, 1.336 forks, 642 issues abertas; criado em 2026-11-27, push mais recente em 2026-12-28 (poucas horas antes desta ingestão).
- Licença: MIT (API do GitHub; não declarada explicitamente no corpo do README lido).
- Organização mantenedora com 144 seguidores e 7 repositórios públicos, criada em 2026-12-04 — a organização GitHub é mais nova que o próprio repositório (que segundo a API foi criado em 2026-11-27, antes da organização existir; provavelmente transferido de uma conta pessoal).
- Mantenedores citados no README: Eric Hartford (QuixiAI, fundador), Chris Or, Joshua Dorst, Mike Biggerstaff, Alexandre N, LIghtJUNction, Dino Vitale. O README busca ativamente um co-mantenedor.

## Relações

- **Mantido por:** organização [nvdriver](https://github.com/nvdriver) no GitHub; Eric Hartford (QuixiAI) é citado como fundador.
- **Baseia-se em pesquisa de:** [Zagitta/gpu-unlock](../zagitta/gpu-unlock.md) e [JustAResearcher/gpu-unlock-ada](../justaresearcher/gpu-unlock-ada.md) — créditos explícitos do README pela pesquisa de desbloqueio de tensor cores (Speed-Select SS0/SS1) em Ada Lovelace, que o `nvdriver` incorpora como parte de um driver completo, não um unlock isolado.
- **Referência oficial:** [NVIDIA/open-gpu-kernel-modules](https://github.com/NVIDIA/open-gpu-kernel-modules) (MIT/GPLv2) — fonte oficial das interfaces e comportamento que o `nvdriver` reproduz; não documentado como página própria nesta wiki.
- **Outras fontes de pesquisa citadas, não documentadas na wiki:** `arikamidotnet`/`FBR-ROM/FBR-RAM-Downloader` (unlock de clock de memória HBM2 em Volta), `Cinderella-Man/geforce-dynbar1-p2p` e `tinygrad/open-gpu-kernel-modules` (P2P/Dynamic BAR1 em GeForce), `us4us/nvidia-open-gpu-kernel-modules` e `scottjg/nvidia-armsbc` (suporte ARM64/SBC).
- **Repositório irmão:** `nvdriver/nvdriver-windows` (driver para Windows, não documentado nesta ingestão).

## Perguntas abertas

- Por que a organização GitHub `nvdriver` (criada em 2026-12-04) é mais nova que o repositório (criado em 2026-11-27) — houve transferência de uma conta pessoal?
- Qual é a licença formal exata do projeto, já que o README não a declara no corpo lido e a wiki depende só da API do GitHub?
- O que explica o crescimento de mais de 10 mil estrelas em cerca de um mês?
- Como o projeto pretende lidar com a defasagem entre o firmware GSP-RM assinado pela NVIDIA e versões futuras de driver, já que depende de perfis fixados (`580.178.04`, `615.71.09`)?

## Fontes

- README: https://raw.githubusercontent.com/nvdriver/nvdriver/778c4ea838021fd9bd080839a2bed1051fd7ec3b/README.md (commit `778c4ea838021fd9bd080839a2bed1051fd7ec3b`, consultado em 2026-12-28). Somente o README foi lido; `AGENTS.md`, `CONTRIBUTING.md`, `docs/*` e o código-fonte não foram consultados.
- Metadados do repositório e da organização: API do GitHub, consultados em 2026-12-28.
