# Memory Bank — Brasaland AI Engineering Project

## Purpose

This folder contains curated documentation that captures the **essential context** for the Brasaland AI Engineering project. Use it as the **single source of truth** when:
- Onboarding a new team member
- Reviewing strategic decisions or priorities
- Deciding where code should live (which folder)
- Aligning with stakeholders on what's been built and what's next
- Troubleshooting architectural questions

---

## Quick Navigation

| Document | Purpose | Audience |
| --- | --- | --- |
| **[`projectbrief.md`](./projectbrief.md)** | Business problem, objectives, success criteria | PMs, stakeholders, all engineers (context) |
| **[`techContext.md`](./techContext.md)** | Tech stack, architecture decisions, constraints | Engineers, architects, tech leads |
| **[`progress.md`](./progress.md)** | Current state, roadmap, blockers, next steps | PMs, engineers, leadership |

---

## The Brasaland Story (TL;DR)

**Who:** Brasaland is a 14-location grilled food restaurant chain (Colombia + Florida) with 115 people, $6M revenue, and a loyal customer base.

**Problem:** They operate a multi-country business using single-restaurant tools → no real-time visibility, fragmented operations, no customer data, legacy processes.

**Solution:** Build Brasaland Digital — a unified platform for sales, operations, customers, suppliers, and people. Enable data-driven decisions and automation without losing what makes Brasaland good.

**Your Role:** You are part of the team building this platform from near-zero.

---

## What to Read First

### If You're New to the Project:
1. Start: **[`projectbrief.md`](./projectbrief.md)** (10 min) — understand the business problem
2. Then: **[`techContext.md`](./techContext.md)** (10 min) — learn the tech stack & architecture
3. Finally: **[`progress.md`](./progress.md)** (10 min) — see where we are and what's next

### If You're Joining a Specific Team:

- **Frontend Engineer?** → [`projectbrief.md`](./projectbrief.md) + [`techContext.md`](./techContext.md) (UI/Frontend section)
- **Backend Engineer?** → All three documents, focus on API & Database sections in [`techContext.md`](./techContext.md)
- **Data/ML Engineer?** → [`projectbrief.md`](./projectbrief.md) + Data sections in [`techContext.md`](./techContext.md) + [`progress.md`](./progress.md)
- **AI/Agent Specialist?** → Agents section in [`techContext.md`](./techContext.md) + [`progress.md`](./progress.md) Phase 3
- **DevOps/Infrastructure?** → Infrastructure & Deployment in [`techContext.md`](./techContext.md) + [`progress.md`](./progress.md)
- **Product/PM?** → [`projectbrief.md`](./projectbrief.md) (priority) + Roadmap in [`progress.md`](./progress.md)

### If You're Making a Decision:

- **"Where should I put this code?"** → See "Where to Put This" table in root [`README.md`](../README.md)
- **"What tech should we use?"** → Check "Technology Decisions Pending" table in [`techContext.md`](./techContext.md)
- **"Are we on track?"** → Review metrics in [`progress.md`](./progress.md)
- **"Why did we design it this way?"** → Read the "Architectural Decisions" section in [`techContext.md`](./techContext.md)

---

## Key Facts at a Glance

### Business

| Fact | Value |
| --- | --- |
| **Company** | Brasaland (restaurant chain) |
| **Locations** | 14 (Colombia + Florida) |
| **Employees** | 115 |
| **Revenue (annual)** | ~$6 million |
| **Main Problem** | No visibility, fragmented operations, no customer data |
| **Main Solution** | Brasaland Digital platform (unified data, dashboards, automation, AI) |
| **Urgency** | Competitors gaining ground; must move quickly but sustainably |
| **Stakeholders** | CEO (Mariana), operations (Felipe), marketing (Camila), HR (Ashley), training (Jake), tech (Nicolás) |

### Technology

| Aspect | Decision |
| --- | --- |
| **Language** | Python 3.12 (backend/data) + JavaScript/TypeScript (frontend) |
| **Backend Framework** | FastAPI (one centralized API, not microservices early) |
| **Frontend** | HTML/Tailwind CSS (website), TBD (mobile app — React Native or Flutter) |
| **Database** | TBD (PostgreSQL recommended) |
| **AI/LLMs** | TBD (OpenAI, Anthropic, or open-source) |
| **Data Pipeline** | Python + pandas, TBD (dbt or Airflow) |
| **Bilingual** | Spanish/English from day one |
| **Multi-currency** | COP (Colombian Pesos) & USD (US Dollars) |
| **Cloud** | TBD (AWS, GCP, or Azure) |
| **Deployment** | Docker + CI/CD (GitHub Actions likely) |

### Project Phases

| Phase | Timeline | Focus |
| --- | --- | --- |
| **Phase 1: Foundation** | Weeks 1–4 | Database, API, real-time sales dashboard |
| **Phase 2: Operations** | Weeks 5–10 | Loyalty app, menu system, location dashboards, pipelines |
| **Phase 3: AI Agents** | Weeks 11–16 | Executive assistant, support, forecasting, onboarding, procurement agents |
| **Phase 4: Workflows** | Weeks 17–20 | Automation, alerts, reports, notifications |
| **Phase 5: Scale & Polish** | Weeks 21–24 | Multi-location rollout, security, performance, adoption |

---

## Organizational Map

### Brasaland Leadership

| Role | Name | Location | Mandate |
| --- | --- | --- | --- |
| CEO | Mariana Restrepo | Medellín | Executive strategy, two-country growth, board alignment |
| CTO | Nicolás Park | Medellín | Tech strategy, Brasaland Digital team, infrastructure |

### Department Heads (Primary Users)

| Department | Lead | Location | Need |
| --- | --- | --- | --- |
| Restaurant Operations | Felipe Guerrero | Medellín | Real-time sales, smart ordering, operation alerts |
| Procurement & Suppliers | Lucía Fernández | Medellín | Supplier dashboard, price tracking, consolidated purchasing |
| Marketing & Digital | Camila Ospina | Medellín | Loyalty app, customer CRM, personalization |
| People & Culture | Ashley Turner | Miami | HR portal, onboarding automation, KPI dashboards |
| Training & Quality | Jake Morrison | Miami | Recipe database, training platform, multilingual updates |

---

## Monorepo Folder Guide

```text
Root of project: /workspaces/ilanmogy-monorepo-brasaland/

uis/              ← User interfaces (website, mobile app, dashboards)
services/         ← Central FastAPI backend API
data/             ← Data pipelines, raw/processed datasets, evaluation
  ├── raw/        ← Source data (POS exports, etc.)
  ├── pipelines/  ← ETL/ELT scripts
  ├── process/    ← Clean output tables
  └── eval/       ← Test/evaluation datasets
agents/           ← AI agents (executive assistant, support, etc.)
skills/           ← Reusable agent capabilities (data-analysis, research, code-review)
mcps/             ← MCP servers for agent tool access
workflows/        ← n8n/Make automation flows
packages/         ← Shared libraries (@repo/shared-types, etc.)
shared/           ← Schemas, templates, loose assets
docs/             ← Architecture, ADRs, operational guides
infra/            ← Docker, Terraform, deployment config
scripts/          ← One-off helper scripts
internal/         ← Internal CLIs and dev tools
memory-bank/      ← 👈 You are here (strategic context & decisions)
```

**Rule:** Each folder has a **single responsibility**. If you're unsure where code belongs, check `README.md` in the folder and the decision table in root `README.md`.

---

## Critical Success Factors

1. **Bilingual (ES/EN) from day one** — Not an afterthought
2. **Data-driven** — Raw data flows through pipelines; services read clean data
3. **Centralized architecture** — One FastAPI API (not fragmented microservices early)
4. **Incremental rollout** — Pilot with 3–5 locations first, then scale to all 14
5. **Stakeholder alignment** — Weekly demos to show progress; monthly formal reviews
6. **User adoption** — Training, support, and feedback loops matter as much as code

---

## Communication Channels

- **Daily:** Slack/Discord for quick questions
- **Weekly:** Progress summary shared with team
- **Bi-weekly:** Sync with CTO and product leads
- **Monthly:** Formal demo + retrospective with all stakeholders
- **Quarterly:** Strategic review and roadmap refresh

---

## Getting Help

**Questions about the business?**
→ See **[`projectbrief.md`](./projectbrief.md)** or ask product/PM team

**Questions about the tech or architecture?**
→ See **[`techContext.md`](./techContext.md)** or ask CTO/tech leads

**Questions about priorities or what's next?**
→ See **[`progress.md`](./progress.md)** or ask PM or CTO

**Questions about where code goes?**
→ See **[`../README.md`](../README.md)** (folder guide) or ask a senior engineer

---

## Document Maintenance

- **Last Updated:** Dec 29, 2024
- **Next Review:** Jan 15, 2025 (Phase 1 checkpoint)
- **Maintainers:** Brasaland Digital team (CTO, PMs, tech leads)
- **Update Process:** When making architectural decisions or at end of each phase, review and update this memory bank
- **Version Control:** These files are part of the repo; changes go through normal PR review

---

## Legal & Context

- This project is part of the **4Geeks Academy AI Engineering Career Program**
- It reflects a real business scenario (Brasaland) for learning purposes
- Student teams collaborate on this monorepo across different milestones (Web, Backend, Data, AI, Workflows, etc.)
- Respect the monorepo structure; communicate with other teams before making broad changes

---

**Welcome to Brasaland Digital. Let's build it right.** 🚀
