<div align="center">

<img src="public/assets/features/core-platform-landscape.jpg" alt="SRS Genie Open Source Edition" width="100%" />

# SRS Genie™ — Open Source Edition

**Generate IEEE 830–compliant Software Requirement Specifications (SRS), 9 Strategic Planning Documents, and a 61-file Multi-Agent `.specs/` Hierarchy (`system2specs v2.0.0`) + `AGENTS.md` & `CLAUDE.md` — 100% free, local-first, and Bring-Your-Own-Key (BYOK).**

[![License: MIT](https://img.shields.io/badge/License-MIT-d90429?style=for-the-badge)](./LICENSE)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.8-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![React](https://img.shields.io/badge/React-19-149ECA?style=for-the-badge&logo=react&logoColor=white)](https://react.dev/)
[![MCP Ready](https://img.shields.io/badge/MCP_Protocol-SSE_%7C_npx_%7C_stdio-2c2c2c?style=for-the-badge)](https://modelcontextprotocol.io/)

> **Managed Cloud / Enterprise SaaS Edition:** Looking for hosted multi-tenant workspaces, team RBAC, Cashfree billing, and the 13-view Admin Console? Visit **[srsgenie.agapeinfosys.com](https://srsgenie.agapeinfosys.com)**.

</div>

---

## Core Features

| Feature | Description | Preview |
| :--- | :--- | :---: |
| **15-Section Interactive Intake Wizard** | Capture product overview, architecture portals, user roles, UI/UX, tech stack, security, scalability, QA, and risks with Markdown preview, attachments, auto-saved drafts, session deduplication, and resumable generation checkpoints. | <img src="public/assets/features/01-intake-wizard-landscape.jpg" width="260" alt="15-Section Intake Wizard" /> |
| **Consolidated IEEE 830 Formal SRS** | Compiles your generated architecture, requirements, and constraints into a formal, print/PDF-ready IEEE 830 Software Requirement Specification with automated spec validation. | <img src="public/assets/features/02-ieee830-srs-landscape.jpg" width="260" alt="IEEE 830 Formal SRS" /> |
| **9 Strategic Planning Documents** | Generates `project_plan.md`, `PRD.md`, `designs.md`, `architecture.md`, `tech_spec.md`, `roadmap.md`, `risk.md`, `qa.md`, and `deployment.md`. | <img src="public/assets/features/03-strategic-plans-landscape.jpg" width="260" alt="9 Strategic Planning Documents" /> |
| **Vibe Task Decomposition** | Breaks specs into actionable AI coding tasks with prompt chains, complexity tags (`XS`–`XL`), scope boundaries, and status/type filters. | <img src="public/assets/features/04-vibe-tasks-landscape.jpg" width="260" alt="Vibe Task Decomposition" /> |
| **IDE Rules & Manifest Generator** | One-click export of tailored rules for **Cursor** (`.cursorrules`), **Claude Code** (`CLAUDE.md`), **Windsurf** (`.windsurfrules`), **Antigravity**, and `AGENTS.md`. | <img src="public/assets/features/05-ide-rules-landscape.jpg" width="260" alt="IDE Rules Generator" /> |
| **BYOK Multi-AI & ZIP Export** | Route explicitly across Google Gemini, OpenAI, Anthropic (native Messages API + Claude extended thinking support), DeepSeek, Groq, Ollama (local), or any OpenAI-compatible endpoint in **AI Settings** without silent cross-provider failover, or run offline with deterministic templates. Export the full `.specs/` suite as a `.zip`. | <img src="public/assets/features/06-multi-ai-zip-landscape.jpg" width="260" alt="BYOK Multi-AI & ZIP Export" /> |

---

## Multi-Agent `.specs/` Hierarchy & MCP Gateway

<div align="center">
  <img src="public/assets/features/07-specs-hierarchy-landscape.jpg" alt="6-Tier .specs Specification Hierarchy" width="49%" />
  <img src="public/assets/features/mcp-gateway-landscape.jpg" alt="Model Context Protocol Gateway" width="49%" />
</div>

- **61-File `.specs/` Multi-Agent Suite (`system2specs v2.0.0`):** Ready for Cursor, Windsurf, Claude Code, and Antigravity with `AGENTS.md`, `CLAUDE.md`, `_index.md`, `Light`/`Standard`/`Deep` profiles, human gates (`G1`–`G4`), `operations/` runbooks, dependency DAGs, `tools/specs.sh`, and coordination manifests.
- **MCP Gateway Hub:** Generate MCP credentials and test `.specs` tool calls (`get_spec_index`, `get_spec_file`, `get_strategic_plan`, `append_decision_log`) directly in the browser.

---

## Quick Start

```bash
# 1. Install dependencies
npm install

# 2. (Optional) Configure a default Gemini key
cp .env.example .env.local

# 3. Start the local dev server
npm run dev
```

Open `http://localhost:3000`, click **Get Started Free**, and optionally configure your AI provider key under **AI Keys / AI Settings**.

## Scripts

- `npm run dev` — Start Vite dev server with local `/api/ai/proxy`
- `npm run build` — Typecheck and build production bundle (`dist/`)
- `npm run preview` — Preview production build locally with `/api/ai/proxy`
- `npm test` — Run OSS boundary, `.specs`, and TypeScript smoke tests
- `npm run test:mcp` — Run hardened MCP server integration tests

## License

MIT — see [LICENSE](./LICENSE).
