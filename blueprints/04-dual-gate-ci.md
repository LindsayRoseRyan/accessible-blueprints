---
id: blueprint-04-dual-gate-ci
title: "Blueprint 04: Dual-Gate CI/CD Verification"
stack_layer: "Testing / CI & CD"
status: draft
version: "1.0.0"
reading_time_human: "~6 min"
token_budget_agent: "~2,000 tokens"
companion_markdown_url: "/blueprints/04-dual-gate-ci.md"
verification_tools:
  - "GitHub Actions"
  - "Playwright + @axe-core/playwright"
  - "JSON Schema / CLI contract harness"
---

# Blueprint 04: Dual-Gate CI/CD Verification

*Automated guardrails that block human-breaking and agent-breaking regressions before merge.*

> **Formats:** Human-readable web guide | Companion raw Markdown: `/blueprints/04-dual-gate-ci.md` | Agent Drop-In included in Section 6.

---

## 1. Plain-Language Summary

- **What this solves:** Accessibility and agent-readiness that depend on memory or occasional manual audits decay within weeks — especially now that coding agents ship PRs at high velocity. Without automated CI gates, unlabeled buttons, bare `400` errors, hanging CLI scripts, and bloated `AGENTS.md` files slip straight into `main`.
- **Who it serves:** QA, platform, DevOps, frontend, and backend engineers — and coding agents that rely on fast, deterministic CI feedback to self-correct before human review.
- **Definition of done:** Every pull request automatically verifies repo clarity, WCAG 2.2 AA + AXTree snapshots, RFC 9457 error contracts, CLI dual-mode behavior, and reports results in a scannable, accessible summary.

---

## 2. Where It Breaks: Human vs. Agent

| Engineering Anti-Pattern | How It Breaks for Humans | How It Breaks for Agents | Shared Root Cause |
| :--- | :--- | :--- | :--- |
| **Quarterly manual a11y audits** | Shipped regressions hurt assistive-tech users for months before discovery | Agents copy broken patterns already merged into `main` | No shift-left automated verification gate |
| **CSS/XPath-based E2E tests** | Tests stay green even when keyboard focus and ARIA semantics are broken | Tests pass while browser agents fail on unnamed controls | Tests assert DOM implementation instead of semantic AXTree |
| **400-line raw CI failure logs** | High cognitive friction; brutal for screen-reader users to scan | Agents waste context window hunting for the one failing assertion | Missing structured, scannable failure summaries |
| **Unchecked API/CLI contracts** | Silent error-format drift breaks client error handling and ops scripts | Agents enter retry loops when `recovery_hint` or exit codes disappear | Contracts documented in prose instead of asserted in CI |
| **Unbounded `AGENTS.md` & doc drift** | Engineers stop trusting stale READMEs | Agents load stale/bloated instructions and follow deprecated paths | No automated parity or line-budget check |

---

## 3. The Dual-POUR Specification

### P — Perceivable (Failures Are Immediately Scannable)
- **MUST** emit concise, structured CI summaries (e.g., GitHub Actions `$GITHUB_STEP_SUMMARY` Markdown table) showing which gate failed, the exact file/test, and the command to reproduce locally.
- **MUST** output machine-readable test reports (JSON / JUnit) alongside human-readable summaries so coding agents can parse failures without scraping raw ANSI logs.

### O — Operable (One Local Command Mirrors CI Exactly)
- **MUST** run the exact same non-interactive commands in CI that engineers and agents run locally (`npm run check`, `pytest`, etc.) — zero "CI-only mystery scripts."
- **MUST** keep core PR gates fast (target under 3–5 minutes) by running Repo, UI, and API/CLI gates in parallel.

### U — Understandable (Actionable Failure Diagnostics)
- **MUST** fail with a clear explanation of **which contract broke** and **how to fix or update it intentionally** (e.g., how to review and update an intentional `ariaSnapshot` change).
- **SHOULD** distinguish blocking contract/accessibility failures from advisory warnings so teams don't develop alert fatigue.

### R — Robust (Defense-in-Depth Across All Layers)
- **MUST** verify four independent surfaces on every PR:
  1. **Repo & Docs Gate:** `README.md`, `AGENTS.md` size budget, `.env.example` parity, and `/llms.txt` link integrity (when publishing docs/blueprints).
  2. **UI & AXTree Gate:** `axe-core` WCAG 2.2 AA + keyboard-only flow + Playwright `toMatchAriaSnapshot()`.
  3. **API & CLI Contract Gate:** RFC 9457 error schema compliance, pagination bounds, `NO_COLOR=1`, `--json` stdout purity, and semantic exit codes.
  4. **Security & Privacy Gate:** Secret scanning so no `.env`, API key, or personal data leaks into commits or snapshots.

---

## 4. Reference Implementation

> **GitHub Actions quick note:** Writing Markdown to `$GITHUB_STEP_SUMMARY` renders a clean summary table directly on the pull request's Checks tab (instead of burying results in raw logs), and `::error::` lines surface as inline annotations on the PR diff.

### 4.1 Parallel Dual-Gate Workflow (`.github/workflows/dual-a11y-gate.yml`)

```yaml
name: Dual-Accessibility Gate (Human + Agent)

on:
  pull_request:
  push:
    branches: [main]

permissions:
  contents: read

jobs:
  repo-and-docs-gate:
    name: 1. Repo & Context Gate
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 22
      - name: Verify entrypoints, AGENTS.md budget & .env.example parity
        run: node scripts/verify-repo-contract.mjs

  ui-axtree-gate:
    name: 2. UI WCAG + AXTree Gate
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm
      - run: npm ci
      - run: npx playwright install --with-deps chromium
      - name: Run WCAG 2.2 AA, keyboard & AXTree snapshot tests
        run: npm run test:a11y -- --reporter=list,json
        env:
          PLAYWRIGHT_JSON_OUTPUT_NAME: test-results/a11y-report.json
      - name: Write accessible step summary
        if: always()
        run: node scripts/ci-summary.mjs test-results/a11y-report.json >> "$GITHUB_STEP_SUMMARY"

  api-and-cli-contract-gate:
    name: 3. API & CLI Contract Gate
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm
      - run: npm ci
      - name: Validate RFC 9457 error contracts & bounded pagination
        run: npm run test:contracts
      - name: Validate CLI dual-mode (--help, --json, NO_COLOR, exit codes)
        run: pytest tests/contracts/test_cli_contract.py

  security-and-secrets-gate:
    name: 4. Security & Secrets Gate
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      - name: Scan commits and snapshots for leaked secrets or .env files
        uses: gitleaks/gitleaks-action@v2
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

### 4.2 Accessible Step Summary Script (`scripts/ci-summary.mjs`)

Instead of forcing humans (or agents) to dig through 500 lines of log output, turn the JSON test report into a tight, scannable Markdown table — recursing into nested `test.describe()` suites and handling missing reports cleanly:

```js
// scripts/ci-summary.mjs
import { existsSync, readFileSync } from 'node:fs';

const reportPath = process.argv[2];

console.log('## Dual-Accessibility UI Gate Summary\n');

if (!reportPath || !existsSync(reportPath)) {
  console.log('| Status | Check | Location |');
  console.log('| :--- | :--- | :--- |');
  console.log('| FAIL | Report not generated (build/setup failed before Playwright ran) | — |');
  console.log('\nReproduce locally: `npm run test:a11y`');
  process.exit(0);
}

const report = JSON.parse(readFileSync(reportPath, 'utf8'));
const rows = [];

// Playwright nests test.describe() blocks recursively inside suite.suites
function collectSpecs(suites, prefix = '') {
  for (const suite of suites ?? []) {
    const label = prefix ? `${prefix} › ${suite.title}` : suite.title;
    for (const spec of suite.specs ?? []) {
      const ok = spec.ok ? 'PASS' : 'FAIL';
      const title = label ? `${label} › ${spec.title}` : spec.title;
      rows.push(`| ${ok} | ${title} | \`${spec.file}:${spec.line}\` |`);
    }
    collectSpecs(suite.suites, label);
  }
}

collectSpecs(report.suites);

console.log('| Status | Check | Location |');
console.log('| :--- | :--- | :--- |');
console.log(rows.join('\n') || '| PASS | All checks passed | — |');
console.log('\nReproduce locally: `npm run test:a11y`');
```

---

## 5. Automated Verification Gate

**Minimum Pass Criteria for Any Repository Adopting This Blueprint:**
- [ ] All four gates (`Repo`, `UI/AXTree`, `API/CLI Contracts`, `Secret Scan`) run automatically on every pull request.
- [ ] Branch protection requires the Dual-Accessibility Gate to pass before merging to `main`.
- [ ] Every CI job has a 1:1 local reproduction command listed in `AGENTS.md`.
- [ ] Failures emit both a structured JSON artifact and a concise Markdown summary table.

---

## 6. Agent Drop-In (Paste Into Your `AGENTS.md` or Skill Pack)

```markdown
## Dual-Gate CI Rules
- Never bypass, disable, or `.skip()` accessibility (`axe-core`), AXTree (`toMatchAriaSnapshot`), or API/CLI contract tests to make a PR green.
- If a UI change intentionally alters the accessibility tree, update the `ariaSnapshot` explicitly and state the semantic change in the PR summary.
- Run the exact local commands mirrored by CI (`npm run check`) before reporting work complete, and report exact pass/fail status concisely.
```
