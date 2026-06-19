# 06 — UX / SEO / CRO Audit Report
### Haldani Naturals · Senior UX + Local SEO + Conversion Rate Optimization review

**Scope:** all 5 live pages (`index.html`, `about.html`, `services/residential-solar.html`, `solar-dehradun.html`, `styleguide.html`) + `css/styles.css`, `js/main.js`.
**Status:** Report only — no changes made. Findings are grounded in the actual code, not assumptions.

---

## Executive summary
The **foundation is strong** — clean IA logic, conversion-aware layouts, semantic HTML, schema attempts, responsive design, and reduced-motion support. But the site is **not launch-ready**, and the blockers are mostly *content/configuration*, not design. The single biggest theme: **the site looks finished but cannot actually generate or measure a lead yet** — every contact point is a placeholder, there's no tracking, and trust-critical numbers are fabricated.

### Scorecard
| # | Area | Rating | One-line verdict |
|---|---|---|---|
| 1 | Information Architecture | 🟡 6/10 | Logic is sound; 5 of 67 pages exist, many links dead-end to `index.html` |
| 2 | User Experience | 🟢 7/10 | Premium structure; undercut by emoji/placeholder art |
| 3 | Conversion Flow | 🟡 5/10 | Well-placed CTAs, but a single fragile WhatsApp path |
| 4 | Mobile Experience | 🟢 7/10 | Solid responsive; iOS input-zoom bug + no sticky CTA bar |
| 5 | Local SEO | 🔴 4/10 | Invalid schema, placeholder NAP, only 1 city page |
| 6 | Technical SEO | 🔴 4/10 | No sitemap/robots, invalid schema type, no OG image |
| 7 | Content Quality | 🟡 5/10 | Good copy, but fake stats/testimonials + cross-page duplication |
| 8 | Trust Building | 🟡 5/10 | Right elements, all currently placeholders; no privacy policy |
| 9 | Lead Generation | 🔴 4/10 | Dead contact details, no capture/CRM, no analytics |
| 10 | Performance | 🟢 8/10 | Fast static base; fragile once real images land |

---

## 🔴 CRITICAL ISSUES (fix before any public launch or ads)

**C1 — Every contact point is a placeholder → zero leads possible.** *(Lead Gen)*
28 instances of `XXXXX` phone and WhatsApp `91XXXXXXXXXX` across all pages. Every CTA, floating button, `tel:` link, and the lead form currently goes nowhere. **The site cannot convert a single lead in its current state.**
→ Fix: set the real number in `js/main.js` `SITE` config + all `tel:` links + footer email.

**C2 — Fabricated statistics & fake testimonials are live.** *(Content / Trust / Legal)*
16 invented counters ("500+ homes," "5 MW+," "150+ in Dehradun," "4.9 rating") and 12 `[Customer Name]` testimonials. Publishing unverifiable claims is a **trust risk and violates Google/Meta ad policies** (can get ad accounts suspended).
→ Fix: replace with real figures, or remove the stats band / use honest qualitative claims until data exists.

**C3 — Invalid LocalBusiness schema.** *(Technical / Local SEO)*
`"@type":"SolarInstallationCompany"` (used 3×) **is not a real schema.org type** — Google silently ignores the entire block, so there is *no* local rich-result benefit. Compounded by placeholder phone, no street address, no geo-coordinates.
→ Fix: use a valid type (`LocalBusiness`, or `HomeAndConstructionBusiness` / `Electrician`) + real NAP + `geo`.

**C4 — No technical-SEO foundation.** *(Technical SEO)*
Missing `robots.txt`, `sitemap.xml`, custom `404.html`, and `og:image` (none anywhere). For a project whose #1 goal is *SEO domination*, crawlers have no sitemap to follow, and **every WhatsApp/social share renders with no preview image** — ironic given the WhatsApp-first strategy.

**C5 — Zero analytics or conversion tracking.** *(CRO / Lead Gen)*
No GA4, no Meta/Google pixel, no event tracking on WhatsApp clicks or form sends. None of the five stated goals can be measured, and paid campaigns can't be optimized. **Flying completely blind.**

**C6 — Fragile single conversion mechanism.** *(Conversion / Lead Gen)*
The lead form only `window.open`s a WhatsApp deep-link. Problems: (a) on desktop without WhatsApp it fails; (b) if the user doesn't tap "send" in WhatsApp, **the lead is lost with no server-side capture**; (c) no validation feedback, no thank-you state, no email/CRM fallback.
→ Fix: add a real form backend (Formspree / Netlify Forms / CRM) capturing the lead *before* the WhatsApp handoff.

**C7 — Broken/misleading internal links & thin IA.** *(IA)*
Only 5 of 67 planned pages exist. Footer links for Haldwani, Rishikesh, Haridwar, Rudrapur, Kashipur and several services **all point to `index.html`** — users expect a city/service page and land on the homepage. There is also **no Contact page and no Services hub** (nav "Services" is just an on-page anchor).

**C8 — No privacy policy / no real business address.** *(Trust / Legal / Local SEO)*
Personal data (name, phone) is collected with no privacy policy — legally required and **mandatory to run Google/Meta ads**. No physical address breaks Google Business Profile NAP consistency (the #1 local-ranking factor).

---

## 🟡 MEDIUM PRIORITY ISSUES

**M1 — iOS zoom-on-focus.** *(Mobile)* Form inputs are `font-size: .96rem` (~15.4px); Safari auto-zooms any field under 16px. Bump to `16px`.

**M2 — Emoji icons & emoji/gradient image placeholders undercut "premium."** *(UX / Trust)* The biggest visual gap to the Tesla/Apple bar. Swap to **Lucide SVG icons** (already mapped in `03-design-system.md`) and the **real photography** (prompts in `05-image-prompts.md`).

**M3 — Cross-page duplicate content.** *(Content / SEO)* Brand cards, process steps, FAQ answers, and CTA copy repeat verbatim across pages. Fine at 5 pages — **a duplicate-content liability at 67**. City/service pages need genuinely unique local body copy.

**M4 — Hardcoded canonical domain.** *(Technical SEO)* All canonicals point to `https://www.haldaninaturals.com/…`. If the live domain differs (or non-www), canonicals misfire and can de-index pages.

**M5 — No sticky mobile CTA bar.** *(CRO / Mobile)* Floating WhatsApp/call buttons are good, but a persistent bottom "Get Free Quote · Call" bar measurably lifts mobile conversion for service businesses.

**M6 — Accessibility gaps.** *(UX / A11y)* Form fields use placeholder-as-label (no `<label>`); meaningful emoji icons lack `aria-label`/alt; muted text contrast is borderline; no skip-to-content link. (Reduced-motion handling is already done well ✅.)

**M7 — Missing the promised lead magnets.** *(Lead Gen)* The sitemap promises a **savings calculator** and **subsidy-eligibility checker** — the two highest-intent capture tools — but neither is built.

**M8 — No `BreadcrumbList` schema.** *(Technical SEO)* Visual breadcrumbs exist but aren't marked up, missing breadcrumb rich results.

**M9 — Render-blocking fonts.** *(Performance)* Sora (5 weights) + Inter (3 weights) block render. Subset to weights actually used and `preload` the primary font.

---

## 🟢 NICE-TO-HAVE IMPROVEMENTS

- **N1** — Swap emoji → Lucide icon set site-wide.
- **N2** — Build the blog/content engine (per `02-Sitemap.md`) for topical authority + subsidy-keyword capture.
- **N3** — `Review` / `AggregateRating` schema once real reviews exist (star snippets).
- **N4** — Custom 404 page + `site.webmanifest` (PWA installability).
- **N5** — Partner/credential logo strip (Goldi/Adani official logos — *once authorized*).
- **N6** — Interactive savings calculator as a hero feature.
- **N7** — Minify CSS/JS; set up WebP/AVIF + lazy-loading conventions *now*, before images land.
- **N8** — Optional Hindi version with `hreflang` for broader Uttarakhand reach.
- **N9** — Lightweight exit-intent or scroll-depth WhatsApp nudge (use sparingly).
- **N10** — Microcopy polish on form success/error states.

---

## Recommended fix order
1. **Make it real & legal** (C1, C2, C8) — numbers, honest stats, privacy policy.
2. **Make it findable & valid** (C3, C4, M4, M8) — schema, sitemap, robots, canonicals, OG image.
3. **Make it capture & measure** (C5, C6, M7) — form backend, analytics, lead magnets.
4. **Fix the IA truth** (C7) — Contact page, Services hub, stop links pointing to `index.html`.
5. **Premium polish** (M2, M1, M5, M6) — real icons/photos, iOS fix, sticky CTA, a11y.

---

## Headline takeaway
The design and structure are genuinely strong — but **C1 (dead contact details), C2 (fake data), and C5 (no tracking)** mean the site currently looks like a premium business that *cannot receive, verify, or measure a single customer.* Those three are the difference between a portfolio piece and a lead machine.

---

### Items I can fix now without real business data (placeholders only where unavoidable)
C3 schema type · C4 robots/sitemap/OG/404 · M1 iOS input fix · M4 canonical via config · M5 sticky mobile CTA · M6 a11y labels · M8 breadcrumb schema · M9 font loading · N7 perf conventions.

### Items that need your input first
C1 phone/WhatsApp/email · C2 real stats & testimonials · C6 chosen form backend (Formspree/Netlify/CRM) · C5 GA4/pixel IDs · C8 business address + privacy details · domain name (for canonicals/sitemap).
