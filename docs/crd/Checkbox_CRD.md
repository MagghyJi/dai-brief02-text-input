---
id: checkbox
name: Checkbox
version: 0.2.0
format: 2
lifecycle: backlog
tier: core
composition: basic
category: forms
status:
  requirements: complete
  design_specs: not_started
  implementation: not_started
  docs_guidance: in_progress
figma:
docs_site:
related_crds:
  dependency: []
  precedent:
    - text-input
    - button
last_updated: 2026-12-21
---

# CRD: Checkbox

---

# 1 · Requirements

## Purpose

Lets the user confirm a consent or toggle one or more independent options in a form or checklist, with consistent square geometry, states and accessibility across Magghyko DS products.

## Scope

**In scope:**

* Binary selection (`unchecked`, `checked`) for single consents (such as privacy agreements) and independent checklist items.
* Optional secondary `description` and inline `error message`.

**Out of scope:**

* Settings that take effect immediately without form submission (such as Tarottino's reversed-cards switch) — use `Toggle`.
* Mutually exclusive single selection from a list (such as Magghy's Mixing Lab diagnostic quiz) — use `Radio Button`.
* Hierarchical "select all" parent controls requiring a mixed state — `indeterminate` is ruled out for v1.

## Anatomy

* **box** — square bordered control indicator showing checked or unchecked state.
* **check mark** *(shown when checked)* — decorative icon inside `box`.
* **label** — visible text placed to the right of `box` describing the option.
* **description** *(optional)* — secondary text below `label`, aligned with the start of `label`.
* **error message** *(optional, error state only)* — inline validation message below the control.

## Functional requirements

* F1: `Checkbox` supports two selection states: `unchecked` and `checked`.
* F2: `box` always has square corners across all brands and contexts (forms and checklists alike).
* F3: `Checkbox` ships in a single touch-friendly size.
* F4: `label` always sits to the right of `box`; when `label` wraps onto multiple lines, `box` aligns optically with the first line of `label`.
* F5: `Checkbox` accepts an optional `description` aligned with the start of `label`.
* F6: `Checkbox` supports an `error` state displaying error border treatment on `box` and an `error message` below the control.
* F7: `label` supports inline interactive links (such as a Privacy Policy link).

## States

* S1: `unchecked` — empty bordered `box` at rest.
* S2: `checked` — solid filled `box` displaying a high-contrast `check mark`.
* S3: `hover` — pointer over `box` or `label` shifts `box` border or fill emphasis.
* S4: `focus` — active `box` displays high-contrast border or outline emphasis with no blurred glow.
* S5: `disabled` — `box` and `label` are visually muted, non-interactive, non-focusable and excluded from form submission (in both `unchecked` and `checked` states).
* S6: `error` — `box` shows error border treatment and renders `error message` below the control.

## Behaviour

* B1: Clicking `box` or `label` toggles between `unchecked` and `checked`, except when clicking an inline link inside `label`, which navigates without toggling `Checkbox`.
* B2: Entering `error` persists until the user toggles `Checkbox` to satisfy validation or re-submits the form.

## Content

* C1: `label`, `description` and `error message` wrap onto multiple lines cleanly without truncating or overflowing narrow viewports.

## Accessibility

* A1: `check mark` is decorative and carries `aria-hidden="true"`.
* A2: Inline links inside `label` remain independently focusable in Tab order without toggling `Checkbox` on activation.
* A3: `description` and `error message` are programmatically linked to the native checkbox control so screen readers announce them together with `label`.

## Integration

**Composition rules:**

* I1: When used inside checklist card rows (such as Magghy's Mixing Lab `/song-prep/`), `Checkbox` keeps its own square `box` geometry and states while the parent card owns row spacing and completion progress.

**Children:**

None (`composition: basic`; `check mark` is artwork, not a child component).

**Used in:**

* Privacy consent checkboxes on contact forms (Mixxatu, Magghyko, Magghy's Mixing Lab, Mailconfi)
* Interactive export checklist on Magghy's Mixing Lab (`/song-prep/`)

## Ruled out

* `Indeterminate` state: no hierarchical "select all" tables or lists in current products; add via amendment if needed.
* Rounded checkbox corners: caused visual drift between contact forms and checklists; square corners are mandatory everywhere.
* Left-aligned label placement: unnecessary layout variation; right-aligned labels keep scannability consistent across forms and checklists.

## Open questions

| Question | Owner | By | Status |
|---|---|---|---|

## Notes

Shares the `control` Component token family with future binary/selection controls (`Radio Button`, `Toggle`) per `token-conventions.md`.

---

# 2 · Design specifications

## Properties in Figma

| Property | Type | Default | Options | Description |
|---|---|---|---|---|

## Design decisions

* 2026-12-21: `indeterminate` ruled out (F1) because current sites only use single consents and flat checklists.
* 2026-12-21: Square corners enforced everywhere (F2) to eliminate the rounded-vs-square drift between contact forms and `/song-prep/` checklists.
* 2026-12-21: Optional `description` aligned to `label` start (F5) included to support detailed checklist items and privacy explanations.
* 2026-12-21: Native `error` state included (F6) because required privacy consents need direct field-level validation feedback.
* 2026-12-21: Inline links inside `label` navigate without toggling `Checkbox` (F7, B1, A2) to handle Privacy Policy links cleanly.

---

# 3 · Implementation

## Implementation decisions

## Dev notes & deviations

---

# 4 · Documentation guidance

## Usage

**When to use:**

* Form consents and legal acknowledgements (such as Privacy Policy checkboxes).
* Independent multi-select options and interactive checklists (such as `/song-prep/`).

**When not to use:**

* Immediate on/off settings with no submit step (such as Tarottino's reversed-cards switch) — use `Toggle`.
* Mutually exclusive single choices (such as the `/song-prep/` diagnostic quiz) — use `Radio Button`.

**Patterns:**

* For checklist rows, wrap `Checkbox` inside a bordered list row owned by the parent layout (I1).

**Content:**

* Write positive, direct `label` copy (`I agree to the Privacy Policy`) rather than double negatives.
* Use `description` only for helpful clarification; write `error message` stating clearly what must be checked to continue.

## Gotchas

* Never wrap an inline link inside a clickable container that also toggles the checkbox on click — stop propagation or keep the link outside the toggle target so clicking Privacy Policy does not accidentally check the box (B1, A2).
* Always top-align `box` to the first line of `label` when `label` wraps onto multiple lines (F4).

---
