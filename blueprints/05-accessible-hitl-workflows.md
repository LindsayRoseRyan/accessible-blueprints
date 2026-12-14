---
id: blueprint-05-accessible-hitl-workflows
title: "Blueprint 05: Accessible Human-in-the-Loop Agent Workflows"
stack_layer: "Agent Workflows & Safety"
status: draft
version: "1.0.0"
reading_time_human: "~7 min"
token_budget_agent: "~2,100 tokens"
companion_markdown_url: "/blueprints/05-accessible-hitl-workflows.md"
verification_tools:
  - "Decision Packet JSON Schema validation"
  - "Tool safety-tier policy assertions"
  - "Dry-run receipt enforcement"
---

# Blueprint 05: Accessible Human-in-the-Loop Agent Workflows

*Designing agent approvals, diffs, and escalations that respect human cognitive load, assistive tech, and real-world safety.*

> **Formats:** Human-readable web guide | Companion raw Markdown: `/blueprints/05-accessible-hitl-workflows.md` | Agent Drop-In included in Section 6.

---

## 1. Plain-Language Summary

- **What this solves:** When AI agents hand work back to humans — for code review, production deploys, database migrations, or incident triage — the **handoff itself is an accessibility surface**. Dumping 2,000 lines of raw logs, burying risky side effects inside chatty paragraphs, or asking vague open-ended questions causes cognitive fatigue, breaks screen-reader navigation, and leads to rubber-stamp approvals.
- **Who it serves:** Engineers building agentic products, internal platform/ops teams deploying coding or SRE agents, and every human reviewer (especially neurodivergent, keyboard-only, or screen-reader users).
- **Definition of done:** Every high-stakes agent action pauses at an explicit, scannable **Decision Packet** stating intent, blast radius, verification evidence, rollback path, and clear discrete choices — never a wall of unstructured text.

---

## 2. Where It Breaks: Human vs. Agent

| Workflow Anti-Pattern | How It Breaks for Humans | How It Breaks for Agents | Shared Root Cause |
| :--- | :--- | :--- | :--- |
| **2,000-line raw diff / log dumps** | Severe cognitive overload; screen-reader users must traverse hundreds of noisy lines to find what matters | Orchestrators hit token limits or lose track of which action was approved | Missing structured summary layer above raw artifacts |
| **Flat approval prompts** (read-only checks and prod deletes look identical) | Approval fatigue → engineers blindly click "Approve" on dangerous actions | Agent cannot distinguish autonomous work from human-gated actions | Missing explicit Safety Tier taxonomy |
| **Vague escalations** (`"Deployment failed, what should I do?"`) | Forces human to open 4 tabs and re-investigate from scratch | Agent stalls indefinitely without structured decision inputs | Escalation lacks diagnosis, options, and recommended default |
| **Silent long-running execution** | User doesn't know if agent hung, crashed, or is editing prod; triggers duplicate runs | Subagents race or duplicate mutations after timeout | Missing explicit phase/progress status contract |
| **No rollback or dry-run receipt** | High stress during approval; slow recovery if change fails | Agent cannot safely undo its own action when post-checks fail | Missing pre-flight preview + reversal contract |

---

## 3. The Dual-POUR Specification

### P — Perceivable (Scannable Hierarchy Over Walls of Text)
- **MUST** structure every approval request and handoff using a consistent **Decision Packet** (fixed heading order: *Action*, *Safety Tier*, *Blast Radius*, *Verification Evidence*, *Rollback Plan*, *Choices*).
- **MUST** keep the top-level human summary under ~150 words and link or collapse raw logs/diffs behind explicit expandable sections (`<details>` in HTML or file links in CLI/chat).
- **MUST** convey risk tier using explicit text labels (`TIER 3 — PRODUCTION / IRREVERSIBLE`), never color badges alone.

### O — Operable (Explicit Safety Tiers & Discrete Actions)
- **MUST** classify every agent tool and workflow step into four deterministic **Safety Tiers**:
  - **Tier 0 (Read-Only):** Inspect files, query read-only APIs, run `dry_run`. *Autonomous.*
  - **Tier 1 (Local / Reversible):** Edit local branch files, run unit/a11y tests. *Autonomous within scoped files.*
  - **Tier 2 (Shared / Staging):** Open PRs, deploy to staging, post team notifications. *Autonomous only when CI gates pass; otherwise notify.*
  - **Tier 3 (Production / Irreversible / Financial):** Prod deploys, schema drops, permission grants, financial trades, data deletion. *ALWAYS requires explicit human approval + dry-run receipt.*
- **MUST** offer explicit, unambiguous choices at every pause point (e.g., `Approve`, `Run dry-run again`, `Reject & roll back`) that work via keyboard, screen reader, and structured API reply.

### U — Understandable (Decision-Ready Escalations)
- **MUST** include a concrete **recommended option** and trade-off summary whenever escalating an error or ambiguity — never hand back a bare stack trace.
- **MUST** separate **verified facts** (actual test output, command exit codes, live state checks) from **agent inferences or proposals**.

### R — Robust (Dual JSON + Human View)
- **MUST** back every HITL approval UI with a typed JSON schema (`DecisionPacket`) so the exact same payload can render cleanly in a web UI, Slack/Linear card, accessible CLI prompt, or audit log.

---

## 4. Reference Implementation

### 4.1 Typed Decision Packet Contract (`contracts/hitl-decision.ts`)

```ts
// contracts/hitl-decision.ts
import { z } from 'zod';

export const SafetyTierSchema = z.enum([
  'TIER_0_READ_ONLY',
  'TIER_1_LOCAL_REVERSIBLE',
  'TIER_2_SHARED_STAGING',
  'TIER_3_PROD_IRREVERSIBLE',
]);

export const DecisionPacketSchema = z
  .object({
    packet_id: z.string().uuid(),
    safety_tier: SafetyTierSchema,
    title: z.string().min(5).max(120),
    plain_summary: z.string().min(10).max(400),
    target_resource: z.string(),
    action_hash: z.string().regex(/^[a-f0-9]{64}$/, 'Must be SHA-256 hex digest of target + normalized params'),
    blast_radius: z.object({
      affected_scope: z.string(),
      estimated_impact: z.string(),
      reversible: z.boolean(),
    }),
    dry_run_receipt_id: z.string().nullable(), // Verified server-side for TIER_3 (never trust LLM self-attestation)
    verification_checks: z.array(
      z.object({
        name: z.string(),
        status: z.enum(['PASS', 'FAIL', 'SKIPPED']),
        evidence: z.string(),
      }),
    ),
    rollback_plan: z.string().min(10),
    options: z
      .array(
        z.object({
          id: z.string(),
          label: z.string(),
          mutates_state: z.boolean(),
          recommended: z.boolean().default(false),
          effect: z.string(),
        }),
      )
      .min(2),
  })
  .refine((p) => p.options.filter((o) => o.recommended).length <= 1, {
    message: 'At most one option may be marked recommended.',
  })
  .refine((p) => p.options.some((o) => !o.mutates_state), {
    message: 'Every decision packet must include at least one non-mutating cancel/hold option.',
  });

export type DecisionPacket = z.infer<typeof DecisionPacketSchema>;
```

### 4.2 Rendered Accessible Decision Card (What the Human Sees & Hears)

```markdown
## Approval Required — TIER 3 (Production / Irreversible)

**Action:** Roll out `checkout-v2` from 10% to 25% in `prod`
**Summary:** Increases production checkout traffic to `checkout-v2` after staging load tests and dual-accessibility gates passed.

### Blast Radius
- **Target:** `prod / checkout-v2`
- **Estimated Impact:** ~42,500 active users
- **Reversible:** Yes (instant kill-switch to 10% or 0%)
- **Dry-Run Receipt:** `dry_01J9X8M4` (verified 30s ago)

### Verified Pre-Checks
| Check | Status | Evidence |
| :--- | :--- | :--- |
| Staging E2E + WCAG 2.2 AA | PASS | 18/18 tests passed, 0 axe violations |
| Error rate (last 30m) | PASS | 0.04% (threshold < 0.50%) |
| Open incidents | PASS | 0 active checkout incidents |

### Rollback Plan
Run `flags-cli rollout --key checkout-v2 --env prod --percent 10 --reason "Rollback" --yes` (takes < 5 seconds).

### Choose an Action
1. **Approve & Apply 25% (Recommended):** Executes rollout using Idempotency-Key `idem_88a1`.
2. **Hold at 10%:** Cancels rollout and keeps current traffic split unchanged.
3. **Inspect Raw Logs:** Opens full CI + dry-run JSON payload without mutating state.
```

---

## 5. Automated Verification Gate

> **Critical security rule — never trust LLM self-attestation:** An agent must never be able to invent its own `dry_run_receipt_id`, fake `verification_checks: [{ status: 'PASS' }]`, or set `humanApproved = true`. Enforce Tier 3 execution in your **server/control plane** by verifying short-lived, server-issued receipts and human approval records bound to the exact `action_hash`:

```ts
// tests/contracts/hitlPolicy.test.ts
import { describe, it, expect } from 'vitest';
import { DecisionPacketSchema } from '../../contracts/hitl-decision';

interface ServerReceipt {
  id: string;
  action_hash: string;
  all_checks_passed: boolean;
  expires_at_ms: number;
}

interface HumanApprovalRecord {
  packet_id: string;
  action_hash: string;
  approved_by: string;
  expires_at_ms: number;
}

function assertExecutable(
  packet: unknown,
  serverReceipt: ServerReceipt | null,
  humanApproval: HumanApprovalRecord | null,
  nowMs = Date.now(),
): void {
  const parsed = DecisionPacketSchema.parse(packet);

  if (parsed.safety_tier === 'TIER_3_PROD_IRREVERSIBLE') {
    if (!parsed.dry_run_receipt_id || !serverReceipt || serverReceipt.id !== parsed.dry_run_receipt_id) {
      throw new Error('POLICY_BLOCK: Missing server-issued dry_run_receipt_id.');
    }
    if (serverReceipt.expires_at_ms <= nowMs) {
      throw new Error('POLICY_BLOCK: Dry-run receipt expired; re-run dry-run preview.');
    }
    if (serverReceipt.action_hash !== parsed.action_hash || !serverReceipt.all_checks_passed) {
      throw new Error('POLICY_BLOCK: Dry-run receipt does not match action_hash or pre-checks failed.');
    }
    if (
      !humanApproval ||
      humanApproval.packet_id !== parsed.packet_id ||
      humanApproval.action_hash !== parsed.action_hash ||
      humanApproval.expires_at_ms <= nowMs
    ) {
      throw new Error('POLICY_BLOCK: Valid, unexpired human approval matching action_hash is required.');
    }
  }
}

describe('HITL Safety Policy Gate', () => {
  const hash = 'a'.repeat(64);
  const validPacket = {
    packet_id: '550e8400-e29b-41d4-a716-446655440000',
    safety_tier: 'TIER_3_PROD_IRREVERSIBLE',
    title: 'Roll out checkout-v2 to 25% in prod',
    plain_summary: 'Increases prod traffic from 10% to 25% after staging verification.',
    target_resource: 'prod/checkout-v2',
    action_hash: hash,
    blast_radius: { affected_scope: 'checkout', estimated_impact: '42,500 users', reversible: true },
    dry_run_receipt_id: 'dry_01J9X8M4',
    verification_checks: [{ name: 'WCAG + E2E', status: 'PASS', evidence: '18/18 passed' }],
    rollback_plan: 'Set rollout back to 10% via flags-cli.',
    options: [
      { id: 'approve', label: 'Approve', mutates_state: true, recommended: true, effect: 'Applies 25% rollout' },
      { id: 'cancel', label: 'Hold at 10%', mutates_state: false, recommended: false, effect: 'No change' },
    ],
  };

  it('blocks Tier 3 execution when receipt hash does not match payload', () => {
    expect(() =>
      assertExecutable(
        validPacket,
        { id: 'dry_01J9X8M4', action_hash: 'b'.repeat(64), all_checks_passed: true, expires_at_ms: 9_999_999_999_999 },
        { packet_id: validPacket.packet_id, action_hash: hash, approved_by: 'lindsay', expires_at_ms: 9_999_999_999_999 },
        1000,
      ),
    ).toThrow(/action_hash/);
  });
});
```

**Minimum Pass Criteria:**
- [ ] Every agent tool is tagged with a Safety Tier (`TIER_0` through `TIER_3`).
- [ ] `TIER_3` actions are blocked in server/runtime code unless a server-issued, unexpired `dry_run_receipt` and human approval matching `action_hash` exist.
- [ ] Every approval prompt renders from the structured `DecisionPacket` schema (under 150-word summary, explicit rollback plan, at least one non-mutating cancel/hold option).
- [ ] Escalations separate verified facts from recommendations and never dump raw logs without a top-level summary.

---

## 6. Agent Drop-In (Paste Into Your `AGENTS.md` or Skill Pack)

```markdown
## Accessible Human-in-the-Loop (HITL) Rules
- Classify every action before running it: Tier 0 (read), Tier 1 (local/reversible), Tier 2 (staging/shared), Tier 3 (prod/irreversible/financial).
- Never execute a Tier 3 action without first running a dry-run preview and presenting a concise Decision Packet (<150-word summary, blast radius, verified pre-checks, rollback plan, and 2–3 explicit choices).
- Never dump raw logs or multi-hundred-line diffs directly into a decision prompt; summarize outcomes in a structured table and link full artifacts separately.
- Separate verified tool outputs from hypotheses, and always include a recommended next step when escalating a blocker.
```
