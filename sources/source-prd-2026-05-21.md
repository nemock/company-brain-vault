---
id: source-prd-2026-05-21
title: "company-brain PRD — v0.3.0 — 2026-05-21"
type: source
namespace: docs
summary: "The Product Requirements Document for company-brain, version 0.3.0, dated 2026-05-21. Canonical design specification."
auto_inject: false
confidence: 1.0
verified_at: 2026-05-26
verified_by: nemock
tags: [prd, internal-doc, foundational]
source_kind: prior-internal-doc
edges: []
related: []
source_url: https://github.com/nemock/company-brain/blob/main/PRD.md
controlled_document: false
---

# company-brain PRD — v0.3.0 — 2026-05-21

## Context

The canonical design specification for company-brain. Covers vision, scope, architecture, schema (node types + edges + frontmatter), profile mechanism, intake skill, document generation surface (21 generators), and v2 deferred items.

Lives at: `/Volumes/Casima/claudeCode/CompanyWiki/company-brain/PRD.md`.

## Key sections

- **§1 Vision** — AI-native knowledge graph that lives in Obsidian-compatible markdown.
- **§4 v1 scope** — 7 skills + CLI + 21 doc generators + medical-device profile + competitive archive + D3 viewer.
- **§5 Out of scope** — explicit non-goals including controlled-document generation, multi-tenant single-vault, real-time multi-user editing, cloud-hosted variants.
- **§7 Schema** — 10 epistemic node types + 11 entity types + 9 medical-device profile-conditional types + typed edges.
- **§9 Provenance** — every load-bearing claim cites a source node with a typed `source_kind`.
- **§11 Document generation** — full table of 21 doc types with length norms, profile awareness, scaffolds vs. full implementations.
- **§12 Vault as git repository** — first-class delivery model; standard PR/merge workflows.
- **§13 Competitive archive** — competitor entities + IFU history + regulatory clearances + web snapshots.
- **§18 v2 deferred** — BOM/components, recurring competitor monitoring, MCP server.

Updated through project milestone releases. Current version covers v1.0.0 scope.
