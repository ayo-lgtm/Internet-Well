---
name: Chatwoot
category: operations
subcategory: customer-support
status: approved-with-restrictions
tier: C
human_reviewed: false
type: tool
canonical_repo: https://github.com/chatwoot/chatwoot
website: https://www.chatwoot.com
pinned_version: v4.16.0 (2026-07-18)
license: MIT (core); enterprise/ directory under proprietary enterprise license
score: 80
confidence: medium
tested: false
last_verified: 2026-12-04
---

# Chatwoot — live chat and omni-channel support desk

## What it does
Self-hosted Intercom/Zendesk-class support: website live chat, shared
email inbox, WhatsApp/social channels, help-center articles, canned
responses, and automation rules.

## When to use
- Founder support inbox + website chat once email alone stops scaling,
  with customer conversations on infrastructure you control

## When not to use / restrictions
- **Open-core boundary**: files under `enterprise/` are NOT MIT — they are
  under a proprietary license `[V]` — LICENSE file quoted during
  verification. When self-hosting the community build, confirm which
  features load from `enterprise/` before relying on them.
- A solo founder with tiny volume may be better served by plain email +
  a shared label system until volume justifies running Rails + Postgres +
  Redis `[I]`

## Evidence
- 2026-12-04 source recheck `[V]`. The core and enterprise license files both resolve at v4.16.0. [source file reviewed](https://github.com/chatwoot/chatwoot/blob/v4.16.0/LICENSE) · [additional source](https://github.com/chatwoot/chatwoot/blob/v4.16.0/enterprise/LICENSE) · [upstream repository](https://github.com/chatwoot/chatwoot) · [upstream commit 2026-12-04](https://github.com/chatwoot/chatwoot/commit/c9204f1e8481c1b4268f26751048e1e8c897b675).
- Core license MIT with explicit enterprise/ carve-out `[V]` — LICENSE
  file (2026-07-23)
- Latest v4.16.0, 2026-07-18; active `[V]` — repo page
- Corporate maintainer: Chatwoot Inc. `[C]`
- Note: repo sidebar shows "MIT" without the carve-out — an example of why
  this registry reads LICENSE files, not badges `[V]`

## Validation results
- Not execution-tested this pass (Rails+Postgres+Redis stack; Phase 2).

## Security findings
- Holds customer PII and conversation history — same data-protection
  surface as a CRM
- Advisory sweep (2026-07-23): SECURITY.md present; **4 published GHSA
  advisories**, including recent ones — High SQL injection in filter API
  (2026-05-05) and Moderate cross-account resource transfer (2026-07-16)
  `[V]` — GitHub security tab. Published advisories indicate a working
  disclosure process. **Fix verification closed (2026-07-23):** the
  advisory (GHSA-x288-jh8j-348c, CVSS 6.7) states patched versions
  "4.9.0 and later" `[V]` — pinned v4.16.0 includes the fix
- Scorecard `[U]`

## Legal / licensing findings
- MIT core: commercial use, SaaS permitted. Enterprise-directory features
  require a commercial relationship for production use — verify per
  feature. Trademark "Chatwoot" is the company's.

## Installation
Official docker-compose pinned to v4.16.0.

## Agent integration
REST API + webhooks; agent-drafted replies should run in
suggest-then-approve mode, not autonomous send, until accuracy is proven
on your product.

## Required human review
License boundary on enterprise features; customer-data retention policy;
agent reply supervision.

## Score notes
Functional 18/20 · Security 14/20 · Maintenance 14/15 · Docs 8/10 ·
License 7/10 (open-core management) · Reproducibility 7/10 · Provenance
7/10 · Integration 5/5 → **80**
