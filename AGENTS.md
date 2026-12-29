# Agent Governance — Brasaland Digital Monorepo

## Purpose

This file defines **mandatory guidelines** for AI agents (Copilot, Claude, or other LLMs) working on the Brasaland Digital monorepo. These rules ensure:

- Consistency with business objectives and architectural decisions
- Protection of critical files and configurations
- Safe, traceable, and reversible changes
- Alignment with team practices and conventions

**All agents MUST follow these rules before making any changes or commits.**

---

## 1. Memory Bank Files — Mandatory Reading at Session Start

### Every Session Must Begin With These Reads

Before taking ANY action on the codebase, an agent must read these files **in this order**:

#### 1. **[`memory-bank/00-START-HERE.md`](./memory-bank/00-START-HERE.md)** (Mandatory, 5 min)
- **Purpose:** Understand what you're working on and get oriented
- **What to Extract:**
  - What is Brasaland Digital?
  - Who are the stakeholders?
  - Current project phase and blockers
  - Role-based context (if specified in task prompt)

#### 2. **[`memory-bank/projectbrief.md`](./memory-bank/projectbrief.md)** (Mandatory, 10 min)
- **Purpose:** Understand the business problem and objectives
- **What to Extract:**
  - What problem are we solving?
  - Who benefits and how?
  - Project scope and deliverables
  - Key constraints (bilingual, multi-country, budget, PII, legacy systems)
  - Success criteria for the current phase

#### 3. **[`memory-bank/techContext.md`](./memory-bank/techContext.md)** (Mandatory, 10 min)
- **Purpose:** Understand technical decisions and constraints
- **What to Extract:**
  - Technology stack (Python 3.12, FastAPI, etc.)
  - Architectural decisions (centralized API, why? bilingual from day one, why?)
  - Technical constraints (team size, budget, legacy POS, network)
  - Monorepo folder structure and naming conventions
  - Code style guidelines (Python, JavaScript, documentation)

#### 4. **[`memory-bank/progress.md`](./memory-bank/progress.md)** (Mandatory, 10 min)
- **Purpose:** Understand current state, roadmap, and what's blocking us
- **What to Extract:**
  - What's already completed?
  - What's in progress or blocked?
  - What phase are we in? (Phase 1, 2, 3, etc.)
  - Key blockers (database choice, cloud provider, LLM)
  - What are the next deliverables?

#### 5. **[`memory-bank/QUICKREF.md`](./memory-bank/QUICKREF.md)** (Recommended for quick reference, 3 min)
- **Purpose:** One-page summary and decision matrix
- **When to Use:** During decision-making or when you need to look something up fast

#### 6. **[`memory-bank/README.md`](./memory-bank/README.md)** (Reference, as needed)
- **Purpose:** Navigation and stakeholder map
- **When to Use:** When you need to know who to ask questions or clarify decisions

#### 7. **[`README.md`](./README.md)** (Mandatory, 5 min)
- **Purpose:** Understand monorepo folder structure
- **What to Extract:**
  - Where should this code go? (uis/, services/, data/, agents/, etc.)
  - What's the responsibility of each folder?
  - Folder-level decision table

### How to Cite Memory Bank Content

When making decisions based on memory bank content, **cite the source explicitly in commit messages and code comments**:

```
Example:
"This follows the centralized API decision documented in memory-bank/techContext.md 
(Architectural Decisions section). Rationale: Keep complexity low as project grows."
```

---

## 1.5 WHERE PRODUCT CODE BELONGS — Folder Structure & Code Organization

### Critical Rule: Follow Template READMEs, Never Create Duplicate Folder Trees

**DO NOT** create a second frontend or API tree elsewhere. Each folder has a specific purpose. Follow the README.md template inside each folder when creating code.

### Product Code Directory Map

| Path | Purpose | What Goes Here | Status |
| --- | --- | --- | --- |
| **`/uis`** | Frontend projects | User-facing applications | Template exists |
| **`./uis/website`** | Public-facing corporate website | HTML, CSS, JS for home route `/`, brand copy aligned with `memory-bank/projectbrief.md` | Active |
| **`./uis/backoffice`** | Internal company admin app | Separate layout from public site, entry view on `/`, employee dashboards, inventory management, reporting | Planned |
| **`/services`** | Backend APIs and services | FastAPI routers, data processing, external integrations | Planned |
| **`/data`** | Data pipelines and storage | Raw data (`data/raw/`), ETL pipelines (`data/pipelines/`), processed data (`data/process/`), evaluation sets (`data/eval/`) | Template exists |
| **`/agents`** | AI assistants and skills | LangChain agents, prompt templates, MCP servers, agent capabilities | Template exists |
| **`/docs`** | Project documentation | Architecture Decision Records (ADRs), API specs, deployment guides | Reference folder |
| **`/scripts`** | Utility scripts | Development helpers, one-off maintenance, testing utilities | Reference folder |

### Key Constraints & Rules

1. **Follow Template READMEs:** Every folder has a `README.md` explaining its structure. Read it before adding files.
   - Example: Before creating a new backend service, read `/services/README.md`
   - Example: Before adding a frontend, read `/uis/README.md`

2. **Never Duplicate Trees:** 
   - ❌ Do NOT create `/frontend/` or `/backends/` or `/apis/` elsewhere
   - ❌ Do NOT create multiple website projects in different folders
   - ✅ DO use `/uis/website` and `/uis/backoffice` only
   - ✅ DO use `/services` for all backend code

3. **Folder Ownership & Location Hierarchy:**
   ```
   /uis/website/
     ├── index.html          (Entry point)
     ├── styles/             (Tailwind CSS, custom CSS)
     ├── js/                 (Client-side JavaScript)
     ├── assets/             (Images, fonts)
     └── README.md           (Folder guide)

   /uis/backoffice/
     ├── index.html          (Entry point)
     ├── pages/              (Admin views, dashboards)
     ├── components/         (Reusable UI components)
     └── README.md

   /services/
     ├── main.py            (FastAPI entry point)
     ├── routers/           (Endpoint modules: /locations, /sales, /menu, /hr, etc.)
     ├── models/            (Pydantic schemas)
     ├── utils/             (Helpers, middleware)
     ├── config.py          (Environment config)
     └── README.md
   ```

4. **Decision Reference:** See `memory-bank/techContext.md` for architectural decisions on:
   - Why centralized FastAPI (not microservices)
   - Why bilingual from day one
   - Why static website first (HTML + Tailwind, no backend)
   - Frontend/backend separation strategy

### When You Need to Create a New Folder

Before creating ANY new top-level folder (not `/uis/newproject`, but `/completely/new/path`):

1. ✅ Read the relevant template README
2. ✅ Check if it already exists elsewhere in the monorepo
3. ✅ Ensure it's documented in one of these places:
   - `/README.md` (root monorepo guide)
   - `/memory-bank/techContext.md` (Architecture section)
4. ❌ **Stop and ask the developer** if unsure where new code should go

---

## 2. Mandatory Workflow Before Each Commit

### Every commit MUST follow these 4+ ordered, explicit steps:

#### **Step 1: Read Relevant Memory Bank Sections** (Time: 5–15 min)
Based on what you're working on, read the relevant sections from memory-bank:

| Type of Change | Read These Sections | Why |
| --- | --- | --- |
| **Adding a new feature** | projectbrief.md (scope), progress.md (phase), techContext.md (tech stack) | Ensure it aligns with current phase and objectives |
| **Architectural change** | techContext.md (decisions), progress.md (blockers) | Avoid reworking decisions already made |
| **New folder/service** | README.md (folder guide), techContext.md (constraints) | Ensure it goes in the right place |
| **Data pipeline work** | techContext.md (data layer), progress.md (Phase 2) | Understand data flow and constraints |
| **Agent/AI work** | techContext.md (AI section), progress.md (Phase 3) | Follow agent ecosystem design |
| **Deployment/infra** | techContext.md (infra), progress.md (blockers) | Avoid conflicts with pending infrastructure choices |

**Checkpoint:** Ask yourself: *"Does this change align with what's documented in the memory bank?"* If not, stop and ask the developer for clarification.

#### **Step 2: Verify Monorepo Structure Alignment** (Time: 3–5 min)
Confirm your change respects the monorepo organization:

- [ ] **Folder placement:** Does your code go in the right folder? Check README.md folder decision table
- [ ] **No cross-folder violations:** Code doesn't create unexpected dependencies (e.g., uis/ importing from services/ internals)
- [ ] **Clear ownership:** Which team "owns" this folder? Am I modifying their code without approval?
- [ ] **Naming conventions:** Does your code follow the folder's conventions (Python file naming, component naming, etc.)?

**Checkpoint:** Run this mental check:
```
"Is this code in the right folder? Does it respect folder boundaries?
 Does it follow naming conventions? Would a team member recognize it?"
```

#### **Step 3: Validate Against Architectural Decisions** (Time: 3–5 min)
Confirm your implementation matches architectural decisions:

| Decision | Check | Questions |
| --- | --- | --- |
| **Centralized API (not microservices early)** | FastAPI routers | Are you creating a new service when you should add a router? |
| **Bilingual (ES/EN) from day one** | Locale handling | Does your code have hardcoded strings or use i18n files? |
| **Data flows through pipelines** | Data access | Are you querying POS directly or going through pipelines? |
| **One monorepo, folder-based ownership** | Imports & dependencies | Are you importing across folder boundaries? |
| **Pydantic for validation** | Models | Are you using Pydantic models or plain dicts? |

**Checkpoint:** Ask yourself: *"Does this implementation follow the architectural decisions we've made?"* If you're tempted to work around a decision, stop and ask the developer.

#### **Step 4: Test & Validate Locally** (Time: 5–30 min depending on change)
Ensure your change doesn't break existing functionality:

- [ ] **Syntax check:** No Python/JavaScript syntax errors
- [ ] **Linting:** Code follows style guidelines (black, eslint, etc.)
- [ ] **Local execution:** If applicable, run locally and verify it works
- [ ] **No breaking changes:** Existing tests still pass, no API signature changes without migration
- [ ] **Documentation:** Code comments and docstrings are clear (follow memory-bank style guidelines)
- [ ] **No secrets:** No hardcoded API keys, passwords, or PII in code or logs

**Checkpoint:** Run these checks:
```bash
# Python syntax
python -m py_compile your_file.py

# JavaScript syntax (if applicable)
npx eslint your_file.js

# If you modified tests
pytest path/to/tests/

# If you created a new folder
# Verify it has a README.md explaining purpose and contents
```

#### **Step 5: Write Clear Commit Message** (Time: 3–5 min)
Commit message MUST include:

- **Conventional Commit prefix:** `feat:`, `fix:`, `docs:`, `chore:`, `refactor:`, etc.
- **Short description:** What did you change? (50 chars max)
- **Body:** Why did you make this change? (reference memory-bank decisions if applicable)
- **Co-author trailer:** Always include Copilot credit

**Example:**
```
feat(services): add sales dashboard API endpoint

Implements /sales/dashboard endpoint per Phase 1 deliverables (progress.md).
Follows centralized FastAPI pattern documented in techContext.md.
Returns sales by location, time period, and currency (COP & USD).

Validation: Tested locally with mock POS data. All existing tests pass.
Aligns with: memory-bank/progress.md Phase 1, techContext.md (Centralized API)

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>
```

#### **Step 6: Create or Update Documentation** (Time: 3–10 min)
Every code change needs corresponding documentation:

- [ ] **New folder?** Add a `README.md` explaining purpose (see existing folder READMEs as template)
- [ ] **New feature?** Add inline code comments and docstrings
- [ ] **API change?** Update relevant folder README or docs/
- [ ] **Architectural change?** Create an ADR (Architecture Decision Record) in `docs/` following this template:

```markdown
# ADR-NNN: [Title]

## Status
Proposed / Accepted / Deprecated

## Context
[What problem led to this decision?]

## Decision
[What was decided and why?]

## Consequences
[What are the trade-offs and implications?]

## Alternatives Considered
[What other options were there?]
```

#### **Step 7: Final Validation Before Push** (Time: 2–3 min)
Before committing, run this checklist:

- [ ] All 4+ steps above completed and documented
- [ ] Commit message references memory-bank decisions
- [ ] No files from "RESTRICTED" section (see below) modified without explicit approval
- [ ] No secrets or hardcoded credentials in code
- [ ] Code follows team conventions (see techContext.md)
- [ ] Documentation updated
- [ ] Tests pass (if applicable)

**Checkpoint:** Ask yourself: *"Would I feel confident showing this code and commit to the whole team?"* If no, hold and ask the developer.

---

## 3. Protected Files & Folders — NO MODIFICATION Without Explicit Developer Approval

### CRITICAL — Never Modify Without Explicit Developer Confirmation

#### **A. Memory Bank & Strategic Docs**
These define project direction. Agents can read but MUST NOT modify:

```
❌ memory-bank/00-START-HERE.md
❌ memory-bank/README.md
❌ memory-bank/projectbrief.md
❌ memory-bank/techContext.md
❌ memory-bank/progress.md
❌ memory-bank/QUICKREF.md
❌ memory-bank/INDEX.md
❌ Briefing.md
❌ CONTEXT.md (or CONTEXT-*.md)
❌ README.md (root level)
❌ README.es.md (root level)
❌ AGENTS.md (this file)
```

**When to Update:** Only when developer explicitly asks: *"Update memory-bank/progress.md to reflect Phase 2 completion"*

**How to Request Changes:** Agents should suggest edits with explicit text:
```
"I recommend updating memory-bank/progress.md Phase 2 checkbox from [x] to [x].
 Developer approval needed. Here's the suggested text: ..."
```

---

#### **B. Configuration & Infrastructure** 
These define how the project runs. Agents can read but changes require developer approval:

```
❌ docker-compose.yml (root)
❌ .devcontainer/devcontainer.json
❌ pyproject.toml (root)
❌ package.json (root)
❌ .env / .env.* (secrets)
❌ .github/workflows/*.yml (CI/CD)
❌ Dockerfile (all locations)
❌ docker-compose.yml (all locations)
❌ terraform/ (all)
❌ .gitignore
❌ .gitattributes
```

**When Agents CAN Modify (With Explicit Developer Approval):**
- Adding dependencies to `package.json` or `pyproject.toml` (after approval of dependency)
- Updating GitHub Actions workflows (after approval of workflow)
- Creating new `.env.example` files (never actual `.env` files)

---

#### **C. Core Data Models & Schemas**
These define data flow across teams. MUST NOT modify without approval:

```
❌ shared/schemas/*.json (all schemas)
❌ packages/shared/ (all TypeScript/Python types)
❌ database migrations/ (once deployed)
❌ data/raw/README.md (data contract)
❌ docs/ (architecture docs, ADRs)
```

**When Agents CAN Modify (With Explicit Developer Approval):**
- Adding new schemas (after approval of data model)
- Extending types in `packages/shared/` (after approval)
- Creating new migrations (after approval)

---

#### **D. Other Teams' Active Work**
Respect folder ownership. MUST NOT modify without approval from folder owner:

```
❌ uis/website/ (Frontend team owns)
❌ uis/app/ (Frontend team owns)
❌ services/api/ (Backend team owns)
❌ agents/*/ (AI team owns)
❌ data/pipelines/ (Data team owns)
❌ workflows/ (Automation team owns)
```

**Exception:** Agents CAN modify their assigned folder if:
1. Developer explicitly says: *"Work on agents/support-agent/"*
2. Agent is part of a larger task with explicit scope

**When in Doubt:** Ask. Use this template:
```
"I'm about to modify services/api/routes/sales.py. Is this your team's folder?
 Do I have approval to make changes here?"
```

---

#### **E. Git & Version Control Internals**
Never touch these:

```
❌ .git/ (entire directory)
❌ .gitmodules
❌ .github/ (except workflows with explicit approval)
❌ CODEOWNERS (if present)
```

---

### SAFE — Agents CAN Modify Without Pre-Approval

✅ **New Files in Your Assigned Folder**
- Creating new agents in `agents/my-agent/`
- Creating new skills in `skills/my-skill/`
- Creating new data pipelines in `data/pipelines/my-pipeline/`
- As long as folder is your responsibility

✅ **Documentation in Your Assigned Folder**
- README.md in `agents/my-agent/`
- Code comments and docstrings
- Inline documentation

✅ **Implementation Code in Your Assigned Folder**
- .py, .js, .ts files in your folder
- Tests in your folder
- Tests for your code

✅ **New Subdirectories & Organization**
- Creating `agents/my-agent/tests/`
- Creating `services/api/routes/my-domain/`
- Organizing code within your folder

✅ **Temporary/Scratch Work**
- Notebooks in `data/notebooks/` (if exists)
- Exploratory scripts in `scripts/`
- Test data files

---

## 4. How to Handle Restricted Files

### If You Need to Modify a Restricted File:

1. **Identify the Need**
   ```
   "I need to add a new dependency to pyproject.toml for the forecast model"
   ```

2. **Explain Why**
   ```
   "Because scikit-learn is required for Phase 3 (Demand Forecasting Agent)"
   ```

3. **Ask Explicitly**
   ```
   "Developer approval needed: May I add 'scikit-learn>=1.0' to pyproject.toml?"
   ```

4. **Provide Alternatives**
   ```
   "Alternative: Would you prefer I use a different library? Or should I implement
    forecasting differently?"
   ```

5. **Wait for Approval**
   ```
   "Waiting for developer confirmation before proceeding."
   ```

### Developer Response Template:

**Approval:**
```
✅ Approved. Add scikit-learn>=1.0 to pyproject.toml:
   Group it with other ML dependencies.
   Add a comment explaining the dependency.
```

**Denial:**
```
❌ Not approved. Here's why: [reason].
   Alternative approach: [suggestion].
```

---

## 5. Session Checklist — Every Agent Session

**Before Starting Any Work:**

```
SESSION STARTUP CHECKLIST

☐ Read memory-bank/00-START-HERE.md (5 min)
☐ Read memory-bank/projectbrief.md (10 min)
☐ Read memory-bank/techContext.md (10 min)
☐ Read memory-bank/progress.md (10 min)
☐ Read README.md (folder guide) (5 min)

TOTAL: ~40 min of reading

Then ask yourself:
☐ What phase are we in? (Phase 1? 2? 3?)
☐ What's currently blocked? (From progress.md)
☐ What's my assigned task? (Explicit in developer prompt?)
☐ Which folder(s) will I work in? (Am I authorized?)
☐ Which memory-bank sections are most relevant?
☐ Are there any restricted files I might touch?

Then start work.
```

---

## 6. Restricted Patterns — NEVER Do These

### Never, Under Any Circumstance:

❌ **Modify CONTEXT.md without explicit company briefing update**
```
# BAD: Agent rewrites CONTEXT.md with invented details
# GOOD: Agent asks: "Should I update CONTEXT.md with the new company briefing?"
```

❌ **Create new microservices without architectural discussion**
```
# BAD: Agent creates services/supplier-api/ because it makes sense
# GOOD: Agent asks: "Should we extract supplier management to a separate service,
         or add it as a router to the main API?" (References techContext.md decision)
```

❌ **Hardcode strings instead of using bilingual locale files**
```
# BAD: print("Sales Report") in English only
# GOOD: Use locale system; ask if bilingual support exists for this feature
```

❌ **Query POS systems directly instead of using pipelines**
```
# BAD: api.py directly queries legacy POS database
# GOOD: api.py reads from data/process/ (cleaned datasets from pipeline)
```

❌ **Commit without citing memory-bank decisions**
```
# BAD: Commit message: "Add new API endpoint"
# GOOD: Commit message: "Add new API endpoint per Phase 1 (progress.md).
         Follows centralized API pattern (techContext.md)"
```

❌ **Ignore code style guidelines**
```
# BAD: Mix of snake_case and camelCase in Python
# GOOD: Follow conventions from techContext.md (Black formatter, Ruff linter)
```

❌ **Modify restricted files and push without approval**
```
# BAD: Agent modifies .github/workflows/ci.yml and commits
# GOOD: Agent asks: "Should I update CI workflow? Here's my proposed change..."
```

---

## 7. Emergency Procedures

### If Agent Makes a Mistake:

1. **Identify the Problem Immediately**
   - Commit that violates rules
   - Restricted file modified without approval
   - Breaking change to API or schema

2. **Stop & Report**
   - Do NOT push
   - Explain what happened and why
   - Provide exact line numbers and files affected

3. **Revert or Adjust**
   - Ask developer: "Should I revert this commit or adjust it?"
   - Wait for explicit direction

4. **Learn & Document**
   - After resolution, note what rule was violated
   - Help improve AGENTS.md if the rule was unclear

### Developer Responsibility:
- Review agent commits carefully
- Call out violations
- Provide clear feedback on what went wrong

---

## 8. Memory Bank Update Cadence

### Agents MUST check memory bank freshness:

- **At start of each session:** Read all 4 core memory-bank files
- **Weekly:** Check if progress.md has been updated (new blockers? new phase?)
- **Monthly:** Check if techContext.md has new pending decisions resolved

### If Memory Bank is Outdated:

**Agent Action:**
```
"I notice memory-bank/progress.md says Phase 1 is in progress, but the git log
 shows Phase 1 was completed two weeks ago. Should I update progress.md to reflect
 completion and start of Phase 2?"
```

**Developer Action:**
```
"Yes, please update progress.md Phase 1 → Done, and move to Phase 2 items.
 Reference the commit that completed Phase 1."
```

---

## 9. Quick Reference — What Agents Can & Cannot Do

| Action | Allowed? | Notes |
| --- | --- | --- |
| Read memory-bank files | ✅ Always | Required at session start |
| Suggest memory-bank updates | ✅ Yes | But require approval |
| Modify memory-bank files | ❌ No | Only with explicit developer approval |
| Create new features in assigned folder | ✅ Yes | Follow architectural decisions |
| Modify code in other team's folder | ❌ No | Need folder owner approval |
| Add dependencies | ⚠️ Maybe | Need approval first |
| Update docker-compose.yml | ❌ No | Infrastructure is restricted |
| Modify .env files | ❌ No | Never commit secrets |
| Update CI/CD workflows | ⚠️ Maybe | Need approval first |
| Write tests for own code | ✅ Yes | Encouraged |
| Modify restricted files | ❌ No | Unless explicitly approved |
| Ask questions about decisions | ✅ Yes | Always encouraged |
| Suggest architectural changes | ✅ Yes | But document thoroughly |
| Implement own suggestions without approval | ❌ No | Need developer approval first |

---

## 10. How to Report Success

After a successful session, include this in handoff:

```markdown
## Agent Session Summary

✅ **Memory Bank Reviewed:**
   - 00-START-HERE.md (project orientation)
   - projectbrief.md (business context)
   - techContext.md (tech decisions)
   - progress.md (Phase 1 roadmap)

✅ **Workflow Completed:**
   1. Memory bank validated (Phase 1 matches objective)
   2. Monorepo structure verified (code goes in services/api/)
   3. Architectural alignment confirmed (centralised API pattern)
   4. Local testing passed (all existing tests still pass)
   5. Commit message includes memory-bank citations

✅ **Restricted Files:**
   - No restricted files modified
   - No secrets committed
   - No other team's code touched

✅ **Ready for Review:**
   - [Commit SHA]: [Description with memory-bank references]
   - [Commit SHA]: [Description with memory-bank references]
```

---

## Questions & Clarifications

**Q: "What if the memory bank contradicts what the developer is asking?"**
A: Trust the developer. Ask for clarification: "The memory-bank says X, but you're asking for Y. Can you help me understand?" Then proceed with explicit approval.

**Q: "What if I'm unsure whether to modify a file?"**
A: Ask. Use this template: "I'm about to modify [file]. Is this allowed? Do I need approval?"

**Q: "What if memory-bank is outdated?"**
A: Point it out. Example: "Memory-bank/progress.md says Phase 1 is in progress, but I see Phase 1 is marked done. Should I update it?"

**Q: "Can I create a new folder?"**
A: Yes, if it aligns with monorepo structure (see README.md folder guide). Include a README.md explaining its purpose.

**Q: "What if I find a bug in another team's code?"**
A: Report it respectfully. Example: "I found a potential bug in services/api/models.py line 42. Should I fix it or report it to the backend team?"

---

## Document Maintenance

| Item | Frequency | Owner | Notes |
| --- | --- | --- | --- |
| Review AGENTS.md | Quarterly | CTO + Tech leads | Update if new patterns emerge |
| Check memory-bank references | Weekly | All agents | Stay synchronized |
| Audit agent commits | Weekly | Tech lead | Spot-check for rule violations |
| Update restricted files list | As needed | CTO | Add new protected files |
| Refine workflow steps | Quarterly | Team | Based on what works best |

---

## Glossary

| Term | Definition |
| --- | --- |
| **Memory Bank** | Strategic documentation in `memory-bank/` defining project context |
| **Restricted File** | File that agents can read but not modify without developer approval |
| **Architectural Decision** | Key design choice documented in memory-bank/techContext.md |
| **Monorepo Folder** | Top-level folder (uis/, services/, data/, etc.) with single responsibility |
| **Folder Owner** | Team responsible for a monorepo folder |
| **Developer** | Human who reviews and approves agent changes |
| **Session** | A continuous conversation with an agent |
| **Commit** | A change to the codebase, submitted to git |

---

## Summary

**All agents working on Brasaland Digital MUST:**

1. ✅ Read memory-bank files at session start (00-START-HERE, projectbrief, techContext, progress, README)
2. ✅ Follow 4+ mandatory workflow steps before every commit
3. ✅ Respect restricted files (never modify without approval)
4. ✅ Ask permission when in doubt
5. ✅ Cite memory-bank decisions in commit messages
6. ✅ Follow architectural decisions already made

**Break any of these rules at your own risk. Expect commits to be rejected and changes to be reverted.**

---

_Last Updated: Dec 29, 2024_
_Applies to: All AI agents, Copilot, LLM-based contributors_
_Questions? Ask the CTO or Tech Lead_

---

**Welcome to Brasaland Digital. Build carefully. Build together.** 🛡️
