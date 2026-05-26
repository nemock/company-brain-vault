---
id: pillar-above-design-controls
title: "Above Design Controls, Never Inside Them"
type: pillar
namespace: scope-strategy
summary: "company-brain is the planning layer where strategic thinking happens before anything becomes a controlled record. It produces no controlled documents."
auto_inject: true
applicable_when: "design controls, DHF, design history file, controlled document, eQMS, 21 CFR 820, ISO 13485, IEC 62304, V&V protocol, traceability matrix, risk management file"
confidence: 0.98
verified_at: 2026-05-26
verified_by: nemock
staleness_signal: "Revisit only on a deliberate strategic pivot. This is a defining product boundary."
tags: [non-goal, scope, strategy, foundational, medical-device]
edges:
  - target: source-vision-nemock-2026-05
    type: derived_from
    weight: 0.95
  - target: source-prd-2026-05-21
    type: supports
    weight: 0.9
    note: "PRD codifies controlled-document boundary in §5 (permanently out of scope)."
related: []
source_url: null
controlled_document: false
---

# Above Design Controls, Never Inside Them

## Summary

For medical-device users, company-brain is the place to think about hazards, indications-for-use, predicates, and competitive posture *before* anything is committed to a controlled document. It does not produce, manage, or sign controlled records — and every artifact it generates carries an affirmative non-controlled footer.

## What This Excludes

- **No Design History File (DHF) generation.** No design controls workflow lives here.
- **No Risk Management File (RMF) per ISO 14971.** company-brain produces *planning-level* risk thinking; the controlled RMF lives in an eQMS.
- **No traceability matrix per ISO 13485 / 21 CFR 820.** Strategic/rationale traceability yes; DHF traceability no.
- **No V&V protocols or test records.** That workflow belongs to controlled engineering and quality systems.
- **No regulatory submission packaging.** company-brain *informs* a 510(k); it does not produce the submission Word doc.

## Why this matters

The discipline of staying above design controls is what makes company-brain useful to medical-device companies — it's the layer where strategic thinking happens without becoming auditable controlled record. Once content is promoted to controlled status, it migrates to a real eQMS (Greenlight Guru, MasterControl, Qualio, Formwork, Innolitics RDM). company-brain feeds those tools without becoming any of them.

This boundary also means the medical-device profile is *available to any company*, regulated or not. The vocabulary (IEC 62304, ISO 14971, 510(k) predicate chains) is a thinking framework, not a regulatory tool. Quality is a culture; risk management feeds quality.

## What stays inside the line

- Planning-level risk thinking (hazard / hazardous-situation / harm / risk-control-idea — labeled as planning, not controlled).
- Indication-for-use as a planning concept, including version chains over time.
- Predicate-device research and chain visualization.
- Competitive regulatory intelligence (competitor 510(k) history, IFU evolution).
- Strategic / rationale traceability (decision → rationale → source).
