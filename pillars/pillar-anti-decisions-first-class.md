---
id: pillar-anti-decisions-first-class
title: "Anti-Decisions and Non-Goals Are First-Class"
type: pillar
namespace: scope-strategy
summary: "What the company has ruled out is captured, retrievable, and surfaced in generated documents. Non-goal pillars and anti-decisions are not afterthoughts."
auto_inject: true
applicable_when: "non-goal, anti-decision, ruled out, not doing, will not, never, not building, out of scope, what we don't do"
confidence: 0.95
verified_at: 2026-05-26
verified_by: nemock
tags: [foundational, principle, strategy]
edges:
  - target: source-vision-nemock-2026-05
    type: derived_from
    weight: 0.9
related: []
source_url: null
controlled_document: false
---

# Anti-Decisions and Non-Goals Are First-Class

## Summary

What the company has explicitly ruled out is as important as what it has chosen. company-brain models this with two patterns: anti-decisions inside decision nodes (`## What This Rules Out` section), and non-goal pillars (pillars written in negative form with `auto_inject: true`).

## Why this matters

- **What got ruled out is more memorable than what got chosen.** "No physical documentation" is what people remember; "online-only documentation" is the technically-correct positive framing. Both belong in the node.
- **Non-goal pillars firewall future re-litigation.** If someone six months from now asks "should we explore the consumer market?", the non-goal pillar auto-injects and the agent answers correctly without re-running the original decision.
- **Investors and board members care most about what you've ruled out.** A founder who can articulate non-goals is signaling discipline. Generated documents (especially MRDs and investor updates) surface this explicitly.
- **New hires need to know what's out of scope.** Onboarding docs pull from non-goal pillars to teach new joiners the company's boundaries on day one.

## How it shows up

- **Decision template gets a `## What This Rules Out` section.** Mandatory in the schema; both positive and negative framings live in the same node.
- **Pillars can be written in negative form.** A pillar like "We will never enter the consumer market" carries the same first-class status as a positive pillar like "We serve B2B SaaS engineering leadership."
- **Vision intake explicitly sweeps for anti-decisions.** The six-phase flow ends with: *"Were there any 'we are NOT doing X' statements I missed?"* — because dictation buries non-goals inside positive prose.
- **MRD §10 is "What we are explicitly not doing"** — auto-generated from anti-decisions and non-goal pillars.

## Examples in this vault

- `pillar-wiki-not-management-tool` — what we won't try to be (Jira, Linear, eQMS).
- `pillar-above-design-controls` — what we won't produce (DHF, RMF, V&V).
- `pillar-local-first` — what we won't build (SaaS, proprietary sync).
