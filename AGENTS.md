# AGENTS.md — AI Workspace Guide & Architecture Map

> **AI Operating & Maintenance Rule:**
> 1. **Read this file first** before scanning the repository so you know exact file paths, patterns, asset versions, and invariants immediately.
> 2. **Keep this file synchronized:** Whenever you add, remove, rename, or modify any page, section, asset, recipe, or config in this repository, **update the affected sections and the Recent Change Log in `AGENTS.md` in the same turn**.
> 3. Keep `AGENTS.md` concise and well under `24,000` bytes. Do **not** add `AGENTS.md` to `optimize.py`'s `PUBLIC_ROOT_FILES`.

---

## 1. Project & Hosting Identity

- **Owner:** Shaukat Aziz (`BS (Research)` Physics, IISc Bangalore, `2022–2026`)
- **Primary Domain:** `https://shaukataziz.vip`
- **Default Netlify URL:** `https://shaukataziz.netlify.app` (`main--shaukataziz.netlify.app`)
- **Netlify Site:** `shaukataziz` (Site ID: `02aaff51-e75b-4d15-9369-aa1320bd0223`)
- **Git Remote:** `origin` → `https://github.com/Shaukat-aziz/shaukat-aziz.github.io.git` (`main` branch auto-deploys via Netlify Git CD)
- **Build & Publish (`netlify.toml`):** `command = "python3 optimize.py"`, `publish = "dist"` (zero Node/npm/pip dependencies; Python 3 stdlib only; `dist/` and `.netlify/` are gitignored)
- **Contact:** `shaukataziz@atomicmail.io` · Telegram: `https://t.me/shaukatazizzz`
- **Asset Cache-Buster Version:** `?v=2.1.0`

---

## 2. Architecture & File Map

### Root Files
- `index.html` — Main single-page academic portfolio (`#home` hero + `.portrait-card-3d` + `.highlights-strip`, `#about` + Education accordion, `#research`, `#projects`, `#cv`, `.site-footer`, `#contactModal`, `#cvViewModal`).
- `404.html` — Physics-themed error page (`State |404⟩ Not Found`).
- `netlify.toml` — Line 1 MUST stay `"$schema" = "https://open-api.netlify.com/netlify.schema.json"`. Defines `[build]`, canonical `www.` → apex + `/notes|/projects|/blog|/favorites` `301` redirects, and security/cache `[[headers]]`.
- `optimize.py` — Stdlib-only static builder (`PUBLIC_DIRS = ("css", "js", "tabs", "small_files", "assets")`, `PUBLIC_ROOT_FILES = ("index.html", "404.html", "robots.txt", "sitemap.xml", "site.webmanifest")`). Minifies CSS, strips HTML comments, preserves `<script>/<style>/<pre>/<svg>`, and runs `audit_dist()` (using `unquote` for `%20` filenames) verifying all local `href`/`src` links resolve and no 0-byte files exist in `dist/`.
- `package.json` — Scripts: `build` (`python3 optimize.py`), `dev` (`python3 -m http.server 8080`).
- `robots.txt`, `sitemap.xml`, `site.webmanifest` — SEO and PWA metadata for `https://shaukataziz.vip`.
- `.gitignore` — Ignores `.netlify/`, `dist/`, `__pycache__/`, `*.pyc`, `.DS_Store`, `Thumbs.db`, `.env`, `*.backup`.

### `assets/`
- `assets/logo.svg` — Full geometric 3-orbital quantum atom + Dirac `Ψ` emblem (`viewBox="0 0 100 100"`).
- `assets/favicon.svg` — High-contrast circular cosmic favicon (`viewBox="0 0 64 64"`).
- Inline `<svg>` navbar/preloader/footer logos in `index.html`, `tabs/nav.html`, `tabs/nav.js`, and `404.html` use CSS variables (`var(--accent)`, `var(--accent-soft)`, `var(--accent-cyan)`, `var(--bg-1)`, `var(--text-primary)`) with unique `<linearGradient>` IDs per SVG (`preOrbGrad`, `navOrbGrad`, `footOrbGrad`, `tabNavOrbGrad`, `tabFootOrbGrad`, `errOrbGradA`).

### `css/`
- `css/style.css` — Editorial Academic Modernism stylesheet:
  - **6 CSS-Variable Themes:** `:root` (Obsidian Indigo `#6366f1`), `cyan`, `green`, `orange`, `red`, `light` (Editorial Light `#fafafa`). Never use `filter: hue-rotate(...)`.
  - **Typography:** `Plus Jakarta Sans` (headings), `Inter` (body), `JetBrains Mono` (kickers, tags, metadata).
  - **Layout:** Architectural dot-grid backdrop (`.background-elements`), `68px` fixed `<nav>` (`.nav-inner`), `.hero-section` + `.portrait-card-3d` + `.highlights-strip`, `.editorial-section` bands (`max-width: 1120px`), `.cv-banner`, `.section.tab-page-offset` for `/tabs/*.html`.

### `js/`
- `js/script.js` — `CV_PDF_FILENAME`, `setTheme(theme)` (persists `localStorage['site-theme']`, updates `<meta name="theme-color">`, dispatches `themechange`), `updateThemeToggleButtons`, `toggleLightTheme`, `toggleAccordion`, `toggleMenu`, `openContactModal`/`closeContactModal`, `openCVViewModal`/`closeCVViewModal`, `Escape` key handler, fast `#preloader` dismissal.
- `js/quantum-3d.js` — Self-contained dual-canvas (`#quantumCanvasBack`, `#quantumCanvasFront`) Z-occluded 3D Bloch sphere & orbital engine + `#quantumRig` pointer parallax + `#quantumFlipper` (`|0⟩ ↔ |1⟩`) click/button toggle. Reacts to `themechange`, pauses via `IntersectionObserver` & `visibilitychange`, honors `prefers-reduced-motion`.

### `small_files/`
- `small_files/shaukat.png` — Transparent cutout (`448x557` RGBA PNG) → Hero 3D portrait `|0⟩`.
- `small_files/shaukat.jpg` — Transparent cutout (`440x566` RGBA **PNG bytes** with `.jpg` extension — **never re-encode as JPEG**) → Hero 3D portrait `|1⟩`.
- `small_files/shaukat1.jpg` — Framed portrait (`JPEG`) → `#about` sidebar + OG/Twitter preview image.
- `small_files/Z Shaukat Aziz - Curriculum Vitae.pdf` — Local CV PDF (`126,860` bytes), served via `small_files/Z%20Shaukat%20Aziz%20-%20Curriculum%20Vitae.pdf`.

### `notes/`
- Intentionally empty directory preserved by 0-byte `notes/.gitkeep` (excluded from `dist/`).

### `tabs/`
- `tabs/nav.html` & `tabs/nav.js` — Shared subpage navbar, `#contactModal`, `#cvViewModal`, `.site-footer`, and active `aria-current="page"` highlighter; dynamically loads `../js/script.js?v=2.1.0`.
- `tabs/notes.html` — 5 course cards: `Quantum Computing (QT207)`, `Math Methods of Physics (PH205)` (`Notes Updating Soon` disabled badge), `Fundamentals of Astrophysics (PH217)`, `Quantum Cryptography & Communication (QT209)`, `QFT on QC (HE381)`. Course PDFs/books are hosted on Cloudflare R2 (`pub-12c622eb3e0d466d90604b9b34319099.r2.dev/content/`).
- `tabs/projects.html` — 3 project cards: `Quantum Simulation Project` (PH354), `Quantum Optics applied to Quantum qubits`, `Terahertz Quantum Sensing`.
- `tabs/blog.html` — Lazy iframe embedding `https://qphysix.blogspot.com/2025/06/quantum-computing.html`.
- `tabs/favorites.html` — Curated software & people:
  - **Open Source (10):** `Namida Player` (auto-fetches latest GitHub APK release), `ONLYOFFICE`, `Bitwarden`, `Tailscale`, `Brave Browser`, `ReviOS`, `Readest`, `Psiphon Pro`, `Keyguard`, `MJ PDF`.
  - **Closed Source (3):** `VSDC Free Video Editor`, `Reemo.io`, `PDFgear`.
  - **Favorite Person (1):** `Alexandra Elbakyan`.
- `tabs/djvu-viewer.html` — Sanitized `file` query param (`http:`/`https:` only) DJVU fallback viewer.

---

## 3. Fast-Edit Recipes

- **Add/Edit a Favorites Card (`tabs/favorites.html`):**
  Insert inside `.projects-grid` under the right `<h2>` (`Favorite Open Source Projects` / `Favorite Closed Source Projects` / `Favorite Person`) using `40x40` `loading="lazy" decoding="async"` icons and `target="_blank" rel="noopener noreferrer"` on every `.project-link`.
- **Replace the CV PDF:**
  Place new PDF in `small_files/` and update the URL-encoded path in 3 places: `index.html` (desktop nav + `#cv` Download PDF), `tabs/nav.html` (desktop nav), and `CV_PDF_FILENAME` in `js/script.js`.
- **Add a Project:**
  Add the `.project-card` in both `tabs/projects.html` and `#projects` in `index.html` (keeping `.project-tag`, `<h3>`, `<p>`, and `.project-links`).
- **Update CSS or JS:**
  Bump `?v=` consistently across `index.html`, `404.html`, `tabs/nav.js`, `tabs/notes.html`, `tabs/projects.html`, `tabs/blog.html`, and `tabs/favorites.html`.

---

## 4. Invariants & Verification Checklist

- **Always run `python optimize.py`** after edits — must exit `0` with `Audit PASSED`.
- **Never commit** `dist/` or `.netlify/`.
- **Never re-introduce** dice/coin-toss widgets, `filter: hue-rotate` theming, broken `../notes/mmop.pdf` links, `Logo.png` R2 links, or `optimizer@atomicmail.io`.
- Keep `shaukataziz@atomicmail.io` consistent across `index.html` and `tabs/nav.js`.

---

## 5. Recent Change Log

- **2026-12-07:** Added `AGENTS.md` workspace map & maintenance contract; updated `tabs/favorites.html` (replaced DuckDuckGo with Brave Browser, added Keyguard & MJ PDF under Open Source, added PDFgear under Closed Source).
- **2026-11-23:** Switched CV across `index.html`, `tabs/nav.html`, and `js/script.js` to local `small_files/Z Shaukat Aziz - Curriculum Vitae.pdf` (with `unquote` support in `optimize.py`); redesigned homepage to editorial academic aesthetic and removed dice & coin-toss widgets.
- **2026-11-20:** Migrated repo to Netlify (`shaukataziz.vip` / `shaukataziz.netlify.app`), purged `notes/` (kept `.gitkeep`), generated `assets/logo.svg` + `assets/favicon.svg`, added Z-occluded 3D stage (`js/quantum-3d.js`), and rewrote `optimize.py` to stdlib-only.
