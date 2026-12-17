---
type: repo
url: https://github.com/Vigil-SOC/vigil
host: github.com
owner: Vigil-SOC
repo: vigil
commit: 2a3a990e00f622f336d84659d135a76646147733
license: Apache-2.0
language: Python
status: active
created: 2026-12-17
ingested: 2026-12-17
updated: 2026-12-17
tags: [ciberseguranca, agentes, mcp, soc, orquestracao]
---

# Vigil-SOC/vigil

> SOC de IA agêntica open source (Apache 2.0) com humano "on the loop": agentes especialistas triam, investigam e caçam ameaças sobre MCP, enquanto um daemon autônomo trabalha novos achados e toda ação externa espera aprovação humana.

## O que é

Vigil é um "AI SOC" (Security Operations Center) que o usuário hospeda e lê o código, em vez de alugar como caixa-preta: playbooks são arquivos Markdown (`WORKFLOW.md`), a lógica dos agentes é código legível, e integrações usam o padrão aberto MCP. O README reivindica ser o primeiro "AI SOC" construído para um humano *on* the loop em vez de *in* the loop — o que os autores chamam de SOC *autônomo*, em contraste com um meramente agêntico. O projeto é dos fundadores da StackStorm, e carrega a lição de que "o sistema só pode rebaixar sua própria autonomia; só humanos podem promovê-la": o Vigil verifica custo e confiança projetados antes de agir e consulta um humano quando algum dos dois parece errado.

## Como funciona

Três partes principais, além do usuário:

- **Agentes** — especialistas prontos para os papéis centrais de SOC (triagem, investigação, threat hunting, correlação, resposta, relatórios, mapeamento ATT&CK, forense, threat intel, compliance, malware e análise de rede), definidos como manifests em `core/agents/manifests/`; o usuário pode adicionar os próprios pelo console. Todo agente chama as ferramentas de backend do Vigil (findings, casos, aprovações, detecções, ATT&CK, threat intel, memória, skills) e as ferramentas de qualquer integração MCP conectada.
- **Workflows** — arquivos `WORKFLOW.md` (frontmatter YAML + corpo em Markdown) editáveis diretamente ou criados pela tela de Workflows. O campo `run_kind` define a execução: `compose` (fases declaradas, padrão), `investigate` (um agente líder sem fases, usado em resposta a incidente e investigação completa), `root_cause` (um agente traça um comprometimento confirmado para trás) e `hunt`/`adjudicate` (um líder roda um loop de hipóteses despachando agentes trabalhadores).
- **Integrações** — conectadas via MCP, cobrindo SIEM, log search, EDR/XDR, cloud (AWS/Azure/GCP), identidade, threat intel, sandboxes, engenharia de detecção, ticketing, chat/paging, segurança de rede e pipelines de dados. Uma integração é um servidor MCP de terceiros fixado em versão (`mcp-config.json`) ou uma "vendor slice" mantida pelo próprio Vigil em `core/integrations/<vendor>/tool.py`. O próprio Vigil expõe um servidor MCP em `/mcp` com as mesmas ferramentas que seus agentes usam; as que espelham operações congeladas da API `/v1` têm nome e schema fixados em `tools/mcp/frozen_tools.snapshot.json`.

Ações de resposta são sempre propostas como solicitações de aprovação: uma proposta do agente de resposta sempre espera um analista; o executor do daemon executa uma ação aprovada em cerca de 30 segundos salvo interrupção; isolamento de host nunca é executado pelo pipeline de aprovação em si — só quando um agente chama diretamente a ferramenta de uma integração EDR.

Arquitetura: console web (React) e chat → API em Python/FastAPI (findings, casos, aprovações, detecções, ATT&CK, workflows) → camada de agentes em TypeScript (runtimes de workflow) que chama o gateway Bifrost (Anthropic, OpenAI, Vertex, Ollama) e as integrações MCP; PostgreSQL guarda findings, casos, aprovações, runs e configurações; um daemon SOC opcional faz polling de alertas e auto-enriquecimento.

## Instalação e uso rápido

```bash
git clone https://github.com/Vigil-SOC/vigil.git
cd vigil
./start.sh
```

Abre `http://localhost:6988`; a primeira execução cria a conta admin a partir de um código de setup impresso no terminal. `start.sh` provisiona o Python fixado via `uv`, instala dependências, sobe PostgreSQL, Redis e o gateway LLM Bifrost em Docker, inicia um Ollama local se instalado (opcional), inicializa o schema e lança API, camada de agentes e frontend — sem precisar de chave de API em nuvem ou do LogLM para alcançar uma UI funcionando. Pré-requisitos: Docker rodando, Node.js 20+ (camada de agentes e frontend), Git; nenhum Python de sistema é necessário. Também há instalação manual em terminais separados, execução via Docker Compose (stack completa), instalação em Kubernetes via Helm, e um app desktop empacotado (Linux/macOS, sem build para Windows). Suporte a WSL2 no Windows está marcado como não testado.

## Exemplos de uso

- Disparar um workflow pelo chat: `"Run incident response on finding f-20260215-abc123"`, ou pela tela de Workflows.
- Criar um workflow de triagem de phishing customizado como `core/workflows/definitions/phishing-triage/WORKFLOW.md`, com fases `assess` (agente triage), `investigate` (agente investigator) e `contain` (agente responder, com `approval_required: true`), gerado por `python scripts/create_workflow.py phishing-triage --agents triage,investigator,responder`.
- Integrar o Vigil como cliente MCP dentro de uma sessão do Claude Code: `claude plugin marketplace add Vigil-SOC/vigil@v<versão> --sparse .claude-plugin clients/claude-code`, seguido de `claude plugin install vigil-soc@vigil`.

## Quando usar (e quando não usar)

- **Use quando:** quiser um SOC agêntico auditável e auto-hospedado, com playbooks e lógica de agente legíveis e editáveis, aprovação humana obrigatória para ações externas, e integração aberta via MCP com as ferramentas de segurança já existentes.
- **Evite quando:** precisar de um SIEM ou de um pacote de regras de detecção prontas — o README declara explicitamente que o Vigil **não é** SIEM/armazenamento de telemetria bruta, **não é** um pacote de regras de detecção (busca conjuntos da comunidade como Sigma/Splunk ESCU/Elastic/KQL separadamente) e **não é** resposta autônoma (toda ação de resposta espera um analista, nenhum score de confiança aprova sozinho).

## Limitações e cuidados

- Algumas integrações nunca foram testadas contra uma instância real, por falta de uma gratuita para testar, segundo o próprio README; a coluna "Health" em Settings → Integrations indica o que funciona no deployment do usuário.
- `main` é o branch de desenvolvimento ativo; para uma build testada, o README recomenda usar uma tag de release. Builds `beta` (diárias, a partir de `main`) podem incluir mudanças de banco e são de mão única — um banco que rodou uma beta não volta à stable anterior.
- Segredos (JWT, senhas de Postgres/Redis) ficam em arquivos só do dono em `~/.vigil`, nunca em `.env`; cookies de login são `Secure` por padrão, exigindo HTTPS ou `localhost`.
- Repositório recente (criado em 2026-03-13 segundo a API do GitHub) e de ritmo rápido (push mais recente poucas horas antes desta ingestão); apenas o README raiz foi lido — o conteúdo de `core/agents/manifests/`, `core/workflows/definitions/` e `mcp-config.json` não foi verificado.
- Patrocinado pela DeepTempo, cuja LogLM (modelo de fundação para detecção de anomalia comportamental) é uma integração MCP opcional habilitada em Settings, não um pré-requisito.

## Estado e adoção

- Releases citadas no README: projeto declarado **GA** ("generally available"), com releases estáveis e uma beta diária de `main` publicadas na página de releases; esquema de tags de imagem documentado (`<versão>`, `stable`/`latest`, `beta`).
- Atividade e popularidade observadas em 2026-12-17: 650 estrelas, 166 forks, 54 issues abertas, criado em 2026-03-13, último push em 2026-12-17 (API do GitHub). O projeto também publica métricas de adoção diárias sem alteração em [Vigil-SOC/metrics](https://github.com/Vigil-SOC/metrics), segundo o README.
- Licença: Apache 2.0 (confirmado também pela API do GitHub).

## Relações

- Mantido por: [Vigil-SOC](../../../entities/vigil-soc.md), organização fundada por ex-fundadores da StackStorm; patrocinado pela [DeepTempo](../../../entities/deeptempo.md) (LogLM).
- Conceitos: [Cibersegurança com agentes](../../../concepts/ciberseguranca-com-agentes.md), [Model Context Protocol (MCP)](../../../concepts/model-context-protocol.md), [Orquestração multiagente](../../../concepts/orquestracao-multiagente.md), [Agent harness](../../../concepts/agent-harness.md).
- Alternativas (mesma categoria temática na wiki): [H-mmer/pentest-agents](../h-mmer/pentest-agents.md) (ofensivo, não defensivo), [usestrix/strix](../usestrix/strix.md) (pentest autônomo), [mukul975/Anthropic-Cybersecurity-Skills](../mukul975/anthropic-cybersecurity-skills.md) e [SnailSploit/Claude-Red](../snailsploit/claude-red.md) (skills, não uma plataforma completa de SOC).

## Perguntas abertas

- Como os manifests dos agentes embutidos (`core/agents/manifests/`) definem, na prática, os limites de ferramenta e de autonomia de cada papel?
- O "System of Learning" citado na descrição da API do GitHub (ledger append-only, runs futuras recordam veredictos passados) é descrito em detalhe em algum lugar além da descrição curta do repositório? Não encontrado no README.
- Qual é a cobertura real de SOCBench (benchmark citado nas referências) sobre as capacidades do Vigil?

## Fontes

- README: https://raw.githubusercontent.com/Vigil-SOC/vigil/2a3a990e00f622f336d84659d135a76646147733/README.md (commit `2a3a990e00f622f336d84659d135a76646147733`, consultado em 2026-12-17). Somente o README foi lido; os demais arquivos do repositório não foram consultados.
- Metadados: https://api.github.com/repos/Vigil-SOC/vigil e https://api.github.com/orgs/Vigil-SOC (consultados em 2026-12-17).
