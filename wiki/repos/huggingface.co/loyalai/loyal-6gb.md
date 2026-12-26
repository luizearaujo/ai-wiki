---
type: repo
url: https://huggingface.co/LoyalAI/loyal-6gb
host: huggingface.co
owner: LoyalAI
repo: loyal-6gb
commit: 5a1e0aadca6e25468146e0ef18e1f191102de693
license: Apache-2.0
language: desconhecida
status: active
created: 2026-12-26
ingested: 2026-12-26
updated: 2026-12-26
tags: [modelos, llms-compactos-on-device, quantizacao, ternario, gguf, llama.cpp, tool-use, raciocinio]
---

# LoyalAI/loyal-6gb

> Checkpoint de 27B parâmetros comprimido para pesos ternários em um único arquivo GGUF de 6,16 GB, feito para rodar como assistente pessoal local.

## O que é

Loyal 6GB é descrito pela Loyal AI como um modelo de 27B parâmetros (base Qwen3.8-27B) com quase todo peso armazenado em ternário (−1, 0, +1), resultando em um único GGUF de 6,16 GB — 8,7× menor que o mesmo modelo em 16 bits (53,8 GB). O alvo declarado é um assistente pessoal que roda inteiramente na máquina do usuário, mantendo os 262K tokens de contexto, modo de raciocínio ("thinking") e chamada de ferramentas no mesmo formato usado pelo produto hospedado da empresa (Loyal). O README marca explicitamente este lançamento como "o primeiro checkpoint" e diz que o modelo "ainda está sendo treinado".

Não há repositório de código-fonte: a página do Hugging Face funciona como repositório completo (pesos, model card, licença e um script de patch do runtime), equivalente a um README de projeto para efeitos deste schema.

## Como funciona

O arquivo guarda os pesos ternários em uma base rotacionada, o que exige uma transformação correspondente no carregamento — por isso o README pede um build específico do llama.cpp, não o upstream genérico:

- checkout do commit listado em `runtime/llama-cpp-base-commit.txt`;
- aplicação do patch `runtime/llama-cpp-explicit-post.patch`;
- build com `cmake` (`-DGGML_CUDA=ON` para GPU, omitido para CPU).

Composição de quantização por componente, segundo a página: pesos do decoder em ternário TQ1_0 (5,13 GB), cabeça de saída em Q3_K (0,55 GB) e embeddings de token em Q2_K (0,42 GB), totalizando os 6,16 GB do arquivo único. Arquitetura Qwen3.8-27B híbrida (atenção linear e completa), contexto de 262.144 tokens. O "thinking" vem ligado por padrão e pode ser desativado por requisição (`chat_template_kwargs.enable_thinking: false`).

## Instalação e uso rápido

```bash
hf download LoyalAI/loyal-6gb --local-dir loyal-6gb
```

```bash
git clone https://github.com/ggml-org/llama.cpp && cd llama.cpp
git checkout $(cat ../loyal-6gb/runtime/llama-cpp-base-commit.txt)
git apply ../loyal-6gb/runtime/llama-cpp-explicit-post.patch
cmake -B build -DGGML_CUDA=ON && cmake --build build -j --target llama-server
```

```bash
./build/bin/llama-server \
  --model ../loyal-6gb/loyal-6gb.gguf \
  --ctx-size 262144 --gpu-layers 99 --flash-attn on --jinja \
  --reasoning-format deepseek \
  --temp 1.0 --top-p 0.95 --top-k 20 --min-p 0 --presence-penalty 1.5 \
  --host 127.0.0.1 --port 8080
```

A página recomenda penalidade de presença de 1,5 em conversas com chamadas de ferramenta (reduzida em direção a 0 se o modelo começar a alterar nomes, IDs ou código que precisa repetir literalmente), temperatura 1,0, top-p 0,95, top-k 20, min-p 0. O servidor expõe uma API compatível com OpenAI em `/v1`.

## Exemplos de uso

Exemplo derivado da página, chamada de ferramenta via API OpenAI-compatível:

```bash
curl http://127.0.0.1:8080/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{
    "model": "loyal",
    "presence_penalty": 1.5,
    "messages": [{"role": "user", "content": "What is the weather in Lisbon right now?"}],
    "tools": [{"type": "function", "function": {"name": "get_weather", "description": "Current temperature in a city", "parameters": {"type": "object", "properties": {"city": {"type": "string"}}, "required": ["city"]}}}]
  }'
```

## Quando usar (e quando não usar)

- **Use quando:** quiser um assistente de 27B inteiramente local, com tool calling e contexto longo, em hardware sem GPU dedicada de grande porte.
- **Use quando:** o caso exige download pequeno (6,16 GB) em vez de um checkpoint de 16 bits de ~54 GB.
- **Evite quando:** precisar de compatibilidade ampla de runtime — os pesos ternários exigem o build específico do llama.cpp indicado em `runtime/`, não o upstream genérico.
- **Evite quando:** a estabilidade do checkpoint importa mais que o tamanho: a própria página chama este lançamento de "primeiro checkpoint" de um modelo "ainda em treinamento".

## Limitações e cuidados

- **Somente a página do Hugging Face (model card) foi lida.** Os pesos, o script de patch do llama.cpp e `SHA256SUMS` não foram inspecionados.
- **Benchmarks são do próprio projeto.** A tabela comparativa com Qwen 3.8 27B e Bonsai 2.5 27B (IFEval, IFBench, τ²-bench, BFCL v3/v4, τ³-bench) vem da página da LoyalAI, sem auditoria independente lida nesta ingestão — mesmo padrão já observado em [PrismML-Eng/Bonsai-demo](../../github.com/prismml-eng/bonsai-demo.md).
- **Checkpoint inicial e em treinamento.** A própria página descreve este lançamento como preliminar; comportamento e benchmarks podem mudar em checkpoints futuros.
- **Runtime não upstream.** Os pesos em formato rotacionado exigem um commit específico de um fork/patch do llama.cpp; não há garantia declarada de quando ou se isso chega ao upstream oficial, risco similar ao relatado para os formatos `PQ2_0`/`PTQ1_0` do Bonsai.
- **A verificar:** licença e proveniência exatas do script de patch do llama.cpp (`runtime/llama-cpp-explicit-post.patch`) e se ele é mantido pela LoyalAI ou por terceiros.

## Estado e adoção

- Observado em 2026-12-26 via API do Hugging Face: 1.031 likes, 467.677 downloads; criado em 2026-12-16, última modificação em 2026-12-18.
- Licença: Apache-2.0 (model card e API concordam), herdada do modelo-base Qwen3.8-27B, também Apache-2.0.
- Tamanho do arquivo único: 6.163.839.520 bytes (`loyal-6gb.gguf`); hash SHA-256 publicado em `SHA256SUMS`.

## Relações

- **Mantido por:** LoyalAI (Loyal AI), empresa por trás do assistente hospedado [loyal.ai](https://loyal.ai/); sem entidade de organização em plataformas de código documentadas nesta ingestão (ver página [LoyalAI](../../../entities/loyalai.md)).
- **Conceitos:** [LLMs compactos on-device](../../../concepts/llms-compactos-on-device.md) — quantização ternária como ponto extremo da escala de compressão para rodar localmente.
- **Comparável a:** [PrismML-Eng/Bonsai-demo](../../github.com/prismml-eng/bonsai-demo.md) — mesma base (Qwen3.8-27B), mesma estratégia de pesos ternários (~1,75 bit/peso) e mesma dependência de fork/patch do llama.cpp; o README do Loyal 6GB usa a "Bonsai 2.5 27B" do PrismML como baseline direto de benchmark.
- **Depende de:** [ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp) (runtime, em commit e patch específicos), Qwen3.8-27B (modelo-base, Apache-2.0).

## Perguntas abertas

- O patch do llama.cpp necessário para os pesos rotacionados chega ao upstream oficial, ou fica permanentemente em fork?
- Que diferença de qualidade existe entre este "primeiro checkpoint" e futuras versões do Loyal 6GB?
- Os benchmarks da tabela comparativa (Qwen 3.8 27B, Bonsai 2.5 27B, Loyal 6GB) foram medidos nas mesmas condições por partes independentes, ou cada projeto roda seu próprio baseline?
- Qual é a relação entre a Loyal AI e o ecossistema de modelos ternários/Bonsai — reuso de técnica, parceria, ou desenvolvimento paralelo?

## Fontes

- Model card (README): https://huggingface.co/LoyalAI/loyal-6gb/raw/5a1e0aadca6e25468146e0ef18e1f191102de693/README.md (commit `5a1e0aadca6e25468146e0ef18e1f191102de693`, consultado em 2026-12-26). Somente a model card foi lida; pesos, patch do llama.cpp e `SHA256SUMS` não foram consultados.
- Metadados da API do Hugging Face (`api/models/LoyalAI/loyal-6gb`), consultados em 2026-12-26.
