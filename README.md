# Freediving Zurich (`freedivingzurich.ch`)

Repository for the redesigned, mobile-friendly, and SEO-optimized **Freediving Zurich** Blogger website and interactive preview mockup.

## Repository Structure

```text
├── index.html                  # Interactive preview mockup (ready for GitHub Pages / WhatsApp sharing)
├── assets/
│   ├── FZ_Logo_Back_2000px.png # Official club logo ("Duck Dive Like a Pro", 2000x2000 transparent PNG)
│   ├── logo-360.png            # Optimized 360x360 header & favicon logo
│   ├── lake-zurich-bg.{avif,webp,jpg} # Lake Zurich rainbow & monofin duck dive homepage banner
│   ├── lake-zurich-hero.jpg    # Optimized aerial Lake Zurich platform photo (page background, DJI_0056.JPG)
│   └── og-share.jpg            # 1200x630 Open Graph preview image for WhatsApp / social sharing
└── blogger/
    ├── pages/about.html        # Redesigned About page (/p/about.html) markup & styles
    └── theme.xml               # Ready-to-import responsive Blogger v3 XML theme
```

---

## 1. Share the Mockup via WhatsApp (GitHub Pages)

1. Open **GitHub → `schuhu/freedivingzurich.ch` → Settings → Pages**.
2. Under **Build and deployment → Source**, choose **Deploy from a branch**.
3. Select branch **`main`** and folder **`/ (root)`**, then click **Save**.
4. Once built (usually 30–60 seconds), share the preview link in your club's WhatsApp group:

   **`https://schuhu.github.io/freedivingzurich.ch/`**

   - Includes Open Graph tags (`og-share.jpg`) so WhatsApp shows a rich link preview.
   - Automatically displays full-width without nested phone bezels when opened on a smartphone.

---

## 2. Deploy the New Theme to Blogger (`www.freedivingzurich.ch`)

1. **Backup your current theme first:**
   In Blogger → **Theme** → click the dropdown arrow next to **Customize** → **Back up** (Download XML).
2. **Disable Blogger's legacy mobile template (`?m=1`):**
   In Blogger → **Theme** → dropdown → **Mobile Settings** → select **Desktop** → **Save**.
   *(The new `blogger/theme.xml` is fully responsive, so `?m=1` is no longer needed and would otherwise break the mobile header menu.)*
3. **Upload `blogger/theme.xml`:**
   In Blogger → **Theme** → dropdown → **Restore** → upload `blogger/theme.xml`.
4. **Clean up `PageList1` navigation:**
   In Blogger → **Layout** → edit **Navigation (`PageList1`)** and remove `Neuer Post` from the top bar (a subtle `+ Training posten` link is now in the footer and sidebar with `rel="nofollow"`).

---

## 3. Recommended Content Fixes Checklist (Blogger Pages)

- **`/p/kurse.html` (Kontakt / Kurse):**
  - Fix Anna Schmitt's link (`href="mailto:"` → `href="mailto:annakarinaschmitt@gmail.com"`).
  - Fix Waldemar "Valdy" Bruderer's link (currently points to `mailto:simonefuhrmann@gmail.com` → `mailto:wbruderer@gmx.ch`).
- **`/p/foto-film.html`:** Fix typo `@freeedivingzurich` → `@freedivingzurich`.
- **`/p/about.html`:** Fix typo `"nicht komerziell"` → `"nicht kommerziell"`, update `http://www.cmas.org/apnoea` to `https://`.
- **`/p/trainings.html`:** Update `http://www.ruemlang.ch/...` to `https://` and align search description (currently mentions Glattbrugg) with active pools (Oerlikon & Rümlang).
- **`/p/rules-faq.html`:** Optionally wrap sections in `<div class="fz-accordion"><details><summary>...</summary><div class="fz-accordion-body">...</div></details></div>` to use the built-in accessible FAQ accordions.
- **Labels:** Consolidate the 106 old tags into 6–7 clean categories (`Oerlikon`, `Rümlang`, `Herrliberg`, `Pooltraining`, `Tiefentraining`, `Events`).
