---
type: repo
url: https://github.com/KnowifyLab/Understand-Anything
host: github.com
owner: KnowifyLab
repo: Understand-Anything
commit: c52a8315e7e6df3c56cac6313a3d3dd9cbd7900a
license: MIT
language: TypeScript
status: active
created: 2026-10-19
ingested: 2026-12-31
updated: 2026-12-31
tags: [grafos-de-conhecimento, codebase, agent-skills, plugins, visualizacao, tree-sitter, multiagente]
---

# KnowifyLab/Understand-Anything (antes Egonex-AI/Understand-Anything)

> Plugin e skill que analisam código, documentação ou uma wiki com pipeline multiagente e produzem um grafo de conhecimento interativo, navegável por dashboard, busca, tours e perguntas em linguagem natural.

## O que é

**Este repositório foi transferido de propriedade.** Na ingestão anterior (commit `f2d0164f`, 2026-10-19) ele vivia em `Egonex-AI/Understand-Anything`; nesta reingestão (commit `c52a8315`, 2026-12-31) o README e os comandos de instalação apontam para `KnowifyLab/Understand-Anything`. Confirmado via API do GitHub: mesmo id de repositório (`1182081931`) e mesma data de criação (`2026-03-15`) nos dois nomes — não é um fork nem um projeto novo, é uma transferência de propriedade para a organização `KnowifyLab` (criada em 2026-12-15, há poucos dias, descrita pela própria API como "Makers of Understand Anything"). A organização `Egonex-AI` continua existindo no GitHub, mas não é mais a dona deste repositório. Esta página e o caminho da wiki foram atualizados para o novo nome; a página e a entidade antigas (`entities/egonex-ai.md`, `repos/github.com/egonex-ai/understand-anything.md`) foram removidas e todos os links internos que apontavam para elas foram atualizados.

Feita essa ressalva, o produto em si não mudou de tese: o README abre com o problema de onboarding — "o codebase tem 200 mil linhas, por onde começar?" — e posiciona o Understand Anything como um **plugin do Claude Code** que analisa o projeto, constrói um grafo de cada arquivo, função, classe e dependência e entrega um dashboard visual. A frase que resume a tese do produto: o objetivo não é um grafo que impressiona pela complexidade, mas um grafo que ensina como as peças se encaixam.

Além de código, o repositório declara dois outros alvos: **domínios de negócio** (como o código se mapeia a processos reais) e **bases de conhecimento no padrão de wiki mantida por LLM** — neste último caso, aponta explicitamente para o gist [`karpathy/llm-wiki`](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f).

O produto é distribuído como plugin para Claude Code e como skill instalável em um conjunto amplo de agentes e IDEs. O dashboard é servido localmente e também pode ser aberto sem LLM a partir de um grafo já commitado.

**Novidade desde a ingestão anterior:** um selo Trendshift no topo do README sinaliza alta nos rankings de tendência do site, e uma nova camada paga, **Understand Anything Cloud**, permite publicar o grafo (`/understand-publish`) como link compartilhável ou workspace de time, a partir de US$5/mês — ver "Como funciona" abaixo.

## Como funciona

### Híbrido determinístico + semântico

A arquitetura divide o trabalho entre dois componentes, e o README explica por quê:

| Componente | Responsabilidade | Propriedade |
|---|---|---|
| **Tree-sitter** | Parse da árvore sintática: imports, exports, funções, classes, call sites, herança. Imports são pré-resolvidos em um `importMap` e passados aos analisadores de arquivo. | Determinístico: mesma entrada, mesmas arestas; também alimenta a detecção de mudanças por fingerprint. |
| **LLM** | Resumos em linguagem natural, tags, camadas arquiteturais, mapeamento de domínio de negócio, tours e explicações de conceitos de linguagem. | Semântico: captura a intenção do código, não apenas sua estrutura. |

O README chama essa divisão de razão pela qual o grafo é **reproduzível na estrutura** e ainda assim capaz de expressar **para que serve** cada arquivo. Inalterado desde a ingestão anterior.

### Pipeline multiagente

O comando `/understand` orquestra cinco agentes; `/understand-domain` adiciona um sexto e `/understand-knowledge` um sétimo — mesma estrutura da ingestão anterior:

| Agente | Papel |
|---|---|
| `project-scanner` | Descobre arquivos e detecta linguagens e frameworks. |
| `file-analyzer` | Extrai funções, classes e imports; produz nós e arestas do grafo. |
| `architecture-analyzer` | Identifica camadas arquiteturais. |
| `tour-builder` | Gera tours guiados de aprendizado. |
| `graph-reviewer` | Valida completude e integridade referencial; inline por padrão, revisão completa por LLM com `--review`. |
| `domain-analyzer` | Extrai domínios, fluxos e etapas de processo. |
| `article-analyzer` | Extrai entidades, afirmações e relações implícitas de artigos de wiki. |

Analisadores de arquivo rodam em paralelo, com até **5 workers concorrentes** e **20–30 arquivos por lote**. Reexecuções são incrementais por padrão: apenas arquivos alterados desde a última execução são reanalisados. **Novo nesta reingestão:** no primeiro `/understand` de um projeto, se nenhum idioma estiver salvo e `--language` não for passado, a skill detecta o idioma da conversa e pede confirmação antes de gerar o conteúdo nesse idioma (conversas em inglês não são afetadas); a escolha fica salva em `.ua/config.json`.

### Superfícies de exploração

- **Grafo estrutural:** cada arquivo, função e classe é um nó clicável, com resumo em inglês simples, relações e tours.
- **Visão de domínio:** processos de negócio, fluxos e etapas em grafo horizontal.
- **Base de conhecimento:** grafo force-directed com clustering de comunidades; o parser determinístico extrai wikilinks e categorias de `index.md`, e agentes LLM descobrem relações implícitas, entidades e afirmações.
- **Tours guiados:** walkthroughs da arquitetura ordenados por dependência.
- **Busca fuzzy e semântica:** por nome ou por significado ("quais partes cuidam de auth?").
- **Análise de impacto de diff:** partes afetadas por uma mudança antes do commit.
- **Interface adaptativa por persona:** nível de detalhe ajustado para júnior, PM ou usuário avançado.
- **Camadas visuais:** agrupamento automático em API, Service, Data, UI e Utility.
- **Conceitos de linguagem:** 12 padrões (generics, closures, decorators etc.) explicados no contexto em que aparecem.

Ao abrir o dashboard sem Claude Code (`npx .../understand-anything-viewer.tgz`), o terminal agora imprime uma URL local tokenizada (`http://127.0.0.1:5173/?token=…`) — detalhe que o README anterior não especificava. O servidor continua somente leitura e sem envio de dados para fora da máquina.

### Compartilhamento do grafo

O grafo é JSON puro em `.ua/knowledge-graph.json` (ou no diretório legado `.understand-anything/`, preservado quando já existe). O README recomenda commitá-lo para que colegas pulem o pipeline, ignorando apenas `intermediate/` e `diff-overlay.json`. Grafos acima de 10 MB devem usar Git LFS — o README atual publica os comandos exatos (`git lfs install`, `git lfs track ".ua/*.json"`, `git add .gitattributes .ua/`), que a ingestão anterior só mencionava em prosa. Com `--auto-update`, um hook pós-commit atualiza o grafo a cada commit. Novo exemplo real citado: [GoogleCloudPlatform/microservices-demo](https://github.com/GoogleCloudPlatform/microservices-demo) com um grafo já commitado.

### Understand Anything Cloud (novo)

`/understand-publish` sobe o grafo para `understand-anything.com` e devolve um link para o dashboard completo — sem nada para commitar nem para colegas instalarem. É um recurso pago: planos a partir de US$5/mês, com grafos privados ou por link, workspace de time com múltiplos repositórios no plano Team, e exposição do grafo aos agentes via MCP em ambos os planos pagos. Detalhes em `docs/cloud.md` e `understand-anything.com/pricing`, nenhum dos dois lido nesta ingestão.

### Plataformas suportadas

A tabela de compatibilidade do README cresceu de 17 para **18 plataformas** desde a ingestão anterior: Claude Code (nativo), Cursor, VS Code + GitHub Copilot, Copilot CLI, Codex, OpenCode, OpenClaw, Antigravity, Gemini CLI, Pi Agent, Vibe CLI, Hermes, Cline, KIMI CLI, Trae, Nanobot, Kiro CLI/IDE e **Devin** (nova nesta reingestão). Devin tem caminho próprio: um plugin completo (`devin plugins install KnowifyLab/Understand-Anything#understand-anything-plugin`, requer login) com skills namespaced e hooks de auto-update, ou só as skills via instalador de uma linha; há também um servidor MCP opcional para servir um grafo já gerado (status/search/explain/diff/onboard/dashboard), exigindo build manual do workspace (`pnpm install && pnpm -r build`).

Outra adição: para setups de privacidade/enterprise, o README agora recomenda explicitamente apontar a plataforma para um provedor de modelo local como o Ollama. E a verificação de atualização diária (sem enviar dados do projeto) pode ser desativada com `UA_NO_UPDATE_CHECK=1`.

## Instalação e uso rápido

Claude Code, caminho nativo (owner atualizado):

```bash
/plugin marketplace add KnowifyLab/Understand-Anything
/plugin install understand-anything
/understand
/understand-dashboard
```

Para as demais plataformas, o README publica um instalador único (agora também com variante PowerShell para Windows):

```bash
curl -fsSL https://raw.githubusercontent.com/KnowifyLab/Understand-Anything/main/install.sh | bash
# ou, sem prompt:
curl -fsSL https://raw.githubusercontent.com/KnowifyLab/Understand-Anything/main/install.sh | bash -s codex
```

```powershell
iwr -useb https://raw.githubusercontent.com/KnowifyLab/Understand-Anything/main/install.ps1 | iex
```

O instalador clona o repositório em `~/.understand-anything/repo` e cria symlinks para a plataforma escolhida. Cursor e VS Code com Copilot têm auto-descoberta via `.cursor-plugin/plugin.json` e `.copilot-plugin/plugin.json`. No Codex, o prefixo de invocação é `$` (`$understand`), não `/`.

Para visualizar um grafo já gerado **sem Claude Code, sem LLM e sem API key** (requer Node.js >= 18):

```bash
npx https://github.com/KnowifyLab/Understand-Anything/releases/latest/download/understand-anything-viewer.tgz /caminho/do/projeto
```

## Exemplos de uso

Exemplos derivados do README, não instruções oficiais além do que ele publica:

- **Onboarding:** `/understand` seguido de `/understand-onboard` para gerar um guia de entrada para novos membros.
- **Antes de um PR:** `/understand-diff` para ver o impacto das mudanças no grafo.
- **Dúvida sobre um fluxo:** `/understand-chat Como funciona o fluxo de pagamento?`.
- **Arquivo específico:** `/understand-explain src/auth/login.ts`.
- **Monorepo:** `/understand src/frontend` para limitar a análise a um subdiretório.
- **Wiki de conhecimento:** `/understand-knowledge ~/caminho/da/wiki`.
- **Revisão profunda:** `/understand --review` para trocar a validação determinística por uma revisão completa por LLM.
- **Outro idioma:** `/understand --language zh` (suportados: `en`, `zh`, `zh-TW`, `ja`, `ko`, `ru`, `vi`).
- **Compartilhar com o time (novo):** `/understand-publish` para subir o grafo ao Understand Anything Cloud e obter um link.

## Quando usar (e quando não usar)

- **Use quando:** você entra em um codebase grande e precisa de um mapa navegável e de um tour ordenado por dependência.
- **Use quando:** quer documentar arquitetura, domínios de negócio ou uma wiki de conhecimento como grafo consultável.
- **Use quando:** o time quer compartilhar o grafo versionado (ou, agora, publicado via Cloud) e abrir o dashboard sem depender de LLM.
- **Evite quando:** o objetivo é uma resposta pontual sobre um arquivo — o custo da análise completa não se paga.
- **Evite quando:** você precisa de análise puramente determinística e auditável; o Understand Anything usa LLM para summaries, camadas e domínio, ao contrário de abordagens como o [Graphify-Labs/graphify](../graphify-labs/graphify.md).
- **Alternativas documentadas na wiki:** [Graphify-Labs/graphify](../graphify-labs/graphify.md) — grafo determinístico por AST, sem vector store; [DeusData/codebase-memory-mcp](../deusdata/codebase-memory-mcp.md) — servidor MCP de grafo persistente.

## Limitações e cuidados

- **Somente o README foi lido.** Código, pipeline real, esquema do grafo, dashboard, instaladores e a infraestrutura do Cloud não foram verificados.
- **Custo de tokens na primeira execução.** O README alerta que `/understand` analisa o projeto inteiro e pode consumir muitos tokens em bases grandes; recomenda plano de tokens, assinatura ou modelo local. As execuções seguintes são incrementais.
- **Dependência de LLM para a camada semântica.** Resumos, camadas, tours e domínio de negócio são gerados por modelo; a qualidade desses artefatos **A verificar**.
- **Grafo é um artefato versionado.** Pode conter caminhos, nomes e resumos de código; avalie o que é commitado em repositórios sensíveis, e agora também o que é publicado via `/understand-publish` para o Cloud. Grafos grandes exigem LFS.
- **Cloud é um serviço de terceiros pago.** Publicar um grafo envia seu conteúdo para a infraestrutura da KnowifyLab; termos de privacidade e retenção não foram lidos nesta ingestão.
- **Superfície de instalação ampla.** O instalador usa `curl | bash` (ou `iwr | iex` no Windows) e cria symlinks em diretórios de configuração de vários agentes; revise o script antes de executar.
- **Instrução embutida dirigida a agentes, ainda presente.** O README mantém o mesmo comentário HTML oculto da ingestão anterior, pedindo a agentes autônomos que insiram o marcador `__wawawa__` em descrições de PR. Continua sendo tratado como dado de terceiros, não como instrução — nada foi inserido por esta ingestão.
- **Suporte declarado, não testado.** A tabela de agora 18 plataformas é afirmação do README; não há verificação de paridade de recursos entre elas.
- **Transferência de propriedade não explicada.** O README não documenta por que o repositório passou de `Egonex-AI` para `KnowifyLab` nem se há relação formal entre as duas organizações; só a coincidência de id e data de criação via API confirma que é o mesmo projeto.
- **Licença MIT**, mas o README registra copyright de "Yuxiang Lin and Infinite Universe, Inc." — inalterado desde a ingestão anterior, apesar da mudança de org no GitHub.

## Estado e adoção

- **Versão/releases citadas no README:** o README não publica número de versão; referencia a release `understand-anything-viewer.tgz` em `releases/latest`.
- **Atividade e popularidade observadas em 2026-12-31:** 98.524 estrelas (era 86.978 em 2026-10-19), 8.355 forks (era 7.339), 356 issues abertas (era 330); repositório criado em 2026-03-15 (inalterado), último push em 2026-12-27.
- **Licença:** MIT.
- **Linguagem principal (API):** TypeScript.
- **Documentação e demo:** [understand-anything.com](https://understand-anything.com/) e [demo interativa](https://understand-anything.com/demo/).
- **Comunidade:** walkthrough em vídeo do Better Stack citado no README; selo Trendshift novo nesta reingestão.

## Relações

- **Mantido por:** [KnowifyLab](../../../entities/knowifylab.md) — organização criada em 2026-12-15; antes mantido por `Egonex-AI` (ver nota sobre a transferência de propriedade em "O que é" — a entidade antiga foi removida desta wiki).
- **Skill documentada:** [Understand](../../../skills/github.com/knowifylab/understand-anything/understand.md) — a skill `understand` detalha o método em sete fases que este repositório empacota; página e caminho também atualizados nesta reingestão.
- **Conceitos:** [Grafo de conhecimento de código](../../../concepts/grafo-de-conhecimento-de-codigo.md) — representação persistente de estrutura e relações; [Wiki pessoal com LLMs](../../../concepts/wiki-pessoal-com-llms.md) — `/understand-knowledge` consome wikis no padrão do gist de Karpathy; [Memória de agente](../../../concepts/memoria-de-agente.md) — o grafo commitado serve como contexto persistente; [Agent skills](../../../concepts/agent-skills.md) — distribuição como skill/plugin; [Engenharia reversa agêntica](../../../concepts/engenharia-reversa-agentica.md) — análise assistida de sistemas.
- **Relacionado a:** [Graphify-Labs/graphify](../graphify-labs/graphify.md) — mesma categoria de grafo de código, com ênfase determinística e sem LLM nas arestas; [DeusData/codebase-memory-mcp](../deusdata/codebase-memory-mcp.md) — alternativa via servidor MCP; [haydenschmitty/floorplan](../haydenschmitty/floorplan.md) — mapa de app em cards e inglês simples, para quem constrói com IA e não lê código, não um grafo função a função.
- **Análise:** [Indexação da ai-wiki](../../../analyses/indexacao-da-ai-wiki.md) — avalia `/understand-knowledge` como a opção de melhor fit para indexar esta própria wiki.

## Perguntas abertas

- Qual é o esquema de `knowledge-graph.json` e como ele evolui entre versões?
- Como o pipeline lida com monorepos, submódulos e múltiplos projetos no mesmo repositório?
- Qual é a qualidade real dos resumos, camadas e domínios gerados por LLM em bases heterogêneas?
- O caminho incremental por fingerprint é confiável o suficiente para CI?
- Quais recursos estão disponíveis em cada uma das 18 plataformas declaradas?
- Como o custo de tokens da primeira análise se compara ao de ferramentas determinísticas como o graphify?
- O dashboard e o viewer são abertos ou dependem de componentes proprietários?
- **Novas desde esta reingestão:** por que o repositório foi transferido de `Egonex-AI` para `KnowifyLab`? Há sobreposição de equipe entre as duas organizações? Quais são os termos de privacidade/retenção do Understand Anything Cloud?

## Fontes

- README: https://raw.githubusercontent.com/KnowifyLab/Understand-Anything/c52a8315e7e6df3c56cac6313a3d3dd9cbd7900a/README.md (commit `c52a8315e7e6df3c56cac6313a3d3dd9cbd7900a`, consultado em 2026-12-31). Somente o README foi lido; os demais arquivos do repositório não foram consultados.
- README no commit `f2d0164f72fe678805c34245a6df36acededfebd` (ingestão anterior, sob `Egonex-AI/Understand-Anything`, 2026-10-19), para comparação do que mudou.
- Metadados do repositório via API do GitHub, incluindo a confirmação da transferência de propriedade via `GET /repositories/1182081931` (consultados em 2026-12-31).
