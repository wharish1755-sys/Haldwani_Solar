# 07 — Prioritized Implementation Roadmap
### Haldani Naturals · Derived from the audit in `06-audit-report.md`

**Legend**
- **Effort:** XS (<30 min) · S (1–2 h) · M (½ day) · L (1–2 days) · XL (multi-day / ongoing)
- **Impact:** 🔴 Critical · 🟠 High · 🟡 Medium · ⚪ Low
- **Dep (dependency):** 🔓 I can do now · 🔑 needs your input/data

---

## 🥇 Priority 1 — Lead Generation
*Goal: turn the site from "looks done" into "captures & measures leads."*

| # | Item | Audit ref | Effort | Impact | Dep |
|---|---|---|---|---|---|
| 1.1 | Wire **real phone / WhatsApp / email** into `SITE` config + all `tel:`/`wa.me` links | C1 | XS | 🔴 | 🔑 |
| 1.2 | **Form backend** (Formspree/Netlify/CRM) — capture lead server-side *before* WhatsApp handoff + validation + thank-you state | C6 | M | 🟠 | 🔑 |
| 1.3 | **Analytics + conversion tracking** — GA4 + events on WhatsApp clicks, form sends, call taps; Meta/Google pixels for ads | C5 | M | 🟠 | 🔑 |
| 1.4 | **Sticky mobile CTA bar** ("Get Quote · Call") | M5 | S | 🟠 | 🔓 |
| 1.5 | **iOS input-zoom fix** (16px fields → fewer abandoned forms) | M1 | XS | 🟡 | 🔓 |
| 1.6 | **Lead magnets:** savings calculator + subsidy-eligibility checker (highest-intent capture) | M7 | L | 🟠 | 🔓 |
| 1.7 | Replace **fake stats/testimonials** with honest proof (trust → conversion) | C2 | S | 🟠 | 🔑 |
| 1.8 | **Privacy policy** (legally required to run ads / collect data) | C8 | S | 🟠 | 🔑 |

**Tier total:** ~3–4 focused days. **The 3 that unlock everything:** 1.1, 1.2, 1.3.

---

## 🥈 Priority 2 — SEO
*Goal: become crawlable, valid, and structurally dominant across Uttarakhand.*

| # | Item | Audit ref | Effort | Impact | Dep |
|---|---|---|---|---|---|
| 2.1 | **Fix invalid schema** → valid `LocalBusiness` + real NAP + geo | C3 | S | 🟠 | 🔑 (data) / 🔓 (structure) |
| 2.2 | **`robots.txt` + `sitemap.xml`** | C4 | S | 🟠 | 🔓 |
| 2.3 | **OG image + social preview tags** (also fixes blank WhatsApp shares) | C4 | S | 🟡 | 🔓 |
| 2.4 | **Correct canonical domain** via central config | M4 | S | 🟡 | 🔑 (domain) |
| 2.5 | **`BreadcrumbList` schema** on inner pages | M8 | S | 🟡 | 🔓 |
| 2.6 | **Complete the IA** — Contact page, Services hub, fix links pointing to `index.html` | C7 | M | 🟠 | 🔓 |
| 2.7 | **Build remaining 60+ pages** (service + Service×City) — the domination moat | C7 | XL | 🟠 | 🔓* |
| 2.8 | **Unique local content** per city/service page (avoid thin-duplicate penalty) | M3 | XL | 🟠 | 🔑 (local facts) |
| 2.9 | **Google Business Profile** setup + NAP consistency | C8 | S | 🟠 | 🔑 |
| 2.10 | **Blog/content engine** (subsidy/ROI keywords) | N2 | XL | 🟡 | 🔓 |

**Note (2.7):** *strongly recommend migrating to Astro/Next.js first* — turns 60 hand-built files into ~3 templates + a data file. Needs Node installed.

---

## 🥉 Priority 3 — Branding & Design
*Goal: close the gap to the Tesla/Apple premium bar.*

| # | Item | Audit ref | Effort | Impact | Dep |
|---|---|---|---|---|---|
| 3.1 | **Real photography** into hero/section placeholders (from `05-image-prompts.md`) | M2 | M | 🟠 | 🔑 (generate images) |
| 3.2 | **Lucide SVG icons** replacing emoji site-wide | M2 | M | 🟡 | 🔓 |
| 3.3 | **Logo + brand assets** integration | — | S | 🟠 | 🔑 |
| 3.4 | **Accessibility pass** — `<label>`s, aria on icons, contrast, skip-link | M6 | M | 🟡 | 🔓 |
| 3.5 | **Official Goldi/Adani partner logos** (once authorized) | N5 | S | 🟡 | 🔑 |
| 3.6 | **Microcopy & form success/error polish** | N10 | S | ⚪ | 🔓 |

---

## 🏅 Priority 4 — Performance
*Goal: protect speed / Core Web Vitals — especially before images land.*

| # | Item | Audit ref | Effort | Impact | Dep |
|---|---|---|---|---|---|
| 4.1 | **Image optimization pipeline** — WebP/AVIF + lazy-load conventions (set up *before* photos) | N7 | M | 🟠 | 🔓 |
| 4.2 | **Font subsetting + preload** (drop unused weights) | M9 | S | 🟡 | 🔓 |
| 4.3 | **Minify CSS/JS** for production | N7 | S | 🟡 | 🔓 |
| 4.4 | **CDN + cache headers** on deploy (Netlify/Vercel) | — | S | 🟡 | 🔓 |
| 4.5 | **`site.webmanifest` / PWA** + custom 404 | N4 | S | ⚪ | 🔓 |

---

## Recommended execution sequence

**⚡ Sprint 0 — Quick wins, shippable today (no data needed, ~½ day):**
`2.2` robots/sitemap · `2.3` OG tags · `2.5` breadcrumb schema · `1.4` sticky mobile CTA · `1.5` iOS fix · `4.2` fonts · `2.6` Contact + Services hub.
→ Moves Technical SEO & Mobile from 🔴/🟡 toward 🟢 immediately; clears 7 audit items.

**Sprint 1 — Lead machine (when data is provided):**
`1.1` contacts · `1.2` form backend · `1.3` analytics · `1.7` real stats · `1.8` privacy · `2.1` schema NAP · `2.9` GBP.

**Sprint 2 — Premium polish:**
`3.1` photos · `3.2` icons · `3.3` logo · `3.4` a11y · `4.1` image pipeline.

**Sprint 3 — Scale & dominate:**
Migrate to Astro/Next → `2.7` all pages · `2.8` local content · `1.6` calculator · `2.10` blog.

---

**Effort-to-impact sweet spot:** Sprint 0 is ~½ day, needs nothing from you, and clears 7 audit items — the highest-leverage starting point.

### Data needed to unlock Sprint 1
Phone / WhatsApp / email · real stats & testimonials · domain name · chosen form backend (Formspree/Netlify/CRM) · GA4 + pixel IDs · business address + privacy details.
