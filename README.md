# Hi, I'm Kartikey Jain 👋

### Commercial operator who builds.

**GTM Engineering · Revenue Operations · AI Automation · Technical Implementation**

I spent six-plus years building enterprise partnerships, growing revenue, improving customer operations and working alongside engineering teams. Now I'm learning to build the systems behind those commercial processes myself — from CRM workflows and lead qualification to authenticated APIs, backend services and event-driven integrations.

MBA, TIAS School for Business and Society, Netherlands. Based in India, with international experience across Europe and India.

[LinkedIn](https://www.linkedin.com/in/kartikeyjain94/) · [Engineering portfolio](https://github.com/kartikeyj94-maker/builder-track-2027) · [Learning log](https://github.com/kartikeyj94-maker/builder-track-2027/blob/main/LEARNING_LOG.md)

---

## Commercial impact

| Experience | Business outcome |
|---|---|
| Strategic partnerships — Orange Health Labs | Managed a **$1.8M+ partner portfolio** across 50+ strategic accounts, including Amazon, Tata MD and Ultrahuman. |
| API-enabled operations | Collaborated with engineering to automate approximately 90% of 15,000 monthly partner orders, reducing operational errors from around 30% to below 1%. |
| GTM and RevOps consulting | Built commercial workflows using Clay, HubSpot and AI-assisted automation; experience in ICP research, pipeline management and founder-led GTM execution. |

My approach: start with the business problem, understand the customer journey, then build, test and measure the right technical solution.

## What I build

- **GTM systems:** Account research, ICP scoring, buying-signal research, enrichment, lead qualification and routing.
- **Revenue infrastructure:** CRM integrations, data validation, deduplication, contact sync and human-review workflows.
- **Technical delivery:** REST APIs, webhooks, authentication, SQL-backed persistence, API testing and customer onboarding prototypes.
- **AI-assisted workflows:** Structured research, Claygent, development with coding assistants and defensible automation.

---

## Featured projects

### 01 — GTM Intelligence & CRM Integration Engine

**Clay · n8n · HubSpot · Python · FastAPI · Cloudflare Tunnel · SQLite**

An integrated GTM engine for validating prospect data, preparing CRM contact previews and routing records that need more evidence or human review.

[![Watch the GTM Intelligence Engine portfolio demo](https://img.youtube.com/vi/d0H2qNCnqWk/mqdefault.jpg)](https://youtu.be/d0H2qNCnqWk)

[Watch the narrated GTM pipeline demo (2:38)](https://youtu.be/d0H2qNCnqWk) — Clay → n8n → FastAPI → SQLite, with qualification safeguards, duplicate prevention and zero CRM writes in this synthetic-data development demonstration.

```mermaid
flowchart LR
    A[Clay] --> B[n8n]
    B --> C[Cloudflare Tunnel]
    C --> D[FastAPI]
    D --> E[Validation & qualification]
    E --> F[SQLite review queue]
```

- Personally operated a live, authenticated Clay → n8n → FastAPI → SQLite workflow using synthetic contacts.
- Implemented strict Pydantic schema validation, independent authentication credentials, explicit checkbox normalization and evidence-aware qualification.
- Verified duplicate protection with SHA-256 snapshot fingerprints, unique database IDs and persistence across server restarts.
- Validated Clay REST and CLI/OAuth connectivity, HubSpot REST retrieval and approval-gated contact synchronization through a separate test-portal writer.
- Created and verified three approved synthetic contacts in a designated HubSpot test portal; duplicate and unverified contacts were blocked in sync tests.
- **32 new webhook and queue tests; 502 passing learning-suite tests** after PR #34. PR and post-merge CI passed.

[Source code](https://github.com/kartikeyj94-maker/builder-track-2027/tree/main/learning/crm-integrations) · [Live API validation](https://github.com/kartikeyj94-maker/builder-track-2027/pull/31) · [Test contact creation](https://github.com/kartikeyj94-maker/builder-track-2027/pull/32) · [Clay-to-HubSpot sync](https://github.com/kartikeyj94-maker/builder-track-2027/pull/33) · [Event-driven pipeline](https://github.com/kartikeyj94-maker/builder-track-2027/pull/34)

*Scope: live development testing over a temporary HTTPS tunnel, not production hosting. The event-driven flow executes zero CRM writes; the separate approved contact writer is restricted to synthetic records in a test portal. Full company enrichment, permanent deployment and automated review resolution remain future work.*

### 02 — Customer Onboarding & Health Engine

**FastAPI · Pydantic · Python · CRM webhooks · Customer Success**

A backend prototype that transforms simulated CRM deal closures into onboarding plans, customer health scores, prioritized CSM actions and portfolio intelligence.

- **10 REST endpoints and 208 passing standalone CI tests.**
- Authenticated simulated webhooks, idempotent event handling and atomic persistence.
- Customer risk classification, task orchestration and contract-value reporting.
- Personally operated a six-scene product demonstration using fictional customer data.

[Repository](https://github.com/kartikeyj94-maker/customer-onboarding-engine) · [Case study](https://github.com/kartikeyj94-maker/customer-onboarding-engine/blob/main/CASE_STUDY.md) · [Architecture](https://github.com/kartikeyj94-maker/customer-onboarding-engine/blob/main/docs/ARCHITECTURE.md) · [Demo](https://github.com/kartikeyj94-maker/customer-onboarding-engine/blob/main/DEMO.md) · [API evidence](https://github.com/kartikeyj94-maker/customer-onboarding-engine/blob/main/docs/assets/swagger-api.png)

### 03 — Open-source B2B ICP Lead Scorer

**Python · Configurable scoring · CSV · Data quality**

A reusable weighted-scoring utility for B2B qualification, batch processing, missing-data detection and priority classification. **25 locally passing tests; MIT licensed.**

[Repository](https://github.com/kartikeyj94-maker/b2b-icp-lead-scorer)

### Additional RevOps and GTM projects

| Project | Business problem addressed |
|---|---|
| [CRM Intelligence Assistant](https://github.com/kartikeyj94-maker/builder-track-2027/blob/main/learning/CRM_INTELLIGENCE_README.md) | Inconsistent CRM data, duplicate records, missing ownership and operational reporting |
| [Signal-Based GTM Engine](https://github.com/kartikeyj94-maker/builder-track-2027/tree/main/signal-gtm-engine) | Account prioritization using Claygent research, buying signals and a 20-company research experiment |
| [Enterprise CRM Transformation](https://github.com/kartikeyj94-maker/builder-track-2027/blob/main/learning/hubspot-ai/30-day-crm-audit-rebuild.md) | CRM governance, lifecycle workflows, adoption and a 30-day audit/rebuild proposal |

---

## Technical toolkit

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-336791)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![Pydantic](https://img.shields.io/badge/Pydantic-E92063)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)
![HubSpot](https://img.shields.io/badge/HubSpot-FF7A59?logo=hubspot&logoColor=white)
![Salesforce](https://img.shields.io/badge/Salesforce-00A1E0?logo=salesforce&logoColor=white)
![Clay](https://img.shields.io/badge/Clay-7655D6)
![n8n](https://img.shields.io/badge/n8n-EA4B71?logo=n8n&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare_Tunnel-F38020?logo=cloudflare&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-FF6C37?logo=postman&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=githubactions&logoColor=white)
![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?logo=pytest&logoColor=white)

| Domain | Tools and practices applied or explored |
|---|---|
| **GTM & RevOps** | Clay, Claygent, HubSpot CRM, Salesforce, n8n, ICP scoring, enrichment, lifecycle management, CRM governance |
| **API & backend engineering** | Python, JavaScript, FastAPI, Pydantic, Uvicorn, requests, REST APIs, HTTP, JSON, webhooks |
| **Data & storage** | SQL, SQLite, CSV, data normalization, schema validation, field mapping, duplicate detection, SHA-256 snapshot fingerprints |
| **Integration & networking** | Cloudflare Quick Tunnel, HTTPS, localhost services, Clay CLI, OAuth, header authentication |
| **API testing & security** | Postman, Postman Vault, curl, Swagger/OpenAPI, macOS Keychain, credential isolation, dry-run safeguards |
| **Development & reliability** | Git, GitHub, feature branches, PRs, GitHub Actions, Pytest, mocked integrations, regression testing, idempotency |
| **AI-assisted building** | Cursor, Claude Code, ChatGPT, Claygent; structured research, debugging, documentation and code review |

---

## Engineering evidence

[![Builder Track CI](https://github.com/kartikeyj94-maker/builder-track-2027/actions/workflows/python-tests.yml/badge.svg?branch=main)](https://github.com/kartikeyj94-maker/builder-track-2027/actions/workflows/python-tests.yml)
[![Onboarding Engine CI](https://github.com/kartikeyj94-maker/customer-onboarding-engine/actions/workflows/tests.yml/badge.svg?branch=main)](https://github.com/kartikeyj94-maker/customer-onboarding-engine/actions/workflows/tests.yml)

| Milestone | Verified evidence |
|---|---|
| Learning regression suite | **502 passing tests** locally on December 27, 2026 (`python -m pytest learning -q`) |
| Event-driven GTM review | **26 webhook API tests + 6 SQLite queue tests**, included in the 502 |
| Live integration | Clay REST/CLI, HubSpot REST and n8n cloud → temporary HTTPS tunnel → local FastAPI |
| Reliability | Repeated identical submissions created one queue record; persistence verified after server restart |
| CI/CD | [PR #34 merged](https://github.com/kartikeyj94-maker/builder-track-2027/pull/34) and [post-merge CI passed](https://github.com/kartikeyj94-maker/builder-track-2027/actions/runs/52125974524) |
| Standalone onboarding engine | **208 passing CI tests**, reported separately |

Test counts describe different suites and are not added together.

## Building in public

I'm following a structured **450-hour Builder Track** across revenue engineering, AI delivery and B2B product development.

My current focus is backend foundations, CRM integration, API reliability and commercial automation. Next: programmatic LLM integration, structured outputs, tool calling, evaluations and cloud deployment.

I use AI coding assistants as development collaborators, while building independent understanding through debugging, tests and assessment. These are guided portfolio prototypes, not claims of production software engineering or autonomous AI deployment. Professional business outcomes are separate from the learning projects.

---

## Let's build something useful

I'm interested in roles and projects where commercial judgment, customer empathy and technical execution meet:

**GTM Engineer · RevOps / Revenue Systems · Technical Implementation · AI Solutions & Deployment**

I enjoy taking an ambiguous business problem, working with commercial and technical teams, and helping turn it into a system that customers can actually use.

[Connect with me on LinkedIn](https://www.linkedin.com/in/kartikeyjain94/) · [Browse my projects](https://github.com/kartikeyj94-maker?tab=repositories)
