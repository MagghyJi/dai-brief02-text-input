---
id: button
name: Button
version: 0.2.0
format: 2
lifecycle: backlog
tier: core
composition: basic
category: actions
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
last_updated: 2026-12-21
---

# CRD: Button

---

# 1 · Requirements

## Purpose

Triggers an immediate action or primary navigation CTA with clear visual hierarchy, predictable states and consistent multi-brand structure across all six Magghyko DS products.

## Scope

**In scope:**

* Action triggers (`<button>`) and navigation CTAs styled as buttons (`<a>`).
* Four emphasis levels (`primary`, `secondary`, `ghost`, `link-minimal`), two sizes (`default`, `compact`), optional leading or trailing icon, and `icon-only` mode.
* Floating AI assistant trigger (`fab`) as an explicit circular exception.

**Out of scope:**

* Inline text links inside body copy — use `Link`.
* Persistent on/off state controls — use `Toggle` or `Checkbox`.
* Switching between views or panels — use `Tabs`.
* Irreversible destructive actions — `destructive` emphasis is ruled out for v1.

## Anatomy

* **container** — interactive surface framing the button content; square corners by default, circular only for `fab`.
* **label** *(optional in `icon-only`)* — concise action text describing what happens on activation.
* **leading icon** *(optional)* — decorative icon placed before `label`.
* **trailing icon** *(optional)* — decorative icon placed after `label`.
* **spinner** *(optional)* — non-interactive loading indicator shown only in `loading` state.

## Functional requirements

* F1: `Button` supports four emphasis levels: `primary` (solid fill), `secondary` (bordered transparent), `ghost` (borderless utility) and `link-minimal` (editorial bracketed or arrow action).
* F2: `Button` supports two sizes: `default` (matching `Text Input` height for forms and CTAs) and `compact` (for dense headers, toolbars and inline controls).
* F3: `container` has square corners across all standard variants; circular shape is permitted exclusively on `fab` floating AI assistant triggers.
* F4: `container` border style is solid by default; dashed borders on `primary` or `secondary` CTAs are controlled solely through a brand-level token (active on Magghyko).
* F5: `Button` accepts a `leading icon` OR a `trailing icon`, never both at once.
* F6: `Button` supports an `icon-only` mode rendering a single icon with no visible `label`.
* F7: `Button` hugs its content width by default and supports an optional `full-width` mode filling its parent container.
* F8: `Button` renders as `<button>` for actions and as `<a>` when used as a navigation CTA.

## States

* S1: `default` — enabled `container` at rest.
* S2: `hover` — pointer over an enabled `container` shifts fill or border emphasis.
* S3: `focus` — active `container` displays high-contrast border or outline emphasis with no blurred glow.
* S4: `pressed` — active press state visually confirms activation.
* S5: `disabled` — `container` is non-interactive, visually muted while keeping legible contrast, and prevents activation.
* S6: `loading` — `container` displays `spinner` while an async action runs, preserving its resting width.

## Behaviour

* B1: During `loading`, `Button` blocks duplicate activations while preserving its resting width so surrounding layout does not shift.
* B2: During `loading`, `Button` stays focusable rather than using native `disabled`, preventing keyboard focus loss on activation.
* B3: `[review]` `spinner` animates continuously while `loading` is active and stops immediately when `loading` ends.

## Content

* C1: `label` text is authored in sentence case; uppercase presentation is applied solely via brand theme styling and never mixed within the same product.
* C2: Long `label` text wraps cleanly inside `container` on narrow viewports rather than overflowing.

## Accessibility

* A1: `leading icon`, `trailing icon` and `spinner` are decorative and carry `aria-hidden="true"`.
* A2: `icon-only` buttons require a non-empty accessible name describing the action, not the icon glyph.
* A3: During `loading`, `Button` sets `aria-disabled="true"` and `aria-busy="true"` so assistive technology announces pending work without losing focus.
* A4: Under reduced motion, `spinner` stops animating and renders as a static indicator.

## Integration

**Composition rules:**

* I1: When paired inline with `Text Input` (such as Mailconfi's domain bar or Tarottino's chat bar), `Button` uses `default` size so heights align cleanly.

**Children:**

None (`composition: basic`; icons and `spinner` are artwork, not child components).

**Used in:**

* Headers, navigation CTAs and forms across Mixxatu, Storetto, Magghyko, Mailconfi, Magghy's Mixing Lab and Tarottino
* Floating AI assistant trigger (`fab`) on Mailconfi

## Ruled out

* `Destructive` emphasis: no evidenced need across current flows; add via amendment if destructive account actions are introduced.
* `Large` size: two sizes (`default`, `compact`) cover all current contexts without increasing AI variant drift.
* Dual icons (leading and trailing together): adds visual clutter with no clear UX gain.
* Rounded corners on standard buttons: breaks the shared neo-brutalist sharp-grid language; only `fab` is exempted.

## Open questions

| Question | Owner | By | Status |
|---|---|---|---|

## Notes

Brand-specific visual expressions (such as Magghyko's dashed main CTA borders and brand-level uppercase button presentation) are governed exclusively by brand tokens so AI-assisted builds do not mix styles within a single site.

---

# 2 · Design specifications

## Properties in Figma

| Property | Type | Default | Options | Description |
|---|---|---|---|---|

## Design decisions

* 2026-12-21: `fab` included in scope with an explicit circular-shape exception (F3) solely for floating AI triggers (Mailconfi), keeping all standard buttons square.
* 2026-12-21: `link-minimal` included alongside `primary`, `secondary` and `ghost` (F1) to preserve Magghyko's bracketed and arrow editorial actions without ad-hoc overrides.
* 2026-12-21: Dashed borders controlled as a brand-level token (F4) rather than a free variant so Magghyko retains its CTA identity without leaking dashed borders onto other brands.
* 2026-12-21: Two sizes (`default`, `compact`) chosen (F2) so forms match `Text Input` height while dense headers and toolbars stay uncluttered.
* 2026-12-21: `icon-only` kept inside `Button` (F6) rather than a separate component to cover play/pause, close, menu and FAB controls in one unified contract.
* 2026-12-21: Uppercase presentation governed per brand while authoring copy in sentence case (C1), eliminating mixed casing on Tarottino and Storetto.
* 2026-12-21: `loading` uses `aria-disabled="true"` and `aria-busy="true"` while preserving width (B1, B2, A3) so keyboard focus is never lost and layout never jumps.

---

# 3 · Implementation

## Implementation decisions

## Dev notes & deviations

---

# 4 · Documentation guidance

## Usage

**When to use:**

* `primary` for the single main action of a screen, modal or form.
* `secondary` for alternative actions alongside a `primary` button.
* `ghost` for low-emphasis utility controls (`Shuffle deck`, modal close).
* `link-minimal` for editorial bracketed or arrow actions (`[× Close]`, `Visit web app ->`).
* `icon-only` for unmistakable icon actions (play/pause, close, menu); reserve circular `fab` strictly for floating AI assistant triggers.

**When not to use:**

* Inline links inside paragraphs — use `Link`.
* Persistent on/off toggles — use `Toggle` or `Checkbox`.
* Switching between views or panels — use `Tabs`.

**Patterns:**

* Combine `default`-size `Button` with `Text Input` in a shared flex/grid wrapper for inline submission bars (I1).

**Content:**

* Start every `label` with a clear action verb (`Send magic link`, `Copy reading`).
* Always write `label` in sentence case; let the brand theme decide uppercase styling (C1).
* Give every `icon-only` button an action-oriented accessible name (`Play track`, not `Triangle`) (A2).

## Gotchas

* Never apply native `disabled` during `loading` — it drops keyboard focus when the user submits with Enter (B2, A3).
* Never mix uppercase and sentence-case buttons on the same site (C1).
* Do not reuse the circular `fab` shape for regular icon buttons (F3).

---
