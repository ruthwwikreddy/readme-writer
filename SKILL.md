---
name: readme-writer
description: Writes tailored, project-specific README.md files by detecting the project archetype (CLI, library/SDK, web app, API service, AI agent/MCP/skill, data/ML, mobile app, browser extension, infra/DevOps, or monorepo) and applying distinct structures instead of generic AI boilerplate. Use when creating, rewriting, or improving a README.md.
---

# README Writer

AI agents tend to generate the exact same README for every repository: a generic title, emoji-bulleted "Features", `npm install`, `npm start`, "Contributing", and "License" — regardless of what the project actually is.

This skill fixes that by **classifying the project first**, **banning generic boilerplate**, and **using an archetype-specific structure** grounded in the actual codebase.

## Workflow

### 1. Inspect the Repository First

Before writing a single line, inspect the repo to gather real facts:
- **Manifests & config**: `package.json`, `pyproject.toml`, `Cargo.toml`, `go.mod`, `pom.xml`, `pubspec.yaml`, `Dockerfile`, `docker-compose.yml`, `Makefile`, `.env.example`, `manifest.json` (extension), `main.tf`.
- **Entrypoints & exports**: `src/`, `cmd/`, `app/`, `bin`, `exports`, `main`.
- **Tests & scripts**: How it is actually built, tested, linted, and run.
- **CI & badges**: `.github/workflows/`, `LICENSE`, published package names.
- **Existing docs**: Any existing `README.md`, `docs/`, or `CHANGELOG.md`.

Never invent commands, flags, environment variables, or features that do not exist in the codebase.

### 2. Classify the Project Archetype

Pick the **one** primary archetype that best fits the repo (for hybrids—like a CLI + SDK—lead with the primary user-facing interface and add a secondary section for the other):

| Archetype | Signals in Repo | Primary Reader Goal |
| :--- | :--- | :--- |
| **CLI Tool** | `bin` in `package.json`, `cobra`/`clap`/`click`/`argparse`, `cmd/` | Install, run a command, see flags & real output |
| **Library / SDK** | `exports`/`main`, `lib.rs`, `pyproject.toml` without app server | Install, import, minimal working code example, API surface |
| **Web App / Frontend** | React/Next/Vite/Vue/Svelte, `public/`, UI components | What it looks like, live demo/screenshots, local dev + env vars |
| **Backend API / Service** | Express/FastAPI/Gin/Spring, routes, `Dockerfile`, DB migrations | Architecture, env vars, local setup (Docker), endpoints/auth |
| **AI Agent / MCP / Skill** | `SKILL.md`, MCP server config, `agent.py`, tool definitions | What it does, how to connect/install in client, capabilities/tools |
| **Data / ML / Research** | Notebooks (`.ipynb`), `train.py`, `datasets/`, model weights | Problem, dataset, reproduction steps, benchmarks/results |
| **Mobile App** | `ios/`, `android/`, `pubspec.yaml`, `App.tsx`, `Podfile` | Screenshots, platform requirements (Xcode/Android Studio), build & run |
| **Browser Extension** | `manifest.json` (`manifest_version`), `background.js`, `popup/` | Store link / load unpacked steps, permissions explained, dev build |
| **Infra / DevOps / IaC** | `*.tf`, `helm/`, `k8s/`, `ansible/`, `cdk.json` | Architecture, inputs/variables, outputs, state/backend, plan/apply |
| **Monorepo / Workspace** | `pnpm-workspace.yaml`, `turbo.json`, `packages/`, `apps/` | Workspace map (table of packages), shared scripts, how to run one |

Read [references/archetypes.md](references/archetypes.md) for the exact section blueprint, tone, and skeleton for each archetype.

### 3. Anti-Boilerplate Rules (Strict)

To avoid the "every AI README looks the same" trap:
1. **No generic "Features" list**: Do not write a bulleted list of obvious things with emojis (e.g., "🚀 Fast", "🔒 Secure", "✨ Easy to use"). Show capability through real examples, output, or a concise 1–2 sentence pitch.
2. **Omit sections that don't apply**:
   - A private web app or internal service does **not** need an `npm install my-app` or "Contributing" section.
   - A CLI tool does **not** need a "Project Structure" tree unless contributors need it.
   - A library does **not** need `.env` setup instructions.
   - A solo/internal tool does **not** need "Roadmap" or "Acknowledgements" filler.
3. **No fake badges**: Only include badges (CI, npm/PyPI version, license) if the repo actually has those workflows, published packages, or a `LICENSE` file.
4. **Match the project's tone**:
   - Developer tools/libraries: crisp, technical, code-first.
   - Consumer/open-source apps: visual, outcome-focused, clear setup.
   - Research/ML: precise, reproducible, metrics-driven.
   - Infra/IaC: cautious, explicit about blast radius, prerequisites, and variables.
5. **Real examples over placeholders**: Use actual function names, CLI flags, env var names, and sample outputs from the codebase.

### 4. Verify Before Finishing

Check every claim in the generated `README.md` against the repo:
- [ ] Every command (`npm run ...`, `pytest`, `cargo run`, etc.) exists in `package.json`, `Makefile`, or project tooling.
- [ ] Every environment variable matches `.env.example` or config loading code.
- [ ] Every file path, flag, and import path actually exists.
- [ ] The structure clearly reflects the project's archetype, not a generic template.
