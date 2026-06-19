# Haldani Naturals — Solar Website

Premium, animated, SEO-ready website for **Haldani Naturals**, a solar installation company serving all of Uttarakhand. Authorized Goldi Solar dealer (Adani Solar secondary).

Built as a **zero-dependency static site** (HTML + CSS + vanilla JS) — no build tools, opens in any browser, hosts anywhere.

---

## 📁 Structure
```
Solar/
├── index.html            # Home page (all sections)
├── css/styles.css        # Premium design system + components
├── js/main.js            # Nav, scroll-reveal, counters, FAQ, lead form → WhatsApp
├── 01-Brand-Strategy.md  # Full brand & website strategy
├── 02-Sitemap.md         # 67-page SEO sitemap (service × city)
├── 03-Content-Home.md    # Home page reference copy
└── README.md
```

---

## ▶️ Run it locally
No Node required. From the `Solar/` folder:

```bash
python3 -m http.server 8000
```
Then open **http://localhost:8000** in your browser.

(Or just double-click `index.html` — though the local server is recommended so links/fonts behave correctly.)

---

## ✏️ Fill in your real details (important)

**1. Phone & WhatsApp number** — open `js/main.js`, edit the `SITE` config at the top:
```js
const SITE = {
  whatsapp: "91XXXXXXXXXX",   // international format, no + or spaces, e.g. 919876543210
  phone:    "+91XXXXXXXXXX",
  ...
};
```
Also update the two `tel:+91XXXXXXXXXX` links and the footer email in `index.html`.

**2. Other placeholders** — search the project for these and replace:
| Placeholder | Where | What to add |
|---|---|---|
| `[Customer Name]` | testimonials in `index.html` | Real customer names |
| `data-count="500"` etc. | Stats section in `index.html` | Real # installs / MW / years |
| `+91 XXXXX XXXXX` | nav, footer, schema | Real phone |
| `hello@haldaninaturals.com` | footer, schema | Real email |
| `haldaninaturals.com` | `<link canonical>`, og tags | Real domain |

**3. Logo & images** — currently a ☀ emoji mark + CSS gradients/illustration (no photos). Drop real install photos / logo into a `public/` or `assets/` folder and swap in when ready.

---

## 🚀 Deploy (when ready)
Since it's static, the easiest options:
- **Netlify / Vercel / Cloudflare Pages** — drag-and-drop the `Solar` folder, or connect a Git repo.
- **Any shared hosting** — upload the files via FTP.

---

## 🗺️ What's built vs. next

**Built (Phase 1):**
- ✅ Premium animated Home page — hero, services, 7 differentiators, process, animated stats, brands (Goldi/Adani), testimonials, lead form → WhatsApp, FAQ (with schema), footer.
- ✅ SEO foundation: meta tags, Open Graph, `LocalBusiness` + `FAQPage` JSON-LD schema, semantic structure.
- ✅ Mobile responsive + reduced-motion support.
- ✅ Persistent WhatsApp + call floating buttons.

**Next phases (see `02-Sitemap.md`):**
- Phase 2 — Service pages (15) from a shared template.
- Phase 3 — Location pages (28) — Service × City for SEO domination.
- Phase 4 — Brand pages, blog, savings calculator, CRM-connected forms.

> Tip: for the 67-page scale, consider migrating to **Next.js or Astro** later (requires installing Node) so city/service pages can be generated programmatically instead of hand-copied.
