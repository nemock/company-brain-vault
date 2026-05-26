---
id: persona-lead-product-manager
title: "Lead Product Manager"
type: persona
namespace: market
summary: "Secondary persona. Head of Product / VP Product / Senior PM at a 15–50-person company whose job is to maintain product context across functions and synthesize it into planning artifacts."
auto_inject: false
confidence: 0.75
verified_at: 2026-05-26
verified_by: nemock
staleness_signal: "Refine after first PM-led adoption provides direct evidence on workflow fit and multi-user collaboration needs."
tags: [persona, secondary]
edges:
  - target: source-mrd-2026-05-26
    type: derived_from
    weight: 0.85
related: []
source_url: null
controlled_document: false
---

# Lead Product Manager (Secondary Persona)

## Profile

- Head of Product, VP of Product, Senior PM, or first PM hire at a 15–50-person company.
- Technically literate; comfortable with markdown, git workflows, and CLI tools — or willing to become so.

## Current reality

The Lead PM's *job is* maintaining product context — competitive landscape, customer feedback, requirements, decisions, roadmap rationale — and surfacing that context to engineering, sales, marketing, customer success, and leadership. They are the connective tissue across functions.

## The pain — synthesis without a substrate

Information is scattered across tools: engineering has its own backlog in Jira / Linear; sales has its own pipeline in HubSpot / Salesforce; marketing has its own briefs in Notion / Confluence; customer success has its own notes in Gainsight or Zendesk. The PM is constantly losing context as they translate between tools and audiences, and they have no substrate that's actually *shaped* for product synthesis.

Hand-maintained MRDs, PRDs, competitive briefs, and roadmap docs drift from each other within weeks. Every "where did we land on that?" question requires the PM to be the human cache.

## Trigger events

- First competitive teardown that takes a week to compile.
- First board update that contradicts last quarter's by accident.
- First major customer-feedback theme that engineering didn't know about until shipping went sideways.
- First sales request for battle cards that requires reverse-engineering competitive positioning.
- A new sales hire, marketing hire, or engineering manager who needs onboarding into the "why" of the product.

## Why they choose company-brain

A typed knowledge graph is the substrate the PM needs. The 21 document generators are exactly the planning artifacts they're already producing by hand. **Multi-user collaboration via git PR review is decisive** — engineering, marketing, and customer success can all contribute to the graph as primary sources without becoming the PM's bottleneck. The vision-vs-evidence split helps the PM be precise about what's known vs. what's hypothesis.

## Why they don't

- They work in a company that's standardized on Confluence or Notion and changing tooling is a political non-starter.
- Their team isn't technically literate enough for markdown / git workflows.
- They've adopted Productboard or Aha! and the switching cost is too high.
