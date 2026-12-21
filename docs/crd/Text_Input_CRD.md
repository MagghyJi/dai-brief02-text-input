---
id: text-input
name: Text Input
version: 0.3.0
format: 2
lifecycle: active
tier: core
composition: basic
category: forms
status:
  requirements: complete
  design_specs: complete
  implementation: not_started
  docs_guidance: in_progress
figma: https://www.figma.com/design/fmGV2X5uAe6CUeu40G8DP7/CRD-DS-workflow-starter--Copy-?node-id=2010-202
docs_site:
related_crds:
  dependency: []
  precedent: []
last_updated: 2026-12-21
---

# CRD: Text Input

---

# 1 · Requirements

## Purpose

Collects a short, single-line free-text value from the user in a form, with consistent structure, states and feedback across all six Magghyko DS brand themes.

## Scope

**In scope:**

* Single-line free-text entry (`text`, `email`, `url`, `tel` and basic `password` without a visibility toggle).
* Two container styles (`boxed` default and `underlined`) in a single touch-friendly size.
* Inline validation and async feedback states (`error`, `success`, `loading`).

**Out of scope:**

* Multi-line text entry — use `Textarea`.
* Selecting from predefined or searchable options — use `Select` or `Combobox`.
* Numeric entry with increment/decrement steppers — use `Number Input`.
* Password entry with a show/hide visibility toggle — use `Password Input`.
* An input joined inline to an action button (such as Mailconfi's domain bar) — compose `Text Input` and `Button` in a form pattern.
* Locked, copyable read-only values — use a dedicated read-only display pattern.

## Anatomy

* **label** — visible text above the `input container` identifying the field.
* **requirement indicator** *(optional)* — inline text beside the `label` marking the field as required or optional.
* **input container** — bordered box (`boxed`) or bottom-bordered region (`underlined`) framing the editable field.
* **leading icon** *(optional)* — decorative icon at the start of the `input container`.
* **value** — editable single-line text entered by the user inside the `input container`.
* **placeholder** *(optional)* — temporary format hint shown inside an empty `input container`.
* **status indicator** *(optional)* — non-interactive icon at the end of the `input container` signalling `error`, `success` or `loading`.
* **supporting text** *(optional)* — single slot below the `input container` displaying helper, error, success or loading text.

## Functional requirements

* F1: `input container` supports two visual styles: `boxed` (default, full border on all sides, square corners) and `underlined` (bottom border only).
* F2: `Text Input` ships in a single touch-friendly size.
* F3: `input container` accepts an optional `leading icon` that is non-interactive.
* F4: `label` supports an optional `requirement indicator` set by the consumer as required, optional or omitted.
* F5: `input container` renders a `status indicator` only in `error`, `success` and `loading` states; no `status indicator` appears in other states.
* F6: `supporting text` occupies one slot below `input container` and displays at most one message at a time.
* F7: `Text Input` accepts single-line text input types (`text`, `email`, `url`, `tel`, `password`).

## States

* S1: `default` — empty `input container` at rest, optionally showing `placeholder` and helper text in `supporting text`.
* S2: `hover` — pointer over an enabled `input container` visibly shifts border emphasis.
* S3: `focus` — active `input container` shows high-contrast border emphasis with no blurred glow, on both `boxed` and `underlined` styles.
* S4: `filled` — `input container` holds a non-empty `value` at rest, hiding `placeholder`.
* S5: `error` — `input container` shows error border treatment, an error `status indicator`, and an error message in `supporting text`.
* S6: `disabled` — `input container` is visually muted, non-interactive, non-focusable and excluded from form submission.
* S7: `success` — `input container` shows success border treatment, a success `status indicator`, and optional confirmation text in `supporting text`.
* S8: `loading` — `input container` shows a loading `status indicator` and optional status text in `supporting text` while async validation runs.

## Behaviour

* B1: Focusing `input container` places the text caret inside `value` without clearing existing text.
* B2: Entering `error` persists while the user edits `value` and clears only when re-validation completes on blur or form submission.
* B3: Entering `error` replaces any helper text in `supporting text` with the error message; leaving `error` restores helper text if configured.
* B4: During `loading`, `value` remains editable; any edit cancels or supersedes the in-flight validation check so the field never feels frozen.
* B5: `[review]` The `loading` `status indicator` animates continuously while `loading` is active and stops immediately when `loading` ends.

## Content

* C1: `value` stays on a single line and scrolls horizontally inside `input container` when longer than the available width.
* C2: `label` and `supporting text` wrap onto multiple lines rather than truncating or overflowing the component width.

## Accessibility

* A1: `leading icon` is decorative and carries `aria-hidden="true"`.
* A2: `status indicator` is decorative and carries `aria-hidden="true"`; its meaning is conveyed by `supporting text` and native or ARIA state attributes.
* A3: `supporting text` lives inside an `aria-live="polite"` container present in the DOM before state changes occur, announcing `error`, `success` and `loading` updates without interrupting current speech.
* A4: Under reduced motion, the `loading` `status indicator` stops animating and renders as a static indicator paired with loading text in `supporting text`.

## Integration

**Composition rules:**

* I1: `Text Input` stretches to fill the width of its parent layout container; consumers control field width through the surrounding form grid.

**Children:**

None (`composition: basic`; icons inside `leading icon` and `status indicator` are artwork, not child components).

**Used in:**

* Waitlist and authentication forms (Mixxatu, Storetto, Mailconfi)
* Contact forms (Magghyko, Magghy's Mixing Lab, Mixxatu, Mailconfi)
* Follow-up chat prompt (Tarottino)

## Ruled out

* Floating labels: reduce scannability and break always-visible label structure.
* Trailing interactive controls (clear button, password visibility toggle): add internal focus stops and belong in dedicated or composite components.
* Inline text prefixes or suffixes: complicate box layout and narrow mobile reflow.
* Compact and large sizes: no evidenced need; extra sizes increase variant drift in AI-generated builds.
* `Read-only` state: not needed in current forms; locked copyable values belong in a dedicated display pattern.

## Open questions

| Question | Owner | By | Status |
|---|---|---|---|

## Notes

Multi-brand adaptation across Mixxatu, Storetto, Magghyko, Mailconfi, Magghy's Mixing Lab and Tarottino happens exclusively through Primitives and Semantic token mapping, keeping geometry and state behaviour identical across brands.

---

# 2 · Design specifications

## Properties in Figma

| Property | Type | Default | Options | Description |
|---|---|---|---|---|
| `Style` | Variant | `Boxed` | `Boxed`, `Underlined` | Visual container style (F1); `Underlined` preserves Magghyko's editorial forms |
| `State` | Variant | `Default` | `Default`, `Hover`, `Focus`, `Filled`, `Error`, `Success`, `Loading`, `Disabled` | Full interactive and validation state matrix (S1–S8); `status indicator` renders only in `Error`, `Success` and `Loading` (F5) |
| `Label` | Text | `Email address` | — | Visible field label above `input container` |
| `Show requirement` | Boolean | `false` | `true`, `false` | Toggles optional `requirement indicator` beside `label` (F4) |
| `Requirement` | Text | `(Optional)` | — | Consumer-chosen text for `requirement indicator` (required, optional or omitted) |
| `Show leading icon` | Boolean | `false` | `true`, `false` | Toggles decorative `leading icon` inside `input container` (F3, A1) |
| `Leading icon` | Instance swap | `icon/mail` | Icons library | Swappable decorative icon when `Show leading icon` is enabled |
| `Value` | Text | `name@domain.com` | — | Placeholder text in empty states (`Default`, `Hover`, `Disabled`) or entered value in active states |
| `Show supporting text` | Boolean | `true` | `true`, `false` | Toggles single `supporting text` slot below `input container` (F6) |
| `Supporting text` | Text | `Used only to send your login link` | — | Helper, error, success or loading message; error replaces helper text (B3) |

## Design decisions

* 2026-12-21: Optional `leading icon` (F3) included for aesthetic fit, faster field recognition to lower cognitive load, and flexibility across six products.
* 2026-12-21: Consumer-chosen `requirement indicator` (F4) allows required, optional or omitted marking to fit both single-field forms (waitlist, chat) and multi-field forms.
* 2026-12-21: Single touch-friendly size (F2) chosen; no evidenced need for a second size, reducing variant drift across AI-built sites.
* 2026-12-21: Both `boxed` and `underlined` styles (F1) supported to preserve Magghyko's editorial identity and provide a lighter option for minimal or overlay forms.
* 2026-12-21: `success` and `loading` states (S7, S8) included so async validation visibly reassures users that the app is working rather than frozen.
* 2026-12-21: `error` persists while editing until re-validation on blur or submit (B2) so users can read fix instructions while correcting and see clear confirmation when fixed.
* 2026-12-21: `error` replaces helper text in `supporting text` (B3) to keep sharp-grid layouts compact and avoid vertical jump.
* 2026-12-21: Colour states bind existing dual-mode Semantic tokens in Figma Starter (where creating new multi-mode Component variables is restricted to one mode) so Light and Dark modes work immediately; the `input` Component token set can be layered on top in CSS or on a paid Figma plan.

---

# 3 · Implementation

## Implementation decisions

## Dev notes & deviations

---

# 4 · Documentation guidance

## Usage

**When to use:**

* Collecting short, single-line free-text values (`text`, `email`, `url`, `tel`, basic `password`) across all six brand themes.
* Use `boxed` by default; use `underlined` in lighter editorial or overlay contexts such as Magghyko.

**When not to use:**

* Multi-line text or long messages — use `Textarea`.
* Choosing from predefined or searchable options — use `Select` or `Combobox`.
* Numeric entry with steppers — use `Number Input`.
* Passwords requiring a show/hide visibility toggle — use `Password Input`.
* An input joined inline to an action button — compose `Text Input` and `Button` in a form pattern.
* Locked, copyable values — use a read-only display pattern.

**Patterns:**

* Pair `Text Input` with `Button` in a shared form container for inline submission bars (such as Mailconfi's domain bar or Tarottino's chat bar).

**Content:**

* Write a clear, concise `label` above every field; use `placeholder` only for a short format example, never for critical instructions.
* Because an error message replaces helper text (B3), write errors so they state both what failed and how to fix it.
* Keep `requirement indicator` usage consistent within each form; omit it on single-field forms such as a waitlist or chat prompt.

## Gotchas

* Never mount the `aria-live="polite"` container only when an error appears — screen readers may miss the first announcement (A3).
* Because an error message replaces helper text (B3), omitting format rules from the error message leaves users unable to see how to fix it.
* On `underlined` inputs, thickening the bottom border on `focus` must not shift vertical layout (S3).

---
