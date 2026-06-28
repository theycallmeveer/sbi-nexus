# SBI NEXUS
### Autonomous Financial Intelligence for Every Indian

> **SBI Hackathon @ Global Fintech Fest 2026**  
> Theme: Agentic AI & Emerging Tech | Customer Acquisition & Digital Adoption

---

## What is NEXUS?

SBI NEXUS is a 7-agent AI system that builds a living **Financial Twin** for every SBI customer and acts as a proactive relationship manager — not a chatbot.

**Three layers. One intelligence platform.**

| Layer | Who it serves | What it does |
|---|---|---|
| **NEXUS** | Existing SBI customers | Life-event intelligence + autonomous product actions |
| **KARZ** | Gig workers / thin-file customers | Behavioral Credit Score → first formal financial product |
| **ECOSYSTEM** | All actors | Financial Twin as consent-controlled trust credential |

---

## The Problem

- **11.3 crore** Jan Dhan accounts are inoperative *(Parliament Q&A, Dec 2024)*
- **15 crore** gig workers have zero CIBIL score — invisible to formal credit
- SBI products/customer: **2.9** vs ICICI **4.2** — a gap worth thousands of crores
- **98.2%** of SBI transactions already digital — the infrastructure is ready *(SBI FY25 Annual Report)*

---

## The Solution

One intelligence layer that meets every Indian where they are — formal employee or Swiggy delivery partner.

```
RELATIONSHIP MODE (existing customers)        IDENTITY MODE (thin-file / gig)
─────────────────────────────────             ────────────────────────────────
Entry: YONO / SBI app                         Entry: WhatsApp (Hindi)
Data:  Transaction history + AA data          Data:  UPI stream + cash flow patterns
First: Life event detection + products        First: Behavioral Credit Score + micro-loan
Goal:  Deepen relationship                    Goal:  Build credit identity → graduate to NEXUS
```

---

## Architecture — 7-Agent System

```
┌─────────────────────────────────────────────────────────┐
│                    DATA INTAKE                          │
│  Auditor Agent                                          │
│  Pipeline A: SBI history + AA Framework data            │
│  Pipeline B: UPI stream + behavioral signals (KARZ)     │
│  Output: Financial Twin JSON (with confidence scores)   │
└──────────────────────┬──────────────────────────────────┘
                       ↓
┌─────────────────────────────────────────────────────────┐
│                  INTELLIGENCE LAYER                     │
│  Life Event Oracle    → 40+ signals, 12 event types     │
│  Credit Intelligence  → 5-dim Behavioral Credit Score   │
│  Opportunity Strategist → 3-tier recommendation engine  │
└──────────────────────┬──────────────────────────────────┘
                       ↓
┌─────────────────────────────────────────────────────────┐
│                    TRUST LAYER                          │
│  Guardian Agent   → NPA early warning + risk checks     │
│  Concierge Agent  → Executes approved actions via APIs  │
│  Ecosystem Agent  → Consent-gated partner data sharing  │
└─────────────────────────────────────────────────────────┘
```

**Built with LangGraph** — stateful multi-agent orchestration with verified Indian production deployments (IDFC First Bank).

---

## Tech Stack — 100% Free

| Layer | Tool |
|---|---|
| Agent Orchestration | LangGraph (Python) |
| Primary LLM | Gemini 2.0 Flash via Google AI Studio |
| Speed / Voice | Groq + Llama 3.3 70B |
| Database | Supabase PostgreSQL + pgvector |
| Indian Languages | Bhashini API (22 languages, Govt. of India) |
| Workflow Automation | N8N (self-hosted) |
| Frontend | Next.js + React |
| Observability | LangSmith (free tier) |
| Deployment | Vercel (free tier) |

---

## Demo Personas

### Priya Sharma — NEXUS Relationship Mode
- 24 yrs · Mumbai · IT Sector · Salary ₹65,000/mo
- NEXUS detects: first salary jump +40% + new recurring split payment + flat search signals
- Life Event Oracle: *Apartment purchase — 78% confidence — 12-18 months*
- NEXUS acts: Home loan pre-approved (₹38L) + Term insurance (₹1Cr) + Savings Plus upgrade
- **Result: One card. One tap. 90 seconds. No branch visit.**

### Arjun Mehta — KARZ Identity Mode
- 27 yrs · Patna · Swiggy delivery · ₹18K/mo UPI inflows · CIBIL: N/A
- KARZ scores 36 months of UPI data across 5 behavioral dimensions
- **KARZ Score: 81/100** → ₹20,000 micro-loan generated
- Approved via WhatsApp in Hindi — first loan in formal banking
- **Graduation path:** KARZ score → CIBIL building → Full NEXUS relationship

---

## Business Impact

| Revenue Stream | Modelled Impact |
|---|---|
| NEXUS Cross-sell (2.9 → 3.5 products/customer) | ₹3,500 Cr/yr |
| KARZ New Acquisition (1Cr gig workers) | ₹2,100 Cr/yr |
| Ecosystem Platform Fees + NPA Prevention | ₹1,500+ Cr/yr |
| **Total Modelled Impact (FY27)** | **₹7,100 – ₹10,100 Cr/yr** |

*Benchmark: DBS Bank unlocked S$1B in AI value across 13M customers. SBI has 500M.*

---

## Regulatory Architecture

- **FIU Positioning**: NEXUS operates as an FIU within RBI's Account Aggregator framework
- **3-Tier Recommendations**: Educational insights → SBI product suggestions → Regulated advice (locked)
- **DPDP Act 2023 Compliant**: 4 independently toggleable consent scopes, fully revocable
- **Audit Trail**: Every agent action logged to immutable trail via LangSmith

---

## Repository Structure

```
sbi-nexus/
├── agents/                  # All 7 LangGraph agents
│   ├── auditor.py
│   ├── life_event_oracle.py
│   ├── credit_intelligence.py
│   ├── opportunity_strategist.py
│   ├── guardian.py
│   ├── concierge.py
│   └── ecosystem.py
├── core/
│   ├── state.py             # Shared AgentState definition
│   ├── financial_twin.py    # Financial Twin data model
│   └── graph.py             # LangGraph orchestration
├── data/
│   ├── personas/            # Synthetic demo personas (Priya, Arjun)
│   └── schema.sql           # Supabase Financial Twin schema
├── frontend/
│   └── components/          # React card-based approval UI
├── config/
│   └── settings.py          # Environment + model config
├── requirements.txt
└── README.md
```

---

## Team

**Ishank (Veer) Chauhan** | B.Tech CSE | BML Munjal University, Gurugram  
Solo submission · SBI Hackathon @ Global Fintech Fest 2026
