---
id: blueprint-03-recoverable-apis-and-clis
title: "Blueprint 03: Recoverable APIs & Dual-Mode CLIs"
stack_layer: "API / Backend & CLI / DevTools"
status: draft
version: "1.0.0"
reading_time_human: "~7 min"
token_budget_agent: "~2,200 tokens"
companion_markdown_url: "/blueprints/03-recoverable-apis-and-clis.md"
verification_tools:
  - "JSON Schema / OpenAPI contract tests"
  - "CLI dual-mode & exit-code test harness"
  - "NO_COLOR & stderr/stdout separation checks"
---

# Blueprint 03: Recoverable APIs & Dual-Mode CLIs

*Self-explaining error contracts, safe action boundaries, and dual human/machine developer tooling.*

> **Formats:** Human-readable web guide | Companion raw Markdown: `/blueprints/03-recoverable-apis-and-clis.md` | Agent Drop-In included in Section 6.

---

## 1. Plain-Language Summary

- **What this solves:** Backend APIs and CLI tools are often treated as "not accessibility territory." Yet vague `400 Bad Request` errors, unbounded payloads, color-only terminal output, and interactive CLI prompts create massive friction for human engineers (including screen-reader and color-blind users) *and* cause AI agents to loop, hallucinate, or hang indefinitely.
- **Who it serves:** Backend, platform, infrastructure, DevTools, and MCP/agent engineers.
- **Definition of done:** Every API error and CLI command tells both a human and an agent **what happened, why, whether it is safe to retry, and the exact next step* — with deterministic schemas, exit codes, and dry-run safety boundaries.

> **Quick Glossary (Plain English):**
> - **RFC 9457 (Problem Details):** The internet standard JSON shape for HTTP errors (`type`, `title`, `status`, `detail`) instead of every API inventing its own error format.
> - **Idempotency-Key:** A unique ID the caller generates once per action so retrying after a network hiccup never charges or deploys twice.
> - **`stdout` vs. `stderr`:** Two separate terminal output streams — data goes to `stdout` (so scripts/agents can parse `--json`), while errors and progress go to `stderr`.
> - **`TTY` & `NO_COLOR`:** A `TTY` is an interactive human terminal (as opposed to a pipe or script); `NO_COLOR=1` is the standard env var telling CLIs to strip ANSI color escape codes.

---

## 2. Where It Breaks: Human vs. Agent

| Engineering Anti-Pattern | How It Breaks for Humans | How It Breaks for Agents | Shared Root Cause |
| :--- | :--- | :--- | :--- |
| **Bare error responses** (`400 {"error":"bad request"}`) | Forces engineers to grep server logs or read backend source code | Agent guesses parameter names and burns tokens in a retry loop | Error lacks field-level detail, constraints, and recovery hint |
| **Unbounded list endpoints** (`GET /events` returns 50k rows) | Slow UI/CLI, cognitive overload, accidental OOM in scripts | Blows context window and truncates critical fields | Missing mandatory pagination bounds and response budgets |
| **Color-only / spinner-heavy CLI output** | Screen readers announce garbled ANSI escape codes; color-blind users miss status cues | Stdout JSON parsing breaks when progress spinners mix into data | No `NO_COLOR` support, no `--json` mode, mixed stdout/stderr |
| **Interactive-only confirmation prompts** | Breaks voice control, assistive macros, and piped shell workflows | Agent process hangs waiting on stdin until timeout | Missing explicit non-interactive flags (`--yes`, `--dry-run`) |
| **Lying exit codes** (prints `"Error"` to stdout, exits `0`) | Engineers miss silent failures buried in long terminal logs | Scripts and agents assume success and proceed to corrupt state | Broken semantic exit-code contract |

---

## 3. The Dual-POUR Specification

### P — Perceivable (Clean, Unambiguous Output for Eyes, Screen Readers & Parsers)
- **MUST** return structured API errors using **RFC 9457 Problem Details** (`application/problem+json`) with machine-readable `code`, field-level `errors[]`, `retryable`, and plain-language `recovery_hint`.
- **MUST** support both human-readable plain text (default on TTY) and structured output (`--json` or `--format=ndjson`) on CLIs.
- **MUST** respect the `NO_COLOR` standard (and disable spinners/ANSI escapes when stdout is not a TTY), writing **data to `stdout`** and **logs/errors to `stderr`**.

### O — Operable (Safe, Bounded & Non-Interactive Execution)
- **MUST** enforce bounded pagination on collection endpoints (`limit` capped with a sensible default, plus `next_cursor` and `has_more`).
- **MUST** support idempotency keys (`Idempotency-Key` header) on create/charge/dispatch endpoints so retries never duplicate real-world side effects.
- **MUST** provide `--dry-run` (CLI) / `dry_run: true` (API/MCP) previews for destructive or bulk mutations, and require explicit confirmation flags (`--yes`) instead of blocking stdin prompts in non-interactive mode.

### U — Understandable (Self-Explaining Contracts & Exit Codes)
- **MUST** document every API/MCP tool parameter with its type, valid values/range, example, and side-effect profile (`readOnly`, `destructive`, `idempotent`).
- **MUST** use consistent, documented CLI exit codes:
  - `0` — Success
  - `1` — Unexpected/runtime failure (may be retryable)
  - `2` — Invalid arguments or validation error (fix input before retrying)
  - `3` — Authentication or permission error (requires human/credential action)
- **SHOULD** include 2–3 copy-pasteable real examples in `--help` output.

### R — Robust (One Schema Source of Truth)
- **MUST** generate human API documentation, request validation, and MCP/agent tool schemas from a single typed schema (OpenAPI 3.1, JSON Schema, Zod, or Pydantic) so human and agent interfaces never drift.

---

## 4. Reference Implementation

### 4.1 Recoverable API Error Envelope (RFC 9457 Extended)

```json
{
  "type": "https://api.example.com/problems/validation-error",
  "title": "Invalid deployment target",
  "status": 422,
  "code": "INVALID_PARAMETER",
  "detail": "Field 'environment' must be one of the allowed deployment targets.",
  "instance": "/v1/deployments/req_01J9X7K2",
  "retryable": false,
  "errors": [
    {
      "field": "environment",
      "received": "production",
      "expected": ["dev", "staging", "prod"],
      "message": "Use 'prod' instead of 'production'."
    }
  ],
  "recovery_hint": "Change 'environment' to 'prod' and resubmit. Pass 'dry_run: true' to preview changes before deploying."
}
```

### 4.2 Single-Source API / MCP Tool Contract (JSON Schema Snippet)

```json
{
  "name": "create_deployment",
  "description": "Triggers a release deployment. Always run with dry_run=true first to inspect the change plan before applying to prod.",
  "annotations": {
    "readOnlyHint": false,
    "destructiveHint": true,
    "idempotentHint": true
  },
  "inputSchema": {
    "type": "object",
    "required": ["service", "environment", "version", "idempotency_key"],
    "additionalProperties": false,
    "properties": {
      "service": { "type": "string", "minLength": 2, "description": "Service slug, e.g. 'billing-api'." },
      "environment": { "type": "string", "enum": ["dev", "staging", "prod"] },
      "version": { "type": "string", "pattern": "^v\\d+\\.\\d+\\.\\d+$", "description": "Semver tag, e.g. 'v2.4.1'." },
      "dry_run": { "type": "boolean", "default": true, "description": "When true, validates and returns the plan without deploying." },
      "idempotency_key": { "type": "string", "minLength": 8, "description": "Unique caller key preventing duplicate deploys on retry." }
    }
  }
}
```

### 4.3 Dual-Mode CLI Starter (Python — Zero Third-Party Dependencies)

```python
#!/usr/bin/env python3
"""Dual-accessible CLI example: screen-reader clean, NO_COLOR aware, --json & --dry-run ready."""

import argparse
import json
import os
import sys
from typing import Mapping, TextIO

ALLOWED_ENVS = ("dev", "staging", "prod")


def should_use_color(stream: TextIO, env: Mapping[str, str] = os.environ) -> bool:
    """Honor no-color.org: disable ANSI color whenever NO_COLOR is non-empty or stream is not a TTY."""
    if env.get("NO_COLOR", "") != "":
        return False
    return bool(getattr(stream, "isatty", lambda: False)())


def emit(data: dict, as_json: bool, is_error: bool = False) -> None:
    stream = sys.stderr if is_error else sys.stdout
    if as_json:
        print(json.dumps(data, indent=None), file=stream)
        return

    # Plain, screen-reader-friendly output (checks the actual target stream for TTY + NO_COLOR)
    prefix = "[ERROR]" if is_error else "[OK]"
    if should_use_color(stream):
        prefix = f"\033[31m{prefix}\033[0m" if is_error else f"\033[32m{prefix}\033[0m"
    print(f"{prefix} {data['summary']}", file=stream)
    if "recovery_hint" in data:
        print(f"Next step: {data['recovery_hint']}", file=stream)


class DualArgumentParser(argparse.ArgumentParser):
    """Ensures CLI usage/missing-flag errors still emit clean JSON when --json is requested."""

    def error(self, message: str) -> None:
        as_json = "--json" in sys.argv
        emit(
            {
                "status": "error",
                "code": "INVALID_ARGUMENTS",
                "retryable": False,
                "summary": message,
                "recovery_hint": "Run with --help to see required flags and examples.",
            },
            as_json=as_json,
            is_error=True,
        )
        sys.exit(2)


def main() -> int:
    parser = DualArgumentParser(
        prog="deploy-ctl",
        description="Deploy a service safely (human + agent friendly).",
        epilog=(
            "Examples:\n"
            "  deploy-ctl --env prod --version v2.4.1 --dry-run\n"
            "  deploy-ctl --env prod --version v2.4.1 --yes --json\n\n"
            "Exit codes: 0=ok, 1=runtime error, 2=validation/confirmation error, 3=auth error"
        ),
        formatter_class=argparse.RawDescriptionHelpFormatter,
    )
    parser.add_argument("--env", required=True, help=f"Target environment: {', '.join(ALLOWED_ENVS)}")
    parser.add_argument("--version", required=True, help="Release tag, e.g. v2.4.1")
    parser.add_argument("--dry-run", action="store_true", help="Preview plan without applying changes")
    parser.add_argument("--yes", action="store_true", help="Confirm non-interactive execution")
    parser.add_argument("--json", action="store_true", dest="as_json", help="Emit single JSON object")
    args = parser.parse_args()

    if args.env not in ALLOWED_ENVS:
        emit(
            {
                "status": "error",
                "code": "INVALID_ENV",
                "retryable": False,
                "summary": f"Invalid --env '{args.env}'. Allowed values: {', '.join(ALLOWED_ENVS)}.",
                "recovery_hint": f"Re-run with --env prod (or one of: {', '.join(ALLOWED_ENVS)}).",
            },
            as_json=args.as_json,
            is_error=True,
        )
        return 2

    if not args.dry_run and not args.yes:
        emit(
            {
                "status": "error",
                "code": "CONFIRMATION_REQUIRED",
                "retryable": False,
                "summary": f"Live deployment to '{args.env}' requires explicit confirmation.",
                "recovery_hint": "Inspect first with --dry-run, or re-run with --yes to apply.",
            },
            as_json=args.as_json,
            is_error=True,
        )
        return 2

    mode = "dry_run" if args.dry_run else "applied"
    emit(
        {
            "status": "ok",
            "mode": mode,
            "env": args.env,
            "version": args.version,
            "summary": f"Deployment ({mode}) for {args.version} -> {args.env} succeeded.",
        },
        as_json=args.as_json,
    )
    return 0


if __name__ == "__main__":
    sys.exit(main())
```

---

## 5. Automated Verification Gate

Verify both human usability and machine/agent parseability cross-platform (Windows, macOS, Linux) in CI — including a **real TTY test** for `NO_COLOR` (note that simply running a CLI inside a non-TTY subshell would falsely pass even if `NO_COLOR` support were broken):

```python
# tests/contracts/test_cli_contract.py (run with: pytest tests/contracts/test_cli_contract.py)
import io
import json
import subprocess
import sys
from scripts.deploy_ctl import should_use_color


class FakeTTY(io.StringIO):
    def isatty(self) -> bool:
        return True


def test_no_color_disables_ansi_even_on_tty():
    tty = FakeTTY()
    assert should_use_color(tty, env={}) is True
    assert should_use_color(tty, env={"NO_COLOR": "1"}) is False
    assert should_use_color(io.StringIO(), env={}) is False  # non-TTY pipe


def test_missing_required_flag_still_emits_json_on_stderr():
    proc = subprocess.run(
        [sys.executable, "scripts/deploy_ctl.py", "--env", "prod", "--json"],
        capture_output=True,
        text=True,
    )
    assert proc.returncode == 2
    assert proc.stdout == ""
    err = json.loads(proc.stderr)
    assert err["code"] == "INVALID_ARGUMENTS"
    assert err["retryable"] is False and "recovery_hint" in err


def test_invalid_env_and_dry_run_contracts():
    bad = subprocess.run(
        [sys.executable, "scripts/deploy_ctl.py", "--env", "production", "--version", "v2.4.1", "--json"],
        capture_output=True,
        text=True,
    )
    assert bad.returncode == 2 and bad.stdout == ""
    assert json.loads(bad.stderr)["code"] == "INVALID_ENV"

    ok = subprocess.run(
        [sys.executable, "scripts/deploy_ctl.py", "--env", "prod", "--version", "v2.4.1", "--dry-run", "--json"],
        capture_output=True,
        text=True,
    )
    assert ok.returncode == 0 and ok.stderr == ""
    assert json.loads(ok.stdout)["mode"] == "dry_run"
```

**Minimum Pass Criteria:**
- [ ] All `4xx`/`5xx` API responses conform to the RFC 9457 schema and include `retryable` + `recovery_hint`.
- [ ] Every collection endpoint enforces a maximum page size and returns cursor metadata.
- [ ] CLI `--json` writes strictly valid JSON to `stdout` (zero stray logs/spinners) and errors to `stderr`.
- [ ] `NO_COLOR=1` strips all ANSI escape sequences, and no command hangs waiting on stdin.
- [ ] Exit codes distinguish success (`0`), runtime failure (`1`), validation error (`2`), and auth failure (`3`).

---

## 6. Agent Drop-In (Paste Into Your `AGENTS.md` or Skill Pack)

```markdown
## Dual-Accessible API & CLI Rules
- Return RFC 9457 Problem Details (`application/problem+json`) for all API errors, including `code`, field-level `errors[]`, `retryable`, and a concrete `recovery_hint`.
- Bound all list endpoints with explicit pagination (`limit`, `next_cursor`, `has_more`); never return unbounded collections.
- Require idempotency keys for mutating actions and support `dry_run` previews for destructive operations.
- Every CLI must support `--help` with examples, `--json` on stdout (errors on stderr), `NO_COLOR`, non-interactive confirmation flags (`--yes`), and semantic exit codes (`0`/`1`/`2`/`3`).
- Keep OpenAPI/JSON Schema/MCP tool schemas generated from a single source of truth with explicit side-effect annotations.
```
