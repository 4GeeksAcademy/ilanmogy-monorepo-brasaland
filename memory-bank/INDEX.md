# Memory Bank Index

## 📚 Files in This Folder

This memory bank contains the **essential strategic documentation** for the Brasaland AI Engineering project. All files are cross-linked and complementary.

---

### 1. **README.md** ⭐ START HERE
**Purpose:** Navigation guide and orientation for the memory bank.

**What's Inside:**
- Purpose of the memory bank
- Quick navigation table (which file to read when)
- TL;DR Brasaland story
- Organizational map
- Communication channels
- Document maintenance notes

**Who Should Read:** Everyone (5 min read)

**When to Use:** 
- First time in the project
- Need to point someone to the right document
- Orienting a new team member

---

### 2. **projectbrief.md**
**Purpose:** Comprehensive business context — the problem Brasaland is solving and why it matters.

**What's Inside:**
- **Project Overview** — Brasaland's size, revenue, structure
- **The Business Problem** — Why they need Brasaland Digital (fragmentation, no visibility, etc.)
- **Project Objectives** — Primary goals and success criteria
- **Organizational Structure** — Department heads and their responsibilities
- **Who Benefits** — Primary and secondary users
- **Project Scope** — Deliverables and phases
- **Success Criteria** — Immediate, medium-term, and long-term goals
- **Why Brasaland Is Compelling** — For students and for the business
- **Key Constraints** — Language, compliance, cost sensitivity, legacy systems

**Who Should Read:**
- PMs and Product leads (essential)
- All engineers (for context, 10 min)
- Stakeholders (for alignment)

**When to Use:**
- Making feature decisions ("Does this solve a real problem?")
- Aligning with stakeholders
- Understanding priorities
- Explaining the project to others

**Key Takeaway:** Brasaland is a real, profitable business that must grow from 14 locations to many more without losing its soul. Data and automation are the bridge.

---

### 3. **techContext.md**
**Purpose:** Technology stack, architectural decisions, and technical constraints.

**What's Inside:**
- **Technology Stack Overview** — Runtime, frontend, backend, database, AI, automation layers
- **Architectural Decisions** (decided or pending) — Why we chose centralized API, bilingual, multi-currency, data pipelines, etc.
- **Technical Constraints** — Budget, network, legacy POS, team size, data quality
- **Technology Decisions Pending** — Database, cloud provider, LLM, etc. (with options and trade-offs)
- **Dev Environment Setup** — How to get running locally
- **Code Style & Conventions** — Python, JavaScript, documentation standards
- **Related Files & References** — Where to find more context

**Who Should Read:**
- Engineers (essential)
- Architects and Tech leads
- DevOps/Infrastructure team

**When to Use:**
- Building the backend ("What does the API look like?")
- Choosing libraries or frameworks
- Setting up local development
- Making technical decisions
- Understanding constraints ("Why can't we use microservices yet?")

**Key Takeaway:** One centralized FastAPI backend, bilingual from day one, data flows through pipelines, decisions pending on DB/cloud/LLM.

---

### 4. **progress.md**
**Purpose:** Current state of the project, development roadmap, blockers, and next steps.

**What's Inside:**
- **Current State** — What's completed, in progress, not started
- **Development Roadmap** (5 phases, ~24 weeks)
  - Phase 1: Foundation & MVP Dashboard
  - Phase 2: Customer & Operations Systems
  - Phase 3: AI Agents & Personalization
  - Phase 4: Workflows & Automation
  - Phase 5: Scale & Polish
- **Key Dependencies & Blockers** — What's blocking progress, what must happen first
- **Metrics & Success Indicators** — Technical and business KPIs
- **Communication & Handoff** — Stakeholder engagement plan, documentation cadence, branching strategy
- **Open Questions & Decisions Pending** — Unresolved strategic choices

**Who Should Read:**
- PMs and Project leads (essential)
- Engineers (to understand priorities and phases)
- Stakeholders (for roadmap visibility)

**When to Use:**
- Planning sprint work
- Understanding what's blocking you
- Communicating progress to leadership
- Prioritizing features ("What phase are we in?")
- Checking if a decision has already been made

**Key Takeaway:** Phase 1 (foundation) starts immediately; depends on DB/cloud/LLM choices. We're in Foundation phase, aiming for real-time sales dashboard as first MVP.

---

### 5. **QUICKREF.md**
**Purpose:** One-page visual and cheat sheet for essential facts and decisions.

**What's Inside:**
- **The One-Page Project Map** — ASCII art showing what we're building, current state, tech stack, stakeholders, roadmap, success criteria, blockers
- **Cheat Sheet: What to Read When** — Quick reference table for different situations
- **At-a-Glance Decision Matrix** — Pros/cons for database, LLM, and cloud provider choices

**Who Should Read:**
- Everyone (super quick reference)
- Useful for decision meetings, standups, demos

**When to Use:**
- Stuck in a meeting and need quick facts
- Deciding which document to read
- Communicating status to non-technical stakeholders
- Quick decision-making on pending tech choices

**Key Takeaway:** Everything on one page (or close to it) for fast lookup.

---

## Reading Paths by Role

### 👨‍💼 Product Manager / Project Lead
1. **README.md** (this folder navigation) — 5 min
2. **projectbrief.md** (the business problem) — 15 min
3. **progress.md** (roadmap and blockers) — 15 min
4. **QUICKREF.md** (decision matrix, success criteria) — 5 min
**Total:** ~40 min | **Essential?** YES

### 🧑‍💻 Backend Engineer
1. **README.md** — 5 min
2. **projectbrief.md** (understand the business) — 10 min
3. **techContext.md** (fully, Backend & API section) — 20 min
4. **progress.md** (Phase 1 & 2) — 15 min
**Total:** ~50 min | **Essential?** YES

### 🎨 Frontend / UI Engineer
1. **README.md** — 5 min
2. **projectbrief.md** (understand users and needs) — 10 min
3. **techContext.md** (Frontend section + constraints) — 15 min
4. **progress.md** (Phase 2: Customer Systems) — 10 min
**Total:** ~40 min | **Essential?** YES

### 🤖 AI / Agent Specialist
1. **README.md** — 5 min
2. **projectbrief.md** (what problems AI solves) — 10 min
3. **techContext.md** (AI & Agents section) — 15 min
4. **progress.md** (Phase 3: AI Agents) — 10 min
5. **QUICKREF.md** (LLM provider decision matrix) — 3 min
**Total:** ~43 min | **Essential?** YES

### 📊 Data / ML Engineer
1. **README.md** — 5 min
2. **projectbrief.md** (understand data needs) — 10 min
3. **techContext.md** (Data Layer section fully) — 15 min
4. **progress.md** (Phase 2 & 3 for ML/forecasting) — 10 min
**Total:** ~40 min | **Essential?** YES

### 🔧 DevOps / Infrastructure
1. **README.md** — 5 min
2. **projectbrief.md** (constraints section) — 5 min
3. **techContext.md** (Infrastructure, Cloud Provider, Deployment sections) — 15 min
4. **progress.md** (Phase 1 for foundation dependencies) — 10 min
5. **QUICKREF.md** (cloud provider decision matrix) — 3 min
**Total:** ~38 min | **Essential?** YES

### 🎓 New Contributor (Any Role)
1. **README.md** — 5 min
2. **projectbrief.md** (business context) — 10 min
3. **techContext.md** (tech stack & architecture) — 15 min
4. **progress.md** (current state & phases) — 10 min
5. **QUICKREF.md** (quick facts) — 5 min
**Total:** ~45 min | **Essential?** YES

---

## Cross-Reference Map

```
                        🌍 BRASALAND BUSINESS
                               ↓
                    projectbrief.md
         ┌────────────────┬─────────────┬──────────────┐
         ↓                ↓             ↓              ↓
   PROBLEMS       OBJECTIVES    CONSTRAINTS    STAKEHOLDERS
   (Why we      (What we       (Budget,      (Who benefits,
    build)      build)         language,      who decides)
                               POS legacy)
         ├────────────────┼─────────────┼──────────────┤
         ↓                ↓             ↓              ↓
                     techContext.md
              ┌────────────┬──────────┬──────────┐
              ↓            ↓          ↓          ↓
          STACK      DECISIONS   CONSTRAINTS  PENDING
          (Python,   (Why        (Team size,   (DB,
           FastAPI,  centralized network,      cloud,
           etc.)     API, etc.)  budget)       LLM)
              └────────────┬──────────┬──────────┘
                          ↓          ↓
                      progress.md
                  ┌─────────────┬────────────┐
                  ↓             ↓            ↓
            CURRENT STATE   ROADMAP     BLOCKERS
            (What's done)   (5 phases)  (What to do next)
                  │             │            │
                  └─────────────┴────────────┘
                           ↓
                      QUICKREF.md
                   (One-page summary)
```

---

## Maintenance & Updates

| When | What to Update | Who |
| --- | --- | --- |
| Each phase completes | progress.md (what's done, blockers, next phase) | PM + Tech lead |
| When a decision is made | techContext.md (pending → decided section) | CTO / Architect |
| When architecture changes | techContext.md + create ADR in docs/ | Architect + team |
| Monthly demo | progress.md (success metrics, adoption) | PM |
| Quarterly review | All files (refresh, adjust roadmap, update constraints) | Leadership + team |

---

## Related Documentation Outside This Folder

| File | Purpose | Location |
| --- | --- | --- |
| Company briefing (original source) | Full Brasaland context | `Briefing.md` |
| Monorepo guide | Folder structure and decision table | `README.md` |
| Dev environment | Local setup config | `.devcontainer/devcontainer.json` |
| Architecture decisions | ADRs (to be created) | `docs/` |
| Implementation guides | Folder-specific README files | Each `folder/README.md` |

---

## Quick Links to Memory Bank

- **Index (you are here):** `memory-bank/INDEX.md`
- **Navigation & Orientation:** `memory-bank/README.md`
- **Business Brief:** `memory-bank/projectbrief.md`
- **Tech Context:** `memory-bank/techContext.md`
- **Progress & Roadmap:** `memory-bank/progress.md`
- **Quick Reference:** `memory-bank/QUICKREF.md`

---

_Last Updated: Dec 29, 2024_
_Maintainer: Brasaland Digital team_
_Next Review: Jan 15, 2025 (Phase 1 checkpoint)_
