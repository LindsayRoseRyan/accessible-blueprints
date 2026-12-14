---
id: blueprint-01-accessible-codebase
title: "Blueprint 01: The Dual-Accessible Codebase"
stack_layer: "Repo / Architecture"
status: draft
version: "1.0.0"
reading_time_human: "~6 min"
token_budget_agent: "~1,900 tokens"
companion_markdown_url: "/blueprints/01-accessible-codebase.md"
verification_tools:
  - "CI script parity check"
  - "AGENTS.md / README.md lint"
  - "Strict typecheck & schema validation"
---

# Blueprint 01: The Dual-Accessible Codebase

*Low cognitive load for human engineers. Low context waste for coding agents.*

> **Formats:** Human-readable web guide | Companion raw Markdown: `/blueprints/01-accessible-codebase.md` | Agent Drop-In included in Section 6.

---

## 1. Plain-Language Summary

- **What this solves:** Most repositories rely on tribal knowledge — hidden setup steps, sprawling mega-files, undocumented environment variables, and interactive scripts that hang automation. That punishes new hires, neurodivergent engineers, assistive-tech users, *and* coding agents equally.
- **Who it serves:** Every engineer across the stack (frontend, backend, platform, QA) and any coding agent working in the repository.
- **Definition of done:** A human engineer or an AI agent can clone the repo, understand its boundaries in under 2 minutes, run one deterministic verification command without guessing, and ship a change without violating hidden rules.

---

## 2. Where It Breaks: Human vs. Agent

| Engineering Anti-Pattern | How It Breaks for Humans | How It Breaks for Agents | Shared Root Cause |
| :--- | :--- | :--- | :--- |
| **Tribal-knowledge setup** ("ask Sarah for the `.env`") | High onboarding friction; anxiety; wasted hours debugging missing config | Agent guesses env var names, hallucinates defaults, or fails silently | Configuration contract is implicit instead of declared |
| **Sprawling 1,500-line "god files"** | Severe cognitive overload; hard to navigate with screen readers or keyboard-only editors | Blows context window; increases unrelated edits and regressions | Missing module boundaries and separation of concerns |
| **Interactive-only CLI scripts** (`Are you sure? [y/N]`) | Difficult for voice-control or switch-device workflows; breaks scripted pipelines | Process hangs indefinitely waiting for stdin | No non-interactive, deterministic execution contract |
| **Scattered, contradictory docs** | Engineers stop trusting docs and read raw code instead | Agent loads stale instructions and generates deprecated patterns | No single canonical entrypoint or doc-drift check |
| **Vague script names** (`run.sh`, `fix.js`) | Requires reading source code before knowing if a command is safe to run | Agent runs destructive commands or skips required checks | Missing semantic naming and safety boundaries |

---

## 3. The Dual-POUR Specification

### P — Perceivable (Structure & Entrypoints Are Immediately Discoverable)
- **MUST** provide two concise, canonical root entrypoints:
  - `README.md` (human overview: what the project does, quickstart, architecture map).
  - `AGENTS.md` (machine- & human-scannable operating contract: guardrails, verification commands, safe vs. forbidden actions).
- **MUST** keep top-level folders flat and self-describing (prefer `src/`, `tests/`, `docs/`, `scripts/`, `contracts/` over deeply nested or cute codenames).
- **MUST** declare every required and optional environment variable in a tracked `.env.example` with type, purpose, and safe dummy value.

### O — Operable (Every Workflow Runs Deterministically Without Surprises)
- **MUST** expose a standard, predictable command surface (`setup`, `dev`, `check`, `test`, `build`) via `package.json`, `Makefile`, or `justfile`.
- **MUST** provide a single non-interactive `check` command (lint + typecheck + unit tests + accessibility/contract checks) that exits `0` on pass and non-zero on failure.
- **MUST** ensure destructive commands (DB resets, live deploys, migrations) require explicit flags (e.g., `--confirm-prod`) and never trigger from default test/check scripts.

### U — Understandable (Boundaries, Intent & Failures Are Explicit)
- **MUST** enforce typed contracts at module and service boundaries using **one** schema tool for your stack (e.g., TypeScript + Zod, Pydantic, JSON Schema, OpenAPI, or Protobuf — pick one, not all).
- **SHOULD** keep source files focused on one responsibility (target under ~300–400 lines; split when a file mixes I/O, state, and business rules).
- **SHOULD** record architectural *why* decisions in short, numbered **ADRs** (*Architecture Decision Records — 1-page Markdown notes in `docs/adr/0001-title.md` explaining *why* a tradeoff was made) so neither humans nor agents undo intentional choices.

> **Newer to full-stack setups?** You don't need an enterprise monorepo to use this blueprint. Pick **one** task runner (`package.json`, `Makefile`, *or* `justfile`) and **one** schema validator for your language. The clarity comes from having one predictable place for rules, config, and checks.

### R — Robust (Guardrails Survive Tool Changes & Team Growth)
- **MUST** keep `AGENTS.md` vendor-neutral (avoid tying core rules to one IDE or model; point tool-specific files like `.cursorrules` or `CLAUDE.md` back to `AGENTS.md`).
- **MUST** enforce key rules in CI rather than relying on polite notes in documentation.

---

## 4. Reference Implementation

### 4.1 Predictable Repository Layout

```text
repo/
├── AGENTS.md                 # Canonical operating rules & safety guardrails (keep <= 150 lines)
├── README.md                 # Human quickstart + architecture overview
├── .env.example              # Complete, documented config contract (zero real secrets)
├── contracts/                # Shared schemas (JSON Schema / OpenAPI / Zod / shared types)
├── src/
│   ├── domain/               # Pure business logic (zero framework or I/O coupling)
│   ├── adapters/             # DB, HTTP, queue, and external API integrations
│   └── ui/                   # Semantic, accessible UI components (if applicable)
├── tests/
│   ├── unit/                 # Fast, deterministic, offline tests
│   └── contracts/            # API, schema, and accessibility-tree verification
├── docs/
│   └── adr/                  # Short "why we chose X" decision records
└── scripts/                  # Non-interactive automation with --help and exit codes
```

### 4.2 Canonical `AGENTS.md` Starter (Keep It Short & High-Signal)

```markdown
# AGENTS.md

Canonical engineering guardrails for humans and coding agents working in this repository.

## 1. Safety Boundaries (Read First)
- NEVER commit secrets, `.env` files, or production data dumps.
- NEVER run live deploy or database migration scripts without explicit human approval.
- NEVER modify files outside the scoped task without noting why.

## 2. Standard Commands (Non-Interactive)
- Install/setup: `npm ci`
- Full verification gate: `npm run check` (runs lint, typecheck, unit tests, schema/a11y checks)
- Build: `npm run build`

## 3. Codebase Conventions
- All API inputs/outputs and shared data contracts (DTOs) live in `contracts/` and must be schema-validated.
- Keep business logic in `src/domain/` pure and testable without network or database access.
- UI components must use native semantic HTML first, explicit accessible names, and keyboard support.
- Error responses must state what failed, why, and how to fix it (no bare `400 Bad Request`).

## 4. Definition of Done
A task is complete only when:
1. `npm run check` passes with zero errors or skipped tests.
2. Any new env var is documented in `.env.example`.
3. Any architectural tradeoff is noted in `docs/adr/` if it changes system boundaries.
```

### 4.3 Self-Documenting `.env.example`

```dotenv
# REQUIRED | string | Postgres connection string for local/CI database
DATABASE_URL=postgres://postgres:postgres@localhost:5432/app_dev

# OPTIONAL | enum(debug,info,warn,error) | Default: info
LOG_LEVEL=info

# REQUIRED | boolean | Must remain "true" in local dev and CI to block live API calls
USE_SANDBOX_MODE=true
```

### 4.4 Deterministic Command Surface (`package.json` Example)

```json
{
  "scripts": {
    "lint": "eslint .",
    "typecheck": "tsc --noEmit",
    "test:unit": "vitest run",
    "test:a11y": "playwright test tests/contracts/a11y.spec.ts",
    "check:repo": "node scripts/verify-repo-contract.mjs",
    "check": "npm run check:repo && npm run lint && npm run typecheck && npm run test:unit && npm run test:a11y",
    "build": "vite build"
  }
}
```

---

## 5. Automated Verification Gate

Don't rely on code review memory to keep your repo accessible. Add a lightweight, cross-platform Node gate (`scripts/verify-repo-contract.mjs` — works identically on Windows, macOS, and Linux) that checks entrypoints, `AGENTS.md` size, and `.env.example` parity on every PR:

```js
// scripts/verify-repo-contract.mjs (Node 20+, zero dependencies)
import { existsSync, readdirSync, readFileSync, statSync } from 'node:fs';
import { join } from 'node:path';

const errors = [];

// 1. Verify canonical entrypoints exist
for (const file of ['README.md', 'AGENTS.md', '.env.example']) {
  if (!existsSync(file)) errors.push(`Missing required dual-accessibility file: ${file}`);
}

// 2. Keep AGENTS.md concise (<= 150 lines) for human readability and low agent token cost
if (existsSync('AGENTS.md')) {
  const lines = readFileSync('AGENTS.md', 'utf8').split(/\r?\n/).length;
  if (lines > 150) errors.push(`AGENTS.md is ${lines} lines (max 150). Move deep detail into docs/.`);
}

// 3. Verify every process.env.KEY referenced in src/ is declared in .env.example
if (existsSync('.env.example') && existsSync('src')) {
  const declared = new Set(
    readFileSync('.env.example', 'utf8')
      .split(/\r?\n/)
      .map((l) => l.match(/^([A-Z][A-Z0-9_]*)=/)?.[1])
      .filter(Boolean),
  );
  const walk = (dir) =>
    readdirSync(dir).flatMap((name) => {
      const full = join(dir, name);
      return statSync(full).isDirectory() ? walk(full) : [full];
    });
  for (const file of walk('src').filter((f) => /\.(ts|tsx|js|mjs)$/.test(f))) {
    const content = readFileSync(file, 'utf8');
    for (const match of content.matchAll(/process\.env\.([A-Z][A-Z0-9_]*)/g)) {
      const key = match[1];
      if (key !== 'NODE_ENV' && !declared.has(key)) {
        errors.push(`Undocumented env var "${key}" used in ${file} — add it to .env.example.`);
      }
    }
  }
}

if (errors.length > 0) {
  for (const err of errors) console.error(`[ERROR] ${err}`);
  process.exit(1);
}
console.log('[OK] Repo dual-accessibility contract passed.');
```

**Minimum Pass Criteria:**
- [ ] `README.md`, `AGENTS.md`, and `.env.example` exist at repo root.
- [ ] `AGENTS.md` stays at or under 150 lines (high signal, zero bloat).
- [ ] Every custom environment variable used in `src/` is declared in `.env.example`.
- [ ] A single non-interactive `check` command verifies repo contracts, lint, types, tests, and a11y.
- [ ] No interactive stdin prompts exist in default dev/test/check commands.

---

## 6. Agent Drop-In (Paste Into Your `AGENTS.md` or Skill Pack)

```markdown
## Dual-Accessible Codebase Rules
- Keep changes scoped and files cohesive; split files that mix I/O, state, and domain logic.
- Whenever adding a new environment variable, document its requirement, type, and safe default in `.env.example`.
- Never introduce interactive prompts into build, lint, test, or check scripts; support explicit CLI flags instead.
- Prefer explicit typed contracts in `contracts/` over untyped payloads or implicit conventions.
- Before reporting a task complete, run the repository's single non-interactive `check` command and report exact pass/fail output.
```
