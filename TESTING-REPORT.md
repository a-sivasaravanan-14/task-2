# Testing and Audit Report

This report documents the actual, observed test results executed after the final Task 2 code edits to `semantic-portfolio/`. No scores or behaviors have been estimated or fabricated.

## 1. W3C Nu HTML Validator

Executed against the official W3C Nu HTML Checker (`https://validator.w3.org/nu/?out=json`) via HTTPS POST (`text/html; charset=utf-8`) after all Task 2 HTML updates:

| Page | Valid Response | Errors | Warnings |
| :--- | :--- | :--- | :--- |
| `index.html` | Yes | 0 | 0 |
| `about.html` | Yes | 0 | 0 |
| `projects.html` | Yes | 0 | 0 |
| `contact.html` | Yes | 0 | 0 |

## 2. Google Chrome Lighthouse Audits (Post-Task 2)

Executed with Chrome Lighthouse (`13.9.0`) against `http://127.0.0.1:4173` using headless Google Chrome (`--headless=new`):

| Page | Performance | Accessibility | Best Practices | SEO | FCP | LCP | CLS | TBT |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `index.html` | **96** | **100** | **100** | **100** | 1.0 s | 1.2 s | 0 | 230 ms |
| `about.html` | **100** | **100** | **100** | **100** | 1.0 s | 1.0 s | 0 | 40 ms |
| `projects.html` | **99** | **100** | **100** | **100** | 1.3 s | 1.5 s | 0 | 120 ms |
| `contact.html` | **100** | **100** | **100** | **100** | 1.0 s | 1.0 s | 0 | 20 ms |

## 3. Responsive Viewport & Horizontal Overflow Matrix (Headless Chrome CDP)

Verified `document.documentElement.scrollWidth <= window.innerWidth` across all 4 pages at every required viewport width:

| Page | 320px | 375px | 430px | 768px | 1024px | 1440px | 1920px |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `index.html` | Pass | Pass | Pass | Pass | Pass | Pass | Pass |
| `about.html` | Pass | Pass | Pass | Pass | Pass | Pass | Pass |
| `projects.html` | Pass | Pass | Pass | Pass | Pass | Pass | Pass |
| `contact.html` | Pass | Pass | Pass | Pass | Pass | Pass | Pass |

- **320px Header Alignment (`index.html`):** Verified `.brand` and `.header-actions` (`.theme-toggle` + `.nav-toggle`) remain on the same top row (`sameRow: true`) and fit within `320px` (`fitsWidth: true`).

## 4. Light / Dark Mode & Contrast Verification (Headless Chrome CDP)

- **System Preference Fallback (`prefers-color-scheme: dark` with empty `localStorage`):** `data-theme="dark"`, `aria-pressed="true"`, `aria-label="Theme: Dark, switch to light mode"`, visible indicator `"Dark"`.
- **Toggle & Cross-Page Persistence:** Clicking `#theme-toggle` sets `data-theme="dark"` and stores `"dark"` in `localStorage.getItem("portfolio-theme")`; navigating sequentially to `index.html`, `about.html`, `projects.html`, and `contact.html` preserved `data-theme="dark"` on every page.
- **Measured Dark Mode Contrast Ratios (via `getComputedStyle` relative luminance):**
  - `index.html`: `h1` **17.19:1**, `.lead` **12.68:1**, `.eyebrow` **10.12:1**, `.nav-link[aria-current="page"]` **11.29:1**, `.theme-toggle` **11.29:1**, `.btn-primary` **8.79:1**, `.btn-secondary` **14.88:1**, `.btn-ghost` **11.29:1**, `.card h3` **14.88:1**, `footer a` **11.87:1**.
  - `contact.html`: `.demo-notice` **14.88:1**, `.field-hint` **10.98:1**, `.card h3` **8.59:1**, `.btn-ghost` **9.78:1**, `footer a` **11.87:1**.

## 5. Functional & Accessibility Regression Checks (Headless Chrome CDP)

- **Console & Runtime:** `0` console errors and `0` runtime exceptions.
- **Images:** All images on `index.html` (3), `about.html` (1), and `projects.html` (3) loaded with `complete === true` and `naturalWidth > 0`.
- **Mobile Navigation (`375px`):** `.nav-toggle` updated `aria-expanded` from `"false"` to `"true"`, displayed `#primary-navigation`, and pressing `Escape` closed the menu (`aria-expanded="false"`) and returned focus to `.nav-toggle`.
- **Projects Filter (`projects.html`):** Filtering by `Vanilla JS` displayed `2` matching `<article>` entries.
- **Contact Form (`contact.html`):** Empty submit flagged `4` invalid fields (`aria-invalid="true"`), and valid submit displayed the polite `#form-status` live confirmation.

## 6. AeroShards WebGPU Background Verification (Headless Chrome CDP)

- **WebGPU Enabled (`--enable-unsafe-webgpu`):** `0` console errors, `<canvas class="aero-shards-canvas">` mounted cleanly inside `#aero-shards-bg` (`743x426` on default viewport), `hasFallback: false`.
- **Fallback Mode (`--disable-gpu`):** `0` console errors, gracefully activated `.aero-shards-fallback` CSS ambient background without layout shift.

## 7. Testing Limitations & Scope Notes

- Automated browser, viewport, contrast, and Lighthouse checks were executed in headless Google Chrome via CDP and Lighthouse CLI (`13.9.0`). Live manual screen-reader listening (NVDA / JAWS / VoiceOver) and the WAVE browser extension were not run in this CLI environment.
