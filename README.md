# readme-writer

An AI agent skill that stops agents from generating the exact same generic `README.md` for every repository.

## Why

Most AI coding agents (Claude Code, Antigravity, Cursor, Codex) default to the same boilerplate README—emoji-bulleted "Features", `npm install`, `npm start`, "Contributing", and "License"—whether the repo is a CLI tool, a Python ML pipeline, a Terraform module, or a Chrome extension.

`readme-writer` forces the agent to inspect the codebase first, classify the project into one of **10 distinct archetypes**, strip out irrelevant boilerplate, and verify every command, flag, and environment variable against the actual files.

## Install

```bash
npx skills add ruthwwikreddy/readme-writer
```

Or clone/symlink manually into your agent's global skills directory:

```bash
git clone https://github.com/ruthwwikreddy/readme-writer.git ~/.agents/skills/readme-writer
```

## Supported Archetypes

| Archetype | Focus |
| :--- | :--- |
| **CLI Tool** | Install one-liners, real terminal output, flags/options |
| **Library / SDK** | Package install, minimal import/call example, exported API |
| **Web App / Frontend** | Live demo/screenshots, `.env` setup, dev/build scripts |
| **Backend API / Service** | Prerequisites, env var table, Docker/local boot, endpoints |
| **AI Agent / MCP / Skill** | Capabilities, client config snippet, usage prompts |
| **Data / ML / Research** | Benchmarks, environment/GPU setup, dataset layout, train/eval |
| **Mobile App** | Platform prerequisites (Xcode/Android SDK), build & run |
| **Browser Extension** | Permissions explained, load unpacked steps |
| **Infra / DevOps / IaC** | Prerequisites, inputs/variables table, outputs, plan/apply |
| **Monorepo / Workspace** | Package map table, workspace-level scripts |

## Usage

Once installed, ask your AI agent:

- *"Write a README.md for this project"*
- *"Rewrite our README to match what this repo actually does"*

## License

[MIT](LICENSE)
