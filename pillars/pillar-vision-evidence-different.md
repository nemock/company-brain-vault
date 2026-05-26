---
id: pillar-vision-evidence-different
title: "Vision and Evidence Are Different. We Label Them Differently."
type: pillar
namespace: provenance
summary: "Every load-bearing claim cites a source node with a typed source_kind. Generated documents distinguish vision-driven from evidence-driven claims explicitly."
auto_inject: true
applicable_when: "provenance, citation, source, evidence, vision, claim, who said, where does this come from, support for this, references"
confidence: 0.95
verified_at: 2026-05-26
verified_by: nemock
tags: [foundational, provenance, principle]
edges:
  - target: source-vision-nemock-2026-05
    type: derived_from
    weight: 0.9
  - target: source-prd-2026-05-21
    type: supports
    weight: 0.85
    note: "PRD §9 codifies the source-kind taxonomy."
related: []
source_url: null
controlled_document: false
---

# Vision and Evidence Are Different. We Label Them Differently.

## Summary

Early-stage companies are vision-heavy by definition. Pretending all claims are evidence-driven is a lie; pretending none are is paralysis. company-brain distinguishes them explicitly through the `source_kind` taxonomy and surfaces the split in every generated document.

## Why this matters

A claim like "we serve neurosurgical workflows" can be backed by a founder thesis (`source_kind: founder-vision`), a market study (`source_kind: market-data`), a customer interview (`source_kind: customer-interview`), a 510(k) summary (`source_kind: fda-510k-summary`), or an internal data point (`source_kind: internal-data`). All are legitimate sources. Conflating them silently is the failure mode this pillar prevents.

## How it shows up

- **Every load-bearing claim** in a generated document cites a `source` node by id.
- **The MRD has an explicit "Evidence vs. Vision split" section** that auto-generates a breakdown of which claims are vision-driven and which are evidence-driven.
- **A document cannot ship a claim with no traceable source.** Vision counts; uncited prose does not.
- **`source_kind` is a required field** on every source node.

## The 12+ source kinds

`customer-interview`, `market-data`, `citation`, `founder-vision`, `domain-expertise`, `strategic-thesis`, `internal-data`, `prior-internal-doc`, `skill-output`, `press-release`, `web-snapshot`, `web-snapshot-network`, `fda-510k-summary`, `regulatory-filing`.

## What this prevents

- Boards and investors reading a roadmap and not knowing what's evidence-backed.
- New hires absorbing "the founder thinks X" as if it were market truth.
- Claims drifting from their origin so the company can no longer reconstruct *why* it believes what it believes.
