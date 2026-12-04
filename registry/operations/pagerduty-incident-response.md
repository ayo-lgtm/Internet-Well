---
name: PagerDuty Incident Response Documentation
category: operations
subcategory: incident-response-process
status: approved
tier: B
human_reviewed: false
type: reference-implementation
canonical_repo: https://github.com/PagerDuty/incident-response-docs
website: https://response.pagerduty.com
pinned_version: master (127 commits as of 2026-07-23; no tagged releases)
license: Apache-2.0
score: null
confidence: medium
tested: not-applicable
last_verified: 2026-12-04
---

# PagerDuty Incident Response Docs — a real company's IR process, open-sourced

## What it does
PagerDuty's actual internal incident-response process published openly:
severity definitions, on-call expectations, incident-commander role,
during-incident procedures, and postmortem process with templates.

## When to use
- The founder's starting point for an incident-response runbook: strip the
  multi-team roles down to a solo/duo version but keep severity
  definitions, comms discipline, and blameless-postmortem structure
- Postmortem template for any production incident from day one

## When not to use
- Verbatim adoption: it assumes PagerDuty-scale staffing (IC, deputy,
  scribe); a solo founder plays all roles — adapt, don't copy
- It documents process, not tooling setup (pair with Uptime Kuma/
  Prometheus alerting records)

## Evidence
- 2026-12-04 source recheck `[V]`. Checked the upstream repository and the recorded pin's source or license file. [source file reviewed](https://github.com/PagerDuty/incident-response-docs/blob/464fc9d3e47e19e9d8da17cec1a41dc09624e95a/LICENSE) · [upstream repository](https://github.com/PagerDuty/incident-response-docs) · [upstream commit 2026-07-02](https://github.com/PagerDuty/incident-response-docs/commit/464fc9d3e47e19e9d8da17cec1a41dc09624e95a).
- License Apache-2.0 `[V]` — repository (2026-07-23)
- Maintainer: PagerDuty (corporate org repo, used for their own onboarding)
  `[V]` — repo description; this is a rare "reference implementation of a
  process" with real production provenance
- Activity is modest (process docs change slowly); not archived `[V]`
- No tagged releases — pin by commit when vendoring `[V]`

## Validation results
- Documentation resource; content structure verified against
  response.pagerduty.com.

## Legal / licensing findings
- Apache-2.0: adaptation and internal/commercial use permitted with
  attribution preserved. PagerDuty trademark not licensed — don't imply
  endorsement.

## Installation
Fork/vendor the Markdown into your ops repo; adapt severity levels to your
product.

## Agent integration
Give agents the severity definitions and postmortem template as grounding;
an agent can draft postmortem timelines from chat/monitoring logs for
human completion. Incident command decisions are human.

## Required human review
All of it — process must be adapted to your actual capacity; postmortems
reviewed by the founder.

## Score notes
Not scored (process documentation; execution dimensions inapplicable).
