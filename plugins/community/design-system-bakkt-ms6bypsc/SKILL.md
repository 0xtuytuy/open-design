# Design System — Bakkt

> Category: Fintech & Crypto
> Bakkt's institutional digital-asset brand — **rebuilt live from bakkt.com** (WordPress theme `bakkt`, `entry-CoEZEeLF.css`). Every value below is read from the shipped stylesheet and `@font-face` declarations, not from the earlier Figma handover (which mis-stated the canvas color and font names).

## 0. What changed vs. the old handover

The previous spec described a slate-`#020618` canvas and a font called "Boston". The live site tells a different story:

| Item | Old handover (wrong) | Live bakkt.com (correct) |
|---|---|---|
| Dark surface color | Slate 950 `#020618` | **Warm charcoal `#212121`** (`--color-black`) |
| Default (light) canvas | Neutron White `#F9F8F4` | **Glass `#F9F9F9`** (`--color-glass`) |
| Sans / UI font | "Boston" | **Booton** (`bootonTrial`) |
| Mono font | — (missing) | **ABC ROM Mono** (`abcRomMonoUnlicensedTrial`) |
| Display tracking | fixed `-4px` | proportional **`-0.04em`** |
| Slate ramp | "primary surface family" | **supporting** structured-UI palette |

Orange `#FF6900` and the Recital display serif were correct and carry forward.

## 1. Visual Theme & Atmosphere

Bakkt looks like a financial institution moving at crypto speed: **premium, editorial, institutional** with **modern fintech energy**. The strategic idea is the *"exchange of energy"* — value and momentum flowing between parties — expressed through horizontal orange stripe / ticker-tape motifs and high-contrast, motion-friendly layouts.

The **default canvas is light — `#F9F9F9` "glass"**, a barely-cool off-white that carries most of the site. Its counterpart is a **warm near-black charcoal `#212121`** — softer and warmer than a pure slate black — reserved for high-impact **sections** (hero moments, footers, feature bands), not the whole page. Against either surface, a single **vibrant orange `#FF6900`** does all the emotional work as the "energy" signal — used sparingly on primary actions, key data, and brand patterns.

Typography carries the sophistication: a high-contrast **Recital** serif for expressive display, a clean **Booton** sans for UI/body, and **ABC ROM Mono** for data/technical readouts (prices, tickers, code).

**Key characteristics**
- Light-first: glass off-white (`#F9F9F9`) is the default canvas; warm charcoal (`#212121`) is a sectional dark treatment. A true dual system that swaps `--color-bg`/`--color-fg` via `.dark`.
- One decisive accent: Bakkt Orange `#FF6900`, used sparingly (≤ ~10% of a composition).
- Three-family type system: Recital serif (display) · Booton sans (UI/body) · ABC ROM Mono (data).
- Signature horizontal orange stripe / ticker motion motif.
- Grid-driven layouts, generous whitespace, thin hairlines over heavy shadows.
- Fluid, viewport-scaled sizing (buttons, radii, logos all interpolate with `100vw`).

## 2. Color Palette & Roles

Colors are authored as **space-separated RGB channels** so they compose with alpha: `rgb(var(--color-orange) / .5)`.

### Core neutrals (the real canvas)
- **Glass `#F9F9F9`** (`--color-glass`, `249 249 249`): off-white — **default page canvas** (light) & primary text on dark.
- **Black `#212121`** (`--color-black`, `33 33 33`): warm charcoal — **sectional dark** surface (hero/footer/feature bands) & primary text on light.
- **White `#FFFFFF`** (`--color-white`): max-contrast light surface for elevated cards.
- **Content `#0C0A09`** (`--color-content`): near-black editorial ink for dense copy.

### Greys
- **Grey `#757575`** (`--color-grey`): muted / secondary body text.
- **Grey-dark `#585858`**: stronger muted text.
- **Grey-light `#ECEBEA`**: hairlines, dividers, subtle fills (default light border).

### Brand accent — Orange
- **Orange `#FF6900`** (`--color-orange`): the core accent — primary CTAs, key data, brand patterns.
- **Orange 400 `#FF8904`** (`--color-orange400`): hover / active / secondary emphasis.

### Support accents
- **Blue `#C6D7DD`** (`--color-blue`): soft cool wash / focus ring.
- **Red `#B4412D`** (`--color-red`): brand red for the occasional alert accent.

### Status
- **Error dark `#BD3323`** / **Error light `#FDF1F0`**.

### Slate ramp — *supporting* structured-UI palette
`slate50 #F8FAFC · slate200 #E2E8F0 · slate300 #CAD5E2 · slate400 #90A1B9 · slate600 #45556C · slate700 #314158 · slate800 #1D293D · slate950 #020618`.
Use these for data-dense UI chrome, borders and elevated dark containers — **not** as the main brand surface. `slate950 #020618` is the deepest elevated container, not the page background.

### Usage rules
- **One accent, used sparingly.** Orange is a signal, not a surface. Over ~10% orange → pull back.
- **Contrast pairing:** glass/white text on charcoal; charcoal/content text on glass/white.
- **Warm vs cool:** the brand neutrals (black/glass/grey) are the default; reach for the slate ramp only for structured data UI.
- **Depth from tone, not shadow:** stack charcoal → slate950 → slate800 and use hairlines.

## 3. Typography

### Families
- **Display — Recital** (serif): high-contrast editorial serif for headlines & brand statements. `--font-display`. Fallback `Georgia, "Times New Roman", serif`.
- **UI / Body — Booton** (sans): clean functional sans for subheads, body, UI. `--font-sans`. Fallback `Inter, -apple-system, system-ui, sans-serif`.
- **Data / Mono — ABC ROM Mono**: technical readouts, prices, tickers, code. `--font-mono`. Fallback `ui-monospace, "SF Mono", Menlo, monospace`.

### Display scale (Recital)
| Token | Size | Line-height |
|---|---|---|
| `--text-lg`  | 20px | 1.25 |
| `--text-xl`  | 24px | 1.25 |
| `--text-2xl` | 32px | 1.15 |
| `--text-3xl` | 48px | 1.15 |
| `--text-4xl` | 64px | 1.00 |

### Tracking — proportional, a signature
Large Recital headlines use markedly negative **em-based** tracking: `--tracking-tighter: -0.04em` on display, `--tracking-tight: -0.02em` on mid sizes. Booton body sits at normal; small-caps / labels may open up to `--tracking-wide: 0.02em`. Do not loosen big serif headlines.

- Headlines: Recital, tight leading (1.0–1.25) + negative em tracking.
- Body/UI: Booton, comfortable leading (1.4–1.6).
- Data: ABC ROM Mono for numeric/ticker content.
- Never set long body copy in Recital.

## 4. Layout & Spacing

- **Grid-first**, expose structure with thin rules over boxes; generous whitespace between sections.
- **Spacing scale (px):** 0·2·4·8·12·16·20·24·32·48·64·80 (`--spacing-0…11`).
- **Radii:** `--border-radius-sm/md: 8px`, `--border-radius-lg: 16px` (all scale fluidly with viewport on the live site).
- **Fluid sizing** is a system trait — controls, logos and radii interpolate across breakpoints with `calc(... + (100vw - N))`.
- Prefer flat surfaces with `1px` `--color-border` hairlines / tonal shifts over shadows.

## 5. Components

- **Buttons:** pill CTAs and sharp rectangular buttons coexist; sizes are fluid (`--size-button`, `--size-buttonLg`, `--size-buttonChip`). Primary CTA = Orange `#FF6900`; secondary = charcoal/slate outline or fill.
- **Cards / containers:** flat, thin-bordered, tonal; minimal shadow.
- **Data viz:** neutral base, a single orange highlight for the number that matters; clean lines; numeric labels in ABC ROM Mono.
- **Icons:** thin-line geometric.

## 6. Signature Motifs

- **Orange energy stripes:** repeating horizontal orange lines (data-flow / ticker) — the hero graphic element. Section accents or backgrounds, never behind body text.
- **Motion:** smooth, precise, ticker-tape-like horizontal movement (NYSE-inspired); fluid transitions over bouncy ones.

## 7. Do / Don't

- ✅ Glass `#F9F9F9` as the default canvas (charcoal `#212121` for sectional dark bands), one confident orange accent, Recital headline over Booton body, mono for data.
- ✅ Tight negative **em** tracking on big Recital headlines.
- ✅ Grid alignment + whitespace + fluid sizing.
- ❌ Slate `#020618` as the page background (it's an elevated container, not the canvas).
- ❌ Multiple competing accent colors, or orange as a large fill.
- ❌ Recital for long body copy or loose tracking on display type.
- ❌ Heavy drop shadows / skeuomorphism.

## Provenance

Formalized by Open Design from candidate f4abc767-7eec-4bc7-9869-2ec9af547178.
