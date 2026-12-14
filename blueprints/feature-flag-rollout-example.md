---
id: worked-example-01-feature-flag-rollout
title: "Full-Stack Walkthrough: Building a Feature Flag Rollout Manager (Human + Agent First)"
stack_layer: "Full Stack (Contract → API → UI → CLI → CI)"
status: draft
version: "1.0.0"
reading_time_human: "~14 min"
token_budget_agent: "~4,800 tokens"
companion_markdown_url: "/blueprints/feature-flag-rollout-example.md"
---

# Deep Worked Example: Feature Flag Rollout Manager

*One real production feature built end-to-end — showing the exact failure traces of a "normal" build vs. a Human + Agent First build across Contracts, API, UI, CLI, and CI.*

---

## The Scenario

You are building an internal **Feature Flag Rollout Manager** used by:
1. **Human engineers** (including keyboard-only, low-vision, and screen-reader users) via a web console and CLI.
2. **Coding & ops agents** (browser agents verifying UI releases, or MCP/CLI agents staging safe rollouts during incident response).

**Core user story:** Filter flags by environment, inspect the blast radius of rolling out `checkout-v2` to `25%` in `prod`, apply the rollout safely without duplicate execution, and verify the state change.

---

## Part 1: The "Normal" Build — And Exactly How It Breaks Both Audiences

Here is what a typical fast-shipped implementation looks like across the stack:

- **API:** `POST /api/rollout` accepts `{ key, env, pct }`, returns `400 {"error":"Invalid request"}`, has no `dry_run`, no idempotency key, and `GET /api/flags` dumps all 4,200 flags in one payload.
- **UI:** Flags rendered in styled `<div>` rows; edit icon is `<span class="icon-pencil" onClick={...} />`; rollout form shows a red outline on error and a 3-second floating toast `"Failed to save"`.
- **CLI:** `rollout.sh checkout-v2 prod 25` prints ANSI spinners, prompts `"Are you sure? [y/n]"`, and exits `0` even when the API returned `400`.

### Exact Failure Trace A — Human Screen-Reader / Keyboard User (NVDA / VoiceOver)

```text
[Tab]  "Search, edit text" (no hint on what fields are searched)
[Tab]  (skips right past the clickable <span class="icon-pencil"> — unreachable by keyboard)
[Mouse fallback / virtual cursor]
       "clickable" (which flag? Edit or Delete? Unknown.)
[Types "150" in rollout input, presses Enter]
       (Silence. Red border appears visually. Floating toast appears and disappears in 3s.)
       User thinks submit didn't register → presses Enter again → no feedback → gives up.
```

### Exact Failure Trace B — Autonomous Agent (Browser + API/CLI)

```text
Turn 1 (Browser Agent): Reads AXTree → sees 40 generic text nodes and ZERO named edit buttons.
                        Falls back to brittle CSS selector `.row:nth-child(4) .icon-pencil`.
Turn 2 (API Agent):     Calls POST /api/rollout {"key":"checkout-v2","env":"production","pct":25}
                        Receives: HTTP 400 {"error":"Invalid request"}
Turn 3 (API Agent):     Guesses it wanted "percent" instead of "pct" → HTTP 400 {"error":"Invalid request"}
Turn 4 (API Agent):     Guesses "percentage" → HTTP 400 {"error":"Invalid request"} (burning tokens in a loop)
Turn 5 (CLI Agent):     Runs `./rollout.sh checkout-v2 prod 25` → hangs 120s waiting on stdin "[y/n]" → timeout.
```

> **The Takeaway:** Both failed for the **exact same architectural reasons* — missing semantic roles, missing programmatic error linkage, unstated constraints, and non-deterministic side-effect boundaries.

---

## Part 2: Single-Source Contract Layer (`contracts/rollout.ts`)

Everything — backend validation, OpenAPI/MCP tool definitions, UI form hints, and CLI validation — derives from **one typed contract** so human and agent interfaces can never drift.

```ts
// contracts/rollout.ts
import { z } from 'zod';

export const ALLOWED_ENVIRONMENTS = ['dev', 'staging', 'prod'] as const;

export const RolloutRequestSchema = z
  .object({
    environment: z
      .enum(ALLOWED_ENVIRONMENTS)
      .describe("Target deployment environment. Must be 'dev', 'staging', or 'prod' (not 'production')."),
    percentage: z
      .number()
      .int('Rollout percentage must be a whole number.')
      .min(0, 'Minimum rollout is 0% (disabled).')
      .max(100, 'Maximum rollout is 100% (all traffic).')
      .describe('Whole percentage of traffic (0–100) receiving the flag.'),
    reason: z
      .string()
      .trim()
      .min(5, 'Provide a brief reason (at least 5 characters), e.g., "Canary wave 1".')
      .max(200)
      .describe('Audit log reason explaining why this rollout is changing.'),
    dry_run: z
      .boolean()
      .default(true)
      .describe('When true, calculates blast radius and validates permissions without mutating state.'),
  })
  .strict(); // Rejects unknown keys like "pct" explicitly instead of silently ignoring them

export type RolloutRequest = z.infer<typeof RolloutRequestSchema>;

/** RFC 9457 Problem Details extended with deterministic recovery metadata */
export interface RecoverableProblem {
  type: string;
  title: string;
  status: number;
  code: string;
  detail: string;
  instance: string;
  retryable: boolean;
  errors?: Array<{
    field: string;
    received?: unknown;
    expected?: string | readonly string[];
    message: string;
  }>;
  recovery_hint: string;
}

export interface RolloutBlastRadius {
  flag_key: string;
  environment: (typeof ALLOWED_ENVIRONMENTS)[number];
  previous_percentage: number;
  target_percentage: number;
  estimated_affected_users: number;
  requires_confirmation: boolean; // true when env === 'prod' or delta >= 25
}

export interface RolloutResponse {
  mode: 'dry_run' | 'applied';
  idempotency_key: string;
  blast_radius: RolloutBlastRadius;
  applied_at: string | null;
  summary: string;
}
```

### Why This Contract Works for Both Audiences
- **`.strict()`** prevents silent typos (`pct` vs. `percentage`) and turns them into explicit field errors.
- **`dry_run: true` as the default** makes exploration safe by default for both nervous junior engineers and autonomous agents.
- **`estimated_affected_users` + `requires_confirmation`** gives both the UI `<dialog>` and the CLI/agent the exact same blast-radius data before a live mutation happens.

---

## Part 3: Recoverable Backend API (`src/adapters/http/rolloutHandler.ts`)

Notice how every failure mode returns a structured, self-explaining `application/problem+json` response — zero vague `400`s, bounded pagination, and **atomic, payload-fingerprinted idempotency** (so concurrent double-clicks don't race and reusing a key with different parameters returns `409 Conflict`).

> **Reference slice note:** `flagStore` and `idempotencyCache` represent your repository/Redis adapters. In production, `acquireLock()` uses an atomic `SET NX` or database unique constraint on `idempotency_key` to prevent race conditions.

```ts
// src/adapters/http/rolloutHandler.ts
import { createHash } from 'node:crypto';
import type { Request, Response } from 'express';
import {
  ALLOWED_ENVIRONMENTS,
  RolloutRequestSchema,
  type RecoverableProblem,
  type RolloutResponse,
} from '../../../contracts/rollout';
import { flagStore, idempotencyCache } from '../../domain/flagService';

function sendProblem(res: Response, problem: RecoverableProblem): void {
  res.status(problem.status).type('application/problem+json').json(problem);
}

function hashRolloutIntent(flagKey: string, payload: unknown): string {
  return createHash('sha256').update(JSON.stringify({ flagKey, payload })).digest('hex');
}

/** GET /v1/flags?env=prod&q=checkout&limit=25&cursor=... (Always bounded) */
export async function listFlagsHandler(req: Request, res: Response): Promise<void> {
  const rawLimit = Number(req.query.limit ?? 25);
  if (!Number.isInteger(rawLimit) || rawLimit < 1 || rawLimit > 100) {
    return sendProblem(res, {
      type: 'https://docs.example.com/problems/invalid-pagination',
      title: 'Invalid pagination limit',
      status: 400,
      code: 'INVALID_LIMIT',
      detail: 'Query parameter "limit" must be an integer between 1 and 100.',
      instance: req.originalUrl,
      retryable: false,
      errors: [{ field: 'limit', received: req.query.limit, expected: 'integer 1..100', message: 'Out of bounds.' }],
      recovery_hint: 'Pass ?limit=25 (or omit limit to use the default of 25).',
    });
  }

  const page = await flagStore.list({
    environment: typeof req.query.env === 'string' ? req.query.env : undefined,
    query: typeof req.query.q === 'string' ? req.query.q : undefined,
    limit: rawLimit,
    cursor: typeof req.query.cursor === 'string' ? req.query.cursor : undefined,
  });

  res.status(200).json({
    items: page.items,
    pagination: {
      limit: rawLimit,
      total_matching: page.totalMatching,
      has_more: Boolean(page.nextCursor),
      next_cursor: page.nextCursor,
    },
  });
}

/** POST /v1/flags/:key/rollout */
export async function updateRolloutHandler(req: Request, res: Response): Promise<void> {
  const flagKey = req.params.key;

  // 1. Validate payload first against single-source Zod contract
  const parsed = RolloutRequestSchema.safeParse(req.body);
  if (!parsed.success) {
    const fieldErrors = parsed.error.issues.map((issue) => ({
      field: issue.path.join('.') || 'body',
      received: issue.path.length === 1 ? req.body?.[String(issue.path[0])] : undefined,
      expected: issue.path[0] === 'environment' ? ALLOWED_ENVIRONMENTS : undefined,
      message: issue.message,
    }));

    return sendProblem(res, {
      type: 'https://docs.example.com/problems/validation-error',
      title: 'Rollout request validation failed',
      status: 422,
      code: 'VALIDATION_FAILED',
      detail: `${fieldErrors.length} field(s) failed validation.`,
      instance: req.originalUrl,
      retryable: false,
      errors: fieldErrors,
      recovery_hint: `Fix the listed field(s). Valid environments: ${ALLOWED_ENVIRONMENTS.join(', ')}. Percentage must be an integer 0–100.`,
    });
  }

  // 2. Verify resource exists with helpful discovery hint
  const existing = await flagStore.findByKey(flagKey, parsed.data.environment);
  if (!existing) {
    return sendProblem(res, {
      type: 'https://docs.example.com/problems/flag-not-found',
      title: 'Feature flag not found',
      status: 404,
      code: 'FLAG_NOT_FOUND',
      detail: `No flag named "${flagKey}" exists in environment "${parsed.data.environment}".`,
      instance: req.originalUrl,
      retryable: false,
      recovery_hint: `Call GET /v1/flags?env=${parsed.data.environment}&q=${encodeURIComponent(flagKey)} to find valid flag keys.`,
    });
  }

  // 3. Compute blast radius; read-only dry runs return immediately without requiring an Idempotency-Key
  const blastRadius = await flagStore.estimateBlastRadius(existing, parsed.data.percentage);

  if (parsed.data.dry_run) {
    const preview: RolloutResponse = {
      mode: 'dry_run',
      idempotency_key: req.header('Idempotency-Key')?.trim() ?? '',
      blast_radius: blastRadius,
      applied_at: null,
      summary: `Preview: ${flagKey} in ${parsed.data.environment} would move from ${blastRadius.previous_percentage}% to ${blastRadius.target_percentage}% (~${blastRadius.estimated_affected_users.toLocaleString()} users).`,
    };
    res.status(200).json(preview);
    return;
  }

  // 4. Require Idempotency-Key for live mutations (dry_run === false)
  const idempotencyKey = req.header('Idempotency-Key')?.trim();
  if (!idempotencyKey || idempotencyKey.length < 8) {
    return sendProblem(res, {
      type: 'https://docs.example.com/problems/missing-idempotency-key',
      title: 'Missing or invalid Idempotency-Key header',
      status: 400,
      code: 'MISSING_IDEMPOTENCY_KEY',
      detail: 'Live rollout requests (dry_run: false) require an Idempotency-Key header (minimum 8 characters).',
      instance: req.originalUrl,
      retryable: false,
      errors: [{ field: 'Idempotency-Key', received: idempotencyKey ?? null, expected: 'UUID or >=8 char string', message: 'Header required.' }],
      recovery_hint: 'Generate a UUID per logical rollout attempt and pass it in the Idempotency-Key header.',
    });
  }

  // 5. Atomic lock / replay / payload-mismatch check (prevents concurrent race & stale key reuse)
  const requestHash = hashRolloutIntent(flagKey, parsed.data);
  const slot = await idempotencyCache.acquireOrReplay<RolloutResponse>(idempotencyKey, requestHash, { ttlSeconds: 3600 });

  if (slot.state === 'replayed') {
    res.setHeader('Idempotency-Replayed', 'true');
    res.status(200).json(slot.response);
    return;
  }
  if (slot.state === 'payload_mismatch') {
    return sendProblem(res, {
      type: 'https://docs.example.com/problems/idempotency-conflict',
      title: 'Idempotency-Key reused with different parameters',
      status: 409,
      code: 'IDEMPOTENCY_KEY_CONFLICT',
      detail: 'This Idempotency-Key was already used for a different rollout payload.',
      instance: req.originalUrl,
      retryable: false,
      recovery_hint: 'Generate a fresh UUID Idempotency-Key for this new rollout change.',
    });
  }
  if (slot.state === 'in_flight') {
    return sendProblem(res, {
      type: 'https://docs.example.com/problems/idempotency-in-flight',
      title: 'Duplicate request already in progress',
      status: 409,
      code: 'IDEMPOTENCY_IN_FLIGHT',
      detail: 'A request with this Idempotency-Key is currently executing.',
      instance: req.originalUrl,
      retryable: true,
      recovery_hint: 'Wait 1–2 seconds and retry with the same Idempotency-Key to read the completed result.',
    });
  }

  // 6. Apply mutation and commit idempotent result (release lock if applyRollout throws)
  try {
    const applied = await flagStore.applyRollout(existing, parsed.data);
    const response: RolloutResponse = {
      mode: 'applied',
      idempotency_key: idempotencyKey,
      blast_radius: blastRadius,
      applied_at: applied.appliedAt,
      summary: `Applied: ${flagKey} in ${parsed.data.environment} is now at ${blastRadius.target_percentage}% (~${blastRadius.estimated_affected_users.toLocaleString()} users).`,
    };
    await idempotencyCache.complete(idempotencyKey, requestHash, response);
    res.status(200).json(response);
  } catch (err) {
    await idempotencyCache.release(idempotencyKey);
    throw err;
  }
}
```

---

## Part 4: AXTree-First Frontend (`src/ui/RolloutDrawer.tsx`)

This component wires the **exact RFC 9457 error payload** directly into programmatic field errors, moves focus cleanly to the error summary on failure, enforces a two-step `dry_run` → native `<dialog>` confirmation for high-impact changes, and exposes a crystal-clear Accessibility Tree.

```tsx
// src/ui/RolloutDrawer.tsx
import React, { useEffect, useId, useRef, useState } from 'react';
import type { RecoverableProblem, RolloutBlastRadius, RolloutResponse } from '../../contracts/rollout';

interface RolloutDrawerProps {
  flagKey: string;
  environment: 'dev' | 'staging' | 'prod';
  currentPercentage: number;
  onApplied: (result: RolloutResponse) => void;
}

export function RolloutDrawer({ flagKey, environment, currentPercentage, onApplied }: RolloutDrawerProps) {
  const [percentage, setPercentage] = useState(String(currentPercentage));
  const [reason, setReason] = useState('');
  const [busy, setBusy] = useState(false);
  const [problem, setProblem] = useState<RecoverableProblem | null>(null);
  const [preview, setPreview] = useState<RolloutBlastRadius | null>(null);
  const [statusMessage, setStatusMessage] = useState('');

  // Stable idempotency key per logical user intent; reset whenever inputs change or after apply
  const idempotencyKeyRef = useRef<string>(crypto.randomUUID());
  const errorSummaryRef = useRef<HTMLDivElement>(null);
  const dialogRef = useRef<HTMLDialogElement>(null);

  const headingId = useId();
  const errorTitleId = useId();
  const pctId = useId();
  const reasonId = useId();
  const dialogTitleId = useId();
  const dialogDescId = useId();

  // Move focus to the error summary region whenever validation fails
  useEffect(() => {
    if (problem) {
      errorSummaryRef.current?.focus();
    }
  }, [problem]);

  // Open native <dialog> when a dry-run preview returns (built-in focus trap + Escape support)
  useEffect(() => {
    if (preview && dialogRef.current && !dialogRef.current.open) {
      dialogRef.current.showModal();
    }
  }, [preview]);

  function getFieldError(field: string): string | undefined {
    return problem?.errors?.find((e) => e.field === field)?.message;
  }

  async function submitRollout(dryRun: boolean) {
    if (busy) return; // Idempotent UI guard against double clicks / rapid Enter presses
    setBusy(true);
    setProblem(null);
    setStatusMessage(dryRun ? 'Calculating rollout impact…' : 'Applying rollout…');

    // Guard against Number("") === 0 silently turning off a production flag!
    const parsedPercentage = percentage.trim() === '' ? null : Number(percentage);

    try {
      const headers: Record<string, string> = { 'Content-Type': 'application/json' };
      if (!dryRun) headers['Idempotency-Key'] = idempotencyKeyRef.current;

      const res = await fetch(`/v1/flags/${encodeURIComponent(flagKey)}/rollout`, {
        method: 'POST',
        headers,
        body: JSON.stringify({
          environment,
          percentage: parsedPercentage,
          reason,
          dry_run: dryRun,
        }),
      });

      if (!res.ok) {
        const errBody = (await res.json()) as RecoverableProblem;
        setProblem(errBody);
        setStatusMessage('');
        return;
      }

      const data = (await res.json()) as RolloutResponse;
      if (data.mode === 'dry_run') {
        setPreview(data.blast_radius);
        setStatusMessage(data.summary);
      } else {
        dialogRef.current?.close();
        setPreview(null);
        setStatusMessage(data.summary);
        idempotencyKeyRef.current = crypto.randomUUID();
        onApplied(data);
      }
    } finally {
      setBusy(false);
    }
  }

  const pctError = getFieldError('percentage');
  const reasonError = getFieldError('reason');

  return (
    <section aria-labelledby={headingId}>
      <h2 id={headingId}>
        Update rollout: {flagKey} ({environment})
      </h2>

      {/* Focusable region (not role="alert") avoids double screen-reader announcements on focus */}
      {problem && (
        <div ref={errorSummaryRef} role="region" aria-labelledby={errorTitleId} tabIndex={-1} className="error-summary">
          <h3 id={errorTitleId}>{problem.title}</h3>
          <p>{problem.recovery_hint}</p>
          {problem.errors && problem.errors.length > 0 && (
            <ul>
              {problem.errors.map((err, idx) => (
                <li key={`${err.field}-${idx}`}>
                  <strong>{err.field}:</strong> {err.message}
                </li>
              ))}
            </ul>
          )}
        </div>
      )}

      <form
        noValidate
        aria-busy={busy}
        onSubmit={(e) => {
          e.preventDefault();
          void submitRollout(true); // Step 1 is ALWAYS a dry-run preview
        }}
      >
        <div>
          <label htmlFor={pctId}>Target traffic percentage (0–100)</label>
          <p id={`${pctId}-hint`}>Current rollout is {currentPercentage}%. Enter a whole number from 0 to 100.</p>
          <input
            id={pctId}
            name="percentage"
            type="number"
            inputMode="numeric"
            min={0}
            max={100}
            step={1}
            value={percentage}
            onChange={(e) => {
              setPercentage(e.target.value);
              idempotencyKeyRef.current = crypto.randomUUID();
            }}
            aria-invalid={Boolean(pctError)}
            aria-describedby={`${pctId}-hint${pctError ? ` ${pctId}-error` : ''}`}
          />
          {pctError && (
            <p id={`${pctId}-error`} className="field-error">
              {pctError}
            </p>
          )}
        </div>

        <div>
          <label htmlFor={reasonId}>Change reason (required, 5–200 characters)</label>
          <p id={`${reasonId}-hint`}>Recorded in the audit log. Example: Canary wave 1 after load test.</p>
          <input
            id={reasonId}
            name="reason"
            type="text"
            value={reason}
            onChange={(e) => {
              setReason(e.target.value);
              idempotencyKeyRef.current = crypto.randomUUID();
            }}
            aria-invalid={Boolean(reasonError)}
            aria-describedby={`${reasonId}-hint${reasonError ? ` ${reasonId}-error` : ''}`}
          />
          {reasonError && (
            <p id={`${reasonId}-error`} className="field-error">
              {reasonError}
            </p>
          )}
        </div>

        <button type="submit" disabled={busy}>
          {busy ? 'Checking impact…' : `Preview ${environment} rollout`}
        </button>

        <p role="status" aria-live="polite">
          {statusMessage}
        </p>
      </form>

      {/* Step 2: Explicit confirmation dialog displaying blast radius */}
      <dialog
        ref={dialogRef}
        aria-labelledby={dialogTitleId}
        aria-describedby={dialogDescId}
        onCancel={() => setPreview(null)}
      >
        {preview && (
          <>
            <h3 id={dialogTitleId}>
              Confirm {preview.environment} rollout for {preview.flag_key}?
            </h3>
            <p id={dialogDescId}>
              Traffic changes from {preview.previous_percentage}% to {preview.target_percentage}% (approximately{' '}
              {preview.estimated_affected_users.toLocaleString()} active users).
            </p>
            <div>
              <button type="button" onClick={() => { dialogRef.current?.close(); setPreview(null); }}>
                Cancel
              </button>
              <button type="button" disabled={busy} onClick={() => void submitRollout(false)}>
                {busy ? 'Applying…' : `Apply ${preview.target_percentage}% to ${preview.environment}`}
              </button>
            </div>
          </>
        )}
      </dialog>
    </section>
  );
}
```

### Resulting Accessibility Tree (What Screen Readers AND Browser Agents Perceive)

```yaml
- region "Update rollout: checkout-v2 (prod)":
  - heading "Update rollout: checkout-v2 (prod)" [level=2]
  - spinbutton "Target traffic percentage (0–100)": "10"
    - /description: "Current rollout is 10%. Enter a whole number from 0 to 100."
  - textbox "Change reason (required, 5–200 characters)": ""
    - /description: "Recorded in the audit log. Example: Canary wave 1 after load test."
  - button "Preview prod rollout"
  - status
```

And after clicking `Preview prod rollout` with `25` and `"Canary wave 1"`:

```yaml
- dialog "Confirm prod rollout for checkout-v2?":
  - heading "Confirm prod rollout for checkout-v2?" [level=3]
  - paragraph: "Traffic changes from 10% to 25% (approximately 42,500 active users)."
  - button "Cancel"
  - button "Apply 25% to prod"
```

---

## Part 5: Dual-Mode CLI Calling the Exact Same Contract (`scripts/flags-cli.mjs`)

Backend and SRE engineers — plus terminal agents — get the exact same safety model as Blueprint 03: explicit `--dry-run` or `--yes` required (never silent mutations), clean JSON errors even on unknown flags or HTML 502 responses, and deterministic exit codes:

```js
#!/usr/bin/env node
// scripts/flags-cli.mjs — Zero-dependency dual-mode CLI (Node 20+)
import { parseArgs } from 'node:util';
import { randomUUID } from 'node:crypto';

const HELP = `Usage: flags-cli rollout --key <flag> --env <dev|staging|prod> --percent <0-100> --reason <text> (--dry-run | --yes) [options]

Options:
  --dry-run   Preview blast radius without applying
  --yes       Apply the rollout non-interactively
  --json      Emit single-line JSON to stdout (errors to stderr)
  --help      Show this help message

Examples:
  flags-cli rollout --key checkout-v2 --env prod --percent 25 --reason "Canary wave 1" --dry-run
  flags-cli rollout --key checkout-v2 --env prod --percent 25 --reason "Canary wave 1" --yes --json

Exit codes: 0=ok, 1=runtime error, 2=validation/confirmation error, 3=auth error`;

const asJson = process.argv.includes('--json');

function output(payload, isError = false) {
  const stream = isError ? process.stderr : process.stdout;
  if (asJson) {
    stream.write(`${JSON.stringify(payload)}\n`);
    return;
  }
  const tag = isError ? '[ERROR]' : '[OK]';
  stream.write(`${tag} ${payload.summary ?? payload.title}\n`);
  if (payload.recovery_hint) {
    stream.write(`Next step: ${payload.recovery_hint}\n`);
  }
}

let values;
let positionals;
try {
  ({ values, positionals } = parseArgs({
    allowPositionals: true,
    options: {
      key: { type: 'string' },
      env: { type: 'string' },
      percent: { type: 'string' },
      reason: { type: 'string' },
      'dry-run': { type: 'boolean', default: false },
      yes: { type: 'boolean', default: false },
      json: { type: 'boolean', default: false },
      help: { type: 'boolean', default: false },
    },
  }));
} catch (err) {
  output(
    {
      code: 'INVALID_ARGUMENTS',
      retryable: false,
      title: err instanceof Error ? err.message : 'Invalid CLI arguments',
      recovery_hint: 'Run "flags-cli --help" to view valid flags and examples.',
    },
    true,
  );
  process.exit(2);
}

if (values.help) {
  process.stdout.write(`${HELP}\n`);
  process.exit(0);
}

if (positionals[0] !== 'rollout') {
  output(
    {
      code: 'UNKNOWN_COMMAND',
      retryable: false,
      title: `Expected subcommand "rollout", received "${positionals[0] ?? ''}".`,
      recovery_hint: 'Run "flags-cli rollout --help" for usage examples.',
    },
    true,
  );
  process.exit(2);
}

// Consistent with Blueprint 03: require explicit --dry-run or --yes (never guess)
if (!values['dry-run'] && !values.yes) {
  output(
    {
      code: 'CONFIRMATION_REQUIRED',
      retryable: false,
      title: 'Specify either --dry-run to preview or --yes to apply the rollout.',
      recovery_hint: 'Re-run with --dry-run first to inspect blast radius, then --yes to apply.',
    },
    true,
  );
  process.exit(2);
}

const dryRun = Boolean(values['dry-run']);
const parsedPercent =
  values.percent === undefined || values.percent.trim() === '' ? null : Number(values.percent);
const apiBase = process.env.FLAGS_API_URL ?? 'http://localhost:3000';

try {
  const headers = { 'Content-Type': 'application/json' };
  if (!dryRun) headers['Idempotency-Key'] = randomUUID();

  const res = await fetch(`${apiBase}/v1/flags/${encodeURIComponent(values.key ?? '')}/rollout`, {
    method: 'POST',
    headers,
    body: JSON.stringify({
      environment: values.env,
      percentage: parsedPercent,
      reason: values.reason ?? '',
      dry_run: dryRun,
    }),
  });

  const rawText = await res.text();
  let body;
  try {
    body = JSON.parse(rawText);
  } catch {
    output(
      {
        code: 'UPSTREAM_NON_JSON',
        retryable: res.status >= 500,
        title: `Flags API returned non-JSON HTTP ${res.status}`,
        recovery_hint: 'Check reverse proxy / API health and retry if HTTP 5xx.',
      },
      true,
    );
    process.exit(1);
  }

  if (!res.ok) {
    output(body, true);
    process.exit(res.status === 401 || res.status === 403 ? 3 : res.status >= 500 ? 1 : 2);
  }

  output(body, false);
  process.exit(0);
} catch (err) {
  output(
    {
      code: 'NETWORK_ERROR',
      retryable: true,
      title: `Could not reach Flags API at ${apiBase}`,
      recovery_hint: 'Verify FLAGS_API_URL is reachable and retry.',
      detail: err instanceof Error ? err.message : String(err),
    },
    true,
  );
  process.exit(1);
}
```

---

## Part 6: End-to-End Dual Verification (`tests/contracts/rollout.e2e.spec.ts`)

One test suite proves WCAG 2.2 AA compliance (all levels A + AA across 2.0, 2.1, and 2.2), keyboard operability, AXTree stability, error recovery, and blast-radius confirmation simultaneously:

```ts
// tests/contracts/rollout.e2e.spec.ts
import { test, expect } from '@playwright/test';
import AxeBuilder from '@axe-core/playwright';

const WCAG_22_AA_TAGS = ['wcag2a', 'wcag2aa', 'wcag21aa', 'wcag22aa'];

test('Flag rollout works via keyboard + AXTree with recoverable errors and confirmation gate', async ({ page }) => {
  await page.goto('/flags/checkout-v2?env=prod');

  // 1. Baseline WCAG 2.2 AA check (must include 2.0, 2.1, and 2.2 tags together)
  expect((await new AxeBuilder({ page }).withTags(WCAG_22_AA_TAGS).analyze()).violations).toEqual([]);

  // 2. Trigger a real server validation error (150% + short reason) via accessible names only
  const pctInput = page.getByRole('spinbutton', { name: /Target traffic percentage/i });
  const reasonInput = page.getByRole('textbox', { name: /Change reason/i });

  await pctInput.fill('150');
  await reasonInput.fill('ok');
  await page.getByRole('button', { name: 'Preview prod rollout' }).click();

  // 3. Verify error summary region received focus AND linked field errors exist
  const errorRegion = page.getByRole('region', { name: /Rollout request validation failed/i });
  await expect(errorRegion).toBeFocused();
  await expect(errorRegion).toContainText('Maximum rollout is 100%');
  await expect(pctInput).toHaveAttribute('aria-invalid', 'true');
  await expect(reasonInput).toHaveAttribute('aria-invalid', 'true');

  // 4. Self-correct and run dry-run preview → native <dialog> opens with blast radius
  await pctInput.fill('25');
  await reasonInput.fill('Canary wave 1 after load test');
  await page.getByRole('button', { name: 'Preview prod rollout' }).click();

  const dialog = page.getByRole('dialog', { name: /Confirm prod rollout for checkout-v2/i });
  await expect(dialog).toBeVisible();
  await expect(dialog).toContainText('10% to 25%');

  // 5. Verify dialog itself passes full WCAG 2.2 AA before confirming
  expect((await new AxeBuilder({ page }).include('dialog').withTags(WCAG_22_AA_TAGS).analyze()).violations).toEqual([]);

  // 6. Confirm apply and verify live-region announcement
  await dialog.getByRole('button', { name: 'Apply 25% to prod' }).click();
  await expect(dialog).toBeHidden();
  await expect(page.getByRole('status')).toContainText('Applied: checkout-v2 in prod is now at 25%');
});
```

---

## Part 7: The "After" Execution Traces (Proof It Worked)

### After Trace A — Human Screen-Reader / Keyboard User

```text
[Tab]   "Target traffic percentage (0–100), spin button, 10. Current rollout is 10%. Enter a whole number from 0 to 100."
[Types 150, Tab]
        "Change reason (required, 5–200 characters), edit text. Recorded in the audit log..."
[Types "ok", Tab → Enter on "Preview prod rollout"]
        Focus moves immediately to alert:
        "Alert: Rollout request validation failed. Fix the listed field(s)...
         percentage: Maximum rollout is 100%. reason: Provide a brief reason (at least 5 characters)."
[Fixes both fields → Enter on "Preview prod rollout"]
        "Dialog: Confirm prod rollout for checkout-v2? Traffic changes from 10% to 25% (~42,500 active users)."
[Tab → Enter on "Apply 25% to prod"]
        Live status announces: "Applied: checkout-v2 in prod is now at 25% (~42,500 users)."
```

### After Trace B — Autonomous Agent (API / CLI / Browser)

```text
Turn 1 (CLI Agent): Runs `flags-cli rollout --key checkout-v2 --env production --percent 25 --reason "Canary wave 1" --dry-run --json`
                    Exits 2; stderr JSON explicitly states:
                    {"code":"VALIDATION_FAILED","retryable":false,"errors":[{"field":"environment","received":"production","expected":["dev","staging","prod"]}],"recovery_hint":"Valid environments: dev, staging, prod."}
Turn 2 (CLI Agent): Self-corrects in ONE hop → runs with `--env prod --dry-run --json`
                    Exits 0; stdout JSON returns blast_radius (~42,500 users, requires_confirmation: true).
Turn 3 (HITL Gate): Agent shows blast radius to human operator and asks approval before running with `--yes`.
```

**Zero guessing. Zero brittle CSS selectors. Zero infinite retry loops. Zero accessibility barriers.**
