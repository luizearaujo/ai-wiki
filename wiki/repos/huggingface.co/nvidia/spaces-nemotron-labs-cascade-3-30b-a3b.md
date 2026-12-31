---
type: repo
url: https://huggingface.co/spaces/nvidia/Nemotron-Labs-Cascade-3-30B-A3B
host: huggingface.co
owner: nvidia
repo: Nemotron-Labs-Cascade-3-30B-A3B
commit: 0a242d3a03f38f97249d9acadd142768261d0f4a
license: OpenMDW-1.1 (do modelo subjacente, citado no README do Space; o código do próprio Space não declara licença separada)
language: Python
status: active
created: 2026-12-31
ingested: 2026-12-31
updated: 2026-12-31
tags: [modelos, demos, gradio, zerogpu, moe, mamba, hibrido-mamba-attention, nemotron, huggingface-spaces, agentic-coding, raciocinio]
---

# nvidia/Nemotron-Labs-Cascade-3-30B-A3B (Hugging Face Space)

> "NVIDIA Nemotron · Cascade-3 Studio" — chat studio e workflow canvas em Gradio para o modelo aberto `nvidia/Nemotron-Labs-Cascade-3-30B-A3B`, um MoE híbrido Mamba-Attention de 30B parâmetros (3B ativados).

## O que é

Este é um **Hugging Face Space** (app hospedado, não um repositório de modelo): demo interativa e workflow canvas construídos sobre o modelo `nvidia/Nemotron-Labs-Cascade-3-30B-A3B`. O README do Space descreve o modelo subjacente como um MoE aberto de 30B parâmetros com 3B ativados por token — 52 camadas (23 Mamba-2, 23 MoE, 6 de atenção), 128 experts roteados com 6 ativos por token, contexto de até 1M de tokens, pesos BF16 em ~63 GB distribuídos em 13 shards — pós-treinado com "Cascade RL" e destilação on-policy multi-domínio voltada para codificação agêntica, uso de terminal e raciocínio.

A página de modelo propriamente dita (`huggingface.co/nvidia/Nemotron-Labs-Cascade-3-30B-A3B`, sem o prefixo `spaces/`) é um recurso distinto do Hugging Face e **não foi ingerida nesta wiki** — só o README deste Space foi lido, por isso os detalhes de arquitetura acima vêm da descrição que o próprio Space publica sobre o modelo, não do model card.

## Como funciona

- **Hardware:** ZeroGPU `xlarge` (RTX Pro 6000 Blackwell completa, 96 GB) solicitada por chamada via `@spaces.GPU(size="xlarge")` — a Space em si roda num tier base menor (`zero-a10g`, conforme a API), e cada inferência pede a GPU maior sob demanda, padrão típico de Spaces ZeroGPU.
- **Código do modelo:** `NemotronHForCausalLM` nativo do transformers v5, sem `trust_remote_code`.
- **Kernels Mamba-2:** na inicialização tenta usar wheels pré-compiladas do PyPI para `causal-conv1d` e `mamba-ssm` (nunca builda do source); se nenhuma wheel for compatível, cai para as operações Mamba em PyTorch puro do transformers — sem compilação `nvcc` no startup, então um restart é só o download/carga dos 63 GB (~5 min).
- **Layout do app** (`app.py`, servindo tudo por um único `gr.Server` + `gr.Workflow`): `/` redireciona para `/studio`; `/studio` é a página de chat (landing estilo NVIDIA-Nemotron que vira thread de chat em streaming), com seletor **Instruct/Thinking** (mapeado para a flag `enable_thinking` do chat template) e respostas de código com abas **Preview/Code**; `/workflow` é um canvas `gr.Workflow` (`workflow.json`) ligando Prompt/Temperature/Max new tokens/Thinking a um nó **Cascade-3 Chat**, também exposto como endpoint `/chat_reply`; `@server.api(name="chat")` e `@server.api(name="chat_stream")` expõem a mesma geração como API single-shot ou SSE; `/status`, `/examples.json` e `/docs` completam o app.
- `hf_oauth: true` está ativado para que as execuções do workflow canvas consumam a cota ZeroGPU do próprio visitante (e o dono do Space possa editar o grafo).
- **Sampling** (conforme o model card, segundo o README do Space): `temperature=1.0`, `top_p=0.95`, `top_k` desabilitado; modo Instruct é o padrão; histórico multi-turn descarta raciocínio anterior; entrada truncada em 12.288 tokens antes da geração; máximo de tokens novos padrão 4096 (seletor 1024/2048/4096/8192, cap de API 8192), contando raciocínio + resposta.
- **Proveniência do app:** o README traz o selo "Built with ML Intern" e as tags `ml-intern`/`zerogpu`, e declara seguir o layout de dois outros Spaces (`facebook/grog3d` e `akhaliq/NemoChonk-95B-Chat`, nenhum documentado nesta wiki) — indício de que o código do app (`app.py`, `studio.html`, `workflow.json`) foi gerado por um agente de IA (o "ML Intern" do Hugging Face) a partir desses exemplos, não escrito à mão do zero.

## Instalação e uso rápido

Não há instalação local publicada: o Space roda hospedado em `https://nvidia-nemotron-labs-cascade-3-30b-a3b.hf.space`, acessível pela própria página do Hugging Face. Requer hardware ZeroGPU atribuído (Settings → Hardware); em CPU, o app sobe mas reporta "No GPU attached" em vez de carregar o modelo. Uso típico: abrir a Space, usar `/studio` para chat (ou `/workflow` para o canvas de workflow), ou chamar os endpoints Gradio/FastAPI documentados em `/docs` e `/gradio_api/info`.

## Exemplos de uso

- Testar o modelo Cascade-3 em modo Instruct (resposta direta) ou Thinking (bloco de raciocínio visível e recolhível) sem instalar nada localmente.
- Usar o canvas `/workflow` para compor um pipeline simples de prompt → chat → resposta, editável via OAuth pelo dono do Space.
- Chamar `/chat_stream` programaticamente via `@gradio/client` para integrar a geração em streaming de outra aplicação.

## Quando usar (e quando não usar)

- **Use quando:** quiser avaliar rapidamente as capacidades do Cascade-3 (modo Thinking, código, contexto longo) sem baixar os ~63 GB de pesos ou provisionar hardware próprio.
- **Evite quando:** precisar de inferência local ou offline — este Space não roda localmente; para isso seria necessário baixar o modelo subjacente diretamente do seu repositório no Hugging Face (não ingerido aqui) e usar um runtime compatível com `transformers` v5.

## Limitações e cuidados

- Somente o README deste Space foi lido. O model card do modelo subjacente (`nvidia/Nemotron-Labs-Cascade-3-30B-A3B`, sem `spaces/`) não foi consultado — arquitetura, benchmarks e licença detalhados aqui vêm da descrição que o README do Space faz do modelo, não da fonte primária.
- Chamadas anônimas à API do Space esbarram no limite de execuções do ZeroGPU (confirmado por uma tentativa de leitura automatizada nesta ingestão, que recebeu a mensagem de limite ao chamar a página sem token); uso sustentado exige login/token do Hugging Face.
- O app parece gerado por um agente ("ML Intern"), a partir do layout de outros dois Spaces — não há indicação de quanto do código foi revisado manualmente além do que o README descreve.
- Benchmarks e detalhes de treinamento ("Cascade RL", destilação on-policy multi-domínio) são afirmações do próprio fornecedor (NVIDIA), repetidas pelo README do Space, e não foram verificados de forma independente nesta ingestão.
- Licença: o README aponta OpenMDW-1.1 para o modelo; não verificado se essa licença também cobre o código do próprio Space (`app.py`, `studio.html`, `workflow.json`).

## Estado e adoção

- 61 likes, criado em 2026-12-19, última modificação em 2026-12-20 (observado em 2026-12-31) — Space criado dias antes desta ingestão.
- SDK: Gradio 6.34.0; hardware ZeroGPU (`zero-a10g` como tier base, `xlarge` sob demanda); estado do runtime `RUNNING` no momento da consulta.
- Uso de disco: ~126 GB dos 150 GB disponíveis no ZeroGPU (63 GB de download + 63 GB de cópia empacotada), segundo o próprio README.

## Relações

- Mantido por: [NVIDIA](../../../entities/nvidia.md) (organização `nvidia` no Hugging Face — presença distinta da organização GitHub `NVIDIA-NeMo`, já documentada nesta wiki).
- Documenta o uso de: `nvidia/Nemotron-Labs-Cascade-3-30B-A3B` (model card não ingerido nesta wiki; ver Limitações).
- Possível parente na família Nemotron: [NVIDIA-NeMo/Nemotron](../../github.com/nvidia-nemo/nemotron.md) cita o "Nemotron 3.5 Lightning" com a mesma escala (30B/3B) e a mesma licença (OpenMDW-1.1) do Cascade-3 — **A verificar**: não está confirmado se são o mesmo modelo ou modelos distintos da mesma geração.
- Segue o layout de (citados no README, não documentados nesta wiki): `facebook/grog3d` e `akhaliq/NemoChonk-95B-Chat`, ambos Spaces do Hugging Face.
- Fonte complementar citada no README, não ingerida: blog [research.nvidia.com/labs/nemotron/nemotron-cascade-3](https://research.nvidia.com/labs/nemotron/nemotron-cascade-3/).

## Perguntas abertas

- O Cascade-3 (30B-A3B) é o mesmo modelo citado como "Nemotron 3.5 Lightning" em `NVIDIA-NeMo/Nemotron`, um rebranding, ou uma geração distinta?
- O que o model card do modelo subjacente documenta sobre benchmarks e metodologia de "Cascade RL" além do que o README do Space resume?
- Quanto do código do app (`app.py`, `studio.html`, `workflow.json`) foi gerado pelo agente "ML Intern" vs. editado manualmente pela equipe NVIDIA?

## Fontes

- README do Space: `https://huggingface.co/spaces/nvidia/Nemotron-Labs-Cascade-3-30B-A3B/raw/0a242d3a03f38f97249d9acadd142768261d0f4a/README.md` (commit `0a242d3a03f38f97249d9acadd142768261d0f4a`, consultado em 2026-12-31). Somente este README foi lido; `app.py`, `studio.html`, `workflow.json` e `requirements.txt` não foram consultados.
- Metadados da API do Hugging Face: `https://huggingface.co/api/spaces/nvidia/Nemotron-Labs-Cascade-3-30B-A3B`, consultados em 2026-12-31.
