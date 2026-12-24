---
type: repo
url: https://github.com/petergyang/video-explainer
host: github.com
owner: petergyang
repo: video-explainer
commit: be2f729161585be2482f6a5699e8cfb47da3daeb
license: MIT (fonte Inter embutida sob SIL Open Font License)
language: Python
status: active
created: 2026-12-24
ingested: 2026-12-24
updated: 2026-12-24
tags: [agent-skills, producao-de-video-agentica, geracao-de-midia, voz]
---

# petergyang/video-explainer

> Skill de agente (`/video-explainer`) que transforma qualquer tópico, documento, codebase ou URL em um vídeo explicativo curto, com roteiro, visuais, voiceover, legendas e uma página de revisão — em vez dos slides estáticos que modelos de IA geram por padrão.

## O que é

video-explainer é distribuído como uma **skill** instalável em Claude Code, no app desktop do ChatGPT ou em outro agente (não como aplicação própria): o repositório contém o `SKILL.md`, scripts e assets que o agente executa. O README parte da observação de que, hoje, pedir a um modelo um "vídeo explicativo" sem skill tende a produzir slides estáticos; a skill resolve isso definindo um pipeline completo de produção.

## Como funciona

A skill oferece três estilos visuais — **Motion** (padrão, kinetic graphics 2D de alta energia), **Illustrated** (ilustrações desenhadas à mão) e **3D** (fly-through de câmera em Three.js em um único take, com iluminação de estúdio, reflexos, bloom e meshes opcionais do Blender) — e pode adicionar automaticamente legendas sincronizadas palavra a palavra, mídia/capturas/citações da web com atribuição de fonte, voiceover (local e gratuito, via Gemini TTS na nuvem, ou nenhum para vídeos só com música) e música/efeitos sonoros sintetizados localmente ou via Gemini Lyria. O agente verifica os fatos, escreve o roteiro, gera voiceover e visuais, e roda 10 checagens de QA automatizadas; antes de mostrar um rascunho, um segundo agente revisa os frames e devolve qualquer coisa que pareça slide ou clip art. O usuário então abre uma página de revisão no navegador, reproduz o vídeo, pausa em qualquer frame e deixa comentários ancorados; cada rascunho mantém só a versão anterior para comparação, e o render final substitui todos os rascunhos.

A renderização usa [HyperFrames](../heygen-com/hyperframes.md) (HTML/Canvas/WebGL para vídeo 1080p) e o modelo [Parakeet](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3) da NVIDIA para alinhar a fala localmente. Estilo (fontes, cores, temas `default`/`paper`/`blueprint`, legendas) é configurável globalmente em `~/.config/video-explainer/style.json`.

## Instalação

```text
Install the /video-explainer skill globally from https://github.com/petergyang/video-explainer
```

ou

```bash
npx skills add petergyang/video-explainer --skill video-explainer --global --yes
```

Dependências verificadas e instaladas (com permissão) na primeira execução: ffmpeg, Python 3.10+, Node.js 22+ (para HyperFrames e Parakeet), opcionalmente yt-dlp (clipes de vídeo da web) e Blender (meshes 3D customizados); opcionalmente uma chave de API Gemini (com billing) para TTS expressivo e música Lyria. O README estima ~400 MB de disco (~1,4 GB com voiceover local habilitado).

## Exemplos de uso

- `/video-explainer explain how black holes form` gera um vídeo nos três estilos possíveis, com ou sem legendas; o usuário pode pedir ELI5, maior profundidade técnica, duração diferente, modo silencioso ou proporção vertical `9:16`.
- Depois do rascunho, o usuário abre a página de revisão, assiste, pausa em um frame específico e comenta — o agente itera a partir desse feedback.

## Quando usar (e quando não usar)

- **Use quando:** quiser produzir vídeos explicativos curtos e recorrentes (tutoriais, explicações técnicas, conteúdo educacional) sem operar manualmente uma timeline de edição, e aceitar um ciclo agente → rascunho → revisão → ajuste.
- **Evite quando:** precisar de controle fino de edição tradicional (timeline, corte manual) — a skill decide a composição; ou quando o orçamento de tokens/chamadas de API para verificação de fatos, QA automatizado e revisão por um segundo agente for uma restrição, já que o pipeline roda várias passagens antes de entregar um rascunho.

## Limitações e cuidados

- É uma skill, não um serviço: a qualidade e o custo dependem do agente/modelo que a executa (Claude, ChatGPT, Gemini ou outro), não de uma API fixa do próprio projeto.
- Checagem de fatos e QA são feitas pelo próprio agente/skill, sem validação externa independente nesta ingestão.
- Custo variável: voiceover e música na nuvem (Gemini TTS/Lyria) exigem chave de API paga; a rota 100% local evita isso mas usa mais disco (~1,4 GB) e depende de modelos rodando na máquina do usuário.
- Repositório recente (criado em 2026-11-15, pouco mais de um mês antes desta ingestão).
- Não lidos nesta ingestão: `SKILL.md`, `reference.md`, `eval.md` e os scripts em `skills/video-explainer/`; o fluxo descrito acima vem do que o README resume sobre eles, não de leitura direta.

## Estado e adoção

- Observado em 2026-12-24 (API do GitHub): ~955 estrelas, 117 forks, 1 issue aberta; criado em 2026-11-15, último push em 2026-11-25.
- Licença: MIT para a skill; a fonte Inter embutida usa a SIL Open Font License, licença separada e compatível, conforme o README.

## Relações

- Mantido por: [Peter Yang (petergyang)](../../../entities/petergyang.md), que já mantém [no-ai-slop](../petergyang/no-ai-slop.md) na wiki.
- Conceitos: [Produção de vídeo agêntica](../../../concepts/producao-de-video-agentica.md) — roteiro, visuais, voiceover, legendas e gate de qualidade por um segundo agente, análogo ao padrão de [calesthio/OpenMontage](../calesthio/openmontage.md) e [heygen-com/hyperframes](../heygen-com/hyperframes.md).
- Depende de: [heygen-com/hyperframes](../heygen-com/hyperframes.md) para renderização HTML/Canvas/WebGL, e do modelo Parakeet da NVIDIA para alinhamento de fala.

## Perguntas abertas

- Qual é o custo real (tokens, tempo, chamadas de API) de um vídeo completo em cada estilo, comparado a uma produção manual curta?
- Como as 10 checagens de QA automatizadas e a revisão por um segundo agente são implementadas — critérios determinísticos, outro LLM como juiz, ou ambos?
- Qual a qualidade real dos três estilos visuais (Motion, Illustrated, 3D) fora dos exemplos do próprio README?

## Fontes

- README: https://raw.githubusercontent.com/petergyang/video-explainer/be2f729161585be2482f6a5699e8cfb47da3daeb/README.md (commit `be2f729161585be2482f6a5699e8cfb47da3daeb`, consultado em 2026-12-24). Somente o README foi lido.
- Metadados: https://api.github.com/repos/petergyang/video-explainer (consultado em 2026-12-24).
