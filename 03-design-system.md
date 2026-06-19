# 04 — Design System
### Haldani Naturals · "Solar Premium"
**Aesthetic:** Tesla Energy (dark, cinematic, engineered) × Apple (restraint, whitespace, type) × Modern SaaS (clean components, crisp interaction).

> This is the single source of truth. Every token here maps 1:1 to a CSS variable in `css/styles.css`. A live visual reference is in `styleguide.html`.

---

## 0. Design Principles

1. **Restraint is premium.** Generous whitespace, few colors, one accent. If in doubt, remove.
2. **Gold is a spotlight, not a flood.** Solar gold highlights *one* thing per view — the action you want taken.
3. **Dark = authority, Light = clarity.** Alternate dark "hero/conviction" sections with light "explanation" sections for rhythm.
4. **Motion has manners.** Animations are quiet, quick, and purposeful — they guide attention, never perform.
5. **Trust is a visual property.** Badges, warranties, and proof are designed in, not bolted on.
6. **Mobile is the primary canvas.** Most Uttarakhand solar traffic is mobile-first; design there first.

---

## 1. Colors

### Brand core
| Token | Hex | Use |
|---|---|---|
| `--navy-900` | `#0A1A2F` | Primary dark surfaces, hero, footer, primary text |
| `--navy-800` | `#0F2240` | Gradient partner for navy-900 |
| `--navy-700` | `#16304F` | Raised dark elements, avatars |
| `--gold-500` | `#F5A623` | **Primary accent / CTA** (ties to Goldi Solar) |
| `--gold-400` | `#FFB938` | Gradient highlight, hover |
| `--gold-600` | `#D98C08` | Gold text on light (AA contrast) |
| `--emerald-500` | `#1FA971` | "Naturals" accent, success, secondary brand |
| `--emerald-400` | `#2BC488` | Live dots, ticks on dark |

### Neutrals
| Token | Hex | Use |
|---|---|---|
| `--bg` | `#F8FAFC` | Page background (light sections) |
| `--surface` | `#FFFFFF` | Cards, forms |
| `--ink-900` | `#0A1A2F` | Headings / primary text |
| `--ink-700` | `#2B3A4F` | Body text |
| `--ink-500` | `#5B6B80` | Muted / captions |
| `--line` | `#E6EBF2` | Borders, dividers (light) |
| `--line-dark` | `rgba(255,255,255,.12)` | Borders on dark |

### Usage rules
- **60 / 30 / 10:** 60% neutral (bg/surface), 30% navy, 10% gold. Gold never exceeds ~10% of a view.
- **One primary CTA color** — gold. Secondary actions are ghost/outline, never a second bright color.
- **Gradients:** only two sanctioned — gold (`100deg, gold-500→gold-400`) and navy (`160deg, navy-900→navy-800`). No rainbow gradients.
- **Contrast:** body text ≥ 4.5:1, large text ≥ 3:1 (WCAG AA). Gold text on white uses `--gold-600`, never `--gold-500`.

---

## 2. Typography

| Role | Family | Token |
|---|---|---|
| Headings | **Sora** (geometric, premium-modern) | `--font-head` |
| Body / UI | **Inter** (clean, legible) | `--font-body` |

### Type scale (fluid, `clamp()`)
| Element | Size | Weight | Tracking | Line-height |
|---|---|---|---|---|
| H1 | `clamp(2.4rem, 5.2vw, 4.1rem)` | 700 | −0.02em | 1.12 |
| H2 | `clamp(1.9rem, 3.6vw, 2.9rem)` | 700 | −0.02em | 1.12 |
| H3 | `clamp(1.2rem, 2vw, 1.45rem)` | 700 | −0.02em | 1.15 |
| Body L | 1.08–1.25rem | 400 | 0 | 1.65 |
| Body | 1rem | 400 | 0 | 1.65 |
| Small / caption | 0.85–0.92rem | 400–500 | 0 | 1.5 |
| Eyebrow | 0.8rem | 600 | **0.16em** | uppercase |

### Rules
- **Headlines tight, body loose.** Negative tracking on headings; comfortable 1.65 line-height on body.
- **Measure:** body copy max ~70ch; section intros max ~720px.
- **One emphasis device:** the gold gradient `.text-grad` on a single keyword phrase per headline. Never bold + color + underline together.
- **Eyebrows** label every section (uppercase, gold-600, letter-spaced) — the SaaS signature.

---

## 3. Spacing

Base unit **4px**. Use the scale; avoid arbitrary values.

| Step | px | Typical use |
|---|---|---|
| 1 | 4 | icon gaps, tight inline |
| 2 | 8 | chip padding, small gaps |
| 3 | 12 | button gaps, form field gaps |
| 4 | 16 | base padding |
| 5 | 24 | container side padding, card inner |
| 6 | 32 | card padding |
| 7 | 48 | grid gaps (large) |
| 8 | 56–64 | section-head margin |
| 9 | `clamp(64px,9vw,120px)` | **section vertical padding** |

- **Container:** max-width `1180px`, side padding `24px`.
- **Grid gaps:** 22px default cards; 40–50px between major columns.
- **Section rhythm:** every `.section` uses the fluid vertical padding token — consistent vertical music across the page.

---

## 4. Buttons

| Variant | Class | Use |
|---|---|---|
| Primary | `.btn .btn-primary` | The one main action (gold gradient, navy text, gold shadow) |
| Ghost | `.btn .btn-ghost` | Secondary on dark (glass, white border) |
| Dark | `.btn .btn-dark` | Action on light backgrounds |
| WhatsApp | `.btn .btn-wa` | WhatsApp-specific (#25D366) |
| Large | add `.btn-lg` | Hero / primary CTAs |

### Anatomy
- Shape: **fully rounded pill** (`border-radius: 100px`).
- Padding: `14px 26px` (lg: `17px 34px`).
- Type: Sora 600, ~0.98rem.
- Icon gap: 0.55rem; trailing `→` for forward actions.

### States & motion
- **Hover:** lift `translateY(-3px)` + deepen shadow, 0.25s ease.
- **Active:** `scale(0.97)` — tactile press.
- **Focus:** visible ring (gold) for keyboard users — never remove outline without replacement.
- **One primary per view.** Multiple gold buttons compete and dilute conversion.

---

## 5. Cards

**Base:** `.card` — white surface, `--line` border, `--radius` (16px), soft `--shadow-sm`.

- **Hover:** `translateY(-6px)`, shadow deepens to `--shadow`, border tints gold (0.4 alpha). 0.35s ease.
- **Icon tile:** 54px, radius 14px, soft gold gradient fill, ~1.5rem glyph.
- **Anatomy order:** icon → H3 → 1–2 line description → optional `.link` ("Learn more →" with arrow that slides on hover).
- **Variants:**
  - `.brand-card` — larger radius (28px), more padding, for Goldi/Adani.
  - `.t-card` — testimonial: stars → quote → avatar + name + city tag.
  - `.benefit` — on dark: number tile + title + caption, subtle glass fill.

### Card rules
- Consistent internal padding (30px), consistent corner radius family.
- Max one elevated/hover state at a time; don't stack shadows.
- Imagery (when added): top-aligned, 16:9 or 4:3, radius matches card top.

---

## 6. Icons

- **Style:** single-line / minimal, 2px stroke feel. For production use **Lucide** (or Phosphor) — consistent geometric set matching Sora.
- **Current build** uses emoji glyphs (☀️🏢🏭🔧📄🛡️) as fast placeholders — **replace with Lucide SVGs** for an award-level finish.
- **Sizing:** 20px inline, 24px in buttons, ~1.5rem (24px) in 54px icon tiles.
- **Color:** inherit text color, or gold-600 on light / gold-400 on dark for accent icons. One stroke weight across the whole site.
- **Don't:** mix filled + outline + emoji in the same context; don't use multicolor stock icons.

### Recommended icon mapping (Lucide)
| Meaning | Icon |
|---|---|
| Residential | `home` |
| Commercial | `building-2` |
| Industrial | `factory` |
| EPC | `wrench` / `hard-hat` |
| Subsidy/Docs | `file-check` |
| Maintenance | `shield-check` |
| Savings | `trending-down` / `indian-rupee` |
| Net metering | `gauge` |

---

## 7. Animations

**Philosophy:** quiet, quick, purposeful. Standard easing `cubic-bezier(.22,.61,.36,1)` (`--ease`).

| Animation | Spec | Where |
|---|---|---|
| **Scroll reveal** | opacity 0→1 + `translateY(28px)→0`, 0.7s, staggered via `data-delay` (0.08s steps) | sections, cards |
| **Count-up stats** | easeOutCubic over 1.6s, triggered at 60% in view | stats band |
| **Button hover** | lift 3px + shadow, 0.25s | all buttons |
| **Card hover** | lift 6px + border tint, 0.35s | cards |
| **Hero sun glow** | float 28px loop, 9s ease-in-out | hero |
| **Cities marquee** | infinite linear translateX, 26s | under hero |
| **WhatsApp pulse** | expanding ring, 2.2s loop | floating button |
| **FAQ accordion** | max-height ease, 0.4s; "+"→"×" 0.3s rotate | FAQ |
| **Nav scroll** | bg blur + shrink height, 0.35s | navbar |

### Motion rules
- **Durations:** micro-interactions 0.2–0.35s; entrances 0.6–0.8s; ambient loops 9–26s.
- **Trigger once:** reveals unobserve after firing — no replay flicker.
- **Stagger, don't swarm:** max 3-step delay so groups feel choreographed, not slow.
- **Respect users:** `@media (prefers-reduced-motion: reduce)` disables all animation and shows content immediately. **Mandatory.**
- **No layout-shifting animation** above the fold (protects CLS / SEO).

---

## 8. Mobile Design Rules

**Mobile-first.** Breakpoints: `≤720px` (phone), `≤980px` (tablet), `>980px` (desktop).

### Layout
- Single-column below 720px; all multi-col grids (`grid-3`, `steps`, `stats`, `t-grid`, `brands`) collapse to 1.
- Container side padding stays 24px; never let content touch edges.
- Hero: `min-height` releases on mobile (no forced 100vh), CTAs stack full-width.

### Navigation
- Desktop links + inline CTA **hidden** ≤720px; replaced by a **burger → full-screen overlay menu** (navy, large Sora links, primary CTA at bottom).
- Body scroll locks while menu open.

### Touch & ergonomics
- **Tap targets ≥ 44×44px** (buttons, nav, FAQ rows, floaties).
- Primary CTAs go **full-width** on phone.
- **Persistent floating WhatsApp + Call** buttons (bottom-right, 56px) — the mobile conversion anchor. Always reachable.
- Forms: 16px input font (prevents iOS zoom), large 14px padding, native selects.

### Performance (mobile SEO)
- System-light: no heavy framework, fonts preconnected + `display=swap`.
- Animations GPU-friendly (transform/opacity only).
- Images (when added): responsive, lazy-loaded, modern formats (WebP/AVIF).
- Target Lighthouse mobile 90+ across Performance/SEO/Accessibility.

---

## Appendix · Elevation, Radius, Forms

**Radius:** `--radius-sm` 10px (inputs) · `--radius` 16px (cards) · `--radius-lg` 28px (feature/brand cards) · 100px (pills).

**Shadows:** `--shadow-sm` (resting) · `--shadow` (hover) · `--shadow-lg` (CTA band) · `--shadow-gold` (primary button). Never stack; one elevation per element.

**Forms:** dark glass fields on the CTA band — `rgba(255,255,255,.06)` fill, white text, gold focus border, 12px radius. Labels via placeholder + select prompts. Submit = full-width primary. Errors (to add): emerald for valid, soft red `#e5484d` for invalid, with helper text.

**Accessibility checklist:** AA contrast · visible focus rings · reduced-motion support · semantic landmarks · 44px targets · alt text on real images · labelled form controls.
