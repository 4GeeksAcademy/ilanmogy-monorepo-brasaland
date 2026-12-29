# Brasaland AI Engineering Project — Business Brief

## Project Overview

**Brasaland** is a grilled food restaurant chain with 14 company-owned locations across two countries: **Colombia** (Medellín headquarters + regional locations) and **United States** (Florida operations). Founded in 2008, the company has grown from a single family-run restaurant to a ~115-person organization generating approximately **$6 million in annual revenue**.

---

## The Business Problem

Brasaland operates a **two-country, multi-location business using tools designed for a single restaurant**. This mismatch creates systemic inefficiencies across every operational function:

### Core Challenges

1. **No Real-Time Visibility**
   - Operations leadership cannot answer basic questions like "How many covers served today in Miami?" or "Which location has the highest ticket average this month?" without phone calls and manual reports.
   - Decisions are made on intuition, PDF reports that arrive Tuesday mornings, and weekly phone calls rather than live data.

2. **Fragmented Operations**
   - Each of 14 locations operates in near-complete isolation with no centralized coordination.
   - Ingredient orders placed by WhatsApp and phone calls rather than data-driven demand forecasting → frequent stockouts or overstock.
   - No consolidated view of sales, inventory, or staffing across locations.

3. **No Customer Data or Digital Engagement**
   - Loyalty programme (Brasa Points) runs on physical stamp cards that 60% of customers don't use and generate zero insight.
   - No understanding of who Brasaland's customers are, what they buy, or when they visit.
   - 2008-era website (static, no online ordering capability) with a 2.8 app rating.

4. **Supplier & Procurement Blindness**
   - ~20 suppliers across two countries negotiated separately with no consolidated purchasing data.
   - Price changes discovered on invoices rather than managed proactively.
   - No visibility into what the chain is actually spending on ingredients and supplies.

5. **HR & Compliance Complexity**
   - 115 employees across two markets with very different labour laws managed via email and Excel.
   - Onboarding new staff (high turnover in kitchens) is entirely manual.
   - No HR dashboards tracking turnover, absenteeism, or vacancy fill rates.

6. **Inconsistent Standards & Training**
   - Training materials scattered across Google Drive; impossible to navigate.
   - Recipe and procedure updates take days to communicate to 14 locations in two languages.
   - No systematic way to ensure a Brasaland burger is prepared identically in Medellín and Miami.

---

## Why This Matters

Brasaland is **profitable and has a loyal customer base** — but it's being outpaced by competitors (even smaller chains) with:
- Digital ordering and customer engagement platforms
- Data-driven marketing and personalization
- Operational dashboards that enable managers to act on information instead of instinct
- Automated supply chain and HR workflows

**The strategic objective:** Keep the soul of what makes Brasaland good (consistent taste, warm service, speed) while building the systems that let it grow sustainably across two markets.

---

## Project Objectives

### Primary Goals

1. **Build a unified digital platform** (`Brasaland Digital`) that connects locations, customers, suppliers, and leadership across both countries and time zones.

2. **Enable real-time visibility and automation** at every operational level:
   - **Restaurant Operations**: Real-time sales dashboards per location, intelligent ordering, automated alerts
   - **Procurement**: Supplier management with price tracking and negotiation leverage
   - **Customer Experience**: Digital loyalty app, online ordering, personalized marketing
   - **People & Culture**: HR portal, automated onboarding, turnover/absence dashboards
   - **Training & Quality**: Searchable recipe database, structured onboarding, simultaneous update distribution
   - **Executive Leadership**: Executive dashboard, natural-language AI query assistant, automated weekly reports

3. **Maintain consistency and brand integrity** while enabling scale in two markets and languages.

---

## Organizational Structure

The company is led by **CEO Mariana Restrepo** (daughter of founder, elevated in 2019). The mandate to build digital systems is owned by an internal team called **Brasaland Digital**.

| Department | Lead | Location | Key Responsibility |
| --- | --- | --- | --- |
| Restaurant Operations | Felipe Guerrero | Medellín | 14 locations, daily kitchen/staff management, supply orders |
| Procurement & Suppliers | Lucía Fernández | Medellín | ~20 supplier relationships, price negotiation, consolidated purchasing |
| Marketing & Digital | Camila Ospina | Medellín | Website, social media, loyalty programme, customer engagement |
| People & Culture | Ashley Turner | Miami | 115 employees, HR processes, two-country labour compliance |
| Training & Quality | Jake Morrison | Miami | Recipes, procedures, multilingual training materials, consistency |
| Technology (CTO) | Nicolás Park | Medellín | Small team; building Brasaland Digital from near-zero |
| Executive Leadership | Mariana Restrepo | Medellín | CEO; strategic decisions, two-country growth, board alignment |

---

## Who Benefits From This Project

**Primary Users (Stakeholders Directly Impacted)**

1. **Restaurant Managers & Kitchen Staff** (across 14 locations)
   - Real-time sales data, automated ordering, training materials in one place
   - Reduces manual work and improves consistency

2. **Procurement & Finance Teams**
   - Consolidated purchasing visibility, supplier dashboards, price alerts
   - Enables central negotiation and cost control

3. **Marketing & Customer-Facing Teams**
   - Digital loyalty app, customer behaviour data, personalization engine
   - Builds deeper customer relationships and repeat business

4. **HR & People Teams** (Colombia & Miami)
   - Digital HR portal, onboarding automation, KPI dashboards
   - Reduces administrative overhead and improves retention visibility

5. **Training & Quality Leadership**
   - Centralized, searchable recipe database with multilingual support
   - Instant update distribution to all 14 locations
   - Proof of training completion

6. **Executive Leadership**
   - Real-time exec dashboard, AI-powered insights, automated reporting
   - Data-driven decision-making instead of intuition

**Secondary Users (Indirect Benefit)**

- **Customers**: Better digital experience, online ordering, personalized loyalty rewards, consistent quality
- **Suppliers**: Clearer demand signals, consolidated negotiations, payment accuracy
- **New Employees**: Structured onboarding, accessible training materials, clear procedures

---

## Project Scope

### Deliverables (Planned by Milestone)

This is a **multi-milestone project** (spanning course objectives from Web through Agents, Workflows, and Real-time Telemetry). Key systems to be built:

1. **Customer-Facing UI** (Loyalty App, Website, Ordering)
   - Bilingual website (Spanish/English)
   - Digital loyalty and ordering app
   - Customer CRM and behaviour tracking

2. **Central API & Microservices** (FastAPI backend)
   - Locations, menus, sales, customers, suppliers, HR data
   - Webhook integrations with POS systems
   - Real-time sales telemetry

3. **Data Pipeline** (ETL, Aggregation, ML)
   - Raw data ingestion from locations (sales, inventory, HR events)
   - Data cleaning and transformation
   - Demand forecasting and ML models

4. **AI Agents & Automation**
   - **Executive AI Assistant**: Natural-language queries on company performance
   - **Support Agent**: Customer service chatbot
   - **Training & Onboarding Agent**: Interactive training for new staff
   - **Supplier & Procurement Agent**: Price negotiation support
   - **Demand Forecasting**: Ingredient ordering optimization

5. **Operational Dashboards**
   - Real-time sales per location (COP & USD)
   - Inventory and ordering status
   - HR metrics (turnover, absenteeism, vacancy fill)
   - Executive summary dashboard

6. **Workflows & Automation** (n8n, Make, or Zapier)
   - Automated alerts (no sales during opening hours)
   - Nightly ETL from locations to central data warehouse
   - Automated weekly executive reports
   - New hire onboarding workflows

---

## Success Criteria

### Immediate Impact (Months 1–3)

- [ ] Bilingual website (ES/EN) live and replacing outdated 2019 version
- [ ] Data pipeline ingesting sales, inventory, and HR data from at least 3–5 pilot locations
- [ ] Real-time sales dashboard (by location, currency, time period)
- [ ] Executive AI assistant answering natural-language queries on sales/operations

### Medium-Term (Months 4–6)

- [ ] Digital loyalty app (mobile-first, iOS & Android) with 1,000+ active users
- [ ] Supplier management platform with price tracking and alert system
- [ ] HR portal (holiday requests, absence management, KPI dashboard)
- [ ] Automated weekly executive reports (email/dashboard)
- [ ] All 14 locations feeding data to central system

### Long-Term (Months 7+)

- [ ] Demand forecasting model improving ingredient order accuracy by 20%+
- [ ] Customer personalization engine driving 10%+ increase in repeat visits
- [ ] Training platform with searchable recipe database and onboarding certification
- [ ] Multi-country compliance and labour-law automation built into HR workflows

---

## Why Brasaland Is Compelling

### For the AI Engineering Student

- **Real business domain** that any customer understands (everyone eats at restaurants)
- **Multi-market complexity** (two countries, two currencies, two labour markets, two languages)
- **Rich AI opportunities**: forecasting, NLP (queries), personalization, automation, data quality
- **Tangible impact**: Not abstract exercises — the systems you build will genuinely improve how 115 people work and serve customers
- **End-to-end systems thinking**: UI, API, data pipeline, AI, workflows, operations — the full modern stack

### For Mariana & Brasaland Digital

- **Proven use case**: The problems are real and measurable (operational efficiency, customer insights, revenue impact)
- **Scalable foundation**: Systems built now will support growth to 20, 30, 50+ locations without redesign
- **Competitive advantage**: Smaller, newer chains are winning with digital-first operations — Brasaland must catch up
- **Data moat**: First-party customer and operations data becomes a strategic asset for personalization and expansion

---

## Key Constraints & Considerations

1. **Language & Cultural Sensitivity**: Spanish/English support from day one; Colombian and US market differences matter
2. **Labour Law Compliance**: HR systems must respect two different legal frameworks (Colombia vs. Florida)
3. **Cost Sensitivity**: A $6M revenue company cannot overspend on infrastructure; cloud costs and licensing must be justified
4. **Change Management**: 115 employees across two countries — adoption requires clear communication and training
5. **Data Privacy**: Collect and use customer data responsibly; comply with both Colombian and US regulations
6. **Legacy POS Integration**: Current point-of-sale systems in each country are different; must be bridged, not replaced immediately
7. **Operational Continuity**: Systems must not disrupt daily operations; rollout must be gradual and fault-tolerant

---

_This project brief is the north star for all technical decisions and feature prioritization. When in doubt, ask: "Does this help Brasaland operate like a modern company without losing its soul?"_
