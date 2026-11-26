# SRS Genie (Open Source Edition)

Generate **IEEE-830 Software Requirements Specifications (SRS)**, **9 Strategic Planning Documents**, and a **33-file Multi-Agent `.specs/` Hierarchy + `AGENTS.md`** — completely free, local-first, and Bring-Your-Own-Key (BYOK).

> **Managed Cloud Edition:** Looking for hosted workspaces, team collaboration, and zero-setup AI synthesis? Visit **[srsgenie.agapeinfosys.com](https://srsgenie.agapeinfosys.com)**.

## Features

- **15-Section Interactive Intake Wizard** for capturing product scope, architecture archetypes, security, and non-functional requirements.
- **9 Strategic Planning Documents**: Project Plan, PRD, UI/UX Designs, System Architecture, Tech Spec, Roadmap, Risk Register, QA Plan, and Deployment Guide.
- **33-File `.specs/` Multi-Agent Suite**: Ready for Cursor, Windsurf, Claude Code, and Antigravity with `AGENTS.md`, dependency DAGs, and coordination manifests.
- **BYOK AI Provider Support**: Configure Google Gemini, OpenAI, Anthropic Claude, DeepSeek, Groq, Ollama (local), or any OpenAI-compatible endpoint directly in the **AI Settings** modal (stored locally in your browser) or via `.env.local`. Works offline with deterministic templates too.
- **MCP Gateway Hub**: Generate MCP credentials and test `.specs` tool calls directly in the browser.
- **Zero Lock-In**: Export the entire specification suite as a clean `.zip` archive.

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
- `npm test` — Run OSS boundary, `.specs`, and TypeScript smoke tests

## License

MIT — see [LICENSE](./LICENSE).
