# Hi, I'm Kartikey Jain

**Commercial operator who builds | GTM Engineering · Revenue Operations · AI & Technical Delivery**

I come from enterprise sales, strategic partnerships and revenue operations. After years of working with customers, negotiating partnerships and coordinating integrations, I wanted to build the systems behind those commercial processes myself.

I'm an MBA graduate from TIAS School for Business and Society, Netherlands, currently building practical software at the intersection of GTM, customer deployment and B2B product development.

[LinkedIn](https://www.linkedin.com/in/kartikeyjain94/) · [Engineering portfolio](https://github.com/kartikeyj94-maker/builder-track-2027) · [Learning log](https://github.com/kartikeyj94-maker/builder-track-2027/blob/main/LEARNING_LOG.md)

## Commercial experience

- Managed a **$1.8M+ partner portfolio across 50+ strategic accounts** at Orange Health Labs, including Amazon, Tata MD, Fortis and Ultrahuman.
- Helped automate approximately **90% of 15,000 monthly partner orders** through API-enabled workflows, reducing operational errors from around 30% to below 1%.
- Experienced in enterprise acquisition, partner growth, customer onboarding, revenue forecasting, CRM automation and cross-functional delivery.

## Selected engineering projects

### 1. GTM Intelligence & CRM Integration Engine

[Source code and documentation](https://github.com/kartikeyj94-maker/builder-track-2027/tree/main/learning/crm-integrations) · [Event-driven pipeline PR #34](https://github.com/kartikeyj94-maker/builder-track-2027/pull/34)

An event-driven GTM prototype connecting Clay, n8n and a Python/FastAPI backend through a temporary Cloudflare HTTPS tunnel, with a persistent SQLite review queue.

- Personally operated a live Clay → n8n → FastAPI → SQLite integration using synthetic contacts.
- Implemented separate webhook credentials, strict Pydantic validation, contact approval checks and evidence-based manual-review routing.
- Verified snapshot-based deduplication and database persistence across application restarts.
- Validated live Clay REST authentication and HubSpot API retrieval; separately created and verified three approved synthetic contacts in a designated HubSpot test portal.
- **32 new automated tests** for webhook and review-queue behaviour; **502 passing learning-suite tests** after merging PR #34.

The event-driven workflow is dry-run only: no CRM writes, no fabricated company evidence and no permanent production deployment. The separate contact-writer demonstration is restricted to synthetic contacts in a test portal.

### 2. Customer Onboarding & Health Engine

[Standalone product](https://github.com/kartikeyj94-maker/customer-onboarding-engine) · [Case study](https://github.com/kartikeyj94-maker/customer-onboarding-engine/blob/main/CASE_STUDY.md) · [Architecture](https://github.com/kartikeyj94-maker/customer-onboarding-engine/blob/main/docs/ARCHITECTURE.md) · [Demo](https://github.com/kartikeyj94-maker/customer-onboarding-engine/blob/main/DEMO.md)

A FastAPI prototype turning simulated CRM deal closures into onboarding plans, explainable health scores, prioritised CSM actions and portfolio intelligence.

- **10 REST endpoints and 208 passing standalone CI tests.**
- Authenticated simulated webhooks, idempotency, input validation and atomic persistence.
- Personally operated six-scene product demonstration using fictional customers.

[Swagger and API evidence](https://github.com/kartikeyj94-maker/customer-onboarding-engine/blob/main/docs/assets/swagger-api.png) · [Portfolio API output](https://github.com/kartikeyj94-maker/customer-onboarding-engine/blob/main/docs/assets/portfolio-summary.png)

### 3. Open-source B2B ICP Lead Scorer

[Repository](https://github.com/kartikeyj94-maker/b2b-icp-lead-scorer)

A configurable lead qualification utility with weighted scoring, CSV batch processing and missing-data detection. **25 locally passing tests**, MIT licensed.

### More experiments

| Project | Focus |
|---|---|
| [CRM Intelligence Assistant](https://github.com/kartikeyj94-maker/builder-track-2027/blob/main/learning/CRM_INTELLIGENCE_README.md) | CRM validation, deduplication, domain normalisation and operational reporting |
| [Signal-Based GTM Engine](https://github.com/kartikeyj94-maker/builder-track-2027/tree/main/signal-gtm-engine) | Claygent research, buying signals and a 20-company qualification experiment |
| [Enterprise CRM Transformation](https://github.com/kartikeyj94-maker/builder-track-2027/blob/main/learning/hubspot-ai/30-day-crm-audit-rebuild.md) | CRM governance, adoption and implementation planning |

## Engineering evidence

[![Builder Track CI](https://github.com/kartikeyj94-maker/builder-track-2027/actions/workflows/python-tests.yml/badge.svg?branch=main)](https://github.com/kartikeyj94-maker/builder-track-2027/actions/workflows/python-tests.yml)
[![Standalone onboarding CI](https://github.com/kartikeyj94-maker/customer-onboarding-engine/actions/workflows/tests.yml/badge.svg?branch=main)](https://github.com/kartikeyj94-maker/customer-onboarding-engine/actions/workflows/tests.yml)

| Builder Track milestone | Evidence as of December 27, 2026 |
|---|---|
| Learning regression suite | **502 passed** locally (`python -m pytest learning -q`) |
| New webhook and queue tests | **32** (included in 502) |
| External platforms | HubSpot REST API, Clay REST/CLI and n8n cloud |
| Live event-driven demo | Authenticated HTTPS ingestion, validation and SQLite persistence |
| Continuous integration | [PR #34](https://github.com/kartikeyj94-maker/builder-track-2027/pull/34) and [post-merge CI passed](https://github.com/kartikeyj94-maker/builder-track-2027/actions/runs/52125974524) |

The learning-suite count is reported separately from standalone project tests; counts are not combined.

## Toolkit

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![HubSpot](https://img.shields.io/badge/HubSpot-FF7A59?logo=hubspot&logoColor=white)
![Clay](https://img.shields.io/badge/Clay-7655D6)
![Postman](https://img.shields.io/badge/Postman-FF6C37?logo=postman&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=githubactions&logoColor=white)

**Engineering:** Python, SQL, JavaScript, FastAPI, Pydantic, REST APIs, webhooks, OAuth, JSON, SQLite, Pytest, Git and GitHub Actions.

**GTM systems:** HubSpot, Salesforce, Clay, n8n, CRM automation, lead qualification and customer lifecycle operations.

**Development workflow:** Cursor, Claude Code, AI-assisted development, regression testing and documented code reviews.

## Building in public

I'm following a structured 450-hour Builder Track across revenue engineering, enterprise AI delivery and B2B product development. My next areas of focus are LLM-powered workflows, tool calling, evaluations and cloud deployment.

These are guided, AI-assisted learning prototypes, not production deployments. I distinguish live platform connectivity from simulated workflows and automated test evidence from independent coding proficiency. Professional outcomes above are separate from portfolio experiments.

I'm open to opportunities in **GTM Engineering, RevOps, Deployment Strategy, AI Solutions and Technical Implementation**, especially with teams building from zero to one.

[Let's connect on LinkedIn](https://www.linkedin.com/in/kartikeyjain94/)
