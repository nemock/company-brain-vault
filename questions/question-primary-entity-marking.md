---
id: question-primary-entity-marking
title: "How should generators identify the primary entity (persona, product, competitor) when multiple exist?"
type: question
namespace: schema
summary: "MRD and one-pager generators currently select by alphabetical sort of node id. This produced wrong results in the meta-vault (fractional-exec persona surfaced instead of medtech-founder). Need a mechanism to mark primary entities."
auto_inject: false
confidence: 0.95
verified_at: 2026-05-26
verified_by: nemock
staleness_signal: "Tracks resolution via spec-primary-entity-marking. Close out when the schema change ships (estimated v0.8.0)."
tags: [schema, generator, finding, dogfood, scoped]
edges:
  - target: product-company-brain
    type: related_to
    weight: 0.7
  - target: source-mrd-2026-05-26
    type: related_to
    weight: 0.6
related: []
source_url: null
controlled_document: false
---

# Question: How should generators identify the primary entity?

## The finding

During the meta-vault dogfooding session on 2026-05-26, the one-pager generator picked `persona-fractional-exec` as the "Who it's for" persona — because the generator selects by alphabetical sort of node id, not by any ranking. The intended primary persona is `persona-medtech-founder`.

The same issue affects the MRD generator (which currently surfaces all personas equally), and will affect any future generator that needs to pick a single representative entity from a set.

## Affected generators

- **one-pager** — "Who it's for" picks one persona, currently alphabetical.
- **MRD** — surfaces all personas in §3 without ranking.
- **press-release** — will pick one persona as "the user."
- **sales-battle-card** — picks first competitor by id unless `--competitor` is passed.
- **investor-update** — likely needs to surface top metrics, decisions, risks.
- **onboarding-doc** — should lead with primary persona, primary product.

## Candidate mechanisms

1. **`primary: true` frontmatter boolean** on the entity. Generators prefer entities with `primary: true`. Simple, explicit, low burden. Risk: forgetting to set it.
2. **`priority: 1 | 2 | 3` integer field** on the entity. Generators sort by priority ascending. More expressive but more friction.
3. **Convention via `auto_inject: true`** — entities marked for auto-injection are by definition foundational and should be primary. Pro: leverages existing field. Con: conflates "agent context governance" with "doc generation prominence."
4. **Naming convention** — e.g., `persona-primary-medtech-founder`, `persona-secondary-software-founder`. Pro: zero schema change. Con: ugly, fragile, breaks if priority changes.
5. **Materiality** (from the update-brief design) — `materiality: high | medium | low`. Pro: unifies the question with the audience-brief ranking question. Con: introduces a single field doing two different jobs.

## Recommendation (tentative)

Option 1 (`primary: true` boolean) for the smallest possible schema change. Generators prefer `primary: true` entities; if none are marked, fall back to current alphabetical-by-id behavior with a footer note "(no primary marked; selected by id sort)" to surface the gap.

A more ambitious move would combine with the materiality work from the `update-brief` design — but that's larger and shouldn't block the next render fix.

## Status

**Scoped, awaiting implementation.** Resolution path is `spec-primary-entity-marking` (in the company-brain repo at `docs/specs/spec-primary-entity-marking.md`) — proposes a `primary: bool` field on base frontmatter, with generator behavior (filter-by-primary → fall back to alphabetical), `--strict` validator warnings, and `intake` defaults that auto-mark first-of-type as primary.

Estimated effort: ~3 working days. Target release: `v0.8.0` (hygiene release before `spec-strategic-model` implementation begins).

Additional dogfood evidence captured on 2026-05-26: after updating the meta-vault personas from industry-based (`persona-medtech-founder`, etc.) to role-based (`persona-founder`, `persona-lead-product-manager`, `persona-lead-marketing-manager`), the auto-rendered MRD lists them as Founder → Lead Marketing Manager → Lead Product Manager because `lead-m` < `lead-p` alphabetically. Bug is now always-on instead of occasional, which raises the urgency of the fix.
