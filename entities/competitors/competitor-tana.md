---
id: competitor-tana
title: "Tana (tana.inc)"
type: competitor
namespace: competitive
summary: "Closed-cloud, $25M-funded, AI-native, typed-node, team-scope outliner. Closest commercial competitor — but different deployment model and no medtech."
auto_inject: false
confidence: 0.85
verified_at: 2026-05-26
verified_by: nemock
staleness_signal: "Refresh immediately if Tana ships a medical-device template or open-sources a self-hostable variant. Quarterly otherwise."
tags: [competitor, top-threat, saas, commercial-cousin]
legal_name: "Tana AS"
canonical_url: https://tana.inc
edges:
  - target: source-competitive-brief-2026-05-26
    type: derived_from
    weight: 0.9
related: []
source_url: https://tana.inc
controlled_document: false
---

# Tana (tana.inc)

## At a glance

- **Founded:** 2020.
- **Funding:** $25M total. Series A Feb 2025, $14M led by Tola Capital.
- **License:** Closed-source SaaS.
- **Pricing:** Free / Plus $10/mo / Pro $18/mo / Team & Business custom.
- **Schema:** "Supertags" — typed objects with custom fields.
- **AI:** First-class. Multi-model routing (OpenAI/Anthropic/Google), AI agents in meetings, proposal-based edits with diff preview, MCP server.
- **Doc generation:** Some artifacts (PRs, decks, customer journey maps).
- **Medical-device profile:** None.

## Positioning

AI-native outliner where every node has a typed supertag with custom fields. The pitch is *"your team graph as durable memory for AI agents."*

## Why it matters

The only well-funded, AI-native, typed-node, team-scope competitor in the competitive scan. Architecturally the closest commercial cousin.

## Where they win

- Polished AI-in-meeting UX.
- Schema flexibility (supertags model anything).
- $25M funding and mature team.
- Brand momentum among operators and VCs.
- Real-time collab (live presence, cursors).

## Where we win

- Open source + MIT.
- Local-first / data sovereignty.
- Git-native distribution.
- Pre-built business schemas (Tana ships with no opinion; users build supertags from scratch).
- Medical-device profile.
- 21 planning-document generators.
- Markdown in git as source of truth.

## Product-principle difference

Tana's AI-in-meeting UX captures meeting content as company knowledge. company-brain deliberately doesn't pursue this — meetings are high-noise environments with speculation and noise; we capture authoritative thinking after decisions are committed, with provenance. Different theory of what "company knowledge" should be.

## Battle card

`battle-cards/tana.md` in `CompanyWiki/`.
