---
id: persona-lead-marketing-manager
title: "Lead Marketing Manager"
type: persona
namespace: market
summary: "Tertiary persona. Head of Marketing / VP Marketing / Senior Marketing Manager at a 15–50-person company who maintains market intelligence and produces marketing artifacts that drift from product reality without a typed graph as substrate."
auto_inject: false
confidence: 0.75
verified_at: 2026-05-26
verified_by: nemock
staleness_signal: "Refine after first marketing-led adoption provides direct evidence on workflow fit."
tags: [persona, tertiary]
edges:
  - target: source-mrd-2026-05-26
    type: derived_from
    weight: 0.85
related: []
source_url: null
controlled_document: false
---

# Lead Marketing Manager (Tertiary Persona)

## Profile

- Head of Marketing, VP of Marketing, Senior Marketing Manager, or first marketing hire at a 15–50-person company.
- Technically literate enough for markdown / git workflows.
- Owns sales enablement, content briefs, MRDs, positioning docs, and competitive intelligence.

## Current reality

The Lead Marketing Manager's *job is* maintaining market intelligence — positioning, ICP, competitive landscape, messaging frameworks, sales enablement — and producing the artifacts that translate that intelligence into go-to-market motion (MRDs, sales battle cards, competitive briefs, investor materials, press releases, web copy).

## The pain — marketing reality drifting from product reality

Marketing materials drift from the product within weeks of being written. The sales deck says one thing; the website says another; the latest investor update implies a third. The Marketing Manager is structurally one step behind the product team and is constantly playing catch-up.

Hand-authored MRDs, sales battle cards, and competitive briefs become stale within weeks of being written, and the cost of refreshing them is high enough that they often aren't refreshed until something breaks — a sales rep gets corrected on a call, an investor catches an outdated claim, the founder reads the website and finds inaccuracies.

## Trigger events

- First major messaging refresh that requires reconciling 6+ marketing artifacts.
- First competitor making a move that the marketing materials don't reflect.
- First inconsistency caught in public between sales deck, website, and investor update.
- First handoff from a departing PM where company-knowledge transfer happens over a week of meetings.

## Why they choose company-brain

The 21 document generators are precisely the marketing artifacts the Marketing Manager produces. Update the product node, the positioning pillars, or a competitor's IFU once — and the MRD, sales battle cards, competitive brief, and investor update all reflect it on the next render. **Multi-user collaboration matters here too** — the Marketing Manager pulls primary-source information from the Founder, the PM, customer interviews, and competitive research into one graph instead of brokering it through scattered Slack threads. The vision-vs-evidence labeling helps them be honest about what's evidence-backed vs. founder vision when shaping investor narrative.

## Why they don't

- They live entirely in WYSIWYG tools (Canva, Notion, Figma) and the CLI / markdown workflow is a non-starter.
- They've adopted a marketing-specific stack (HubSpot Marketing, Marketo) and don't see overlap.
- The company's marketing budget is spent on demand-gen tools, not strategy / planning tools.
