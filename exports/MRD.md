# Marketing Requirements Document

> Vault: `/Volumes/Casima/claudeCode/company-brain-vault` · Profile: `default`

## 1. Executive summary

The 4 governing principles of this company shape every section that follows. The product set is anchored on 1 product, positioned against 5 known competitors.

**Top principles:**
- [pillar-anti-decisions-first-class] **Anti-Decisions and Non-Goals Are First-Class** — What the company has ruled out is captured, retrievable, and surfaced in generated documents. Non-goal pillars and anti-decisions are not afterthoughts.
- [pillar-local-first] **Local-First. Your Vault, Your Machine, Your Git.** — company-brain runs entirely on the user's machine. The vault is markdown in the user's own git repository. No cloud product, no proprietary sync, no vendor lock.
- [pillar-strategic-models-consume-typed-nodes] **Strategic-Model Nodes Consume Other Typed Nodes** — Strategic-model artifacts (SWOT, Lean Canvas, Magic Quadrant, Porter's 5, BMC) are typed records generated from other typed records. They regenerate when underlying intelligence changes.
- [pillar-vision-evidence-different] **Vision and Evidence Are Different. We Label Them Differently.** — Every load-bearing claim cites a source node with a typed source_kind. Generated documents distinguish vision-driven from evidence-driven claims explicitly.

**What we are explicitly not doing** (full detail in §10):
- [pillar-above-design-controls] Above Design Controls, Never Inside Them
- [pillar-wiki-not-management-tool] Wiki, Not Management Tool

## 2. Vision and positioning

The company's positioning rests on the following pillars:

### Anti-Decisions and Non-Goals Are First-Class [pillar-anti-decisions-first-class]

What the company has ruled out is captured, retrievable, and surfaced in generated documents. Non-goal pillars and anti-decisions are not afterthoughts.

_Applies when:_ non-goal, anti-decision, ruled out, not doing, will not, never, not building, out of scope, what we don't do

### Local-First. Your Vault, Your Machine, Your Git. [pillar-local-first]

company-brain runs entirely on the user's machine. The vault is markdown in the user's own git repository. No cloud product, no proprietary sync, no vendor lock.

_Applies when:_ cloud, SaaS, hosted, sync, multi-tenant, data sovereignty, HIPAA, PHI, vendor lock, export, portability, on-prem

### Strategic-Model Nodes Consume Other Typed Nodes [pillar-strategic-models-consume-typed-nodes]

Strategic-model artifacts (SWOT, Lean Canvas, Magic Quadrant, Porter's 5, BMC) are typed records generated from other typed records. They regenerate when underlying intelligence changes.

_Applies when:_ SWOT, Lean Canvas, Business Model Canvas, BMC, Porter's, magic quadrant, segment profile, strategic model, positioning analysis, competitive matrix

### Vision and Evidence Are Different. We Label Them Differently. [pillar-vision-evidence-different]

Every load-bearing claim cites a source node with a typed source_kind. Generated documents distinguish vision-driven from evidence-driven claims explicitly.

_Applies when:_ provenance, citation, source, evidence, vision, claim, who said, where does this come from, support for this, references


**Vision sources** (founder-vision, strategic-thesis, domain-expertise):

- [source-vision-nemock-2026-05] _founder-vision_ — Founder Vision — nemock — May 2026

## 3. Market and personas

**Personas:**

- [persona-founder] **Founder** — Primary persona. Founder/CEO of a 1–15-person early-stage company. Technically literate, currently the source of ground truth for everything — and feeling the scalability cost of that.
- [persona-lead-marketing-manager] **Lead Marketing Manager** — Tertiary persona. Head of Marketing / VP Marketing / Senior Marketing Manager at a 15–50-person company who maintains market intelligence and produces marketing artifacts that drift from product reality without a typed graph as substrate.
- [persona-lead-product-manager] **Lead Product Manager** — Secondary persona. Head of Product / VP Product / Senior PM at a 15–50-person company whose job is to maintain product context across functions and synthesize it into planning artifacts.


## 4. Market requirements

_No market-class requirements captured yet. Use the `intake` skill to add requirements with `requirement_class: market`._

## 5. Competitive landscape

### Aha! (aha.io) [competitor-aha]

12-year-old, bootstrapped, ~$100M ARR all-in-one product development suite spanning 8 modules. Closest SaaS analog to company-brain on document-generation breadth.

- **Canonical URL:** https://aha.io

### Decision Graph (decisiongraph.dev) [competitor-decision-graph]

AGPL-3.0 typed knowledge graph for ADRs, decisions, incidents, runbooks, hiring. Highest architectural similarity score (11/16) in the competitive scan.

- **Canonical URL:** https://decisiongraph.dev

### GBrain (garrytan/gbrain) [competitor-gbrain]

Garry Tan's (YC President) opinionated agent brain with typed knowledge graph. MIT, 19.1k stars. Personal-PKM-shaped, not company-strategy-shaped. Closest direct competitor by distribution muscle.

- **Canonical URL:** https://github.com/garrytan/gbrain

### Innolitics RDM (github.com/innolitics/rdm) [competitor-innolitics-rdm]

MIT-licensed markdown + Jinja templates for medical device regulatory documentation. The only open-source medtech competitor in the scan — but templates, not a graph. Complementary, not directly competitive.

- **Canonical URL:** https://innolitics.com

### Tana (tana.inc) [competitor-tana]

Closed-cloud, $25M-funded, AI-native, typed-node, team-scope outliner. Closest commercial competitor — but different deployment model and no medtech.

- **Canonical URL:** https://tana.inc


## 6. Evidence vs. vision split

A breakdown of which claims in this vault are grounded in evidence (customer interviews, market data, internal telemetry, FDA filings, web snapshots, press releases) and which are vision-driven (founder vision, strategic thesis, domain expertise). Both are legitimate; conflating them silently is the failure mode this section prevents.

- **Evidence-derived claims:** 1
- **Vision-derived claims:** 5
- **Uncited claims:** 0

## 7. Open questions

- [question-primary-entity-marking] **How should generators identify the primary entity (persona, product, competitor) when multiple exist?** — MRD and one-pager generators currently select by alphabetical sort of node id. This produced wrong results in the meta-vault (fractional-exec persona surfaced instead of medtech-founder). Need a mechanism to mark primary entities.

## 8. What we are explicitly not doing


**Non-goal pillars** (durable boundaries):

### Above Design Controls, Never Inside Them [pillar-above-design-controls]

company-brain is the planning layer where strategic thinking happens before anything becomes a controlled record. It produces no controlled documents.

_Applies when:_ design controls, DHF, design history file, controlled document, eQMS, 21 CFR 820, ISO 13485, IEC 62304, V&V protocol, traceability matrix, risk management file

### Wiki, Not Management Tool [pillar-wiki-not-management-tool]

company-brain is a knowledge tool that produces documents informing management. It does not perform management itself.

_Applies when:_ project management, sprint, Gantt, OKR, scorecard, scheduling, real-time, daily standup, kanban, backlog, capacity, burndown, ticketing, daily check-in




## 9. Sources

A bibliography of every source node in this vault, labeled by `source_kind`. Citations elsewhere in this document point at the node ids listed here.

| Source | Kind | Title |
|---|---|---|
| [source-aha-deep-dive-2026-05-26] | prior-internal-doc | Aha! Deep Dive and Roadmap Implications — v0.2.0 — 2026-05-26 |
| [source-competitive-brief-2026-05-26] | prior-internal-doc | company-brain Competitive Brief — v0.1.0 — 2026-05-26 |
| [source-mrd-2026-05-26] | prior-internal-doc | company-brain MRD — v0.1.0 — 2026-05-26 |
| [source-prd-2026-05-21] | prior-internal-doc | company-brain PRD — v0.3.0 — 2026-05-21 |
| [source-vision-nemock-2026-05] | founder-vision | Founder Vision — nemock — May 2026 |

---

_company-brain v0.7.0 · MRD generated 2026-05-26 from vault at `/Volumes/Casima/claudeCode/company-brain-vault`._
