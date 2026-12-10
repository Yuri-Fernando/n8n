# 🔁 n8n — AI Automation & SaaS Research: laboratório de fluxos autorais para IA agentiva, automação e SaaS

### n8n · Agentic AI · Workflow Automation · MCP · SaaS · Marketing · Business Automation

![plataforma](https://img.shields.io/badge/plataforma-n8n-4a5563) ![tipo](https://img.shields.io/badge/tipo-laborat%C3%B3rio%20de%20P%26D-2a78d6) ![licen%C3%A7a](https://img.shields.io/badge/licen%C3%A7a-n%C3%A3o%20definida-4a5563)

## Status

🟡 **Em desenvolvimento — Laboratório contínuo de Pesquisa / P&D**

Nesta revisão o repositório contém a documentação das frentes e capturas de tela dos workflows; os workflows (.json) são mantidos privados por decisão do autor; este README documenta a arquitetura, o funcionamento e as evidências.

---

## Descrição / Contexto

Este repositório reúne uma coleção de **fluxos autorais em desenvolvimento utilizando n8n**, com foco em **IA agentiva, automação de processos, SaaS, marketing digital, criação de conteúdo, produtividade e integração de sistemas empresariais**.

Mais do que uma coleção de workflows, o projeto funciona como um **laboratório contínuo de experimentação**, no qual novas arquiteturas, agentes, personas, integrações e estratégias de automação são desenvolvidas, testadas e reutilizadas em diferentes produtos e cenários.

O foco principal é explorar como o **n8n pode atuar como camada de orquestração para sistemas inteligentes**, conectando agentes de IA, APIs, bancos de dados, CRMs, canais de comunicação e sistemas empresariais.

---

## 🎯 Objetivo

Construir e experimentar fluxos reutilizáveis para:

- Agentes conversacionais;
- Automação de marketing;
- Geração e publicação de conteúdo;
- Personas de IA;
- SaaS baseado em automação;
- Processos comerciais;
- Agendamento;
- Produtividade;
- Integração entre sistemas;
- Automação orientada a eventos;
- Estudos e experimentação com n8n;
- Integração com ferramentas empresariais.

A ideia é transformar automações isoladas em **infraestrutura reutilizável para agentes, produtos SaaS e processos de negócio**.

---

## 🔬 Linha de Pesquisa / Desenvolvimento — Áreas em Desenvolvimento

---

## 1. Agentes Conversacionais

Desenvolvimento de agentes especializados para diferentes canais, produtos e objetivos.

#### Agente Instagram

Automação de interações e workflows relacionados ao Instagram.

Possíveis aplicações:

- Atendimento;
- Respostas;
- Captação de leads;
- Automação de conteúdo;
- Marketing conversacional.

#### Agente Facebook

Integração de agentes com fluxos do Facebook para:

- Atendimento;
- Automação de mensagens;
- Gestão de leads;
- Marketing.

#### Agente WhatsApp

Utilizando **EvolutionAPI** e integrações de WhatsApp.

Explorações:

- Atendimento automatizado;
- CRM;
- Memória contextual;
- Follow-up;
- Qualificação de leads;
- SDR;
- Conversão.

#### Agente Conecta AI SaaS

**Projeto de maior foco dentro deste laboratório.**

Exploração da construção de uma infraestrutura SaaS baseada em:

```text
n8n
 +
AI Agents
 +
CRM
 +
WhatsApp
 +
Memória
 +
Automação
 +
SaaS
```

Objetivos:

- Multi-tenant;
- Automação comercial;
- Agentes especializados;
- Gestão de leads;
- Workflows reutilizáveis;
- Integrações externas;
- Arquitetura orientada a produto.

#### Agente Agendador

Agente conectado ao **Google Calendar** utilizando tools para:

- Criar eventos;
- Consultar disponibilidade;
- Reagendar;
- Cancelar;
- Confirmar compromissos;
- Automatizar follow-ups.

---

## 2. Pesquisa em IA Agentiva

Esta área concentra experimentos com:

- AI Agents;
- Multi-Agent Systems;
- Personas de IA;
- Prompt Engineering;
- Memory;
- Context Engineering;
- Tool Calling;
- MCP;
- Agent Orchestration;
- LLM routing;
- RAG;
- Avaliação de agentes.

A ideia é testar diferentes arquiteturas para permitir que agentes:

```mermaid
flowchart LR
    a["Entendam"] --> b["Planejem"] --> c["Escolham ferramentas"] --> d["Executem"]
    d --> e["Registrem contexto"] --> f["Tomem novas decisões"]
```

---

## 3. Personas de IA

Desenvolvimento e experimentação com **personas especializadas de IA** para diferentes objetivos.

Exemplos:

- Persona de vendas;
- Persona de atendimento;
- Persona de marketing;
- Persona de conteúdo;
- Persona de SDR;
- Persona especialista;
- Persona para produtos SaaS.

Cada persona pode possuir:

- Prompt específico;
- Regras de comportamento;
- Contexto;
- Memória;
- Ferramentas;
- Objetivos;
- Estilo de comunicação.

---

## 4. Marketing Digital

Pesquisa e desenvolvimento de automações para marketing digital.

Explorações:

- Geração de conteúdo;
- Copywriting;
- Automação de campanhas;
- Captação de leads;
- Lead nurturing;
- Follow-up;
- Segmentação;
- Personalização;
- Automação de publicação;
- Reaproveitamento de conteúdo;
- Marketing conversacional.

Fluxo conceitual:

```mermaid
flowchart LR
    a["Pesquisa"] --> b["Geração"] --> c["Revisão"] --> d["Personalização"]
    d --> e["Publicação"] --> f["Distribuição"] --> g["Análise"]
```

---

## 5. Criação e Automação de Postagens

Experimentação de workflows para automatizar etapas do processo de produção e distribuição de conteúdo.

Possibilidades:

- Geração de posts;
- Criação de variações;
- Adaptação para diferentes plataformas;
- Agendamento;
- Publicação;
- Reaproveitamento de conteúdos;
- Organização do calendário editorial;
- Análise dos resultados.

---

## 6. YouTube

### Canal Dark

Pesquisa de automação para criação e operação de canais de conteúdo com menor dependência de produção manual.

Exploração de:

- Pesquisa de temas;
- Geração de roteiros;
- Personas;
- Copy;
- Produção;
- Organização;
- Publicação;
- Distribuição.

### Mineração e Remodelação

Fluxos para:

- Pesquisa de conteúdos;
- Extração de informações;
- Análise de referências;
- Transformação de conteúdo;
- Reestruturação;
- Criação de novas abordagens.

---

## 7. Produtividade

Automação de tarefas pessoais e profissionais.

Possibilidades:

- Organização de tarefas;
- Agendamento;
- Lembretes;
- Processamento de informações;
- Integração de ferramentas;
- Automação de rotinas;
- Assistentes pessoais.

---

## 8. Automação de Processos de Negócio

Uma das linhas de evolução do laboratório é utilizar o n8n como camada de integração para **processos empresariais**.

Explorações incluem:

- CRM;
- ERP;
- Financeiro;
- Comercial;
- Atendimento;
- Recursos Humanos;
- Operações;
- Gestão de documentos;
- Processos administrativos.

---

## 9. Integração com Sistemas Empresariais

O projeto também pesquisa integrações com sistemas corporativos e plataformas de negócio.

Exemplos de direção técnica:

```mermaid
flowchart LR
    n8["n8n"] --> api["API / Connector"] --> se["Sistema empresarial"]
    se --> pr["Processamento"] --> ia["IA / Regras de negócio"] --> ac["Ação automatizada"]
```

Entre as tecnologias e plataformas investigadas ou planejadas estão:

- SAP;
- CRMs;
- ERPs;
- APIs REST;
- Webhooks;
- Bancos de dados;
- Sistemas legados;
- Serviços cloud.

A intenção é explorar como agentes e workflows podem atuar como uma **camada de integração inteligente entre sistemas heterogêneos**.

---

## 10. Automação Comercial

Desenvolvimento de fluxos para:

- Captura de leads;
- Qualificação;
- Lead scoring;
- CRM;
- Follow-up;
- Agendamento;
- Confirmações;
- Reativação;
- Retenção;
- Pós-venda.

Arquitetura conceitual:

```mermaid
flowchart LR
    l["Lead"] --> crm["CRM"] --> ag["AI Agent"] --> q["Qualification"]
    q --> d["Decision"] --> f["Follow-up"] --> m["Meeting"] --> c["Conversion"]
```

---

## 11. SaaS & Product Research

Uma das principais linhas deste repositório é transformar workflows em componentes reutilizáveis para **produtos SaaS**.

A pesquisa explora:

- Multi-tenant;
- Billing;
- Authentication;
- APIs;
- Dashboards;
- Workflow templates;
- Agent orchestration;
- CRM;
- Analytics;
- Automação comercial.

Objetivo:

```mermaid
flowchart LR
    w["Workflow"] --> rc["Reusable Component"] --> s["Service"] --> saas["SaaS"]
```

---

## 🏗️ Arquitetura Conceitual

O laboratório está sendo construído em torno de uma arquitetura modular:

```mermaid
flowchart TB
    ue["User / Event"] --> n8["n8n"]
    n8 --> ag["AI Agents"] --> llm["OpenAI / LLMs"]
    n8 --> api["APIs"] --> sys["CRM / ERP<br/>Calendar · SAP"]
    n8 --> db["Databases"] --> st["Supabase · Redis<br/>PostgreSQL"]
    llm --> dl["Decision Layer"] --> ba["Business Automation"]
    ba --> wa["WhatsApp"]
    ba --> crm["CRM"]
    ba --> saas["SaaS"]
```

---

## 🧭 Princípios do Laboratório

### Modularidade

Workflows devem ser reutilizáveis e independentes sempre que possível.

### Integração

O n8n funciona como camada de conexão entre sistemas, agentes e serviços.

### Automação

Processos repetitivos devem ser transformados em workflows executáveis.

### Agentic AI

Agentes devem ser capazes de interpretar contexto e utilizar ferramentas de forma dinâmica.

### Produto

Experimentos devem, quando aplicável, possuir potencial de evolução para produtos SaaS.

### Pesquisa Aplicada

Novas ferramentas, modelos, integrações e arquiteturas são constantemente testados.

---

## 🛠️ Tecnologias e Integrações

| Categoria | Tecnologias / Plataformas |
|---|---|
| Orquestração | **n8n** |
| IA | OpenAI · LLMs · AI Agents |
| Comunicação | WhatsApp · Instagram · Facebook · Telegram |
| Automação | Webhooks · REST APIs |
| CRM | HubSpot · Supabase |
| Memória | Redis |
| Agenda | Google Calendar |
| ERP / Enterprise | SAP · APIs corporativas |
| Dados | PostgreSQL · Supabase |
| SaaS | Multi-tenant · APIs · Dashboards |
| Marketing | Content Automation · Publishing · Personas |
| MCP | Model Context Protocol |
| Cloud / Infra | Docker · APIs · Webhooks |

---

## 🖼️ Evidências

Capturas de tela dos workflows no editor do n8n, versionadas na raiz do repositório:

<p align="center"><a href="Captura%20de%20tela%202026-03-13%20181010.jpg"><img src="Captura%20de%20tela%202026-03-13%20181010.jpg" width="100%" alt="Workflow n8n"></a><br><sub>Captura de workflow no editor do n8n (13/03/2026)</sub></p>
<p align="center"><a href="Captura%20de%20tela%202026-03-13%20181115.jpg"><img src="Captura%20de%20tela%202026-03-13%20181115.jpg" width="100%" alt="Workflow n8n"></a><br><sub>Captura de workflow no editor do n8n (13/03/2026)</sub></p>
<p align="center"><a href="Captura%20de%20tela%202026-03-13%20181237.jpg"><img src="Captura%20de%20tela%202026-03-13%20181237.jpg" width="100%" alt="Workflow n8n"></a><br><sub>Captura de workflow no editor do n8n (13/03/2026)</sub></p>
<p align="center"><a href="Captura%20de%20tela%202026-03-13%20181529.jpg"><img src="Captura%20de%20tela%202026-03-13%20181529.jpg" width="100%" alt="Workflow n8n"></a><br><sub>Captura de workflow no editor do n8n (13/03/2026)</sub></p>
<p align="center"><a href="Captura%20de%20tela%202026-03-13%20181633.jpg"><img src="Captura%20de%20tela%202026-03-13%20181633.jpg" width="100%" alt="Workflow n8n"></a><br><sub>Captura de workflow no editor do n8n (13/03/2026)</sub></p>
<p align="center"><a href="Captura%20de%20tela%202026-03-13%20181701.jpg"><img src="Captura%20de%20tela%202026-03-13%20181701.jpg" width="100%" alt="Workflow n8n"></a><br><sub>Captura de workflow no editor do n8n (13/03/2026)</sub></p>
<p align="center"><a href="Captura%20de%20tela%202026-03-13%20181747.jpg"><img src="Captura%20de%20tela%202026-03-13%20181747.jpg" width="100%" alt="Workflow n8n"></a><br><sub>Captura de workflow no editor do n8n (13/03/2026)</sub></p>
<p align="center"><a href="Captura%20de%20tela%202026-03-13%20182007.jpg"><img src="Captura%20de%20tela%202026-03-13%20182007.jpg" width="100%" alt="Workflow n8n"></a><br><sub>Captura de workflow no editor do n8n (13/03/2026)</sub></p>
<p align="center"><a href="Captura%20de%20tela%202026-03-13%20182224.jpg"><img src="Captura%20de%20tela%202026-03-13%20182224.jpg" width="100%" alt="Workflow n8n"></a><br><sub>Captura de workflow no editor do n8n (13/03/2026)</sub></p>
<p align="center"><a href="Captura%20de%20tela%202026-03-18%20130810.jpg"><img src="Captura%20de%20tela%202026-03-18%20130810.jpg" width="100%" alt="Workflow n8n"></a><br><sub>Captura de workflow no editor do n8n (18/03/2026)</sub></p>
<p align="center"><a href="Captura%20de%20tela%202026-03-18%20130838.jpg"><img src="Captura%20de%20tela%202026-03-18%20130838.jpg" width="100%" alt="Workflow n8n"></a><br><sub>Captura de workflow no editor do n8n (18/03/2026)</sub></p>

---

## 🎓 O que este repositório demonstra

- Desenvolvimento de workflows n8n;
- Automação de processos;
- Integração entre sistemas;
- Construção de AI Agents;
- Tool Calling;
- Personas de IA;
- CRM Automation;
- Marketing Automation;
- SaaS Architecture;
- Integração com APIs;
- Integração com sistemas empresariais;
- Automação comercial;
- Agendamento;
- Gestão de leads;
- Automação de conteúdo;
- Pesquisa aplicada em Agentic AI.

---

## 🗺️ Roadmap

- [ ] Evolução do Conecta AI SaaS;
- [ ] Multi-tenant;
- [ ] Dashboard SaaS;
- [ ] Billing;
- [ ] Agentes especializados;
- [ ] Memória de longo prazo;
- [ ] Agent-to-Agent;
- [ ] MCP Tool Orchestration;
- [ ] Automação avançada de marketing;
- [ ] Pipeline completo de criação e publicação;
- [ ] Integração com SAP;
- [ ] Integrações com novos ERPs;
- [ ] Integrações com CRMs adicionais;
- [ ] Observabilidade dos workflows;
- [ ] Analytics;
- [ ] A/B testing;
- [ ] Automação de processos empresariais;
- [ ] Novos experimentos e produtos SaaS.

---

## ▶️ Como rodar

Não há código executável nem workflows exportados neste repositório nesta revisão — apenas documentação e capturas. Não existe, portanto, um passo a passo de execução a reproduzir a partir dele.

Quando os workflows forem versionados como `.json`, a reprodução será pela importação no editor do n8n (*Import from File*), configurando as credenciais de cada integração no próprio n8n — nunca no repositório.

---

## 📁 Estrutura do repositório

Árvore atual:

```text
n8n/
├── Captura de tela 2026-03-13 181010.jpg
├── Captura de tela 2026-03-13 181115.jpg
├── Captura de tela 2026-03-13 181237.jpg
├── Captura de tela 2026-03-13 181529.jpg
├── Captura de tela 2026-03-13 181633.jpg
├── Captura de tela 2026-03-13 181701.jpg
├── Captura de tela 2026-03-13 181747.jpg
├── Captura de tela 2026-03-13 182007.jpg
├── Captura de tela 2026-03-13 182224.jpg
├── Captura de tela 2026-03-18 130810.jpg
├── Captura de tela 2026-03-18 130838.jpg
└── README.md
```

Estrutura conceitual (organização planejada dos fluxos):

```text
n8n/
│
├── agents/
│   ├── instagram/
│   ├── facebook/
│   ├── whatsapp/
│   ├── calendar/
│   └── conecta-ai/
│
├── marketing/
│   ├── content/
│   ├── publishing/
│   ├── campaigns/
│   └── personas/
│
├── youtube/
│   ├── dark-channel/
│   └── content-mining/
│
├── business/
│   ├── crm/
│   ├── sales/
│   ├── erp/
│   ├── finance/
│   └── integrations/
│
├── saas/
│   ├── multi-tenant/
│   ├── billing/
│   └── products/
│
├── productivity/
│
├── mcp/
│
└── experiments/
```

---

## ⚠️ Limitações

- A árvore apresentada como “Estrutura conceitual” é a organização planejada dos fluxos, não a árvore atual do repositório.
- Não há testes automatizados nem métricas de execução publicadas.

---

## Status

🟡 **Em desenvolvimento — Laboratório contínuo de Pesquisa / P&D**

Este repositório está em evolução contínua.

Os fluxos são desenvolvidos, testados, refatorados e reutilizados conforme novos experimentos e necessidades surgem.

O foco atual está especialmente concentrado em:

- **Conecta AI SaaS**;
- Agentes conversacionais;
- Automação de marketing;
- Personas de IA;
- Publicação automatizada;
- Integrações com CRM;
- Integrações empresariais;
- Estudos avançados de n8n;
- MCP e Tool Orchestration;
- Automação de processos de negócio.

Novos workflows, agentes, integrações e produtos experimentais serão continuamente adicionados ao repositório.

> **Este repositório não representa um produto final. É um laboratório vivo de desenvolvimento e pesquisa aplicada em n8n, IA agentiva, automação, SaaS e marketing.**

---

## 🤖 Autor

**Yuri Fernando Dubbern**

Engenharia Elétrica · Ciência da Computação · Inteligência Artificial ·
Sistemas Embarcados · Projeto de Hardware · Pesquisa e Desenvolvimento

[LinkedIn](https://www.linkedin.com/in/yuridubbern) · [GitHub](https://github.com/Yuri-Fernando) · [Lattes](http://lattes.cnpq.br/7151392692642166) · [Linktree](https://linktr.ee/yuri.f.dubbern)

---

## Licença

MIT — ver [LICENSE](LICENSE).
