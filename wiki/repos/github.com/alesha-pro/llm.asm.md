---
type: repo
url: https://github.com/alesha-pro/llm.asm
host: github.com
owner: alesha-pro
repo: llm.asm
commit: 3aa1d9f97824f953baee71ab0382a45f6e2260a0
license: MIT
language: Assembly
status: active
created: 2026-12-17
ingested: 2026-12-17
updated: 2026-12-17
tags: [inferencia-local, bare-metal, moe, gpu, agent-harness]
---

# alesha-pro/llm.asm

> Sistema operacional Ring-0 autoevolutivo e motor de inferência GPU, escrito inteiramente em x86-64 NASM e SASS Ampere montado à mão, que o README descreve como capaz de bootar via UEFI em uma RTX 3090 sem Linux, CUDA, driver NVIDIA ou libc e rodar o `Qwen4-35B-A3B` compilando e recarregando apps C em Ring-0 ao vivo.

## O que é

Segundo o README, substitui toda a pilha moderna de IA (Linux, Python, PyTorch, runtime CUDA, drivers de kernel) por um único executável UEFI Ring-0 em assembly x86-64 que inicializa a GPU a partir do silício frio, roda localmente um modelo Mixture-of-Experts de 35B parâmetros e permite que o próprio modelo modifique o sistema operacional em execução e compile apps nativos enquanto o usuário interage com ele. O repositório também contém, além do sistema operacional bare-metal principal, mais seis subsistemas independentes: um motor de inferência CPU para Linux em NASM puro, um sistema operacional bare-metal SMP para CPU, um treinador de mini-GPT do zero com TUI, um "kernel surgeon" Ring `-1` baseado em SVM da AMD que usa um LLM para corrigir falhas do kernel Linux ao vivo, uma guarda recorrente em eBPF para o LSM do Linux 6.12, e um sistema operacional "zero-app" em que um modelo gera jogos x86-64 sob demanda dentro de uma sandbox.

## Como funciona

O carregador UEFI (`loader.asm`) inicializa tabelas de página privadas, o BAR0 do PCIe, o firmware `FWSEC-FRTS` da VBIOS, o SEC2, o firmware GSP-RM R610 e a GMMU v2 Ampere, além dos canais de computação/DMA `0xC7C0`/`0xC7B5` — tudo sem passar pelo driver da NVIDIA. Sobre isso roda um conjunto de 26.641 instruções SASS SM86 montadas manualmente (GEMV quantizado DP4A, prefill em Tensor Core HMMA/IMMA, recorrência Gated DeltaNet, atenção split-K e kernels MoE), que o README afirma ter "0 violações de escalonador" segundo uma ferramenta própria de auditoria (`sass-toolchain`). O modelo `Qwen4-35B-A3B` é servido em quantização `UD-IQ4_XS` mais uma tabela N-gram PLE de 11 GiB lida do disco de boot via `EFI_BLOCK_IO_PROTOCOL`, com cache KV FP16 de 65.536 tokens em 22.398/24.576 MiB de VRAM em uma única RTX 3090. Acima da camada de inferência, um compilador C minimalista compila um subconjunto de C padrão para bytecode verificado em menos de 1 ms, com hot-reload atômico de apps em até 16 slots de um RAM-FS; uma interface em framebuffer split-pane roda a cerca de 22 Hz despachando teclas enquanto o modelo gera tokens; e uma pilha TCP/IPv4 em NASM puro serve uma API HTTP/SSE compatível com OpenAI e uma Web UI editável na porta 8080.

## Instalação e uso rápido

```bash
sudo apt-get install nasm binutils dosfstools mtools xorriso python3
git clone https://github.com/alesha-pro/llm.asm.git && cd llm.asm
make -C 00-engine/baremetal iso \
  GGUF=/path/to/Qwen4-35B-A3B-UD-IQ4_XS.gguf \
  PLE_GGUF=/path/to/Qwen4-35B-A3B-PLE.gguf \
  TARGET=nvidia-ga10x \
  ISO_OUT=llm-asm-qwen4.iso
```

A ISO resultante é gravada em USB ou anexada como CD-ROM UEFI (QEMU `q35`/OVMF com passthrough de GPU via VFIO, ou hardware real). O README também documenta: build de binários Linux estáticos sem libc/CUDA (`make` em `00-engine/`), um motor para AMD Radeon AI PRO R9700 via KFD, e os fases 01–03 (inferência CPU em NASM puro, sistema operacional bare-metal para CPU, treinador de mini-GPT). Pré-requisitos declarados: sem gcc/clang/libc/toolchain CUDA para o build bare-metal; o build do engine Linux usa `make` padrão. O README dá uma tabela de RAM de sistema necessária (até ~30,4 GiB para Qwen4-35B-A3B com o shard PLE) e descreve o comportamento do loader quando a RAM é insuficiente.

## Exemplos de uso

- Rodar `make -C 00-engine/baremetal iso ... TARGET=nvidia-ga10x` para gerar uma ISO UEFI com `Qwen4-35B-A3B` e testá-la em QEMU/OVMF com GPU passthrough, segundo os parâmetros de RAM de convidado documentados no README (ex.: 31.100 MiB testados para o shard PLE em 9 partes).
- Usar os comandos de barra dentro do sistema operacional (`/effort`, `/reset`, `/clear`, `/tools`, `/apps`, `/hud`) e as ferramentas do agente embutido (`inspect_os()`, `set_theme()`, `app_write()`/`app_run()`) para o modelo escrever e recarregar ao vivo um app C ou web no RAM-FS.

## Quando usar (e quando não usar)

- **Use quando:** tiver interesse em pesquisa de sistemas de baixíssimo nível — bootloaders UEFI, programação direta de GPU sem driver, SASS escrito à mão, hypervisors Ring `-1`, eBPF — aplicados a inferência de LLM, e quiser estudar ou portar esse trabalho (o próprio README lista guias de port para GPU e exemplos de ports de terceiros).
- **Evite quando:** precisar de um motor de inferência de produção com garantias de suporte, compatibilidade ampla de hardware ou processo de verificação independente — o projeto é de um único mantenedor, extremamente jovem (criado em 2026-11-25) e os números de desempenho citados (ex.: 150 tok/s para um MoE de 35B bare-metal em uma única RTX 3090, auditoria de "0 violações" em 26.641 instruções SASS) não foram reproduzidos nesta ingestão nem têm fonte externa de verificação — **a verificar**.

## Limitações e cuidados

- Todos os números de desempenho, de VRAM e de "0 violações de escalonador" vêm exclusivamente do próprio README do projeto; nenhuma fonte independente foi consultada nesta ingestão para confirmá-los. Tratar como alegação do autor, não como fato estabelecido.
- Hardware e SO suportados são estreitos por natureza do projeto: GPUs Ampere (RTX 30xx) e, em parte, Ada (SM89) e AMD RDNA 4 (gfx1201) via portas específicas; NICs limitadas a alguns chips Intel e Realtek citados.
- O módulo `04-ring1-kernel-surgeon` usa um LLM para corrigir faults do kernel Linux em tempo real (SVM da AMD, Ring `-1`); o README cita "97,54% pass@1, 0% perigoso" como número próprio, sem detalhar a metodologia de avaliação no texto lido.
- Repositório muito recente (criado em 2026-11-25, 33 dias antes desta ingestão) com atividade intensa (8.852 estrelas, 1.328 forks, push horas antes da consulta); somente o README raiz foi lido — o código em `00-engine/`, os demais módulos e os scripts de benchmark não foram verificados.
- Já existem pelo menos cinco ports/forks de terceiros listados pelo próprio README (Rust/Limine, AArch64, macOS, RISC-V, UEFI estendido), não ingeridos nesta wiki.

## Estado e adoção

- Releases citadas no README: nenhuma versão ou tag de release é mencionada; o projeto é apresentado como ativo e em expansão contínua ("Star History" ao final do README).
- Atividade e popularidade observadas em 2026-12-17: 8.852 estrelas, 1.328 forks, 53 issues abertas, criado em 2026-11-25, último push em 2026-12-17 (API do GitHub) — crescimento muito rápido para a idade do repositório.
- Licença: MIT (README e API do GitHub concordam).

## Relações

- Mantido por: [alesha-pro](../../../entities/alesha-pro.md) (Alexey Fateev).
- Conceitos: [Agent harness](../../../concepts/agent-harness.md) (ferramentas do agente embutido que leem/escrevem o SO ao vivo). Não é um caso de [streaming de experts em MoE](../../../concepts/streaming-de-experts-em-moe.md): segundo o README, o GGUF inteiro e o shard PLE são copiados do disco de boot para a RAM do sistema antes de a GPU ser iniciada e permanecem lá — não há leitura de experts sob demanda durante a geração de tokens.
- Alternativas (mesma categoria temática na wiki): [JustVugg/colibri](../justvugg/colibri.md), [Edge0-AI/Edge0](../edge0-ai/edge0.md), [FareedKhan-dev/kimi-k3-in-c](../fareedkhan-dev/kimi-k3-in-c.md), [Drumih/turbo-fieldfare](../drumih/turbo-fieldfare.md) — todos motores de inferência local de baixo nível que trocam memória/dependências por desempenho; `llm.asm` é o único que remove inteiramente o sistema operacional e o driver de GPU.
- Repositório irmão citado pelo README: [alesha-pro/weird-silicon](https://github.com/alesha-pro/weird-silicon) (não ingerido).

## Perguntas abertas

- Os benchmarks de desempenho (tok/s, uso de VRAM, "0 violações de escalonador") foram reproduzidos por alguém fora do autor?
- Como a auditoria `sass-toolchain` verifica as 26.641 instruções SASS, e esse processo é auditável por terceiros?
- Qual é a cobertura real de testes dos seis módulos auxiliares (01 a 06), além dos números isolados citados na tabela do README?

## Fontes

- README: https://raw.githubusercontent.com/alesha-pro/llm.asm/3aa1d9f97824f953baee71ab0382a45f6e2260a0/README.md (commit `3aa1d9f97824f953baee71ab0382a45f6e2260a0`, consultado em 2026-12-17). Somente o README foi lido; os demais arquivos do repositório não foram consultados.
- Metadados: https://api.github.com/repos/alesha-pro/llm.asm e https://api.github.com/users/alesha-pro (consultados em 2026-12-17).
