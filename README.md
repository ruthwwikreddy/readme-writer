# readme-writer

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

**Stop AI agents from writing the exact same `README.md` for every repository.**

`readme-writer` is a cross-agent skill for **Antigravity**, **Claude Code**, **Cursor**, and **Codex** that inspects your codebase, classifies the project into one of **10 distinct archetypes**, and writes a tailored, verified README instead of generic boilerplate.

---

## The Problem

Ask an AI agent to write a README for a CLI tool, a Terraform module, and a FastAPI service, and you'll get three nearly identical files:

- Generic emoji-bulleted *"Features"* (`🚀 Fast`, `🔒 Secure`, `✨ Easy to use`)
- `npm install` / `npm start` placeholders that don't match the project
- Irrelevant *"Contributing"* and *"Project Structure"* filler
- Unverified commands, flags, and environment variables

## How `readme-writer` Fixes It

1. **Inspects First** — Reads actual manifests (`package.json`, `pyproject.toml`, `Cargo.toml`, `go.mod`, `Dockerfile`, `.env.example`), entrypoints, and scripts before writing a line.
2. **Classifies the Archetype** — Picks the project's true archetype and loads its dedicated section blueprint from [`references/archetypes.md`](references/archetypes.md).
3. **Strips Boilerplate** — Bans generic feature lists, fake badges, and sections that don't apply to the repo.
4. **Verifies Everything** — Checks that every command, flag, file path, and env var actually exists in the codebase.

---

## Before vs. After (Example: CLI Tool)

**Generic AI README:**
```markdown
## Features
- 🚀 Blazingly fast performance
- 🔒 Secure by default
- ✨ Easy to use

## Installation
npm install my-cli
npm start
```

**With `readme-writer`:**
```markdown
# my-cli

Convert and validate OpenAPI specs from the terminal.

## Install
brew install org/tap/my-cli

## Usage
$ my-cli check ./openapi.yaml
✓ 14 endpoints valid
✗ 1 warning: missing description on GET /users
```

---

## Install

```bash
npx skills add ruthwwikreddy/readme-writer
```

Or install manually by cloning into your global skills directory:

```bash
# Antigravity / Codex / Universal
git clone https://github.com/ruthwwikreddy/readme-writer.git ~/.agents/skills/readme-writer

# Claude Code
git clone https://github.com/ruthwwikreddy/readme-writer.git ~/.claude/skills/readme-writer
```

---

## Supported Archetypes

| Archetype | What the README Focuses On | What It Skips |
| :--- | :--- | :--- |
| **CLI Tool** | Install one-liners, real terminal output, flags/options | Architecture diagrams, `.env` boilerplate |
| **Library / SDK** | Package install, minimal import/call snippet, exported API | Docker, deployment, screenshots |
| **Web App / Frontend** | Live demo/screenshots, `.env` setup, dev & build scripts | Library install commands, API tables |
| **Backend API / Service** | Prerequisites, env var table, Docker/local boot, endpoints | UI screenshots, frontend build steps |
| **AI Agent / MCP / Skill** | Capabilities, client config snippet, usage prompts | Generic web app boilerplate |
| **Data / ML / Research** | Benchmarks, environment/GPU setup, dataset layout, train/eval | Web deployment, generic filler |
| **Mobile App** | Platform prerequisites (Xcode/Android SDK), build & run | Server deployment, npm library install |
| **Browser Extension** | Permissions explained, load unpacked steps | Backend/Docker setup |
| **Infra / DevOps / IaC** | Prerequisites, inputs/variables table, outputs, plan/apply | Generic feature lists, screenshots |
| **Monorepo / Workspace** | Package map table, workspace-level scripts | Deep-dive docs for every sub-package |

---

## What's Included

- [`SKILL.md`](SKILL.md) — Core workflow, archetype detection table, anti-boilerplate rules, and verification checklist.
- [`references/archetypes.md`](references/archetypes.md) — Detailed section blueprints, tone guidelines, skip lists, and skeletons for all 10 archetypes.

---

## Usage

Once installed, prompt your agent naturally:

```text
Write a README.md for this project.
```

```text
Rewrite our README.md to match what this codebase actually does.
```

---

## Author & License

Built by [Ruthwik Reddy](https://www.ruthwikreddy.live/) · Licensed under [MIT](LICENSE)
