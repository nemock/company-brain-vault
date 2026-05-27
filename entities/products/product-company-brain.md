---
id: product-company-brain
title: "company-brain"
type: product
namespace: scope-strategy
summary: "Open-source AI-native knowledge graph for companies. Typed markdown nodes in a git repo, generates 21 planning documents, medical-device profile available, MIT-licensed, runs locally."
auto_inject: true
applicable_when: "company-brain, our product, the product, what we ship, what we sell, the wiki, the tool"
primary: true
confidence: 0.95
verified_at: 2026-05-26
verified_by: nemock
staleness_signal: "Revise on every v0.x.0 release that changes positioning or scope."
tags: [product, primary, foundational]
edges:
  - target: source-prd-2026-05-21
    type: derived_from
    weight: 0.95
    note: "Product definition formalized in the PRD."
  - target: source-vision-nemock-2026-05
    type: derived_from
    weight: 0.9
related: []
source_url: https://github.com/nemock/company-brain
controlled_document: false
---

# company-brain

## Summary

company-brain is an open-source, AI-native knowledge graph for companies. It captures company knowledge as typed markdown nodes (products, personas, competitors, decisions, pillars, indications-for-use, regulatory-clearances, hazards, requirements, metrics) connected by typed edges, all living in a git repository. It generates 21 planning documents from the graph.

## Distribution

- **License:** MIT.
- **Distribution:** `uv tool install git+https://github.com/nemock/company-brain`.
- **Runtime:** Python CLI (`cb`) + 7 Claude Code skills.
- **Repository:** github.com/nemock/company-brain.
- **Current version:** 0.7.0 (May 2026).

## Architecture

- **Vault is a git repository.** `cb scaffold` initializes the vault as a git repo. Collaboration via standard PR workflows.
- **Skills own knowledge writing** (intake, atomize). LLM-driven, conversational, produce markdown.
- **CLI owns rendering, validation, viewer, analytics, git scaffolding.** Deterministic, never writes node content.
- **Profile-aware schema.** v1 ships `default` and `medical-device` profiles; reserved slots for `saas`, `hardware`, `services`.

## The seven skills

- `vault-architect` — scaffold a new vault.
- `intake` — conversational capture into typed nodes (11 sub-modes including vision, product, competitor, IFU, clearance, risk, meeting-notes).
- `atomize` — ingest existing markdown, Word, PDF, transcripts, image screenshots.
- `query` — answer questions against the graph with citations.
- `doc-generate` — 21 generators (MRD, one-pager, PID, business plan, sales battle card, competitive brief, IFU comparison, risk register, SRD/SRS/HRS, decision log, press release, investor update, onboarding doc, etc.).
- `maintain` — repair, decay, audit, INDEX.md regeneration.
- `visualize` — D3 interactive HTML viewer with graph / IFU-chain / predicate-tree modes.

## Target market

Early-stage to Series A medical-device and software companies transitioning from pitch-deck-as-source-of-truth to formalized documentation. See personas: `persona-medtech-founder`, `persona-software-founder`, `persona-fractional-exec`.

## Status

Pre-1.0, under active development. v0.5.0 shipped. v1.0.0 is the public-announcement milestone.
