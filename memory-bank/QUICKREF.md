# Quick Reference — Brasaland Project Essentials

## The One-Page Project Map

```
BRASALAND DIGITAL — Unified Platform for a 14-Location Restaurant Chain

📊 WHAT WE'RE BUILDING
├── Bilingual (ES/EN) customer-facing apps
│   ├── Loyalty app with real-time points & rewards
│   ├── Digital menu & online ordering
│   └── Customer dashboard with order history
│
├── Operations dashboards (real-time visibility)
│   ├── Sales by location, time, item, currency (COP & USD)
│   ├── Inventory levels & smart ordering
│   ├── Staff scheduling & HR metrics
│   └── Location-specific performance alerts
│
├── AI assistants (domain-specific, not one monolithic bot)
│   ├── Executive Assistant → "How much did we sell this week?"
│   ├── Customer Support → Order status, loyalty questions
│   ├── Forecasting Agent → Ingredient demand prediction
│   ├── Training Agent → Interactive onboarding for new staff
│   └── Procurement Agent → Supplier price tracking & negotiation
│
└── Automation workflows
    ├── Nightly ETL (POS → central warehouse)
    ├── Weekly executive reports (auto-emailed Monday 7am)
    ├── Stock-out alerts (zero sales during open hours)
    ├── New-hire onboarding automation
    └── Supplier price notifications


📍 CURRENT STATE (Dec 29, 2024)
✅ Bilingual website scaffolding complete (HTML + Tailwind)
✅ Monorepo folder structure & documentation
✅ Dev environment config (devcontainer with Python 3.12 + Node 22)
✅ Agent & skills templates (Python scaffolding)
❌ Central FastAPI API (not started)
❌ Database (not provisioned)
❌ Customer-facing apps (not started)
❌ AI agents (not started)
❌ Automation workflows (not started)


🛠 TECH STACK (Decided)
Backend:    Python 3.12 + FastAPI (centralized API)
Frontend:   HTML/Tailwind CSS (web), TBD (mobile)
Database:   TBD (PostgreSQL recommended)
Data:       Python + pandas + TBD orchestration
AI:         LangChain + TBD LLM (OpenAI/Anthropic/open-source)
Automation: TBD (n8n/Make/Airflow)
Cloud:      TBD (AWS/GCP/Azure)
Bilingual:  JSON locale files (ES/EN from day one)
Currency:   Both COP & USD tracked explicitly


👥 STAKEHOLDERS
├── CEO: Mariana Restrepo (makes strategic calls)
├── CTO: Nicolás Park (tech strategy, small team)
├── Operations: Felipe Guerrero (14 locations, wants real-time sales)
├── Marketing: Camila Ospina (wants loyalty app, customer insights)
├── HR: Ashley Turner (needs digital HR portal, onboarding)
├── Training: Jake Morrison (wants recipe database, multilingual)
└── Procurement: Lucía Fernández (wants supplier visibility)


📅 ROADMAP (5 Phases, ~6 Months Total)
Phase 1 (Weeks 1–4):    Foundation: DB, API, real-time sales dashboard
Phase 2 (Weeks 5–10):   Loyalty app, menu system, location dashboards
Phase 3 (Weeks 11–16):  AI agents (executive, support, forecasting, etc.)
Phase 4 (Weeks 17–20):  Automation workflows (reports, alerts, onboarding)
Phase 5 (Weeks 21–24):  Scale to all 14 locations, hardening, adoption


🎯 SUCCESS LOOKS LIKE
✓ Real-time sales visibility across all 14 locations
✓ 50%+ of customers using loyalty app
✓ Location managers making decisions based on live data (not phone calls)
✓ AI agents save 10+ hours/week for operations & leadership
✓ 80%+ team adoption of new systems
✓ 85%+ accuracy on demand forecasts (ingredient ordering)
✓ Executive can query "How much did we sell?" and get instant answer


⚠️ TOP BLOCKERS RIGHT NOW
1. Database platform not chosen (AWS RDS? GCP Cloud SQL? Other?)
2. LLM provider not selected (OpenAI? Anthropic? Open-source?)
3. Cloud provider not chosen (AWS? GCP? Azure?)
→ These three decisions needed before API can be built (by end of Month 1)


📂 WHERE CODE GOES
uis/              Frontend (website, app UIs, dashboards)
services/         FastAPI backend API (one centralized app)
data/             Pipelines, raw data, processed datasets
agents/           AI agents (independent, domain-specific)
skills/           Reusable agent capabilities
mcps/             MCP servers for agent tool access
workflows/        n8n/automation flows
packages/         Shared libraries & types
shared/           Schemas, templates, loose assets
docs/             Architecture & decisions
infra/            Docker, Terraform, deployment
memory-bank/      👈 Strategic docs (this folder)


💬 HOW TO STAY ALIGNED
Daily:        Slack/Discord quick questions
Weekly:       Short progress update
Bi-weekly:    30-min sync (CTO + leads)
Monthly:      Formal demo + all stakeholders
Quarterly:    Strategy & roadmap review


🔗 QUICK LINKS
Memory Bank Index:      ./memory-bank/README.md
Business Brief:         ./memory-bank/projectbrief.md
Tech Context:           ./memory-bank/techContext.md
Progress & Roadmap:     ./memory-bank/progress.md
Monorepo Structure:     ./README.md
Company Briefing:       ./Briefing.md
Dev Container Config:   ./.devcontainer/devcontainer.json


❓ COMMON QUESTIONS

Q: Where should I put my new code?
A: Check the folder decision table in ./README.md, then read that folder's README.md

Q: Why is everything bilingual?
A: Brasaland operates in Colombia (Spanish) + Florida (English). Late-stage translation = 10x the cost.

Q: Why one centralized API and not microservices?
A: Brasaland is 115 people, 14 locations. Microservices complexity > actual business problem now.
   We'll extract services only when clear scaling bottleneck exists (probably location-specific ops).

Q: What if I want to change the architecture?
A: Document your proposal in an ADR (Architecture Decision Record) in ./docs/,
   discuss with CTO and product leads, get buy-in, then proceed.

Q: How do we handle Colombia vs. Florida differences?
A: Currency (COP vs USD) tracked explicitly. Labour law differences handled in HR schemas.
   Language (ES vs EN) managed via locale files. Ops differences managed in location config.

Q: When do we start building?
A: Phase 1 starts immediately (after DB + cloud provider choice). First deliverable: real-time sales dashboard.

Q: Who do I ask for help?
A: See "Getting Help" section in ./memory-bank/README.md


🚀 LET'S GO BUILD SOMETHING GREAT
```

---

## Cheat Sheet: What to Read When

| Situation | Read This | Time |
| --- | --- | --- |
| First day on project | memory-bank/README.md → projectbrief.md → techContext.md | 30 min |
| Need to pick a folder | README.md (table) + that folder's README.md | 10 min |
| Making an architecture decision | techContext.md ("Architectural Decisions" section) + ADR template from docs/ | 30 min |
| Want to know what's next | progress.md ("Roadmap" section) | 10 min |
| Have a question about the business | projectbrief.md | 5–10 min |
| Have a technical question | techContext.md | 5–10 min |
| Need to understand current blockers | progress.md ("Key Dependencies & Blockers") | 5 min |
| Joining frontend team | README.md, projectbrief.md, techContext.md (UI section) | 30 min |
| Joining backend team | All memory-bank docs + techContext.md (Backend section) | 45 min |
| Joining data/ML team | projectbrief.md, techContext.md (Data section), progress.md | 30 min |
| Joining AI/agent team | techContext.md (AI & Agents section), progress.md Phase 3 | 30 min |

---

## At-a-Glance Decision Matrix

### Database (TBD)
| Option | Pros | Cons | For Brasaland |
| --- | --- | --- | --- |
| PostgreSQL (AWS RDS) | Fully managed, reliable, scalable | No on-prem option | ✅ Recommended |
| MySQL (Cloud SQL) | Simpler, faster for read-heavy | Less flexible | ⚠️ Second choice |
| MongoDB | Flexible schema, good for rapid iteration | Less relational (Brasaland is relational) | ❌ Not ideal |

### LLM Provider (TBD)
| Option | Pros | Cons | For Brasaland |
| --- | --- | --- | --- |
| OpenAI (GPT-4) | Most capable, fastest, best docs | Highest cost, privacy questions | ✅ Recommended |
| Anthropic (Claude) | Great at long contexts, privacy-focused | Slightly less capable, newer | ✅ Good alternative |
| Open-source (Llama, Mistral) | No API calls, full control | Requires GPU, ops overhead | ⚠️ If budget-constrained |

### Cloud Provider (TBD)
| Option | Pros | Cons | For Brasaland |
| --- | --- | --- | --- |
| AWS | Most services, most mature | Complex, more options = more decisions | ✅ Most common |
| Google Cloud | Better data tools, good BigQuery | Smaller ecosystem | ✅ Good for data-heavy |
| Azure | Good if Microsoft-aligned | Not relevant for Brasaland | ❌ Skip unless mandated |

---

_This is a living document. Update it whenever architectural decisions are made or priorities shift._
