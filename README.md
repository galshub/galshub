<div align="center">

<p align="center">
  <img src="assets/hero_banner.jpg" alt="André Cerciari (@galshub) - Software Engineering, WebApp & AI Deployment" width="100%" style="border-radius: 14px; max-width: 900px;" />
</p>

# André Cerciari (`@galshub`)
### **Software Engineer | WebApp Architect | AI Deployment & Multi-Agent Systems**

[![Website](https://img.shields.io/badge/Production%20App-sideralia.com.br-00f2fe?style=for-the-badge&logo=googlechrome&logoColor=black)](https://sideralia.com.br)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-André%20Cerciari-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/andrecerciari)
[![GitHub](https://img.shields.io/badge/GitHub-galshub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/galshub)
[![Email](https://img.shields.io/badge/Contact-andre.cerciari%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:andre.cerciari@gmail.com)

<p align="center">
  <em>Especialista em construir produtos web escaláveis, arquiteturas híbridas de IA (LLMs com triagem zero-token em &lt; 5ms) e pipelines autônomos multi-agente rodando em produção 24/7.</em>
</p>

```
  +---------------------------------------------------------------------------------------+
  |  [86k+ Linhas em Prod]  •  [348+ Commits Verificados]  •  [100% Taxa Sucesso em Testes]   |
  |  [React 19 / Vite / PWA] • [FastAPI Async] • [AWS Bedrock / Gemini] • [CI/CD & Hardening] |
  +---------------------------------------------------------------------------------------+
```

---

</div>

## 📊 Métricas de Engenharia & Impacto em Produção

Os números abaixo refletem código real, commitado, testado e em operação contínua:

| Métrica | Volume / Resultado | Validação Técnica |
| :--- | :---: | :--- |
| **Linhas de Código em Produção** | **> 86.000 LOC** | 45.9k linhas em React 19/TS + 24.5k em Python/FastAPI + 11.3k em Testes + 4.3k Multi-Agent |
| **Histórico de Commits e Pushes** | **> 740 Commits** | 348+ commits estruturados no ecossistema `sideralia` e 394+ em engenharia de dados |
| **Bateria de Simulação Estocástica** | **200 / 200 (100%)** | Suíte de 200 cenários simultâneos (`simulation_suite_200.py`) com schema adherence perfeito |
| **Auditoria e Hardening CyberSec** | **5.5 ➔ 7.8 / 10** | Contenção de Host Header Spoofing, mitigação de Timing Attacks e isolamento de Webhooks |
| **Latência de Triagem Cognitiva** | **< 5 ms (Zero-Token)** | Roteamento híbrido via SQLite WAL para dados públicos/benchmark sem queima de tokens |
| **Disponibilidade & Automação** | **24/7 em Cloud** | Orquestração systemd na AWS EC2 + GitHub Actions cron a cada 30 min |

---

## 🏗️ Os 3 Pilares de Especialidade

<p align="center">
  <img src="assets/pilares_triad.jpg" alt="Os 3 Pilares de Especialidade // Core Engineering Triad" width="100%" style="border-radius: 14px; max-width: 900px;" />
</p>

<details>
<summary><b>📐 Ver Diagrama de Arquitetura Mermaid</b></summary>

```mermaid
flowchart TD
    subgraph Pilar1["🚀 1. WebApp Development & PWA"]
        FE["React 19 + TypeScript + Vite 6"]
        PWA["PWA Service Worker v8 (Cache Network-First)"]
        UI["Tailwind CSS + Orbital Canvas HUD"]
        PAY["Checkout Pix Asaas & Banco Inter mTLS"]
    end

    subgraph Pilar2["🧠 2. AI Deployment & Multi-Agent"]
        BED["AWS Bedrock (Nova Lite/Pro, Claude 3.5, Titan)"]
        ZT["Zero-Token Triage (< 5ms, SQLite WAL)"]
        AG["GALS Multi-Agent: Copy, Visual, Audio & Publishers"]
        SEC["PromptSecurityGuard & Anti-Alucinação"]
    end

    subgraph Pilar3["🛡️ 3. Software Engineering & Cloud"]
        CICD["GitHub Actions (Node 22 Typecheck + Pytest)"]
        TEST["200-Scenario Simulation Suite"]
        HARD["Cybersec Hardening (PBKDF2 100k, HMAC Constant-Time)"]
        INFRA["AWS EC2 + Nginx Reverse Proxy + Auto SSL"]
    end

    Pilar1 --> Pilar2
    Pilar2 --> Pilar3
```

</details>

---

### 🚀 1. WebApp Development (Full-Stack & High-Performance PWA)

<p align="center">
  <img src="assets/pilar_webapp.jpg" alt="WebApp Development & PWA v8" width="100%" style="border-radius: 12px; max-width: 600px;" />
</p>

Foco em arquiteturas frontend ultra-responsivas, tipagem estrita de ponta a ponta e interfaces com design refinado (HUD Dark, micro-interações fluidas e gamificação conversacional).

* **Stack:** React 19, TypeScript 5.7, Vite 6, TanStack Query v5, React Router 7, Tailwind CSS, Lucide Icons, Marked.js.
* **Progressive Web App (PWA v8):** Arquitetura com Service Worker customizado (`sw.js`), estratégia de navegação *network-first* com fallbacks offline resilientes, auto-update e instalação sem atrito em iOS/Android.
* **Onboarding & Experiência do Usuário:** Tour interativo guiado com motor de *typewriter*, feedback tátil via loader em Braille e animações orbitais fluidas renderizadas nativamente.
* **Integração Fintech & Pagamentos:** Emissão dinâmica de Pix sob demanda integrada via API do Banco Inter (certificados mTLS e webhooks) e Asaas.

> #### 🔍 Evidências de Commits Reais no Repositório:
> - [`b264ea7`](https://github.com/galshub/sideralia) - `fix(mobile,pwa): centralizar home mobile sem espaco vazio, restaurar alerta pwa e atualizar icones pwa`
> - [`233c9ca`](https://github.com/galshub/sideralia) - `fix(pwa): bump sw cache to v8 with network-first navigation, auto-refresh on update, and support guest mobile menu`
> - [`f1f0da9`](https://github.com/galshub/sideralia) - `feat(ui,animation): animacao harmonica e organica de respiracao nos aneis orbitais e singularidade`
> - [`5eca887`](https://github.com/galshub/sideralia) - `feat(onboarding): 3-step interactive guided tour with SIDERAL.IA conversational beats, typewriter and pixel logo`

---

### 🧠 2. AI Deployment & LLMOps (Hybrid Cognitive Engines & Multi-Agent)

<p align="center">
  <img src="assets/pilar_ai_agents.jpg" alt="AI Deployment & Multi-Agent Orchestration" width="100%" style="border-radius: 12px; max-width: 600px;" />
</p>

Engenharia de Inteligência Artificial aplicada ao mundo real: orquestração de LLMs com foco em custo eficiente, latência ultrabaixa e segurança contra injeção de prompts.

* **Stack:** AWS Bedrock (Amazon Nova Lite, Nova Pro, Claude 3.5 Sonnet / Haiku, Titan Embeddings), Google Gemini Flash, SQLite WAL, PyTorch.
* **Zero-Token Triage (< 5ms):** Motor híbrido em Python que resolve consultas conceituais, cálculos e bases cadastrais (CNPJ/CNAE) localmente com custo zero de tokens, acionando a inferência generativa de LLMs apenas quando a complexidade analítica exige.
* **Multi-Agent Autonomous Pipeline (GALS):** Arquitetura distribuída de agentes autônomos:
  - `OrchestratorAgent`: Planejamento de campanhas e estratégia de conteúdo com persistência em Ledger transacional.
  - `CopywriterAgent` & `VisualCreativeAgent`: Geração de copy e processamento automatizado de mídias monocromáticas e carrosséis.
  - `AudioIntelligenceAgent`: Processamento espectral e semântico de faixas de áudio (.wav).
  - `Publishers`: Agentes de publicação automatizada para Instagram, TikTok e YouTube.
* **LLM Guardrails & Anti-Alucinação:** Camada defensiva ativa (`PromptSecurityGuard` + `LLMQueryGuard`) que detecta tentativas de jailbreak, restringe o escopo de execução e força conformidade estrutural de JSON schema em 100% das respostas.

> #### 🔍 Evidências de Commits & Código em Produção:
> - [`ea01a8c`](https://github.com/galshub/sideralia) - `feat(seo,tour): reiniciar tour v2 para todos usuarios e otimizar metatags open graph para conversao`
> - [`app/cognitive_engine.py`](https://github.com/galshub/sideralia) - Implementação de motor cognitivo com fallback resiliente entre Bedrock e Gemini.
> - [`app/llm_guard.py`](https://github.com/galshub/sideralia) - Guardrails de prompt e validação de contexto em tempo de execução.
> - [`gals/content_pipeline.py`](https://github.com/galshub) - Pipeline autônomo multi-agente orquestrando 5 agentes especializados.

---

### 🛡️ 3. Software Engineering, Security & Cloud Infrastructure

<p align="center">
  <img src="assets/pilar_cybersec.jpg" alt="Software Engineering, Cybersec & Simulation Suite" width="100%" style="border-radius: 12px; max-width: 600px;" />
</p>

Construção de software robusto, resiliente a falhas e verificado por testes contínuos e auditorias de cibersegurança.

* **Test-Driven & Massive Simulation:** Mais de 11.300 linhas de testes automatizados (`pytest`). Criação da suíte `simulation_suite_200.py` que executa 200 testes de integração ponta a ponta avaliando consistência de entregáveis, conformidade sintática e taxa de sucesso HTTP (100% 200 OK).
* **Auditoria & Hardening de Cibersegurança:**
  - Mitigação de **Host Header Spoofing** em endpoints administrativos restritos ao loopback real (`127.0.0.1` / `::1`).
  - Proteção contra **Timing Attacks** em validação de tokens e assinaturas de sessão via `hmac.compare_digest`.
  - Hashing criptográfico reforçado com PBKDF2-HMAC-SHA256 (100.000 iterações) e cookies `HttpOnly` com `SameSite=Lax`.
  - Integração nativa com **Google Cloud Secret Manager** para gestão segura de credenciais.
* **DevOps, CI/CD & Automação Cloud:**
  - Pipeline de CI/CD automatizado no GitHub Actions: verificação rigorosa de tipos com TypeScript (`tsc --noEmit`), build Vite e suíte de testes unitários antes de qualquer deploy.
  - Deploy contínuo em instâncias AWS EC2 via systemd services e Nginx reverse proxy com scripts autônomos de renovação SSL Let's Encrypt (`auto_ssl.py`).
  - Scripts de auditoria cron periódica para telemetria, integridade de modelos Bedrock e verificação de integridade pós-deploy.

> #### 🔍 Evidências de Commits Reais no Repositório:
> - [`c265ebb`](https://github.com/galshub/sideralia) - `security: hardening contra host header spoofing, loopback verification e auditoria de integridade`
> - [`27c9836`](https://github.com/galshub/sideralia) - `fix(ci): improve resilience of sparkline_7d exchange rates in CI fallback`
> - [`.github/workflows/deploy.yml`](https://github.com/galshub/sideralia) - CI/CD integrado com Node 22, typechecking e deploy automatizado.

---

## 💼 Projetos em Destaque

### 🌌 [SIDERAL.IA](https://sideralia.com.br) — Copiloto Estratégico & Segundo Cérebro
*Plataforma SaaS em produção que apoia microempreendedores, autônomos e pessoas físicas na tomada de decisão financeira e estratégica.*
- **Papel:** Arquiteto Full-Stack & Desenvolvedor Principal (348+ commits).
- **Destaques:** PWA v8 de alta performance com React 19, backend assíncrono em FastAPI, integração direta com AWS Bedrock e motor de triagem local com resposta sub-milissegundo.
- **Link ao vivo:** [https://sideralia.com.br](https://sideralia.com.br)

### 🤖 GALS Multi-Agent Orchestration Engine
*Sistema autônomo distribuído que orquestra agentes de inteligência artificial para produção criativa, engenharia de áudio e distribuição multi-canal.*
- **Papel:** Arquiteto de Sistemas & Engenheiro de IA.
- **Destaques:** Pipeline com 5 agentes especializados, transações auditadas em ledger JSON, processamento automatizado de mídias e agendamento 24/7 na AWS EC2 e GitHub Actions cron.

### 📈 Data Intelligence & Crawlers (Abrasel)
*Pipeline de inteligência setorial, monitor de inflação de insumos e integração de dados de larga escala (394+ commits).*
- **Papel:** Engenheiro de Dados e Integração.
- **Destaques:** Crawlers diários com sincronização de estado, cálculo de cestas de inflação personalizadas e integração com a API SIGA v3.

---

## 🛠️ Tech Stack & Ferramentas

<div align="center">

| Categoria | Tecnologias Dominadas |
| :--- | :--- |
| **Frontend & Mobile** | React 19, TypeScript, Vite, TanStack Query, React Router 7, PWA, Tailwind CSS, Service Workers |
| **Backend & APIs** | Python 3.12, FastAPI, Uvicorn, SQLAlchemy, SQLite WAL, Node.js, RESTful APIs, Webhooks |
| **AI & LLMOps** | AWS Bedrock (Nova, Claude 3.5, Titan), Gemini Flash, Prompt Defense, Zero-Token Triage, Multi-Agent Chains |
| **Cloud & DevOps** | AWS EC2, AWS SNS/SES, Nginx, Docker, GitHub Actions CI/CD, systemd, Let's Encrypt, Cloud Secret Manager |
| **Fintech & Integrations** | Pix API (Banco Inter mTLS / Asaas), OAuth 2.0 (Google SSO), Magic Links, Web Scraping |
| **Qualidade & Segurança** | Pytest, TestClient, E2E Testing, PBKDF2/HMAC Security, Simulation Test Suites |

</div>

---

## 📬 Vamos Conversar?

Estou sempre aberto a desafios de alto nível técnico em **Desenvolvimento WebApp**, **Deploy de IA / LLMOps** e **Arquitetura de Software**:

- 🌐 **App em Produção:** [sideralia.com.br](https://sideralia.com.br)
- 💼 **LinkedIn:** [linkedin.com/in/andrecerciari](https://linkedin.com/in/andrecerciari)
- 🐙 **GitHub:** [@galshub](https://github.com/galshub)
- ✉️ **E-mail:** [andre.cerciari@gmail.com](mailto:andre.cerciari@gmail.com)

---
<div align="center">
<sub>Desenvolvido com foco em excelência técnica, código limpo e sistemas resilientes em produção.</sub>
</div>
