# Accessible Blueprints (Humans + Agents First)

Practical full-stack engineering blueprints by **Rose (Lindsay Rose Ryan)** for building repositories, UIs, APIs, CLIs, CI pipelines, and human-in-the-loop agent workflows that are accessible to **humans** (WCAG 2.2 Level AA, keyboard navigation, screen readers, low cognitive load) and **AI agents** (clean Accessibility Trees, recoverable RFC 9457 errors, bounded schemas, non-interactive CLIs) from commit one.

> **Read on the web:** [lindsayroseryan.com/blueprints](https://lindsayroseryan.com/blueprints/) · **Agent index:** [lindsayroseryan.com/llms.txt](https://lindsayroseryan.com/llms.txt)

---

## Why Humans + Agents First?

Screen readers and AI agents trip over the exact same shortcuts: unlabeled clickable `<div>` elements, vague `400 Bad Request` errors, interactive CLI prompts that hang automation, and undocumented repo conventions. Fixing software for real human accessibility solves most of agent-readiness at the same time.

| Principle | Human-First Engineering | Agent-First Engineering |
| --- | --- | --- |
| **Perceivable** | Native semantics, accessible names, `NO_COLOR`, clear hierarchy | Clean AXTree snapshots, structured `--json`, raw `.md` & `/llms.txt` |
| **Operable** | 100% keyboard navigation, visible focus, native `<dialog>` confirmations | Non-interactive flags (`--yes`), `dry_run` previews, idempotency keys |
| **Understandable** | Inline constraints, linked field errors, plain-language recovery hints | Extended RFC 9457 errors with `retryable` and exact valid values |
| **Robust** | WCAG 2.2 AA verified in CI; survives assistive tech and team growth | Single-source schemas (Zod / OpenAPI / MCP); survives model churn |

---

## The Blueprints

Every blueprint is self-contained Markdown and ends with a paste-ready **Agent Drop-In** ruleset you can copy straight into your project's `AGENTS.md`.

1. **[Blueprint 01: The Dual-Accessible Codebase](./blueprints/01-accessible-codebase.md)** — Canonical `README.md` + `AGENTS.md`, typed `.env.example` validation, non-interactive `check` scripts, and cross-platform CI parity. ([Web view](https://lindsayroseryan.com/blueprints/01-accessible-codebase))
2. **[Blueprint 02: AXTree-First UI & Forms](./blueprints/02-axtree-first-ui.md)** — Native semantic HTML, programmatic error linkage (`aria-describedby`, `aria-invalid`), native `<dialog>` confirmation gates, and Playwright `ariaSnapshot` + `axe-core` tests. ([Web view](https://lindsayroseryan.com/blueprints/02-axtree-first-ui))
3. **[Blueprint 03: Recoverable APIs & Dual-Mode CLIs](./blueprints/03-recoverable-apis-and-clis.md)** — Extended RFC 9457 error envelopes with `retryable` + `recovery_hint`, bounded cursor pagination, idempotency keys, `dry_run` previews, `NO_COLOR`, and `--json` CLIs. ([Web view](https://lindsayroseryan.com/blueprints/03-recoverable-apis-and-clis))
4. **[Blueprint 04: Dual-Gate CI/CD Verification](./blueprints/04-dual-gate-ci.md)** — Parallel GitHub Actions gates covering repo hygiene, WCAG 2.2 AA + AXTree snapshots, API/CLI checks, secret scanning, and scannable step summaries. ([Web view](https://lindsayroseryan.com/blueprints/04-dual-gate-ci))
5. **[Blueprint 05: Accessible Human-in-the-Loop Agent Workflows](./blueprints/05-accessible-hitl-workflows.md)** — Four-tier safety boundaries, typed `DecisionPacket` approval cards, server-issued `action_hash` receipts, and clear rollback steps. ([Web view](https://lindsayroseryan.com/blueprints/05-accessible-hitl-workflows))

### End-to-End Full-Stack Walkthrough
- **[Feature Flag Rollout Manager (End-to-End)](./blueprints/feature-flag-rollout-example.md)** — One real feature built vertically across Zod schemas, Express RFC 9457 API with atomic idempotency, React AXTree-first drawer, Node dual-mode CLI, Playwright E2E gate, and Before vs. After Screen-Reader and Agent transcripts. ([Web view](https://lindsayroseryan.com/blueprints/feature-flag-rollout-example))

---

## Companion Resources

- **Plain-English Primer:** [Screen Readers Taught Us How to Build for AI Agents](https://lindsayroseryan.com/notes/screen-readers-and-ai-agents)
- **Accessibility Baseline:** [WCAG 2.2 AA Standards](https://github.com/LindsayRoseRyan/.github/blob/main/ACCESSIBILITY.md)
- **More Notes & Workshop:** [lindsayroseryan.com](https://lindsayroseryan.com)

---

## License

MIT — use, adapt, and drop these patterns into your own repos freely.
