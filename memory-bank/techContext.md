# Technical Context — Architecture, Stack & Decisions

## Technology Stack Overview

### Runtime Environments

| Layer | Technology | Version | Purpose |
| --- | --- | --- | --- |
| **Python** | Python | 3.12 | Backend services, AI agents, data pipelines |
| **Node.js** | Node.js | 22 | Frontend builds, tooling, some backend services |
| **JupyterLab** | Jupyter | Latest | Data analysis, notebooks, model experimentation |
| **Docker** | Docker | Latest | Local dev orchestration, containerized services |

### Frontend & UI Layer

| Framework/Tool | Purpose | Location |
| --- | --- | --- |
| **Tailwind CSS** | Utility-first CSS framework | `uis/website/` |
| **Static HTML** | Bilingual website (ES/EN) | `uis/website/index.html` |
| **JavaScript** | Client-side validation, interaction | `uis/website/validation.js` |
| **npm/pnpm** | Package manager (Node.js) | `uis/website/package.json` |

**Current Deliverable:** Bilingual Brasaland website (HTML + Tailwind CSS) — static, no backend integration yet.

### Backend & API Layer

| Framework/Tool | Purpose | Status |
| --- | --- | --- |
| **FastAPI** | Centralized Python-based REST API | Planned (not yet implemented) |
| **Pydantic** | Data validation, OpenAPI schemas | Planned dependency |

**Design Decision:** One centralized FastAPI application (not microservices early). It will expose routers for:
- `/locations` — location data, real-time sales, inventory
- `/menu` — recipes, procedures, training materials
- `/customers` — loyalty, orders, behaviour
- `/suppliers` — procurement, pricing, negotiations
- `/hr` — employees, schedules, onboarding
- `/sales` — transactional data, reporting
- `/admin` — executive dashboards, analytics

### Data Layer

| Component | Technology | Location | Purpose |
| --- | --- | --- | --- |
| **Raw Data** | CSV, JSON, SQL dumps | `data/raw/` | Source datasets (location sales, POS exports, supplier data) |
| **Data Pipelines** | Python + pandas/dbt (planned) | `data/pipelines/` | ETL/ELT jobs to ingest and transform raw data |
| **Processed Data** | Parquet, SQL tables | `data/process/` | Clean datasets ready for consumption by services and dashboards |
| **Evaluation Sets** | Golden datasets, eval metrics | `data/eval/` | RAG/agent evaluation, model quality metrics |
| **Database** | TBD (PostgreSQL or similar) | Cloud or Docker Compose | Centralized data warehouse for all services |

**Current Status:** Folder structure exists; no pipelines or database yet implemented.

### AI & Agents Layer

| Component | Technology | Location | Purpose |
| --- | --- | --- | --- |
| **Agents** | LangChain / LLM SDKs (Python) | `agents/` | AI assistants for support, onboarding, forecasting, executive queries |
| **Skills** | Reusable prompt/instruction templates | `skills/` | Composable agent capabilities (data-analysis, code-review, research) |
| **MCPs** | Model Context Protocol servers | `mcps/` | Tool bridges between agents and databases, APIs, GitHub |
| **Prompts** | Handcrafted system prompts | Per agent | Domain-specific instructions, multilingual support |

**Current Status:**
- Agent template exists (`agents/_template/`) with Python scaffolding
- Skills framework in place (data-analysis, code-review, research templates)
- No production agents yet implemented
- No MCP servers yet built

### Automation & Workflows Layer

| Technology | Purpose | Location | Status |
| --- | --- | --- | --- |
| **n8n / Make / Zapier** | Low-code workflow automation | `workflows/` | Scheduled jobs, webhooks, cross-system orchestration |
| **Cron / APScheduler** | Background job scheduling | Within FastAPI | Nightly ETL, report generation |

**Planned Workflows:**
- Nightly data sync from POS systems to central data warehouse
- Automated weekly executive report generation + email
- Low-sales alerts per location (no transactions during opening hours)
- Supplier price-change notifications
- New-hire onboarding automation

**Current Status:** No workflows yet implemented; folder structure ready.

### Shared Libraries & Schemas

| Package | Purpose | Location |
| --- | --- | --- |
| `@repo/shared-types` | TypeScript/JSON types (locations, customers, sales) | `packages/shared/` |
| JSON Schemas | OpenAPI specs, Pydantic models | `shared/` |
| Email templates | Bilingual notification templates | `shared/` |

**Current Status:** Minimal scaffolding; no actual types or schemas yet.

### Infrastructure & Deployment

| Component | Technology | Location | Purpose |
| --- | --- | --- | --- |
| **Local Dev** | Docker Compose | `docker-compose.yml` (root) | Orchestrates services, DB, Redis for local development |
| **Containerization** | Docker | `infra/` | Dockerfile per service (FastAPI, frontend, workers) |
| **Cloud Deployment** | TBD (AWS, GCP, or similar) | `infra/` | Production infrastructure (not yet decided) |
| **CI/CD** | GitHub Actions | `.github/workflows/` | Automated testing, building, deployment |

**Current Status:** Dev container configured with Python 3.12 + Node 22 + Docker; no docker-compose.yml yet at root.

---

## Architectural Decisions

### 1. Monorepo Structure (Decided ✓)

**Decision:** Use a **monorepo** with clear folder separation by responsibility (not by service or team).

**Rationale:**
- Single company = unified domain logic and data models
- Easier cross-team collaboration and shared code (types, templates, utilities)
- Simpler to evolve as requirements change
- Clear ownership: `uis/` = frontend, `services/` = backend, `data/` = pipelines, etc.

**Trade-off:** Requires discipline to prevent accidental dependencies across folders.

**Implementation:** Folder-level `README.md` files document what goes where; no tool-enforced barriers yet.

---

### 1.5 Folder Structure & Code Organization (Decided ✓)

**Critical Rule:** Each folder has a specific purpose. **Never create duplicate folder trees.** Follow the template `README.md` inside each folder when adding code.

| Path | Purpose | What Goes Here |
| --- | --- | --- |
| **`/uis`** | Frontend projects | User-facing applications (website, backoffice, etc.) |
| **`./uis/website`** | Public-facing corporate website | HTML, CSS, JS; home route `/`; brand aligned with `memory-bank/projectbrief.md` |
| **`./uis/backoffice`** | Internal company admin app | Separate layout, entry view `/`, employee dashboards, inventory, reporting |
| **`/services`** | Backend APIs and services | FastAPI routers, data processing, external API integrations |
| **`/data`** | Data pipelines and storage | Raw data (`data/raw/`), ETL (`data/pipelines/`), processed (`data/process/`), evaluation sets (`data/eval/`) |
| **`/agents`** | AI assistants and skills | LangChain agents, prompt templates, MCP servers, agent capabilities |
| **`/docs`** | Project documentation | Architecture Decision Records (ADRs), API specs, deployment guides |
| **`/scripts`** | Utility scripts | Development helpers, one-off maintenance, testing utilities |

**Violations to Avoid:**
- ❌ **Do NOT** create `/frontend/` or `/backends/` or `/apis/` elsewhere
- ❌ **Do NOT** create multiple website projects in different locations
- ✅ **DO** use `/uis/website` for public website, `/uis/backoffice` for admin app
- ✅ **DO** use `/services` for all backend code

**When in Doubt:** Read the `README.md` in that folder and check `AGENTS.md` section 1.5 for decision guidance.

---

### 2. Centralized FastAPI Backend (Decided ✓)

**Decision:** One main FastAPI application with multiple routers, not early microservices.

**Rationale:**
- Brasaland is a small-to-medium company (115 people, 14 locations)
- Centralized API reduces complexity of auth, logging, monitoring
- Shared business logic (e.g., multi-currency sales, two-country compliance) lives in one place
- Easier to test end-to-end

**When to Split:** Only when a specific domain (e.g., supplier management) needs to run independently with different scaling requirements.

**Location:** `services/api/` (or `services/core-api/`)

---

### 3. Bilingual (Spanish/English) From Day One (Decided ✓)

**Decision:** All UI text, error messages, and customer-facing content support ES and EN simultaneously.

**Rationale:**
- Brasaland operates in Colombia (Spanish-primary) and Florida (English-primary)
- Late-stage bilingual retrofitting is expensive and error-prone
- Language choice should be a user preference, stored in profile

**Implementation Strategy:**
- JSON locale files (`es.json`, `en.json`) in frontend and backend
- Pydantic models with localized field names where relevant
- Database: `locale` field on users, queries, and responses
- Translation via LLM (Claude, GPT) for new content, human review for brand language

**Current Status:** Website has bilingual structure (HTML comments mark sections); backend translation layer not yet built.

---

### 4. Multi-Currency Support (COP & USD) (Decided ✓)

**Decision:** All financial data (sales, supplier costs, payroll) tracks currency explicitly.

**Rationale:**
- Colombia uses Colombian Pesos (COP), Florida uses US Dollars (USD)
- Exchange rates fluctuate; need to track both transaction currency and conversion rates
- Executives need reports in both currencies for each market

**Implementation:**
- Database: `currency` field on transactions, `exchange_rate` field on historical records
- Pydantic models include `amount` and `currency` as paired fields
- APIs return multi-currency data; dashboard aggregates by market and currency
- No automatic conversion; human decisions on what to display

**Current Status:** No currency logic yet implemented.

---

### 5. Data as Source of Truth (Decided ✓)

**Decision:** Raw data flows through pipelines → processed datasets → consumed by services, not direct DB queries from API to POS systems.

**Rationale:**
- Current POS systems (one in Colombia, one in Florida) are legacy and unreliable
- Decoupling API from POS enables gradual replacement without disruption
- Pipelines enable data cleaning, deduplication, compliance checks
- Enables reproducibility: re-run pipeline to verify historical data
- Clear data lineage for auditing and debugging

**Data Flow:** `POS` → `data/raw/` → `data/pipelines/` → `data/process/` → `services/api` (reads) & `uis/dashboards` (read-only)

**Current Status:** Folder structure exists; no actual pipeline implementation yet.

---

### 6. AI Agent Ecosystem (Planned)

**Decision:** Agents are specialized, not one monolithic chatbot. Each agent has clear domain and tools.

**Rationale:**
- Different user groups have different needs (executive vs. kitchen staff vs. customer)
- Specialized agents easier to test, audit, and improve
- Can optimize each agent's model and tools independently

**Planned Agents:**

| Agent | Purpose | Tools | Users |
| --- | --- | --- | --- |
| Executive Assistant | Natural-language queries on sales, operations, analytics | Database, dashboards, real-time metrics | CEO, leadership |
| Support Agent | Customer service, loyalty questions, order help | Customer DB, order history, FAQ | Customers, via app/chat |
| Onboarding Agent | Interactive training for new employees | Training materials DB, multilingual content | New hires |
| Procurement Agent | Supplier price negotiation, cost optimization | Supplier DB, historical pricing, forecasts | Procurement team |
| Demand Forecasting | Predict ingredient needs based on historical patterns | Sales history, seasonality, events | Kitchen managers |

**Current Status:** Agent template scaffolding exists; no production agents yet.

---

### 7. Privacy & Compliance (Constraints)

**Decision:** Customer and employee data subject to both Colombian and US regulations.

**Key Constraints:**
- **GDPR-like compliance** (if EU expansion happens)
- **US Privacy Laws** (California Consumer Privacy Act, state-level variations)
- **Colombian Data Protection** (Habeas Data law, Decree 1377/2013)
- **Labour Law Compliance** (Colombian vs. US employment law differences in HR workflows)
- **PII Handling**: Never log personal identifiers; encrypt sensitive fields

**Implementation:**
- Database encryption at rest
- API: authenticated endpoints with role-based access control (RBAC)
- Data retention policies (delete customer data after X years if not active)
- Audit logs for all data access
- Multilingual privacy policies and consent forms

**Current Status:** Not yet implemented; must be built into API and database layer.

---

## Technical Constraints

### Infrastructure Constraints

1. **Budget**: $6M revenue company → cloud costs must be justified
   - Prefer serverless/container over dedicated infrastructure
   - Use free-tier SaaS where possible (GitHub, Slack, etc.)

2. **Network**: Colombia and Florida operate over public internet (no VPN requirement assumed)
   - API must handle latency gracefully
   - Consider regional caching or edge compute (future optimization)

3. **Legacy Systems**: Two different POS systems (one in Colombia, one in Florida)
   - Cannot immediately replace; must integrate via APIs or data export
   - Eventual goal: unified POS (future project)

### Development Constraints

1. **Team Size**: Small engineering team (CTO Nicolás + 2–3 developers estimated)
   - No large DevOps team; infrastructure must be self-service and low-touch
   - Favour boring, well-documented tools over exotic frameworks

2. **Skill Diversity**: Mix of frontend, backend, data, and AI specialists needed
   - Use established frameworks (FastAPI, React/Vue, pandas) not custom tech
   - Invest in shared documentation and onboarding

### Data Constraints

1. **Quality**: Legacy POS exports may have missing/duplicated/incorrect data
   - Pipelines must include validation, deduplication, reconciliation steps
   - Maintain `data/raw/` → manual inspection layer before processing

2. **Volume**: 14 locations, 115 employees, thousands of customers
   - Manageable for a modern database (PostgreSQL, cloud SQL)
   - Not big-data scale yet; keep queries simple, avoid premature optimization

---

## Technology Decisions Pending (TBD)

| Decision | Options | Impact | Timeline |
| --- | --- | --- | --- |
| **Cloud Provider** | AWS, GCP, or Azure | Terraform/IaC, CI/CD, cost | Month 1 |
| **Primary Database** | PostgreSQL, MySQL, or Cloud SQL | Schema design, ORM choice, migrations | Month 1 |
| **Frontend Framework** | Vue, React, or Svelte | Build config, component structure, dev experience | Month 2 |
| **Mobile App Platform** | React Native, Flutter, or native Swift/Kotlin | Codebase, testing, App Store/Play Store | Month 2 |
| **Search Engine** | Elasticsearch or PostgreSQL FTS | Performance, ops complexity, cost | Month 3 |
| **LLM Provider** | OpenAI, Anthropic, or open-source | Cost, latency, compliance, feature parity | Month 3 |
| **Workflow Engine** | n8n, Make, Zapier, or airflow | UI vs. code, ops, cost, integrations | Month 4 |
| **Observability** | Datadog, New Relic, or open-source (Prometheus + Grafana) | Cost, ease of setup, alerting capabilities | Month 2 |

---

## Dev Environment Setup

### Local Development

**Prerequisites:**
- Docker & Docker Compose
- Python 3.12 (or via devcontainer)
- Node.js 22 (or via devcontainer)
- Git

**Recommended Setup:** Use the provided `.devcontainer/` configuration:
```bash
# Clone repo
git clone https://github.com/4GeeksAcademy/ilanmogy-monorepo-brasaland.git
cd ilanmogy-monorepo-brasaland

# Open in VS Code with devcontainer
# (VS Code will auto-detect .devcontainer/devcontainer.json)
```

**What devcontainer provides:**
- Ubuntu 24.04 base image
- Python 3.12 + JupyterLab
- Node.js 22 + pnpm
- Docker socket for local container builds
- SSH for remote access
- Pre-configured VS Code extensions (Python, Jupyter, Docker, ESLint, Prettier, GitLens)

### Local Services (Future)

```bash
# Start local dev environment (once docker-compose.yml is created)
docker-compose up -d

# This will spin up:
# - FastAPI backend (localhost:8000)
# - Frontend dev server (localhost:3000)
# - PostgreSQL database (localhost:5432)
# - Redis for caching (localhost:6379)
```

---

## Code Style & Conventions

### Python

- **Formatter:** Black (line length 88)
- **Linter:** Ruff
- **Type checking:** Pylance
- **Testing:** pytest
- **Package structure:** PEP 420 (no `__init__.py` required)

### JavaScript/TypeScript

- **Formatter:** Prettier
- **Linter:** ESLint + TypeScript ESLint
- **Package manager:** pnpm (corepack enabled)
- **Testing:** Vitest or Jest

### Documentation

- **Markdown:** One `README.md` per folder explaining its purpose and contents
- **API Docs:** Auto-generated via OpenAPI/Swagger (FastAPI)
- **Architecture:** ADRs (Architecture Decision Records) in `docs/`

---

## Related Files & References

- **[`README.md`](../README.md)**: Overview of monorepo structure and folder purposes
- **[`Briefing.md`](../Briefing.md)**: Full business context (copy of company briefing)
- **[`CONTEXT.md`](../CONTEXT.md)**: Domain facts, field names, operational constraints (to be populated)
- **[`.devcontainer/devcontainer.json`](./.devcontainer/devcontainer.json)**: Local dev environment config
- **[`docker-compose.yml`](../docker-compose.yml)**: Local service orchestration (to be created)

---

_This document is a living guide. As architectural decisions are made, update this file to reflect new choices, rationale, and trade-offs. Keep it in sync with actual implementation._
