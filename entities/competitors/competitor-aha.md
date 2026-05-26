---
id: competitor-aha
title: "Aha! (aha.io)"
type: competitor
namespace: competitive
summary: "12-year-old, bootstrapped, ~$100M ARR all-in-one product development suite spanning 8 modules. Closest SaaS analog to company-brain on document-generation breadth."
auto_inject: false
confidence: 0.9
verified_at: 2026-05-26
verified_by: nemock
staleness_signal: "Refresh immediately if Aha! ships a medical-device template, adds HIPAA, or open-sources any part of their schema. Quarterly otherwise."
tags: [competitor, top-threat, saas, doc-breadth-analog]
legal_name: "Aha! Labs Inc"
canonical_url: https://aha.io
edges:
  - target: source-competitive-brief-2026-05-26
    type: derived_from
    weight: 0.9
  - target: source-aha-deep-dive-2026-05-26
    type: derived_from
    weight: 0.95
related: []
source_url: https://aha.io
controlled_document: false
---

# Aha! (aha.io)

## At a glance

- **Founded:** 2013.
- **Funding:** Bootstrapped (no VC). ~$45–65M reported revenue. $100M ARR self-claim 2022. ~86 employees.
- **Customers:** 5,000+. Known logos: Microsoft, GitHub, HP.
- **License:** Closed SaaS, multi-tenant, hosted on AWS.
- **Modules:** 8 — Roadmaps, Ideas, Develop, Knowledge, Whiteboards, Discovery, Teamwork, **Builder** (2026 AI app generation + AWS deploy).
- **Pricing:** Roadmaps $59–$149/u/mo + Discovery $39 + Whiteboards $9 + Ideas Advanced $20 + Builder $59–$149.
- **AI:** Elle — embedded across all modules + Research agent (Q1'26) + Custom agents.
- **MCP server:** Yes (2025). Exposes records to Claude / ChatGPT / Copilot with read+search+create+update (no delete).
- **Security:** ISO 27001, GDPR. **No HIPAA, no BAA.**
- **Account export/backup:** Enterprise+ tier only (paywalled).

## Positioning

All-in-one product development suite spanning strategy → discovery → roadmap → build → ship → measure. Architectural conceit: same typed record (initiative → feature → requirement) appears in different views across modules — Gantt in Roadmaps, Kanban in Develop, vote target in Ideas.

## Why it matters

Closest SaaS analog to company-brain on document-generation breadth. They generate PRDs, MRDs, business plans, roadmaps, presentations, prototypes — all from a closed proprietary schema in Aha!'s cloud.

## Where they win

- Document breadth from one record graph (PRD + MRD + business plan + roadmap).
- 12 years of polish.
- 5,000+ customers, established brand.
- All-in-one reduces tool sprawl.
- Strategic-model templates as first-class records.
- Already-shipped MCP server.

## Where we win

- Open source + MIT (vs. closed SaaS).
- Local-first / data sovereignty.
- Free vs. $59–$149/user/month.
- Medical-device profile (Aha! has none).
- **HIPAA-compatible by construction** — Aha! has no BAA, decisive gap for any medtech buyer touching PHI.
- Account portability is the *default*, not a paywall.
- Markdown in git as source of truth.
- Anti-decisions and non-goal pillars as first-class.

## Strategic note

Aha! is what company-brain would become if it answered every customer request "yes." See `aha-deep-dive-and-roadmap.md` in CompanyWiki/ for full analysis + locked v1.x roadmap priorities.

## Battle card

`battle-cards/aha.md` in `CompanyWiki/`.
