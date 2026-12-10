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

[Source code and documentation](https://github.com/kartikeyj94-maker/builder-track-2027/tree/main/learning/crm-integrations) · [Integration PR](https://github.com/kartikeyj94-maker/builder-track-2027/pull/18) · [Reliability fixes](https://github.com/kartikeyj94-maker/builder-track-2027/pull/19)

Connects HubSpot CRM and Clay company intelligence to a reusable, configuration-driven ICP qualification pipeline.

- Live HubSpot REST API company retrieval and Clay CLI/OAuth connectivity.
- Python data normalisation, evidence-based scoring and manual-review routing.
- Dry-run CRM update previews that withhold scores when evidence is incomplete.
- **162 passing integration regression tests**; all three CI jobs passed.

Live connectivity was verified separately from the offline end-to-end demo. CRM writes are disabled; direct Clay REST authentication remains unresolved.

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

| Builder Track milestone | Evidence as of December 11, 2026 |
|---|---|
| Cumulative Python tests | **478** locally verified across repository suites |
| CRM integration tests | **162** (included in 478) |
| External platforms | HubSpot REST API and Clay CLI/OAuth |
| Continuous integration | [Three jobs passed](https://github.com/kartikeyj94-maker/builder-track-2027/actions/runs/48641438226) |

Standalone test counts are reported separately and are not added to the Builder Track total.

## Toolkit

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![HubSpot](https://img.shields.io/badge/HubSpot-FF7A59?logo=hubspot&logoColor=white)
![Clay](https://img.shields.io/badge/Clay-7655D6)
![Postman](https://img.shields.io/badge/Postman-FF6C37?logo=postman&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=githubactions&logoColor=white)

**Engineering:** Python, SQL, JavaScript, FastAPI, Pydantic, REST APIs, webhooks, OAuth, JSON, Pytest, Git and GitHub Actions.

**GTM systems:** HubSpot, Salesforce, Clay, n8n, CRM automation, lead qualification and customer lifecycle operations.

**Development workflow:** Cursor, Claude Code, AI-assisted development, regression testing and documented code reviews.

## Building in public

I'm following a structured 450-hour Builder Track across revenue engineering, enterprise AI delivery and B2B product development. My next areas of focus are LLM-powered workflows, tool calling, evaluations and cloud deployment.

These are guided, AI-assisted learning prototypes, not production deployments. I distinguish live platform connectivity from simulated workflows and automated test evidence from independent coding proficiency. Professional outcomes above are separate from portfolio experiments.

I'm open to opportunities in **GTM Engineering, RevOps, Deployment Strategy, AI Solutions and Technical Implementation**, especially with teams building from zero to one.

[Let's connect on LinkedIn](https://www.linkedin.com/in/kartikeyjain94/)
