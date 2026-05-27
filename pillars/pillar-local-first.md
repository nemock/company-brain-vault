---
id: pillar-local-first
title: "Local-First. Your Vault, Your Machine, Your Git."
type: pillar
namespace: scope-strategy
summary: "company-brain runs entirely on the user's machine. The vault is markdown in the user's own git repository. No cloud product, no proprietary sync, no vendor lock."
auto_inject: true
applicable_when: "cloud, SaaS, hosted, sync, multi-tenant, data sovereignty, HIPAA, PHI, vendor lock, export, portability, on-prem"
primary: true
confidence: 0.97
verified_at: 2026-05-26
verified_by: nemock
tags: [foundational, scope, strategy, principle]
edges:
  - target: source-vision-nemock-2026-05
    type: derived_from
    weight: 0.95
  - target: source-prd-2026-05-21
    type: supports
    weight: 0.9
related: []
source_url: null
controlled_document: false
---

# Local-First. Your Vault, Your Machine, Your Git.

## Summary

The vault is markdown files in a git repository the user owns. company-brain is a Python CLI + Claude Code skills installed via `uv tool install`. There is no cloud product, no multi-tenant database, no proprietary sync layer, no managed hosting tier.

## What This Excludes

- **No SaaS variant in v1.** The OSS, local-first, user-owned-data model is the default. A post-v1.0 hosted variant may be revisited only if explicit adopter demand emerges.
- **No proprietary sync layer.** Multi-user collaboration is via standard git workflows (clone, branch, PR, merge). No Notion-style real-time sync.
- **No data leaving the machine by default.** The user controls when (and whether) the vault is pushed to a remote — GitHub, GitLab, Bitbucket, or on-prem Gitea, the user's choice.

## Why this matters

- **Regulated industries cannot use multi-tenant SaaS for planning content** that touches PHI, ITAR-controlled material, or confidential clinical data. Local-first sidesteps this entirely.
- **Vendor lock is the most common reason companies regret SaaS choices five years later.** Markdown files in git are portable by construction — there is no proprietary export to negotiate, no API rate limit, no account-deletion countdown. The user *already* has the data.
- **Open source builds trust** with regulated-industry buyers who want auditable code paths.
- **Cost discipline.** The product is free. Adopters pay zero per-seat for a tool they own.

## What this enables

- A medtech founder can run company-brain in a HIPAA-compliant local environment without procurement involvement.
- A team can host their vault on internal Gitea, GitLab Enterprise, or a private GitHub org.
- Adopters can fork, customize, and audit every line of code.
- The vault outlives the company. The company can shut down; the vault is still git-clonable from wherever it was last pushed.
