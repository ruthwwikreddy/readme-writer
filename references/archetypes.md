# README Archetype Blueprints

Use the blueprint matching the detected project archetype. Adapt section names to fit the project naturally—do not force sections that have nothing real to say.

---

## 1. CLI Tool
**Goal**: Get the user from zero to running their first command in 30 seconds.
**Tone**: Direct, terminal-first, zero fluff.

### Sections
1. **Title + 1-line pitch**: What it does, not how it's built.
2. **Install**: Global install (`brew`, `npm i -g`, `pipx`, `cargo install`, or `npx`/`uvx` one-liner).
3. **Quick Start / Usage**: 1–3 real commands with **actual terminal output** in a code block.
4. **Commands & Flags**: Concise table or sub-sections for key subcommands/options.
5. **Configuration** *(only if applicable)*: Config file path (e.g., `~/.config/tool/config.toml`) or env vars.

*Skip*: Architecture diagrams, folder trees, generic "Features" lists, `.env.example` boilerplate.

### Example Skeleton
```markdown
# my-cli

Convert and validate OpenAPI specs from the terminal.

## Install

\`\`\`bash
brew install org/tap/my-cli
# or run without installing
npx my-cli --help
\`\`\`

## Usage

\`\`\`bash
$ my-cli check ./openapi.yaml
✓ 14 endpoints valid
✗ 1 warning: missing description on GET /users
\`\`\`

## Options

| Flag | Description | Default |
| :--- | :--- | :--- |
| `--strict` | Fail on warnings | `false` |
| `--format` | Output format (`text`, `json`) | `text` |
```

---

## 2. Library / SDK
**Goal**: Show how to install, import, and call the primary API.
**Tone**: Technical, concise, code-first.

### Sections
1. **Title + 1-line pitch**: What problem it solves and target runtime/language.
2. **Install**: Package manager command (`npm i`, `pip install`, `go get`, `cargo add`).
3. **Quick Example**: Minimal, copy-pasteable code snippet showing the core use case.
4. **API / Core Concepts**: Brief reference of main functions, classes, or options—only what's exported.
5. **TypeScript / Types** *(if relevant)*: Note if types are bundled.

*Skip*: `.env` setup, Docker, deployment, screenshots, "Project Structure".

### Example Skeleton
```markdown
# rate-guard

Lightweight token-bucket rate limiter for Node.js and edge runtimes.

## Install

\`\`\`bash
npm install rate-guard
\`\`\`

## Example

\`\`\`ts
import { RateLimiter } from 'rate-guard';

const limiter = new RateLimiter({ requests: 100, windowMs: 60_000 });
const { allowed, remaining } = await limiter.check('user_123');
\`\`\`

## API

### `new RateLimiter(options)`
- `requests` (`number`): Max requests per window.
- `windowMs` (`number`): Window duration in milliseconds.
```

---

## 3. Web App / Frontend
**Goal**: Show what the app looks like/does and how to run it locally.
**Tone**: Clear, visual, developer-friendly.

### Sections
1. **Title + 1-line pitch + Live Demo / Screenshot** *(if available)*.
2. **Tech Stack**: Short inline list or compact table (only if helpful for contributors).
3. **Local Development**:
   1. Clone & install
   2. Copy `.env.example` to `.env` (list required keys)
   3. Run dev server (`npm run dev`, etc.)
4. **Scripts**: Table of `build`, `test`, `lint`, `typecheck` (only scripts that exist).
5. **Deployment** *(only if configured, e.g., Vercel/Docker/Firebase)*.

*Skip*: `npm install <app-name>` as a library, API reference tables.

---

## 4. Backend API / Microservice
**Goal**: Explain how to boot the service, configure dependencies, and call endpoints.
**Tone**: Operational, precise, explicit about dependencies.

### Sections
1. **Title + 1-line pitch**: What service it provides and its protocol (REST, GraphQL, gRPC).
2. **Prerequisites**: Runtime version, DB, Redis, Docker, etc.
3. **Environment Variables**: Table of `VARIABLE`, `Required`, `Default`, `Description` (from `.env.example` / config).
4. **Running Locally**: Docker Compose or local dev commands, including DB migrations/seeding.
5. **Endpoints / API**: Summary table of key routes (`METHOD /path`, auth required, purpose) or link to OpenAPI/Swagger.
6. **Testing**: How to run unit/integration tests.

*Skip*: UI screenshots, frontend build steps.

---

## 5. AI Agent / MCP Server / Skill
**Goal**: Explain what capability it gives the agent and how to wire it into a client.
**Tone**: Practical, integration-focused.

### Sections
1. **Title + 1-line pitch**: What the agent/MCP/skill enables.
2. **Capabilities / Tools**: Concrete list of tools, triggers, or workflows it provides.
3. **Installation / Client Setup**: Exact config snippet (e.g., `mcp_config.json`, Claude Desktop, Antigravity skill path, or CLI install).
4. **Requirements**: API keys, local binaries, or auth needed.
5. **Usage Examples**: Sample prompts or workflows showing it in action.

*Skip*: Generic web app boilerplate.

---

## 6. Data / ML / Research
**Goal**: Enable reproduction of results and explain data/model setup.
**Tone**: Scientific, reproducible, metrics-driven.

### Sections
1. **Title + Abstract/Summary**: Problem statement and approach.
2. **Results / Benchmarks** *(if available)*: Table of metrics.
3. **Setup**: Python/conda/uv environment + hardware requirements (GPU/VRAM if applicable).
4. **Data**: Where to get the dataset and expected directory layout.
5. **Training & Evaluation**: Exact commands to train, evaluate, or run inference.

*Skip*: Web deployment, generic "Contributing" fluff.

---

## 7. Mobile App (iOS / Android / React Native / Flutter)
**Goal**: Help a developer build and run the app on a simulator or physical device.

### Sections
1. **Title + 1-line pitch + Screenshots**.
2. **Prerequisites**: Xcode version, Android SDK, CocoaPods, Flutter/RN version.
3. **Setup & Run**:
   - Install dependencies (`flutter pub get`, `pod install`, etc.)
   - Run on iOS / Android (`flutter run`, `npx react-native run-ios`)
4. **Signing & Release** *(only if documented in repo)*.

*Skip*: Server deployment, npm library install instructions.

---

## 8. Browser Extension
**Goal**: Explain what the extension does in the browser and how to load/build it.

### Sections
1. **Title + 1-line pitch + Store Link / Screenshot**.
2. **Permissions**: Brief explanation of why requested permissions in `manifest.json` are needed.
3. **Load Unpacked (Local Dev)**:
   - Build command (`npm run build`)
   - Steps to load `dist/` in `chrome://extensions` (Developer Mode).

*Skip*: Backend/Docker setup.

---

## 9. Infrastructure / DevOps / IaC (Terraform, Helm, K8s)
**Goal**: Make inputs, outputs, and blast radius crystal clear before anyone runs `apply`.

### Sections
1. **Title + 1-line pitch**: What infrastructure this provisions.
2. **Prerequisites**: Terraform/Helm/kubectl version, cloud provider auth, remote state backend.
3. **Inputs / Variables**: Table of `Name`, `Type`, `Default`, `Required`, `Description`.
4. **Outputs**: Table of exported values.
5. **Usage**: `plan` / `apply` or `helm upgrade --install` commands.

*Skip*: Generic "Features" lists, UI screenshots.

---

## 10. Monorepo / Workspace
**Goal**: Orient the reader across multiple packages/apps quickly.

### Sections
1. **Title + 1-line pitch**: What the workspace contains.
2. **Packages / Apps**: Table mapping `Path`, `Name`, and `Purpose`.
3. **Getting Started**: Root install + how to run all or a single package (e.g., `pnpm --filter ...`).
4. **Workspace Scripts**: Build, test, lint commands from root `package.json` / `Makefile`.

*Skip*: Deep-dive docs for every sub-package (link to each package's own `README.md` instead).
