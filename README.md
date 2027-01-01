# Mhd Wael Abo Kalam

**Applied AI & Agent Reliability Engineer building and shipping AI agents, operational SaaS, and bilingual (AR/EN) customer products.**

I take products from the data model and API to the interface, tests, and deployment. My strongest work combines probabilistic AI with deterministic business rules, idempotent tool recovery, explicit permissions, and human review.

**[Interactive Portfolio & Live Labs](https://waelabokalam.github.io/)** · [TQEN](https://tqentech.com) · [Crave It](https://craveitsyria.com) · [Architecture & Case Studies](https://github.com/waelabokalam/production-systems-architecture) · [Email](mailto:wael.bt2@gmail.com)

## Shipped systems

### TQEN — Restaurant Intelligence & Public AI Agent SaaS

[Live product](https://tqentech.com) · [Interactive invoice lab](https://waelabokalam.github.io/#lab-invoices) · [Architecture walkthrough](https://github.com/waelabokalam/production-systems-architecture/blob/main/case-studies/tqen.md)

Multi-organization, multi-branch restaurant intelligence with an OCR supplier-invoice pipeline, editable verification drafts, deterministic supplier/item matching, approval queues, audit trails, and conversational AI agents.

- **Next.js · TypeScript · FastAPI · PostgreSQL/Supabase · Haystack · Qdrant**
- Deterministic validation reduced bad OCR invoice passes from **24 → 0** across 40 synthetic Arabic/English extracts.
- Separate OCR verification and conversational RAG service paths, with SSE workflow events in the interface.
- **108 automated tests at the documented delivery milestone.** Current scoped verification is recorded in the case study.

### ATG — Logistics & Workflow Operations Platform

[Interactive workflow](https://waelabokalam.github.io/#atg) · [Architecture case study: roles, snapshots and notification outbox](https://github.com/waelabokalam/production-systems-architecture/blob/main/case-studies/atg.md)

Client-delivered, **six-role TypeScript monorepo** spanning mobile and Administration web. Freight workflows use **Case → Milestone → Task**, immutable per-shipment template snapshots, dependency locks, private documents, review/correction history and Client-safe projections.

- **React Native / Expo SDK 52 · Expo Router · Expo Web · Cloudflare Pages · Supabase/PostgreSQL**
- Documented delivery baseline: **54 RLS-protected tables · 30 migrations · 15 Edge Functions**.
- **508 backend acceptance assertions passed**, separately from the **93/93 package/workflow test baseline**; latest local package verification: **95 passed**.

### Crave It — Bilingual Cloud-Kitchen & Subscription Operations

[Live product](https://craveitsyria.com) · [Interactive meal-plan flow](https://waelabokalam.github.io/#crave) · [Architecture walkthrough](https://github.com/waelabokalam/production-systems-architecture/blob/main/case-studies/crave-it.md)

Independently shipped English/Arabic meal planning, ordering, subscriptions, and kitchen operations. The operational workflow connects approved requests and scheduled meals to preparation, dispatch, and delivery tracking.

- **React · TypeScript · Supabase · RLS · Cloudflare Workers**
- Owner and kitchen permissions, Arabic RTL and translation parity, localized ordering, and explicit kitchen states.

Commercial implementations stay private. The public [showcase](https://github.com/waelabokalam/production-systems-architecture) and [interactive portfolio](https://waelabokalam.github.io/) contain architecture diagrams, live browser validators, design decisions, synthetic boundary examples, and dated verification summaries.

## Public code to inspect

| Project | Engineering focus | Evidence |
|---|---|---|
| [AI Connect Reliability Lab](https://github.com/waelabokalam/ai-connect-reliability-lab) | MCP tool-call idempotency, dropped-response replay recovery, local Qwen3-1.7B evals, and deterministic invoice guardrails (TypeScript) | **720 scripted scenario runs (600 injected faults)** · **0 duplicate tool executions** on replay recovery · 7 recorded local Qwen runs (7/7 valid JSON, 3/7 evidence-verified). |
| [Production Systems Architecture](https://github.com/waelabokalam/production-systems-architecture) | Sanitized architecture diagrams, executable specs, and verification logs for TQEN, ATG, and Crave It | Reproducible **24 → 0** invoice validation benchmark, OTel trace logs, and RLS access matrices. |
| [ClinicalBridge](https://github.com/waelabokalam/clinicalbridge) | Four specialist agents plus an orchestrator; LangChain, Gemini and ChromaDB RAG; critical-alert bypass and OpenTelemetry tracing | **5/5 gold scenarios, 15/15 failure-mode checks**, including manual review; 8 offline tracing/stress checks and a documented schema bug-fix iteration. Academic prototype using synthetic records. |
| [FitCircle Booking Assistant](https://github.com/waelabokalam/fitcircle-booking-assistant) | Bilingual Arabic/English booking extraction separated from deterministic 7-day slot availability (TypeScript) | Deterministic slot resolution, local credential-free test mode, and documented live-model results. |
| [Fraud MLOps](https://github.com/waelabokalam/fraud-mlops) | Stratified evaluation, training-only SMOTE, Random Forest, FastAPI, MLflow, Docker and CI/CD | **91.18% recall · 83.78% precision · 87.32% F1** on the project's held-out evaluation dataset. |

## How I work

- Build a complete vertical slice, including authorization and failure handling.
- Keep model output separate from permission, matching, and approval decisions.
- Make behavior inspectable through tests, traces/events, and concise technical documentation.
- Use AI coding tools with explicit scope, code review, and regression evidence.

**Core stack:** Python, TypeScript, JavaScript, Next.js, React, React Native/Expo, FastAPI, PostgreSQL, Supabase (RLS), Haystack, Qdrant, LangChain, MCP, Docker, MLflow, and GitHub Actions.

B.Sc. Artificial Intelligence Engineering, Bahçeşehir University, 2026. UTC+3 with EU/UK/Gulf workday overlap for remote contracts; open to remote roles and UAE/Qatar relocation.
