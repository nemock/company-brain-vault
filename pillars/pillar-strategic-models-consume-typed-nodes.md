---
id: pillar-strategic-models-consume-typed-nodes
title: "Strategic-Model Nodes Consume Other Typed Nodes"
type: pillar
namespace: architecture
summary: "Strategic-model artifacts (SWOT, Lean Canvas, Magic Quadrant, Porter's 5, BMC) are typed records generated from other typed records. They regenerate when underlying intelligence changes."
auto_inject: true
applicable_when: "SWOT, Lean Canvas, Business Model Canvas, BMC, Porter's, magic quadrant, segment profile, strategic model, positioning analysis, competitive matrix"
confidence: 0.9
verified_at: 2026-05-26
verified_by: nemock
staleness_signal: "Revisit if a fundamentally different rendering primitive (graph viz, interactive surface) makes typed-node-consuming nodes obsolete."
tags: [architecture, principle, strategy, roadmap]
edges:
  - target: source-aha-deep-dive-2026-05-26
    type: derived_from
    weight: 0.9
    note: "The framing was sharpened in the Aha! deep-dive — Aha! ships strategic models as templates you fill in; we ship them as generated artifacts."
  - target: source-vision-nemock-2026-05
    type: supports
    weight: 0.7
related: []
source_url: null
controlled_document: false
---

# Strategic-Model Nodes Consume Other Typed Nodes

## Summary

Strategic-model artifacts (SWOT, Lean Canvas, Magic Quadrant, Porter's 5 Forces, Business Model Canvas, Segment Profile) are not slide-deck templates. They are typed records *generated from other typed records* — competitor IFU history, regulatory clearances, pillar nodes, risk insights, customer interviews, market shifts. Update one underlying node and the strategic-model regenerates with a meaningful diff.

## Why this matters

Aha! ships strategic-model templates as static records you fill in by hand. company-brain ships strategic models as generated artifacts that recompute when the underlying competitive picture changes. That difference is architecturally what justifies the typed-node + typed-edge investment.

It is also what makes the dogfooding loop real:

> User: *"Survey our top 5 competitors' IFU evolution over 5 years."* → research-agent skill writes typed nodes → `cb render swot --competitor-set top-5` produces a SWOT.md with cited sources, in one command.

## Implementation direction (v1.x)

- New `strategic-model` node type with a `model:` discriminator (`swot`, `lean-canvas`, `porters-5-forces`, `business-model-canvas`, `segment-profile`, `magic-quadrant`).
- 6 template files in `_system/templates/`.
- `intake strategic-model` sub-mode for hand-curated models.
- `doc-generate <model>` renderers for each model type (markdown / html / docx).
- Magic-quadrant additionally needs an SVG renderer in the `visualize` skill.

## What this is not

- Not slide-deck export (PowerPoint). That can come later; the canonical artifact is markdown.
- Not real-time collaborative editing of strategic models. Same async-git rules as everything else.
- Not bound to medical device — strategic-model nodes work in the default profile. The medical-device profile adds depth (IFU-aware SWOT, predicate-aware magic quadrant) but is not required.
