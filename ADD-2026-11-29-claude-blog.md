# Catalog addition — 2026-11-29

**Change:** one candidate added to `catalog/curated-repositories.json` (153 → 154 entries), placed next to its sibling `AgriciDaniel/jev-seo`. Nothing else modified. Per the catalog lifecycle, this is a **research candidate, not a registry approval** — admission still requires the METHODOLOGY.md pipeline (pinning, license/security review, sandboxed evaluation, human review).

## Added: Claude Blog

- **Entry:** `AgriciDaniel/claude-blog` — role `reference-implementation`, license `MIT`, readiness `experimental`, risk `medium-credentials`, recommendation `content-marketing-skill`; capabilities: blog-writing, content-seo, geo-ai-citation, fact-checking, editorial-review, multilingual-hreflang.
- **Source of the lead:** URL supplied directly by the founder (2026-11-29).
- **Verified 2026-11-29 (primary source, shallow clone read only — nothing installed or executed):**
  - Repository is public; HEAD `4f9c2cb8fd17f594e868d6c2ce0e8fb2c971f987` (2026-11-03), which is also tag `v2.3.2` `[V]`.
  - `LICENSE` read directly — MIT, © 2025-2026 AgriciDaniel `[V]`. `NOTICE` declares methodology adapted (no code copied, per the notice) from Apache-2.0 `pbakaus/impeccable` `[V]`.
  - Packaged as a Claude Code plugin + marketplace (`.claude-plugin/plugin.json`, `marketplace.json`): 32 skill directories, 5 agents (researcher, writer, reviewer, SEO, translator) `[V]`.
  - Ships a sizeable pytest suite (~80 test files, incl. SSRF, path-safety, installer-ownership and secret-handling tests) and CI workflows `[V]` — tests were **not** run here.
  - Dependencies pinned via `requirements.lock` / `uv.lock` `[V]`.
- **Vendor claims, not independently audited `[C]`:** independent `blog-reviewer` scores posts /100 and blocks <90 or any P0; five delivery gates; `/blog factcheck` fetches each cited page; statistics restricted to tier 1–3 dated sources; "Google rankings and AI citations" optimization. No outcome evidence (rankings, citation rates) was examined.

## Why it fits the Well

Content/SEO capability for the marketing lane that pairs with the already-cataloged `jev-seo` audit tool: one handles audit, this handles authoring with a review gate. Its source-tiering and fetch-to-verify fact-check align with the registry's own evidence standard.

## Risk notes and adoption constraints

- **`medium-credentials`:** optional features read `GOOGLE_AI_API_KEY`/`GEMINI_API_KEY` (paid Gemini images/TTS), Pexels/Pixabay/Unsplash keys, Google APIs (Search Console, GA4, PageSpeed), and CMS keys. Core writing/review works keyless per the README. Connecting any of these is a new-provider action requiring explicit authorization.
- **Upstream installers:** `install.sh` / `install.ps1` clone a ref and run that revision's installer. README itself warns the `v2.2.0` uninstaller deletes user files; safe installer starts at `v2.3.0`. If adopted, pin the full SHA above, review the installer first, and prefer the plugin-marketplace path.
- `.mcp.example.json` invokes `npx -y @ycse/nanobanana-mcp@1.1.1` — a separate third-party package needing its own review before use.
- Optional companion plugin `blog-studio` is served from a different branch at a different SHA (`c1cc72f8…`); not covered by this note.
- Generated content still needs human editorial review; the internal score is not a quality certification and does not guarantee rankings or AI citations.

## Not done

No install, no test run, no fixture/baseline evaluation, no registry record. Next step if the founder wants to adopt: resource-selection record vs. alternatives, sandboxed run of its test suite at the pinned SHA, and a sample-post evaluation.
