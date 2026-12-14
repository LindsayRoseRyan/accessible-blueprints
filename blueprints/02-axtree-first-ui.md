---
id: blueprint-02-axtree-first-ui
title: "Blueprint 02: AXTree-First UI & Forms"
stack_layer: "Frontend / UI"
status: draft
version: "1.0.0"
reading_time_human: "~7 min"
token_budget_agent: "~2,100 tokens"
companion_markdown_url: "/blueprints/02-axtree-first-ui.md"
verification_tools:
  - "Playwright ariaSnapshot"
  - "@axe-core/playwright"
  - "Keyboard-only flow assertions"
---

# Blueprint 02: AXTree-First UI & Forms

*Native semantics and deterministic state for screen readers, keyboard users, and browser agents.*

> **Formats:** Human-readable web guide | Companion raw Markdown: `/blueprints/02-axtree-first-ui.md` | Agent Drop-In included in Section 6.

---

## 1. Plain-Language Summary

- **What this solves:** Screen readers and modern browser agents read the exact same interface: the browser's **Accessibility Tree (AXTree)**. When UI relies on clickable `<div>`s, unlabeled icons, visual-only red borders, or custom widgets with missing ARIA states, both assistive-tech users and AI agents fail in the exact same places.
- **Who it serves:** Frontend engineers, design-system teams, QA engineers, assistive-tech users, and browser/testing agents.
- **Definition of done:** Every core user flow can be perceived and completed using **only the keyboard and accessibility tree* — zero brittle CSS selectors, zero vision hacks, and zero mystery states.

---

## 2. Where It Breaks: Human vs. Agent

| Engineering Anti-Pattern | How It Breaks for Humans | How It Breaks for Agents | Shared Root Cause |
| :--- | :--- | :--- | :--- |
| **Clickable `<div onClick>`** | Unreachable via `Tab`; ignored by screen readers as interactive | Missing `button`/`link` role in AXTree; agent skips it or guesses coordinates | Behavior attached without native semantic role |
| **Icon-only buttons (`<button><svg/></button>`)** | Screen reader announces bare `"button"` with zero context | Agent sees unnamed `button ""` and cannot distinguish Edit vs. Delete | Missing programmatic accessible name |
| **Visual-only form errors** (red border or floating unlinked toast) | Screen-reader user doesn't know which field failed or why | Agent submits, sees failure, and loops guessing what to fix | Error text is not linked via `aria-describedby` + `aria-invalid` |
| **Custom modals/dropdowns without ARIA state** | Focus escapes behind modal; user cannot tell if menu is open | Agent cannot tell whether dropdown is expanded or which option is active | Visual state is not reflected in semantic state (`aria-expanded`, `<dialog>`) |
| **Silent async submits** | Keyboard/screen-reader user double-clicks thinking nothing happened | Agent clicks Submit again or asserts against stale pre-load DOM | Missing `aria-busy`, idempotent submit lock, and `aria-live` status |

---

## 3. The Dual-POUR Specification

### P — Perceivable (The Accessibility Tree Tells the Whole Truth)
- **MUST** use native semantic HTML before reaching for ARIA (`<button>`, `<a href>`, `<label for>`, `<fieldset>`/`<legend>`, `<dialog>`, `<nav>`, `<main>`).
- **MUST** give every interactive control a concise, unique accessible name (visible label, text content, or `aria-label` when icon-only).
- **MUST** associate field hints and validation errors programmatically using `aria-describedby` and mark invalid inputs with `aria-invalid="true"`.

### O — Operable (100% Keyboard-Navigable & Idempotent)
- **MUST** support full keyboard operation (`Tab`/`Shift+Tab`, `Enter`, `Space`, `Escape` to close overlays, arrow keys for composite menus/tabs) with clearly visible focus rings (`:focus-visible`).
- **MUST** guard async form submissions against double-execution (disable or ignore duplicate clicks while exposing `aria-busy="true"` and clear pending label text).
- **MUST** place destructive or irreversible actions behind an explicit confirmation boundary (e.g., native `<dialog>` with named Confirm/Cancel controls and focus restoration on close).

### U — Understandable (Explicit Constraints, Errors & Outcomes)
- **MUST** display format requirements *before* submission (e.g., `"Use YYYY-MM-DD"` inside the field's hint text), not only after failure.
- **MUST** write error messages that state **what failed** and **how to fix it** (e.g., `"Enter a work email like name@company.com"` instead of `"Invalid"`).
- **MUST** announce asynchronous status updates via polite live regions (`aria-live="polite"`) and blocking form summaries via `role="alert"`.

### R — Robust (Stable Semantic Contracts Over Brittle Selectors)
- **MUST** synchronize ARIA state attributes (`aria-expanded`, `aria-selected`, `aria-checked`, `aria-pressed`) with real application state.
- **SHOULD** reflect meaningful view/filter/pagination state in the URL so humans can bookmark/share and agents can verify navigation deterministically.
- **MUST** test interactive controls by **role + accessible name** (`getByRole('button', { name: 'Create API key' })`), not CSS classes or layout structure.

---

## 4. Reference Implementation

### 4.1 Accessible-by-Default Form + Native Confirmation Dialog (HTML + Vanilla JS)

```html
<main>
  <h1 id="page-title">Create API Key</h1>

  <!-- Focusable error summary region (no role="alert" on a focused container, avoiding double announcement) -->
  <div id="form-errors" role="region" aria-labelledby="form-errors-title" tabindex="-1" hidden>
    <h2 id="form-errors-title">Fix the following before submitting</h2>
    <ul id="form-errors-list"></ul>
  </div>

  <form id="api-key-form" novalidate aria-busy="false">
    <div>
      <label for="key-name">Key name (required)</label>
      <p id="key-name-hint">3–40 letters, numbers, or hyphens. Example: ci-deploy-bot</p>
      <input
        id="key-name"
        name="keyName"
        type="text"
        required
        pattern="^[a-zA-Z0-9-]{3,40}$"
        autocomplete="off"
        aria-describedby="key-name-hint"
        aria-invalid="false"
      />
      <p id="key-name-error" hidden></p>
    </div>

    <fieldset>
      <legend>Permission scope (required)</legend>
      <label>
        <input type="radio" name="scope" value="read" checked />
        Read only — inspect resources without making changes
      </label>
      <label>
        <input type="radio" name="scope" value="write" />
        Read and write — create or modify resources
      </label>
    </fieldset>

    <button id="submit-btn" type="submit">Create API key</button>

    <!-- Non-blocking outcome announcement for screen readers & browser agents -->
    <p id="form-status" role="status" aria-live="polite"></p>
  </form>

  <!-- Explicit human/agent confirmation gate for destructive actions -->
  <button id="revoke-trigger" type="button">Revoke all keys</button>

  <dialog id="revoke-dialog" aria-labelledby="revoke-title" aria-describedby="revoke-desc">
    <h2 id="revoke-title">Revoke all active API keys?</h2>
    <p id="revoke-desc">This immediately disconnects all integrations using existing keys. This cannot be undone.</p>
    <form method="dialog">
      <button value="cancel">Cancel</button>
      <button value="confirm">Yes, revoke all keys</button>
    </form>
  </dialog>
</main>

<script>
  const form = document.getElementById('api-key-form');
  const keyInput = document.getElementById('key-name');
  const keyError = document.getElementById('key-name-error');
  const errorBox = document.getElementById('form-errors');
  const errorList = document.getElementById('form-errors-list');
  const statusEl = document.getElementById('form-status');
  const revokeTrigger = document.getElementById('revoke-trigger');
  const revokeDialog = document.getElementById('revoke-dialog');

  form.addEventListener('submit', (e) => {
    e.preventDefault();
    const val = keyInput.value.trim();
    const valid = /^[a-zA-Z0-9-]{3,40}$/.test(val);

    if (!valid) {
      const msg = 'Key name must be 3–40 letters, numbers, or hyphens (e.g., ci-deploy-bot).';
      keyInput.setAttribute('aria-invalid', 'true');
      keyInput.setAttribute('aria-describedby', 'key-name-hint key-name-error');
      keyError.textContent = msg;
      keyError.hidden = false;
      errorList.innerHTML = `<li><a href="#key-name">${msg}</a></li>`;
      errorBox.hidden = false;
      errorBox.focus();
      statusEl.textContent = '';
      return;
    }

    // Clear error text AND remove key-name-error from aria-describedby (avoids stale AccName 1.2 descriptions)
    keyInput.setAttribute('aria-invalid', 'false');
    keyInput.setAttribute('aria-describedby', 'key-name-hint');
    keyError.textContent = '';
    keyError.hidden = true;
    errorBox.hidden = true;
    statusEl.textContent = `API key "${val}" created.`;
  });

  revokeTrigger.addEventListener('click', () => revokeDialog.showModal());
  revokeDialog.addEventListener('close', () => {
    if (revokeDialog.returnValue === 'confirm') {
      statusEl.textContent = 'All active API keys were revoked.';
    }
    revokeTrigger.focus(); // Restore focus cleanly after dialog closes
  });
</script>
```

### 4.2 What Both a Screen Reader and a Browser Agent Actually See (AXTree Snapshot)

> **Reading Playwright's `ariaSnapshot` YAML:** Each line shows `- <role> "<accessible name>"`. Lines like `- /description:` represent the element's programmatic `aria-describedby` text — the exact hints a screen reader or browser agent receives.

```yaml
- main:
  - heading "Create API Key" [level=1]
  - textbox "Key name (required)":
    - /description: "3–40 letters, numbers, or hyphens. Example: ci-deploy-bot"
  - group "Permission scope (required)":
    - radio "Read only — inspect resources without making changes" [checked]
    - radio "Read and write — create or modify resources"
  - button "Create API key"
  - status
  - button "Revoke all keys"
```

Notice there is **zero ambiguity**: no unnamed buttons, no hidden `<div>` handlers, and every constraint is attached directly to its control.

### Why These Choices Matter
- **Native `<dialog>` + `method="dialog"`:** Gives built-in focus trapping, `Escape` dismissal, inert background, and clear button roles without 200 lines of fragile JS.
- **Dynamic `aria-describedby` + clearing hidden error text:** Per the ARIA AccName specification, some browsers still compute `aria-describedby` from hidden elements if text remains inside them. Clearing text and removing the ID prevents stale error announcements.
- **Focusable `role="region"` error summary (instead of focusing `role="alert"`):** Prevents screen readers from announcing the error list twice (once for live alert insertion and a second time on focus).

---

## 5. Automated Verification Gate

Combine `axe-core` compliance, true keyboard-only execution, and Playwright's built-in `toMatchAriaSnapshot()` so any PR that degrades the accessibility tree fails CI immediately:

```ts
// tests/contracts/a11y.spec.ts
import { test, expect } from '@playwright/test';
import AxeBuilder from '@axe-core/playwright';

test('API key form is dual-accessible (WCAG + AXTree + keyboard)', async ({ page }) => {
  await page.goto('/settings/api-keys');

  // 1. Zero WCAG 2.2 AA violations (always include 2.0, 2.1, and 2.2 tags together)
  const axeResults = await new AxeBuilder({ page })
    .withTags(['wcag2a', 'wcag2aa', 'wcag21aa', 'wcag22aa'])
    .analyze();
  expect(axeResults.violations).toEqual([]);

  // 2. Verify semantic AXTree contract (catches unnamed controls & broken landmarks)
  await expect(page.getByRole('main')).toMatchAriaSnapshot(`
    - main:
      - heading "Create API Key" [level=1]
      - textbox "Key name (required)"
      - group "Permission scope (required)":
        - radio /Read only/ [checked]
        - radio /Read and write/
      - button "Create API key"
      - button "Revoke all keys"
  `);

  // 3. Operate strictly via accessible names & keyboard (proves human + agent operability)
  const keyInput = page.getByRole('textbox', { name: 'Key name (required)' });
  await keyInput.focus();
  await page.keyboard.type('x'); // invalid: too short
  await page.keyboard.press('Enter'); // submit strictly via keyboard

  const errorSummary = page.getByRole('region', { name: /Fix the following/i });
  await expect(errorSummary).toBeFocused();
  await expect(keyInput).toHaveAttribute('aria-invalid', 'true');
  await expect(errorSummary).toContainText('3–40');
});
```

**Minimum Pass Criteria:**
- [ ] Zero `axe-core` WCAG 2.2 AA violations on default, error, loading, and modal states.
- [ ] Core flow passes using **only** `getByRole` / `getByLabel` locators and keyboard events.
- [ ] `toMatchAriaSnapshot()` passes for key landmarks and interactive widgets.
- [ ] Destructive actions require explicit confirmation via a semantic dialog.

---

## 6. Agent Drop-In (Paste Into Your `AGENTS.md` or Skill Pack)

```markdown
## Dual-Accessible UI Rules (AXTree-First)
- Use native semantic HTML (`<button>`, `<a href>`, `<label>`, `<fieldset>`, `<dialog>`) before adding ARIA. Never use clickable `<div>` or `<span>` elements.
- Every interactive control must have a concise, unique accessible name (never ship unnamed icon-only buttons).
- Link every form field's hint and error message with `aria-describedby` and set `aria-invalid="true"` on validation failure.
- Announce async outcomes via `role="status"` (`aria-live="polite"`) or `role="alert"`, and guard async submits with `aria-busy="true"` to prevent double-submission.
- Write UI tests using role/name locators (`getByRole`, `getByLabel`), `axe-core`, and accessibility-tree snapshots (`toMatchAriaSnapshot`) instead of CSS class selectors.
```
