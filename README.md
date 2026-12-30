# Hi, I'm Kartikey Jain 👋

### Commercial operator who builds.

**GTM Engineering · Revenue Operations · AI Solutions & Deployment · Technical Implementation**

I turn commercial problems into testable systems — connecting CRM data, qualification logic, APIs and human workflows.

My background is six-plus years in enterprise partnerships, sales, revenue operations and customer success, with an MBA from TIAS School for Business and Society in the Netherlands. I've worked alongside engineering teams to scale real business operations. Now I'm building the technical layer myself, combining commercial judgement with AI-assisted software development.

[LinkedIn](https://www.linkedin.com/in/kartikeyjain94/) · [Engineering portfolio](https://github.com/kartikeyj94-maker/builder-track-2027) · [Learning log](https://github.com/kartikeyj94-maker/builder-track-2027/blob/main/LEARNING_LOG.md)

---

## From commercial execution to technical delivery

| Business experience | What I've done |
|---|---|
| Strategic partnerships | Managed a **$1.8M+ partner portfolio** across 50+ strategic accounts at Orange Health Labs, including Amazon, Tata MD and Ultrahuman. |
| API-enabled operations | Collaborated with engineering to automate approximately **90% of 15,000 monthly diagnostic orders**, reducing processing errors from around 30% to below 1%. |
| GTM & RevOps consulting | Built HubSpot and Clay workflows, researched target accounts, and supported commercial execution for startups across Europe and India. |

The projects below are personal development prototypes inspired by these experiences. Their synthetic demo results are not customer outcomes.

---

## Featured projects

### 01 — RevOps Automation Engine
**CRM Intelligence Assistant · v1.0 release candidate**

Python · FastAPI · Pydantic · Salesforce REST · SQL · SQLite

**Problem:** Incomplete, duplicate and inconsistent CRM records make qualification, reporting and automation unreliable.

**What I built**
- Configurable lead qualification, Unicode-aware deduplication, domain normalisation and CSV validation.
- CRM hygiene reporting for ownership, follow-ups and required-field completeness.
- A read-only CRM summary API with validated inputs, typed responses and safe error handling.
- Salesforce Developer Edition extraction and SQLite synchronisation; SQL analytics for overdue opportunities and pipeline concentration.
- Safe CRM contact-update previews with explicit approval, conflict protection and mock PATCH/read-back verification.

**Demonstrated:** 71 Salesforce development-org records persisted; repeat synchronisation maintained record counts. A separate synthetic CRM demo processed seven leads into four unique valid records, three of them priority, and reproduced HTTP 200 and 422.

[Project case study & quickstart](https://github.com/kartikeyj94-maker/builder-track-2027/blob/main/learning/CRM_INTELLIGENCE_README.md) · [Integration evidence](https://github.com/kartikeyj94-maker/builder-track-2027/tree/main/learning/crm-integrations) · [Latest regression fix](https://github.com/kartikeyj94-maker/builder-track-2027/pull/45)

**Reusable companion tool:** [CRM Revenue Leak Auditor](https://github.com/kartikeyj94-maker/crm-revenue-leak-auditor) — a read-only Python auditing engine for missing ownership, duplicates, stalled opportunities and flagged pipeline value. Its standalone README documents 664 local passing tests and 99.90% statement coverage.

### 02 — AI Lead Qualification & Routing Agent
**Deterministic foundation today; LLM agent layer next**

Clay · n8n · HubSpot · Python · FastAPI · SQLite · Postman

**Problem:** Prospect research, CRM data and enrichment live in separate tools. Fit alone does not establish readiness or permission to contact.

[![Watch the narrated GTM review pipeline demo](https://img.youtube.com/vi/d0H2qNCnqWk/mqdefault.jpg)](https://youtu.be/d0H2qNCnqWk)

[Watch the end-to-end demo (2:38)](https://youtu.be/d0H2qNCnqWk)

- Personally operated a live development Clay → n8n → FastAPI → SQLite pipeline using synthetic contacts and a temporary HTTPS tunnel.
- Implemented strict validation, authenticated intake, missing-evidence review routing and SHA-256 snapshot deduplication.
- Verified persistence across restarts and repeated submissions. No CRM writes occurred in the webhook demonstration.
- Built a separate signal-led campaign lab: five synthetic prospects, two evidence-grounded drafts, duplicate/DNC suppression, simulated waterfall enrichment and a manual approval gate. No emails sent.

[Integration engine](https://github.com/kartikeyj94-maker/builder-track-2027/tree/main/learning/crm-integrations) · [Webhook implementation PR](https://github.com/kartikeyj94-maker/builder-track-2027/pull/34) · [Signal-based GTM lab](https://github.com/kartikeyj94-maker/builder-track-2027/tree/main/signal-gtm-engine) · [Campaign case study (release candidate)](https://github.com/kartikeyj94-maker/builder-track-2027/blob/f808f1381daa95edc581544e9f1c04306ede1ddc/learning/CLAY_SIGNAL_LED_CASE_STUDY.md)

**Reusable companion tool:** [B2B ICP & Lead Qualification Engine](https://github.com/kartikeyj94-maker/b2b-icp-lead-scorer) — configurable scoring and batch qualification; MIT-licensed, v0.2.0 beta, with a documented 25-test local baseline.

*Next: structured LLM outputs, tool calling, grounded retrieval, labelled evaluations and cost/latency measurement. The current scoring and routing are deterministic.*

### 03 — Enterprise CRM Onboarding & AI Transformation
**Customer Onboarding & Health Engine + CRM governance design**

FastAPI · Pydantic · HMAC · HubSpot · Product discovery

**Problem:** Manual sales-to-CS handovers, inconsistent onboarding and poor visibility into customer risk create avoidable revenue exposure.

[![Watch the Customer Onboarding & Health Engine demo](https://img.youtube.com/vi/JEsjmXLZdqk/mqdefault.jpg)](https://youtu.be/JEsjmXLZdqk)

[Watch the product demo (4:36)](https://youtu.be/JEsjmXLZdqk)

- Built a local service with 10 REST endpoints, explainable customer health scores, onboarding task plans and prioritised CSM actions.
- Verified signed simulated CRM events, idempotency, concurrent duplicate handling and atomic persistence.
- Demonstrated three fictional accounts representing $144k in contract value, with $36k flagged at risk.
- Documented a CRM transformation approach: completeness checks, human approval for sensitive fields, evidence-backed proposals and stale-state protection requirements, informed by two reported discovery conversations.

[Standalone onboarding repository](https://github.com/kartikeyj94-maker/customer-onboarding-engine) · [Architecture](https://github.com/kartikeyj94-maker/customer-onboarding-engine/blob/main/docs/ARCHITECTURE.md) · [CRM process redesign](https://github.com/kartikeyj94-maker/builder-track-2027/blob/main/learning/crm-process-redesign.md)

The onboarding service has a documented **208 passing standalone CI tests**. The broader governance workflow is a design proposal, not a deployed production approval system.

---

## Engineering evidence

**Checkpoint: December 30, 2026**

[![Builder Track CI](https://github.com/kartikeyj94-maker/builder-track-2027/actions/workflows/python-tests.yml/badge.svg?branch=main)](https://github.com/kartikeyj94-maker/builder-track-2027/actions/workflows/python-tests.yml)
[![Onboarding Engine CI](https://github.com/kartikeyj94-maker/customer-onboarding-engine/actions/workflows/tests.yml/badge.svg?branch=main)](https://github.com/kartikeyj94-maker/customer-onboarding-engine/actions/workflows/tests.yml)

| Scope | Verification |
|---|---|
| Builder Track learning suite | **605 passing local regression tests** |
| Original ICP scoring prototype | **20 passing local tests**, run separately |
| Builder Track CI | [Passing Python, onboarding and JavaScript jobs](https://github.com/kartikeyj94-maker/builder-track-2027/actions/runs/52801861875) on the documentation release branch |
| Standalone onboarding engine | [208 passing CI tests](https://github.com/kartikeyj94-maker/customer-onboarding-engine/actions/runs/47954628518) |
| Standalone ICP scorer | [25-test local baseline](https://github.com/kartikeyj94-maker/b2b-icp-lead-scorer) |
| Standalone revenue leak auditor | [664 local tests and 99.90% statement coverage](https://github.com/kartikeyj94-maker/crm-revenue-leak-auditor) as documented in that repository |

These counts have different scopes and may overlap in implementation history; they are not summed into one test total. The learning suite had two existing dependency deprecation warnings. GitHub Actions runs selected suites rather than every local learning test.

## Technical toolkit

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-336791)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![HubSpot](https://img.shields.io/badge/HubSpot-FF7A59?logo=hubspot&logoColor=white)
![Salesforce](https://img.shields.io/badge/Salesforce-00A1E0?logo=salesforce&logoColor=white)
![Clay](https://img.shields.io/badge/Clay-7655D6)
![n8n](https://img.shields.io/badge/n8n-EA4B71?logo=n8n&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-FF6C37?logo=postman&logoColor=white)
![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?logo=pytest&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=githubactions&logoColor=white)

| Area | Applied tools and practices |
|---|---|
| Revenue systems | ICP design, signal-based qualification, CRM hygiene, workflow routing, customer onboarding |
| Backend & integration | Python, FastAPI, Pydantic, REST, OAuth, webhooks, HMAC, Postman |
| Data engineering foundations | SQL, SQLite, CSV, JSON, normalisation, schema validation, transactional upserts |
| Reliability & governance | Pytest, GitHub Actions, mocks, idempotency, read-only access, dry-run previews, approval and review |
| Product & delivery | PRDs, discovery, process redesign, implementation planning, adoption metrics and pilot design |
| AI-assisted development | Cursor, Claude Code, ChatGPT and Claygent |

---

## Building in public · Builder Track 2027

I'm following a structured **450-hour curriculum** across revenue engineering, applied AI and enterprise implementation.

**Current focus:** reliable CRM integrations, data quality, commercial automation and backend foundations.

**Coming next:** LLM integration, schema-constrained outputs, tool calling, RAG, evaluations, model selection, observability, cloud deployment and enterprise AI adoption.

I document my work through pull requests, reproducible examples, case studies and independent learning assessments. I use AI coding assistants as collaborators and distinguish guided development from independent proficiency. These are local or controlled development prototypes; I do not claim production deployment, autonomous sales agents or measured customer ROI.

[Explore the engineering portfolio](https://github.com/kartikeyj94-maker/builder-track-2027)

---

## 🎉 Beyond the keyboard

Life isn't all APIs, pull requests and CRM records.

- 🃏 **Poker & investing** — playing the long game, making decisions under uncertainty.
- 🧠 **Pub quizzes & board games** — usually the quizmaster, always curious.
- 🎾 **Padel & Pickleball** — a good excuse to get away from my laptop.
- ⚽ **Manchester United & Formula 1** 🏎️ — a weekly exercise in patience and a love of race strategy.
- 🎭 **Improv** — because not everything needs a playbook.
- 🌍 **Solo travel & community** — exploring new places and giving back, including volunteering in the Netherlands.

### 📚 Currently reading

- ☕ ***Tuesdays with Morrie*** — Mitch Albom. A reminder of what matters beyond work.
- 🎲 ***Fooled by Randomness*** — Nassim Nicholas Taleb. Luck, probability and why outcomes don't always reflect good decisions.

---

## Let's build something useful

I'm interested in **GTM Engineering, RevOps / Revenue Systems, AI Solutions & Deployment and Technical Implementation** roles where I can bridge commercial needs, product thinking and engineering delivery.

Based in India, with experience across Europe and India; open to working with international teams.

[Connect on LinkedIn](https://www.linkedin.com/in/kartikeyjain94/) · [Browse repositories](https://github.com/kartikeyj94-maker?tab=repositories)

**Commercial operator. Technical builder. Continuous learner.**
