# Design Tokens

Every choice is justified. If you change one, change it because you've thought about why.

---

## Color

### Surfaces

| token | value | why |
|---|---|---|
| `--on-bg` | `#fafaf6` | Warm cream paper, never pure white. White feels clinical; cream feels considered. |
| `--on-surface` | `rgba(255,255,255,0.46)` | Tile body. Translucent so the page color shows through subtly. |
| `--on-surface-quiet` | `rgba(255,255,255,0.32)` | Full-width tiles (sessions). More transparent, recedes a step. |
| `--on-rule` | `#e9e6dd` | Soft border for tiles. Visible but not loud. |
| `--on-rule-soft` | `#d8d4c7` | Page-level dividers. One step stronger than tile borders. |
| `--on-rule-dashed` | `#ece9df` | Row dividers within lists. Lightest of the three. |

### Ink

| token | value | why |
|---|---|---|
| `--on-ink` | `#2b2a26` | Primary text. Warm-leaning charcoal, not pure black. |
| `--on-ink-quiet` | `#6b6b66` | Secondary text. For supplementary info. |
| `--on-label` | `#948f82` | Marginalia, kv keys, mono accents. Quiet enough to recede; loud enough to read. |
| `--on-foot` | `#b3b0a6` | Footer text. The deepest quiet. |

### Status

Status colors are reserved for **dots and warn/bad cells**. Never decoration. Never fills behind
text. Never the color of a chart.

| token | value | why |
|---|---|---|
| `--on-status-ok` | `#5d8c5a` | Muted green. Saturated greens read as "marketing happy"; this one reads as "checked." |
| `--on-status-warn` | `#c8841a` | Amber, leaning earth-tone. |
| `--on-status-bad` | `#b34a3b` | Terracotta red. Doesn't shout. |

### Accent

| token | value | why |
|---|---|---|
| `--on-accent` | `#6b7d5b` | Olive-moss. Used for max three things per page: the lede pulse dot, italic emphasis in the lede, and action-button outlines. **Decorative use is forbidden.** |

---

## Typography

| token | family | use |
|---|---|---|
| `--on-font-sans` | system stack | UI chrome, default body. |
| `--on-font-serif` | Iowan Old Style → Cambria → Georgia | Editorial lede. The sentence the page narrates. |
| `--on-font-mono` | system mono stack | Marginalia, kv, all numbers, status. |

**Size scale (pixel-based, deliberately small):**

| element | size |
|---|---|
| eyebrow / marginalia | 9.5–10.5px |
| kv body | 11.5px |
| session list | 11px |
| tile note | 10.5px |
| confidence | 10px |
| footer | 10px |
| **lede** | **19px** |

The lede is the only element that breaks the size compression. Everything else is small because
information density is the point. The lede is large because the *sentence* is the point.

**Tabular numerals everywhere.** `font-variant-numeric: tabular-nums` on every element that
displays a number. Numbers must align to the column.

**Letter-spacing:**

- All-caps marginalia: `0.22em` (loose, lets the eye breathe)
- Editorial lede: `-0.005em` (tight, reads as one block)
- Mono body: default

---

## Spacing

Generous. The page should breathe.

- Tile padding: `16px 18px 14px`
- Tile inner gap: `10px`
- Grid gap between tiles: `16px`
- Section margin (top): `22px` for major rules, `26px` for the footer

The tile column min-width is `300px` — gives 2 columns on most viewport widths, 3 on wide. Don't
go lower; tiles get cramped.

---

## Motion

Almost none. The artifact is a journal page, not an interface. Animations:

- Spinner during probe: 0.8s linear infinite (necessary, but small and quiet)
- Action button hover/state transitions: 120ms ease (responsive, not flashy)
- Action button success/fail auto-reset: 4s timeout (long enough to read, short enough not to clutter)

No fade-ins on page load. No staggered tile reveals. No chart animations. No.

---

## Layout

- Page max-width: `940px`. Wider feels like a dashboard; narrower feels like a phone.
- Grid: `auto-fit, minmax(300px, 1fr)`.
- Header is sticky-free. The page is meant to be scrolled, not anchored.

---

## Why this aesthetic

The page is operational. It needs to be legible at a glance, not arresting at a glance.
Operational legibility is mostly typography and information density — both of which are quiet.
Color enters only when something needs attention. The serif lede is the one moment the page
permits itself to *talk* — and what it says is the difference between a dashboard and a document.

Translated to one sentence: **the design refuses chart junk because the work refuses theater.**
