# Codebase ↔ Figma Alignment Demo

A reference web app that demonstrates automated design-to-code parity auditing — catching visual inconsistencies between a Figma file and a React codebase before they ship.

**[Live Preview](https://Parnian777.github.io/design-audit/inconsistency-logs/report.html)** · **[Web Page](https://Parnian777.github.io/design-audit/)** · **[Figma File](https://www.figma.com/design/R7CbqnBL1D60dkDPTMXRcT/Hackathon-futurice?node-id=1-52&t=LnobU9UupgxYzjdI-1)**

---

## What this is

This project pairs a small but realistic React component library with a matching Figma file and a Claude Code skill (`/design-audit`) that compares the two. The audit detects drift across six categories — spacing, typography, color, borders, token usage, and component existence — then writes findings as code comments, posts them as Figma annotations, and generates a self-contained HTML report.

The codebase is intentionally seeded with real-world inconsistencies so the audit has something to find.

---

## Tech stack

- **React 19** + **TypeScript** + **Vite**
- **CSS Modules** with a shared `tokens.css` (CSS custom properties)
- `pnpm` for package management
- Deployed to **GitHub Pages** via a deploy workflow

---

## Project structure

```
src/
  components/
    button/       Button (primary / secondary variant)
    card/         Card (image + title + description + CTA)
    header/       Site header with nav
    footer/       Site footer
  pages/
    home/         Grid of Card instances
  tokens.css      All design tokens (color, spacing, typography, sizing)
  App.tsx         Root layout (Header + main + Footer)

inconsistency-logs/
  report.html     Latest audit HTML report
  assets/         Figma component screenshots captured during the audit
```

---

## Getting started

```bash
pnpm install
pnpm dev        # http://localhost:5173
pnpm build      # production build → dist/
pnpm preview    # preview production build locally
```

---

## Design audit

The `/design-audit` Claude Code skill compares a live Figma file against this codebase. Run it from inside Claude Code:

```
/design-audit
```

The skill will ask for a **Figma file URL** and walks through seven steps:

| Step | What happens |
|------|-------------|
| 1 | Connects to Figma (via the figma-cli daemon or the Figma plugin) |
| 2 | Scopes the audit — which code files and which Figma frames to compare |
| 3 | Reads all component CSS + tokens, then fetches Figma node data in parallel |
| 4 | Runs the six-category audit (see below) |
| 5 | Generates `inconsistency-logs/report.html` with screenshots, side-by-side diffs, and fix callouts |
| 6 | Annotates source files with `/* INCONSISTENCY [SEVERITY]: ... */` comments |
| 7 | Posts comments as pins directly on the Figma nodes |

### Audit categories

1. **Existence parity** — components in Figma with no code counterpart (CRITICAL) or vice-versa (WARNING)
2. **Spacing & sizing** — padding, gap, width, height compared against resolved token values
3. **Typography** — font size, weight, family, line-height, letter-spacing
4. **Color** — fill and stroke colors resolved from Figma variables vs CSS tokens
5. **Border & radius** — corner radius, border width, stroke alignment
6. **Token usage** — dead tokens, duplicate token values, hardcoded values that bypass the token system

### Severity levels

| Badge | Meaning |
|-------|---------|
| CRITICAL | Value mismatch that is visible to users |
| WARNING | Likely bug or tech-debt (dead token, missing font-weight, hardcoded value) |
| INFO | Informational — redundant tokens, minor divergence |

---

## Design tokens

All shared values live in [src/tokens.css](src/tokens.css) as CSS custom properties and are consumed by component CSS Modules via `var(--token-name)`.

| Category | Token prefix | Example |
|----------|-------------|---------|
| Color | `--color-*` | `--color-navy: #1b2a4e` |
| Spacing | `--space-*` | `--space-md: 16px` |
| Border radius | `--radius-*` | `--radius-lg: 12px` |
| Typography | `--font-*` | `--font-size-body: 14px` |
| Sizing | `--size-*` | `--size-card-width: 320px` |

---

## Intentional inconsistencies

The codebase ships with several deliberate mismatches for demo purposes. Running `/design-audit` surfaces all of them. Examples already annotated in source:

- `tokens.css` — `--size-button-height` defined but never used; `--size-page-width` defined but never applied
- `tokens.css` — `--font-size-nav` is redundant (same value as `--font-size-body`)
- `Card.tsx` — the `contact-card` component exists in Figma but has no code counterpart

The `inconsistency-logs/report.html` shows the last full audit run with screenshots.