---
id: competitor-decision-graph
title: "Decision Graph (decisiongraph.dev)"
type: competitor
namespace: competitive
summary: "AGPL-3.0 typed knowledge graph for ADRs, decisions, incidents, runbooks, hiring. Highest architectural similarity score (11/16) in the competitive scan."
auto_inject: false
confidence: 0.85
verified_at: 2026-05-26
verified_by: nemock
staleness_signal: "Refresh immediately if Decision Graph ships planning-document generation or a medical-device profile. Quarterly otherwise."
tags: [competitor, top-threat, oss, direct-architectural]
legal_name: "Decision Graph"
canonical_url: https://decisiongraph.dev
edges:
  - target: source-competitive-brief-2026-05-26
    type: derived_from
    weight: 0.9
related: []
source_url: https://decisiongraph.dev
controlled_document: false
---

# Decision Graph (decisiongraph.dev)

## At a glance

- **License:** AGPL-3.0.
- **Architecture:** Markdown + YAML frontmatter + 12 typed record types + typed edges + CLI + PR workflow.
- **Vocabulary:** ADR, Decision, Strategy, Incident, Runbook, Process, Policy, Meeting, Hiring, Customer, Opportunity, Legal.
- **CLI verbs:** `dg new`, `dg link`, `dg serve`, `dg list`, `dg why`, `dg impact`.
- **Architectural similarity to company-brain:** **11/16 — highest in the entire scan.**
- **Doc generation:** None (visualizes records).
- **Medical-device profile:** None.

## Positioning

Text-based knowledge graph for organizational decision-making and operational memory. Decisions live in markdown with YAML frontmatter, reviewed in PRs, tracked with `git blame`. Live demos for Pied Piper (fictional) and Microsoft.

## Why it matters

The architectural template is identical to company-brain's. Different vocabulary, different use case (retrospective org memory vs. prospective strategy), but the same skeleton. If Decision Graph adds planning-doc generators and a medical-device vocabulary, they're a direct competitor.

## Where they win

- Architectural parity.
- Decision/ops vocabulary is well-suited for ADR + incident + runbook tracking.
- Live demos for recognizable orgs give credibility.
- AGPL signals commercial-OSS intent in the Sourcegraph/MinIO mold.

## Where we win

- 21 planning-document generators.
- Strategy-shaped vocabulary (product, persona, competitor, pillar, IFU, regulatory-clearance) vs. their decision/ops shape.
- Medical-device profile.
- Prospective (generate what you need to ship next week) vs. retrospective (remember why we decided two years ago).
- Anti-decisions as first-class.

## Time-to-overlap

6–12 months if they choose to extend into planning-doc generation + medtech vocabulary.

## Battle card

`battle-cards/decision-graph.md` in `CompanyWiki/`.
