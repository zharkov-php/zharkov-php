# Andrii Zharkov

### Senior Backend & AI Engineer | PHP, Go | SaaS Architecture, AI Agents & RAG

I design and build backend systems, SaaS platforms and APIs in **PHP (Laravel)** and **Go (Golang)**, and bring AI agents, RAG and LLM integrations into production products.

8+ years of experience · Tenerife, Spain · Working remotely with international teams

[![LinkedIn](https://img.shields.io/badge/LinkedIn-andrii--zharkov-0A66C2?style=flat-square)](https://www.linkedin.com/in/andrii-zharkov/)
[![ARIXIK](https://img.shields.io/badge/ARIXIK-arixik.com-1F2937?style=flat-square)](https://arixik.com)
[![XIK](https://img.shields.io/badge/XIK-xik.app-1F2937?style=flat-square)](https://xik.app)

---

## About Me

I'm a backend engineer who works across the whole path from system design to production: service boundaries, data models, API contracts, async processing, deployment and monitoring.

- **Backend and SaaS:** multi-tenant platforms, REST APIs, billing, usage quotas and role-based access control.
- **AI systems:** agents, RAG pipelines, vector search and multi-model LLM orchestration, plus tools for testing and auditing agents.
- **Identity:** migrated Laravel and Drupal applications to Keycloak SSO with OIDC and SAML 2.0, including user provisioning and identity synchronization.
- **Team work:** I have led small development teams and set up shared code review and AI-assisted development workflows.

---

## Featured Projects

### [ARIXIK](https://arixik.com): multi-tenant AI SaaS platform

AI agents that answer customers from a company's own knowledge base on its website, Telegram and WhatsApp, and hand the conversation to a person when needed.

- **My work:** platform architecture, independent Go services, database models and API contracts.
- **AI:** RAG pipelines, vector search, multi-model LLM orchestration and usage analytics.
- **SaaS core:** tenant isolation, role-based access, subscriptions, usage quotas and billing.
- **In development:** Shopify integration.

`Go` `PostgreSQL` `pgvector` `Redis` `ClickHouse` `Next.js` `React Native` `Docker` `AWS` `Stripe`

### Job Follow: lead monitoring and content automation

Finds relevant jobs and leads, and publishes multilingual content, without an operator having to read every source by hand.

- **My work:** a Laravel and Vue.js admin application with independent Go workers.
- **Reliable async delivery:** transactional outbox, deduplication and bounded retries.
- **Controlled AI use:** hybrid rule-based and LLM classification with structured outputs, confidence thresholds, human review and AI budgets.

`PHP` `Laravel` `Go` `PostgreSQL` `RabbitMQ` `Vue.js` `Docker` `OpenAI API`

### [CHPOKAI](https://xik.app/products/chpokai): security and acceptance testing for AI agents

An agent can give a safe-looking answer and still do something unsafe. CHPOKAI checks what the agent actually did.

- **My work:** HTTP, MCP and browser adapters that test for prompt injection, unauthorized tool use and cross-user data leakage.
- **Evidence:** telemetry-based evaluation with SARIF and JUnit reports.
- **Execution:** tenant-isolated scans orchestrated with Temporal, with authorization checks, budgets and cancellation.

`Python` `FastAPI` `Temporal` `PostgreSQL` `Playwright` `Next.js` `Docker`

### [AI Agent Black Box](https://github.com/zharkov-php/ai-agent-black-box): open-source flight recorder for AI agents

A Go backend that records an agent run as an ordered event stream, so its model calls, tool calls, cost, security findings and failures can be reconstructed later.

- **Data safety:** sensitive data is redacted before storage, and API keys are scoped.
- **Analysis:** rule-based prompt-injection signals and decimal-safe token cost accounting.
- **Operations:** Prometheus metrics, correlated logs, integration tests and CI. Runs locally with `make demo`.

`Go` `PostgreSQL` `REST API` `Prometheus` `Docker` `GitHub Actions`

### [AI Operations Platform](https://github.com/zharkov-php/ai-operations-platform): open-source LLM cost analysis

A portfolio project that tracks LLM usage and cost per workload and suggests cheaper ways to run it, with the evidence behind each suggestion.

- **Backend:** Go API and workers, organization-scoped authentication, versioned model pricing and budget alerts.
- **Decisions:** deterministic recommendations with human approval; estimated and verified savings are reported separately.
- **Clients:** Next.js dashboard and Expo mobile app, with typed API bindings. The demo runs on seeded data.

`Go` `PostgreSQL` `Redis` `OpenAPI` `Next.js` `Expo` `GitHub Actions`

---

## Technical Skills

**Main languages and backend**

![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel-FF2D20?style=flat-square&logo=laravel&logoColor=white)
![Go](https://img.shields.io/badge/Go-007D9C?style=flat-square&logo=go&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-C6302B?style=flat-square&logo=redis&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-D95000?style=flat-square&logo=rabbitmq&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-1D63ED?style=flat-square&logo=docker&logoColor=white)

- **Architecture:** system design, domain-driven design, modular monoliths, microservices, multi-tenancy, event-driven architecture
- **AI and LLM:** AI agents, RAG, pgvector, Qdrant, LangChain, LangGraph, OpenAI API, OpenRouter
- **Data and messaging:** PostgreSQL, MySQL, Redis, RabbitMQ, ClickHouse, Elasticsearch
- **Identity and access:** Keycloak, OpenID Connect (OIDC), SAML 2.0, SSO, JWT/JWKS
- **Cloud and delivery:** AWS, Docker, Terraform, GitHub Actions (CI/CD)
- **Observability:** Grafana, Prometheus, Loki, Tempo, OpenTelemetry
- **Also work with:** TypeScript, Vue.js, Python, Symfony

---

## How I Work

**Architecture.** I start from service boundaries, data ownership and failure modes, and add distributed parts only when the load or the team needs them. Retries, idempotency, access control and observability are part of the first design.

**AI-assisted development.** I use Codex, Claude Code and Gemini for planning, implementation, refactoring and test generation. I stay responsible for the result: generated code goes through manual review, automated tests and runtime verification.

---

## Contact

The best way to reach me is [LinkedIn](https://www.linkedin.com/in/andrii-zharkov/).
