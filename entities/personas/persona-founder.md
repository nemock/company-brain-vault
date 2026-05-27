---
id: persona-founder
title: "Founder"
type: persona
namespace: market
summary: "Primary persona. Founder/CEO of a 1–15-person early-stage company. Technically literate, currently the source of ground truth for everything — and feeling the scalability cost of that."
auto_inject: false
primary: true
confidence: 0.75
verified_at: 2026-05-26
verified_by: nemock
staleness_signal: "Refine after pilot interviews and 5–10 cold conversations with target-stage founders provide direct evidence."
tags: [persona, primary]
edges:
  - target: source-mrd-2026-05-26
    type: derived_from
    weight: 0.85
related: []
source_url: null
controlled_document: false
---

# Founder (Primary Persona)

## Profile

- Founder / CEO of a 1–15-person company.
- Pre-seed through seed; sometimes early Series A.
- Technically literate enough to live in markdown, git, and a CLI — typically a technical co-founder or a founder comfortable with developer-shaped tooling.

## Current reality

The Founder *is* the source of ground truth for everything — vision, positioning, customer insights, competitive landscape, product decisions, what's been ruled out and why. It all lives in their head, in scattered Google Docs, in Slack threads, and in an iteratively-updated pitch deck.

## The pain — scalability

Being the source of ground truth doesn't scale. As the company grows, the Founder can't recap their own thinking fast enough for:

- New hires onboarding into a company with no written principles.
- Investors asking for written materials with internal consistency.
- Partners and customers asking pointed questions that require referenced answers.
- The Founder themselves, six months later, trying to reconstruct *why* a decision was made.

The hand-reconciliation tax across the deck, the MRD draft, the competitive brief, the investor update, and the board deck becomes measurable in the Founder's week.

## Trigger events

- Series A diligence.
- Hire #3 through hire #15 onboarding into a company with no written principles.
- First board meeting with non-founder board members.
- First regulatory milestone (510(k) prep, ISO 13485 audit prep, SOC 2 audit prep).
- First major partnership or sales pitch that requires written materials.

## Why they choose company-brain

Externalize the Founder's thinking into a typed graph that any team member — or any AI agent — can query without rebuilding the Founder's mental model from scratch. Open source means no procurement involvement. CLI / markdown / git is the Founder's native environment. Local-first means the company's vision-stage thinking stays on infrastructure the company controls.

## Why they don't

- They're not technical enough for CLI / markdown / git workflows.
- They've already adopted Notion / Confluence and aren't interested in another tool.
- They're past Series A and want a polished all-in-one SaaS (Aha! / Productboard / Tana).
