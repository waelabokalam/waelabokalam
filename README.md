# Mhd Wael Abo Kalam

**Full-Stack AI Engineer building and shipping AI agents, operational SaaS, and bilingual customer products.**

I take products from the data model and API to the interface, tests, and deployment. My strongest work combines probabilistic AI with deterministic business rules, explicit permissions, and human review.

[TQEN](https://tqentech.com) · [Crave It](https://craveitsyria.com) · [Architecture & case studies](https://github.com/waelabokalam/production-systems-architecture) · [LinkedIn](https://www.linkedin.com/in/wael-abokalam-500390329/) · [Email](mailto:wael.bt2@gmail.com)

## Shipped systems

### TQEN — Restaurant Intelligence & Public AI Agent SaaS

[Live product](https://tqentech.com) · [Architecture walkthrough](https://github.com/waelabokalam/production-systems-architecture/blob/main/case-studies/tqen.md)

Multi-organization, multi-branch restaurant intelligence with an OCR supplier-invoice pipeline, editable verification drafts, deterministic supplier/item matching, approval queues, audit trails, and conversational AI agents.

- **Next.js · TypeScript · FastAPI · PostgreSQL/Supabase · Haystack · Qdrant**
- Separate OCR verification and conversational RAG service paths, with SSE workflow events in the interface.
- **108 automated tests at the documented delivery milestone.** Current scoped verification is recorded in the case study.

### ATG — Logistics & Workflow Operations Platform

[Read the ATG architecture case study: roles, snapshots and notification outbox](https://github.com/waelabokalam/production-systems-architecture/blob/main/case-studies/atg.md)

Client-delivered, **six-role TypeScript monorepo** spanning mobile and Administration web. Freight workflows use **Case → Milestone → Task**, immutable per-shipment template snapshots, dependency locks, private documents, review/correction history and Client-safe projections.

- **React Native / Expo SDK 52 · Expo Router · Expo Web · Cloudflare Pages · Supabase/PostgreSQL**
- Documented delivery baseline: **54 RLS-protected tables · 30 migrations · 15 Edge Functions**.
- **508 backend acceptance assertions passed**, separately from the **93/93 package/workflow test baseline**; latest local package verification: **95 passed**.

### Crave It — Bilingual Cloud-Kitchen & Subscription Operations

[Live product](https://craveitsyria.com) · [Architecture walkthrough](https://github.com/waelabokalam/production-systems-architecture/blob/main/case-studies/crave-it.md)

Independently shipped English/Arabic meal planning, ordering, subscriptions, and kitchen operations. The operational workflow connects approved requests and scheduled meals to preparation, dispatch, and delivery tracking.

- **React · TypeScript · Supabase · RLS · Cloudflare Workers**
- Owner and kitchen permissions, Arabic RTL and translation parity, localized ordering, and explicit kitchen states.

Commercial implementations stay private. The public [showcase](https://github.com/waelabokalam/production-systems-architecture) contains architecture diagrams, design decisions, synthetic boundary examples, and dated verification summaries.

## Public code to inspect

| Project | Engineering focus | Evidence |
|---|---|---|
| [ClinicalBridge](https://github.com/waelabokalam/clinicalbridge) | Four specialist agents plus an orchestrator; LangChain, Gemini and ChromaDB RAG; critical-alert bypass and source attribution | **5/5 gold scenarios, 15/15 failure-mode checks**, including manual review; 8 stress cases and a documented bug-fix iteration. Academic prototype using synthetic records. |
| [Fraud MLOps](https://github.com/waelabokalam/fraud-mlops) | Stratified evaluation, training-only SMOTE, Random Forest, FastAPI, MLflow, Docker and CI/CD | **91.18% recall · 83.78% precision · 87.32% F1** on the project's held-out evaluation dataset. |
| [Nexus AI Workspace](https://github.com/waelabokalam/Nexus-ai-workspace) | Next.js AI-demo frontend, chunk-safe SSE parsing, workflow-state rendering and server-side proxy boundaries | Public source and focused parser/proxy/session regression tests. |

## How I work

- Build a complete vertical slice, including authorization and failure handling.
- Keep model output separate from permission, matching, and approval decisions.
- Make behavior inspectable through tests, traces/events, and concise technical documentation.
- Use AI coding tools with explicit scope, code review, and regression evidence.

**Core stack:** Python, TypeScript, JavaScript, Next.js, React, FastAPI, PostgreSQL, Supabase, Haystack, Qdrant, LangChain, Docker, MLflow and GitHub Actions.

B.Sc. Artificial Intelligence Engineering, Bahcesehir University, 2026. Based in Istanbul, UTC+3, with EU/UK overlap for remote work; open to UAE, Qatar and global relocation.
