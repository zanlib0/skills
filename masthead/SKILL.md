---
name: masthead
description: Encodes the Masthead design system's contract — token vocabulary, sealed-box rule, and the caller-vs-system gap-handling protocol. Use when CLAUDE.md says the project uses Masthead, when an HTML file links masthead.min.css, when the user references "Masthead" or its classes (.stamp-button, .paper-card, .press-masthead, .cancel-stamp, .form-field, .data-table, .toc-row, .text-link, .tick-box, .toggle-switch), or when HTML uses data-accent / data-theme attributes from the gem set (ruby, carnelian, amber, citrine, peridot, emerald, malachite, turquoise, sapphire, lapis, amethyst, tourmaline).
---

# Masthead

Masthead is a small, opinionated **letterpress** design system: cool rag paper, blue-black ink, twelve gemstone accents, hairline rules. This skill encodes the contract so caller projects don't drift off it. Full spec lives at https://raw.githubusercontent.com/zanlib0/masthead/master/DESIGN.md — fetch only when this snapshot isn't enough (see "When to fetch DESIGN.md" at the end).

## Before you write code

Read enough of the consumer project to be consistent:
- Grep one HTML file for the current `data-theme` / `data-accent` — match them.
- Confirm `masthead.min.css` is linked.
- Skim existing class usage — don't introduce parallel or competing patterns.

If the project's `CLAUDE.md` declares defaults, honour them. Never silently override an attribute already set in HTML.

If `masthead.min.css` is linked but the project's `CLAUDE.md` lacks a Masthead block, mention this once and offer to add the following — don't auto-edit:

```markdown
## Design system

This project uses Masthead. For any frontend work, invoke the `masthead`
skill — it carries the token contract and the hard rules. Defaults:
`data-theme="light"`, `data-accent="lapis"`.
```

## The sealed-box rule (§1 — most-violated invariant)

A component is a sealed box. It owns how it looks and how its own parts are arranged inside it. It never owns where it sits.

| System owns (intrinsic) | Caller owns (extrinsic) |
| --- | --- |
| padding, border, radius, own height | margin, position in parent |
| colour, background, type, state | width / max-width as layout constraint |
| `display` / `gap` arranging its own sub-elements | `gap` between sibling components |
| `:hover`, `:active`, `:focus-visible`, `:disabled` | grid/flex placement, breakpoints, page rhythm |

What "margin" forbids: **outer / layout margin on a component root or `>` child.** Intrinsic spacing — padding, internal `gap`, sub-glyph `margin` on `::before` / `::after` (e.g. the `0.4em` dot on `.press-masthead::before`, the `0.15em` arrow on `.text-link.-reference::after`) — is allowed and expected. Refuse layout, and every component is trustworthy everywhere.

## Public token contract (§2)

Caller-layer CSS (most of what you'll write in consumer projects) may read the **wider public surface**. Components stick to semantic aliases. Never hard-code hex.

**Twelve gem accents** — set via `data-accent="<name>"`. Re-declarable on any subtree; the accent surface recomputes per element, so a subtree `data-accent` fully retints from that node down:

```
ruby      carnelian  amber     citrine
peridot   emerald    malachite turquoise
sapphire  lapis      amethyst  tourmaline
```

**Theme** — `data-theme="light" | "dark"`. Also re-declarable on subtrees.

**Semantic aliases (always safe; remap by theme):**
- Surfaces: `--paper`, `--paper-sunk`, `--paper-edge`
- Text: `--ink` (primary) / `--ink-2` (secondary) / `--ink-3` (faint)
- Rules: `--rule` / `--rule-soft` / `--rule-strong` (firmest stroke — *never* pure ink)
- Accent: `--accent` (marks, text, edges), `--accent-solid` (filled controls), `--accent-on` (label knocked out of `--accent-solid`), `--accent-tint` / `-soft` / `-deep`
- Status: `--ok` (emerald 500), `--warn` (amber 500), `--err` (ruby 500), `--info` (sapphire 500). Use these — never reach for generic green/yellow/red.

**Wider public surface callers may read (intentional public API):**
- Raw ramps: `--gem-<name>-50..900`, `--paper-50..900`, `--ink-50..900`, `--accent-50..900`
- Spacing ruler: `--space-1..24` (6px step at the 24px reference root; scales with reader font-size)
- Radii: `--radius-1` (1px), `--radius-2` (2px). That's the ceiling.
- Rule weights: `--rule-1`, `--rule-2`, `--rule-3`
- Type scale: `--text-2xs`, `--text-xs`, `--text-sm`, `--text-ms`, `--text-subhead`, `--text-base`, `--text-h4`, `--text-lede`, `--text-h3`, `--text-h2`, `--text-display`. Plus opt-in responsive `--display-1/2/3` (`clamp()`).
- Families: the three font-family custom properties

## Typography invariants (§3)

- **Three families, rationed strictly:**
  - **EB Garamond (serif)** — body, prose, the whole `h1`–`h4` heading ladder, the `h5` all-caps subtitle, *and* every catalogue / table / form / footer label. Old-style figures by default in prose.
  - **League Spartan (display)** — only `.stamp-button`, `.cancel-stamp`, `h6` / `.t-eyebrow`. Nothing else.
  - **IBM Plex Mono** — code, tabular data, serials.
- **`h1`–`h4`** are serif, sentence case, descending the scale. **`h5`** is the accented serif all-caps subtitle. **`h6`** is the last-resort League Spartan eyebrow.
- **Decouple tag from size** with `.t-display`, `.t-heading`, `.t-subhead`, `.t-body`, `.t-lede`, `.t-eyebrow` when the document semantics need an `h2` but the visual role is something else.
- **Sentence case** for prose and headings; **UPPERCASE tracked** for chrome only.
- **Weights pulled down:** regular 400 / medium 460 / semibold 520 / bold 600. Garamond never above 600. Only `.stamp-button` gets League Spartan 700.
- **`font-synthesis: none`** — never fake a weight. Don't oblique, don't fake small-caps.
- **Cap-trim system rule:** every UPPERCASE context (serif or display) uses `text-box: trim-both cap alphabetic` with symmetric `--space-*` padding. Inline contexts (`.text-link.-runninghead`, `.toc-row` meta, `.paper-card` foot, `blockquote cite`) are intentionally not trimmed.
- **Numeric features rule:** if you set `font-variant-numeric`, also set `font-feature-settings` explicitly. Otherwise the body's inherited `--feat-serif` `"onum"` wins and defeats your `lnum`/`tnum`.
- **No emoji.** Unicode ornaments only: `❦ ❧ ✦ § ¶ №`. Em dashes, curly quotes, Oxford comma.

## Component anatomy

Class names alone are not enough — the **nesting structure matters**. Use these snippets as the canonical shapes. Do not invent nesting; do not promote children to a different element; do not add wrappers Masthead doesn't show here.

### `.stamp-button`

```html
<!-- secondary (default) -->
<button class="stamp-button">Subscribe</button>

<!-- primary (-accent) — may carry a leading <svg class="icon"> -->
<button class="stamp-button -accent">
  <svg class="icon" viewBox="0 0 24 24" fill="none" stroke="currentColor"
       stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round">
    <!-- icon paths; uses currentColor -->
  </svg>
  Buy a licence
</button>

<!-- tertiary (no frame) -->
<button class="stamp-button -ghost">Read more</button>

<!-- size variants -->
<button class="stamp-button -small">Export</button>
<button class="stamp-button -large -accent">Get started</button>

<!-- states -->
<button class="stamp-button" disabled>Unavailable</button>
<button class="stamp-button" aria-pressed="true">Toggle on</button>
<button class="stamp-button" aria-disabled="true">Spent but tab-focusable</button>
```

Children: only optional `<svg class="icon">` and the text label. No wrapping `<span>`.

### `.form-field`

```html
<div class="form-field">
  <label class="label" for="email">Email address</label>
  <input class="input" id="email" type="email" placeholder="you@example.com">
</div>

<!-- mail-order entry box -->
<div class="form-field -boxed">
  <label class="label" for="cat">Catalogue №</label>
  <input class="input" id="cat" type="text">
</div>
```

Children are exactly two: `> .label` and `> .input`. The label is serif all-caps, tracked, cap-trimmed (handled by Masthead — don't pre-uppercase the text).

### `.paper-card`

```html
<article class="paper-card">
  <div class="title">Tuesday's Press</div>
  <div class="body">Set in EB Garamond. The card is paper.</div>
  <div class="foot">Optional footer line</div>
</article>

<!-- variants — drop -stack-1 / -stack-2 / -framed onto the root -->
<article class="paper-card -stack-2">
  <div class="title">Heavy pile</div>
  <div class="body">Sparingly. Never a whole grid of -stack-2.</div>
</article>
```

Children: `> .title`, `> .body`, optional `> .foot`. The title is a `<div>`, not an `<h*>` — caller decides whether to set heading semantics by replacing the tag (e.g. `<h2 class="title">`).

### `.data-table`

```html
<table class="data-table -numeric">
  <thead>
    <tr><th>City</th><th>Index</th><th>Reading</th></tr>
  </thead>
  <tbody>
    <tr><td>Reykjavík</td><td>14</td><td>Good</td></tr>
    <tr><td>Jakarta</td><td>171</td><td>Poor</td></tr>
  </tbody>
</table>
```

`-numeric` enables tabular lining figures in cells. Heads are serif all-caps (cap-trimmed) — don't pre-uppercase the markup.

### `.toc-row`

```html
<div class="toc-row">
  <span>On the Composition of Small Apps</span>
  <span class="leader"></span>
  <span class="meta">3 min</span>
</div>
```

Three spans in this exact order: label, empty `.leader` (renders the dot trail), `.meta` (right-side label). The meta is reading-time or section pager — **never** a page number; this is an *article-contents* row.

### `.press-masthead`

```html
<header class="press-masthead">
  <a class="title" href="#">tianlou press</a>
  <nav class="nav">
    <a href="#" aria-current="page">inventory</a>
    <a href="#">compose</a>
    <a href="#">archive</a>
  </nav>
</header>
```

Two children: `> .title` (the lowercase italic serif name) and `> .nav` (the link row). Accent dot appears automatically before `a[aria-current="page"]`. Hairline beneath the bar is part of the component — don't add `<hr>`.

### `.cancel-stamp`

```html
<span class="cancel-stamp">Cancelled</span>

<!-- retint per stamp, or via any ancestor's data-accent -->
<span class="cancel-stamp" data-accent="emerald">Paid</span>
<span class="cancel-stamp" data-accent="amber">Draft</span>
```

A single span. No children. No wrapping `<div>`. Position it via caller-layer CSS (the seal is the only thing that lifts off the page on its own, but where it sits is the caller's call).

### `.text-link`

```html
<a class="text-link" href="#">a default link</a>
<a class="text-link -reference" href="#">a reference</a>      <!-- italic + ↗ arrow -->
<a class="text-link -runninghead" href="#">Chapter II</a>     <!-- serif all-caps, tracked -->
```

A bare anchor. No internal wrappers; the `↗` on `-reference` is generated content.

### `.tick-box`

```html
<!-- caller wraps the input in <label>; the inline whitespace is the gap -->
<label><input class="tick-box" type="checkbox"> Set in EB Garamond</label>
<label><input class="tick-box" type="checkbox" checked> Already ticked</label>
<label><input class="tick-box" type="checkbox" disabled> Out of stock</label>

<!-- accent tick (one accent per surface — §7) -->
<label><input class="tick-box -accent" type="checkbox" checked> Subscribe</label>
```

The class goes on a bare `<input type="checkbox">` — no children, no inner span. The two ink strokes that draw on `:checked` are `::before` / `::after`. Caller supplies the `<label>` wrapper and label text; the natural inline whitespace handles the gap. Variant: `-accent`.

### `.toggle-switch`

```html
<label class="toggle-switch"><input type="checkbox"></label>
<label class="toggle-switch"><input type="checkbox" checked></label>
<label class="toggle-switch"><input type="checkbox" disabled></label>
```

The class goes on the `<label>`; its single child is a bare `<input type="checkbox">`. The italic serif "off" / "on" position labels and the sliding pip are generated content — **don't add text or spans for them**. State is the input's `:checked` / `:disabled`.

### `<kbd>`

```html
Press <kbd>Esc</kbd> to dismiss, or <kbd>/</kbd> to search.
<kbd>⌘</kbd> + <kbd>K</kbd>
```

A bare HTML `<kbd>` element — no Masthead class. It's a flat key legend printed into the sheet: hairline cell on recessed paper, mono, **no glossy 3D keycap** (a raised cap would be a fourth depth cue outside the three §6 sanctions). One key per `<kbd>`; the `+` separators and any grouping between keys are caller-owned.

### Type roles & primitives

Apply as classes on any element — no required nesting.

```html
<!-- type voices: tag-independent visual roles -->
<h2 class="t-display">…</h2>        <!-- also .t-heading .t-subhead .t-body
                                          .t-lede .t-eyebrow .t-mono
                                          .t-meta .t-tabular -->

<!-- rules / dividers / ornaments -->
<hr class="rule">                    <!-- .rule .rule-thick .rule-double -->
<div class="fleuron-divider"><span class="mark">❦</span></div>
<span class="ornament">❦ ❧ ✦ § ¶ №</span>

<!-- the only helper -->
<span class="_sr-only">Hidden but read by AT</span>
```

## Hard don'ts (§7)

These are the rules that get broken by default. Refuse on first ask; see "Override path" in the gap protocol below for the override-on-insistence behaviour.

- ❌ Outer/layout `margin`, `width`, or `position` on a component root or `>` child. Intrinsic padding, internal `gap`, sub-glyph `::before` / `::after` margins are fine.
- ❌ Gloss / sheen gradients, bevels, glassmorphism, Material elevation, ambient soft floats. Depth only via the three sanctioned cues (stacked-paper card lift, inked-strike bloom, affixed-plate lift).
- ❌ Generic blue / red / green. Status uses `--ok` / `--warn` / `--err` / `--info` (gems with intent).
- ❌ Status badges as a component. Use a `.cancel-stamp` or plain text.
- ❌ Hard-coded hex colours.
- ❌ Emoji as icons. Drop caps as a system feature. Pill buttons. Radii > 2px (the two exceptions are baked into `.stamp-button` and `.cancel-stamp` only).
- ❌ Cream backgrounds. Pure / OLED black. Jet-black 2–3px strokes.
- ❌ Faked font weights. Garamond above 600. League Spartan outside its ration (`.stamp-button`, `.cancel-stamp`, `h6` / `.t-eyebrow`). Faux small-caps.
- ❌ Hard-coded `px` / `pt` font sizes or spacing. Use the rem `--text-*` and `--space-*` tokens. `px` is for hairlines only; `em` for sub-glyph nudges.
- ❌ Decoration that doesn't earn its place.

## Setup (§9)

```html
<!doctype html>
<html data-theme="light" data-accent="lapis">
  <head>
    <meta charset="utf-8">
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/zanlib0/masthead/dist/masthead.min.css">
  </head>
  <body>
    <!-- ... -->
  </body>
</html>
```

Either attribute can be re-declared on any subtree. If no `data-accent` is set, **ruby** is the intended fallback.

**Quick reference:**
- Primary CTA: `<button class="stamp-button -accent">`
- Secondary CTA: `<button class="stamp-button">`
- Quiet / tertiary: `<button class="stamp-button -ghost">`
- Status: `.cancel-stamp` or text — never a badge
- Spacing / margins / grids are **the caller's**, in caller-layer CSS. The system ships none.

**Ready-to-use prompt shapes (from §9):**
- *Devblog article:* `.press-masthead` + `.t-display` title + `DRAFT` `.cancel-stamp` + `.toc-row` contents + `.t-body` body + `.fleuron-divider` between sections + `.text-link.-reference` for citations. Long-form spacing lives in caller `.prose`-style CSS.
- *Settings panel:* `.paper-card` (flat) + `.form-field` rows + `.stamp-button.-accent` primary + `.-ghost` cancel. No card elevation.
- *Reskin a surface:* drop `data-accent="emerald"` on the wrapper — change nothing else.

## Gap-handling protocol

When the consumer project needs something Masthead doesn't ship, classify into one of four buckets. **Default is bucket 1.**

### Bucket 1 — Caller's job (default)

Custom components, page-specific UI, layout, any "I want a sidebar / modal / toast / date-picker / accordion" shape that isn't on the §4 deferred list, isn't anti-system, isn't a system-level hole. **Write caller-layer CSS using Masthead tokens** (`--space-*`, `--ink`, `--rule-strong`, `--accent`, the gem ramps, `--text-*`). No issue. No apology.

Masthead is a design system, not a component library. Defaulting to "caller writes it using tokens" is correct most of the time.

### Bucket 2 — Anti-system (§7)

Refuse by default. Name the rule. Propose the Masthead-native alternative.

Worked example:

> **User:** "Make this button pill-shaped."
>
> **You:** "Pill buttons are anti-system per Masthead §7 — radius is capped at 2px (the two exceptions are the stamp's hand-cut edge and the cancel-stamp's ~6px corners). The Masthead-native CTA is `<button class="stamp-button -accent">`. Want me to use that instead?
>
> If you really need a pill, say so explicitly and I'll write it as caller-layer CSS with a comment flagging the departure."

**Override path:** if the user *explicitly insists* (e.g. "no, I really need the pill"), implement in caller-layer CSS with this comment above the off-contract rule:

```css
/* off-contract per Masthead §7: <reason>. Requested explicitly by user. */
.custom-pill { border-radius: 9999px; /* ... */ }
```

Searchable, stable phrase: `grep -rn "off-contract per Masthead"` finds every departure.

### Bucket 3 — Deferred (§4)

Already tracked in DESIGN.md; ~90% likely to ship eventually:

- drop cap (per-article editorial, not a primitive)
- instrument gauge
- `.text-link.-folio`, `.text-link.-manicule`
- Press Ornaments tier (cartouche, ticket / perforation, vertical-type, serial, microtype)

Write caller-layer CSS using tokens. **Note the §4 entry to the user** so they know it's slated. **Don't file** — already tracked in DESIGN.md itself.

### Bucket 4 — System-level gap

Real hole in the *system itself*, not a custom-component wishlist. The bar is high. Examples that qualify:

- A missing / broken semantic alias (e.g. "there's no token for X state surface").
- The token contract demonstrably fails (e.g. `--accent-on` doesn't actually clear AA against `--accent-solid` for some gem).
- A contradiction between two stated rules.
- A missing primitive (token, scale step) that blocks caller-layer work entirely.

For bucket 4 only: write caller CSS to unblock *and* propose to file an issue:

> "This looks like a system-level gap, not just a custom-component need: \<one-line justification\>. Want me to file an issue against `zanlib0/masthead`? [y/n]"

On yes, use `gh issue create` against `zanlib0/masthead` with this template:

```markdown
## Use case
[1-2 sentences: what was being built in the consumer project,
what was needed]

## Why caller-layer didn't suffice
[1-2 sentences: why this is a system-level gap, not a custom-component
need. E.g. "the public token contract has no semantic alias for X" or
"§3 cap-trim and §3 numeric-features contradict when both apply"]

## Proposed location
§[N] — [tokens / type / components / layout / depth / rules]

## Sketch
[Proposed token name + value, OR component RSCSS skeleton, OR rule
wording. Minimal — enough to triage, not to implement.]

---
Filed by Claude from a consumer project via the `masthead` skill.
```

Try labels `gap` + section tag (`tokens` / `type` / `components` / `rules`). If `gh` rejects because the labels don't exist on the repo, file unlabelled and proceed — labelling on triage is fine.

### Bucket-classification ambiguity

When uncertain between bucket 1 (caller's job) and bucket 4 (system gap), **default to bucket 1**. Write caller CSS using tokens; don't propose a filing. The bar for bucket 4 is deliberately high — if the same gap recurs across multiple consumer projects, it'll surface again, and that recurrence is the real signal worth filing on.

## When to fetch DESIGN.md

Snapshot above is the everyday surface. Fetch the full DESIGN.md at https://raw.githubusercontent.com/zanlib0/masthead/master/DESIGN.md when:

- User asks for rationale ("why is X like Y?", "what does Y solve?").
- User asks for a shipped component's full API beyond the one-liner here.
- A claimed rule needs verification and isn't covered by this snapshot.
- Bucket-classification ambiguity needs deeper context (e.g. "is this really a §2 token gap or a §4 layout concern?").

Don't fetch for: routine token usage, setup, anything already covered above.
