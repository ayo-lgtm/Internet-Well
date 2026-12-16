# ADD — 2026-12-16 — meta/meta-wearables-webapp

Source: GitHub link shared directly by the user (Dec 16, 2026). Verified live against the GitHub API and a shallow read-only clone at `d67708b20363488176b7bae625c90b8529f42db9` (Dec 14, 2026) before adding. Catalog 166 -> 167.

- meta/meta-wearables-webapp — 254 stars / 39 forks at check, BSD-3-Clause (GitHub reports NOASSERTION; LICENSE file is the three-clause BSD text), created May 8, 2026, last pushed Dec 14, 2026. Official Meta toolkit of agent skills (Claude Code, Codex, Cursor, Muse Code plugin marketplace, plus AGENTS.md) for building HTML/CSS/JS web apps for Meta Ray-Ban Display glasses: React + Vite + TypeScript scaffold on the MRBD UI Toolkit, D-pad/600x600/300 KB startup constraints, a headless quality gate, a WebMCP skill so Meta AI can drive the app by voice, Vercel publish with add-to-glasses QR, and a companion Three.js game plugin. Also points to a public, no-auth docs MCP server (`mcp.developer.meta.com/wearables`).

Governance notes:
- Niche: only relevant to founders targeting Meta Ray-Ban Display hardware.
- `install-skills.sh` downloads the `main` branch tarball (unpinned) and, piped via curl, defaults to installing everything, including overwriting `./AGENTS.md` and replacing `~/.cursor/plugins/local/...`. Do not run it; if adopted, install from a reviewed commit pin.
- The publish skill deploys to Vercel production with an authenticated CLI: needs explicit deploy authorization.
- Readiness `development`: the hardware platform and plugin (manifest v131.0.0) are moving fast; recheck within 90 days.
