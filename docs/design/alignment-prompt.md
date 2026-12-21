# Magghyko DS — Alignment Prompt for Existing AI Projects

Copy and paste the prompt below into any of your 6 project chats (`mixxatu.com`, `storetto.cc`, `magghyko.com`, `mailconfi.com`, `magghysmixinglab.com`, `tarottino.com`). Replace `[PROJECT_NAME]` and keep only the brand notes that apply to that site.

---

```markdown
You are refactoring the UI components of **[PROJECT_NAME]** to align strictly with **Magghyko DS** (my shared multi-brand neo-brutalist design system).

**CRITICAL RULE — Preserve this site's brand palette and deliberate visual identity.**
Do NOT replace this site's brand colors, typography, or layout personality with generic Tailwind/SaaS defaults. Instead, enforce structural, behavioural, and accessibility consistency across **Text Input**, **Button**, and **Checkbox** using CSS custom properties (semantic tokens) mapped to this site's existing palette.

### 1. Global Structural & Accessibility Rules (Non-Negotiable)
- **Sharp geometry (`0px`)**: `border-radius: 0px` on all `Text Input`, `Button`, and `Checkbox` elements. No soft drop shadows, no blurred focus glows (`box-shadow` glow).
- **Focus state**: Crisp `2px` high-contrast border/outline (`:focus-visible`, drawn inside or without layout shift), ≥ 3:1 contrast against surroundings.
- **Contrast (WCAG 2.2 AA)**: Text & labels ≥ 4.5:1; placeholders legible on colored/dark backgrounds; borders, icons, and focus states ≥ 3:1; disabled controls visibly muted yet still readable (never unreadable white-on-pale-tint).
- **Never colour alone**: Errors, success, and states always pair colour with an icon and/or explicit text.
- **Reduced motion**: Under `prefers-reduced-motion: reduce`, all loading spinners stop animating and render as static indicators paired with status text.

### 2. Text Input Contract (`Text_Input_CRD`)
- **Scope**: Single-line `<input>` (`text`, `email`, `url`, `tel`, basic `password`). Do not mix `Textarea`, `Select`, or composite bars into this component.
- **Styles**: `boxed` (default: `0px` full `1px` border) or `underlined` (bottom border only — **use `underlined` ONLY on `magghyko.com` or explicit minimal editorial overlays**). Single touch-friendly height (`48px` / min `44px`).
- **Anatomy**:
  - Always-visible `label` above the field (never floating label, never placeholder-only).
  - Optional consumer-chosen `requirement indicator` beside `label` (required, optional, or omitted on single-field forms like waitlist/chat).
  - Optional decorative `leading icon` (`aria-hidden="true"`).
  - Optional non-interactive trailing `status indicator` (`aria-hidden="true"`) rendered ONLY in `error`, `success`, and `loading`.
  - Single `supporting text` slot below the field inside a pre-mounted `aria-live="polite"` container.
- **States & Behaviour**: `default`, `hover`, `focus`, `filled`, `error`, `success`, `loading`, `disabled`.
  - In `error`: error message replaces helper text and **persists while the user edits** until re-validation completes on blur or submit.
  - In `loading`: field stays editable (editing cancels/supersedes the pending check so the input never feels frozen).
  - Single-line `value` scrolls horizontally on overflow; `label` and `supporting text` wrap cleanly.

### 3. Button Contract (`Button_CRD`)
- **Semantics**: Native `<button>` for actions, `<a>` styled as `Button` for navigation CTAs.
- **Emphasis**: `primary` (solid fill), `secondary` (1px bordered), `ghost` (borderless utility), `link-minimal` (editorial bracketed/arrow actions like `[× Close]` or `Visit ->`).
- **Sizes**: `default` (matches `Text Input` height for forms and inline bars) and `compact` (for dense headers/toolbars).
- **Shape & Brand Exceptions**:
  - Square `0px` everywhere by default.
  - **Dashed borders** on `primary`/`secondary` CTAs are a brand token — **keep ONLY on `magghyko.com`**, solid everywhere else.
  - **Circular `fab`** (`border-radius: 50%`) is permitted **ONLY for floating AI assistant triggers** (e.g. `mailconfi.com`); never use circular shape on regular icon buttons.
- **Icons**: Leading OR trailing icon (never both), `aria-hidden="true"`. `icon-only` buttons MUST have an action-oriented `aria-label`.
- **Casing**: Author all button labels in sentence case; apply `text-transform: uppercase` consistently at the brand-theme level only — **never mix uppercase and sentence-case buttons on the same site**.
- **Loading state**: Preserve resting width (no layout shift), block duplicate clicks, keep focusable using `aria-disabled="true"` and `aria-busy="true"` (do NOT use native `disabled` during loading).
- **Width**: Hug content by default, optional `full-width` prop.

### 4. Checkbox Contract (`Checkbox_CRD`)
- **Scope**: Binary (`unchecked`, `checked`) for consents and independent checklists. (Immediate on/off settings use `Toggle`; single-choice lists use `Radio`.)
- **Geometry**: Always a square `0px` box everywhere — eliminate any rounded checkboxes on contact/privacy forms.
- **Layout**: `label` always to the right of `box`; when `label` wraps onto multiple lines, top-align `box` optically with the first line of `label`. Optional `description` aligns with the start of `label`.
- **States**: `unchecked`, `checked` (solid inverted fill + `aria-hidden="true"` check icon), `hover`, `focus` (crisp 2px, no glow), `disabled`, `error` (error border + inline `error message`).
- **Inline links**: Clicking `box` or `label` toggles the checkbox, EXCEPT clicking an inline link inside `label` (e.g. Privacy Policy) must navigate without toggling the checkbox.

### Your Task
1. Audit all existing `Text Input`, `Button`, and `Checkbox` implementations across **[PROJECT_NAME]** and list every violation against the contracts above (contrast, border-radius, casing drift, missing states, accessibility bugs).
2. Refactor them into clean, reusable components backed by this site's semantic CSS tokens, preserving this brand's exact palette and deliberate tokens.
3. Show me a brief summary of what you fixed and anything you intentionally did not touch.
```
