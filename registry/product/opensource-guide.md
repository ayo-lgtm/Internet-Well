---
name: Open Source Guides (opensource.guide)
category: product
subcategory: open-source-strategy
status: approved
tier: B
human_reviewed: false
type: reference-implementation
canonical_repo: https://github.com/github/opensource.guide
website: https://opensource.guide
pinned_version: rolling (5,459 commits; pin by commit when vendoring)
license: CC-BY-4.0 (content); code under licenses listed in notices.md
score: null
confidence: high
tested: not-applicable
last_verified: 2026-12-04
---

# Open Source Guides — running and sustaining open-source projects

## What it does
GitHub's curated guides on starting, licensing, governing, growing, and
funding open-source projects: "Starting an Open Source Project," "Legal
Side of Open Source," "Building Communities," "Getting Paid for Open
Source Work," maintainer self-care, and metrics.

## When to use
- A founder open-sourcing anything (SDKs, tools, this registry's model):
  checklist for licenses, contributor guidelines, community setup
- Deciding *whether* to open-source a component — the business-model
  discussion is sober, not evangelical `[I]`

## When not to use
- As legal advice on licensing disputes (counsel)
- Product/company strategy generally — it is scoped to open source

## Evidence
- 2026-12-04 source recheck `[V]`. Checked the upstream repository and the recorded pin's source or license file. [source file reviewed](https://github.com/github/opensource.guide/blob/e7ac98e94600c5eea834f9a026c000d26b28df24/LICENSE) · [additional source](https://github.com/github/opensource.guide/blob/e7ac98e94600c5eea834f9a026c000d26b28df24/notices.md) · [upstream repository](https://github.com/github/opensource.guide) · [upstream commit 2026-09-30](https://github.com/github/opensource.guide/commit/e7ac98e94600c5eea834f9a026c000d26b28df24).
- Content license CC-BY-4.0 `[V]` — repository (2026-07-23); split code
  licensing documented in notices.md `[V]`
- Provenance: created and curated by GitHub with named community
  reviewers; explicitly "not exclusive to GitHub products" `[V]` — repo
- Sustained maintenance (5,459 commits; 15.6k stars as context) `[V]`

## Legal / licensing findings
- CC-BY-4.0: adapt freely with attribution; no ShareAlike obligation.

## Installation
Read online; vendor relevant guides with attribution.

## Agent integration
Grounding for agents drafting CONTRIBUTING.md, licensing decisions
matrices, and community docs — require citation of the specific guide.

## Required human review
License selection for your own projects; anything with legal effect.

## Score notes
Not scored (reference documentation).
