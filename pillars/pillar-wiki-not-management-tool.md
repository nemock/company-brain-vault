---
id: pillar-wiki-not-management-tool
title: "Wiki, Not Management Tool"
type: pillar
namespace: scope-strategy
summary: "company-brain is a knowledge tool that produces documents informing management. It does not perform management itself."
auto_inject: true
applicable_when: "project management, sprint, Gantt, OKR, scorecard, scheduling, real-time, daily standup, kanban, backlog, capacity, burndown, ticketing, daily check-in"
confidence: 0.95
verified_at: 2026-05-26
verified_by: nemock
staleness_signal: "Revisit only if a credible substrate-level innovation makes high-frequency operational tracking compatible with markdown-in-git."
tags: [non-goal, scope, strategy, foundational]
edges:
  - target: source-vision-nemock-2026-05
    type: derived_from
    weight: 0.9
related: []
source_url: null
controlled_document: false
---

# Wiki, Not Management Tool

## Summary

Declarative knowledge in, project-related documents out. company-brain is the wiki layer where institutional knowledge lives — not the management surface where work gets tracked in real time.

## What This Excludes

- **No real-time sprint backlogs or burn-down charts.** Jira, Linear, Asana own this.
- **No Gantt-style scheduling or capacity planning.** Productboard, Aha! own this.
- **No individual-feature traceability at the DHF level.** That belongs in an eQMS (Greenlight Guru, MasterControl, Innolitics RDM).
- **No daily standups as a primary workflow.** Asynchronous markdown is the wrong primitive.
- **No continuous OKR check-ins or scoring updates.** High-frequency operational state wants a database.
- **No customer support ticket queues.** Zendesk, Intercom own this.
- **No high-volume metric streaming.** Mixpanel, Amplitude, Datadog own this.

## The diagnostic test

If a proposed feature would generate more than ~5 vault changes per user per week as part of normal operation, it is probably crossing the line from knowledge into management. If it would benefit from real-time multi-user editing, it is management. If it would naturally want a relational database, it is management. If a user would expect to interact with it daily as a primary workflow surface, it is management.

## Why this matters

The discipline of saying no to management features is what creates room for the things company-brain does uniquely well: typed-graph document generation, medical-device-profile thinking, local-first data sovereignty, anti-decisions as first-class concepts. The moment we try to be Jira, we stop being a wiki and lose the moat.

We feed the tools you use. We are not any of them.
