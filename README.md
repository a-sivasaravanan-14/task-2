# Semantic Personal Portfolio Website

A multi-page personal portfolio template built with **HTML5**, **CSS3**, and **Vanilla JavaScript**, designed to demonstrate semantic HTML5 architecture, WCAG 2.2 AA accessibility practices, targeted ARIA implementation, responsive design, and technical SEO optimization.

> **Placeholder Content Policy:** All personal details (name `Jordan Taylor`, `hello@example.com`, `+1 (555) 010-0199`, educational placeholders, and sample project entries) are editable placeholders. No personal achievements, degrees, or external repository URLs have been fabricated.

## Reference Material

- Reference tutorial: [Semantic HTML Tags | HTML5 Semantic Elements Tutorial (`kX3TfdUqpuU`)](https://www.youtube.com/watch?v=kX3TfdUqpuU) (Dave Gray).
- Note: The video stream itself could not be watched directly in this environment; standard semantic HTML5 concepts covered by the tutorial (single `<h1>` per page, sequential headings, `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, `<footer>`, `<figure>`/`<figcaption>`, `<details>`/`<summary>`, `<time>`, minimizing generic `<div>` tags, and W3C validation) were verified and applied alongside all assignment requirements.

## Project Structure

```text
semantic-portfolio/
├── index.html                   # Home page (hero, profile figure, skills, featured projects)
├── about.html                   # About page (intro, education, skills, interests, achievements)
├── projects.html                # Projects page (independent <article> entries, filter bar, disclosures)
├── contact.html                 # Contact page (accessible validated form, <address>, demo notice)
├── css/
│   └── style.css                # Design tokens (CSS variables), responsive layouts, WCAG focus styles
├── js/
│   └── script.js                # Mobile nav toggle, project filters, subject prefill, form validation
├── assets/
│   └── images/
│       ├── favicon.svg
│       ├── profile-placeholder.svg
│       ├── project-semantic-docs.svg
│       ├── project-a11y-form.svg
│       └── project-task-board.svg
├── README.md                    # Project setup and overview
├── REQUIREMENTS-CHECKLIST.md    # Requirement-by-requirement verification table
└── TESTING-REPORT.md            # Observed W3C, headless Chrome E2E, and Lighthouse audit results
```

## Setup & Local Preview

No build tools, package managers, or frameworks are required.

1. Open a terminal inside the `semantic-portfolio/` directory.
2. Start any static HTTP server (recommended so query-string prefill and relative paths behave identically to production hosting):

   ```powershell
   python -m http.server 4173 --bind 127.0.0.1
   ```

   Or with Node.js:

   ```powershell
   npx serve .
   ```

3. Open `http://127.0.0.1:4173/index.html` in your browser.

## Customizing Placeholder Content

1. **Identity & Contact Info:** Replace `Jordan Taylor`, `hello@example.com`, `+1 (555) 010-0199`, and `City, Country` across `index.html`, `about.html`, `projects.html`, and `contact.html`.
2. **Profile & Project Visuals:** Replace the SVGs in `assets/images/` with optimized images and update their `alt`, `width`, `height`, and `<figcaption>` descriptions.
3. **Education, Achievements & Project Links:** Update the placeholder timeline items in `about.html` and add your verified GitHub/live demo links in `projects.html`.
4. **Contact Form Backend:** `contact.html` runs purely in the browser and explicitly informs visitors that no email is transmitted. To accept real submissions, connect `#contact-form` in `js/script.js` to an API endpoint or form backend before deploying.

## Quality & Audit Summary

- **W3C Nu HTML Validator:** `0` errors and `0` warnings across all 4 HTML pages.
- **Google Chrome Lighthouse (13.9.0):** `100` Accessibility, `100` Best Practices, and `100` SEO on all 4 pages (`Performance` `96`–`100`, `CLS 0`).
- **Interactive Browser Checks (Headless Chrome CDP):** `0` console errors, `0` broken images, `0` horizontal overflow at `320px`, `375px`, `430px`, `768px`, `1024px`, `1440px`, and `1920px`, verified skip link, Escape-dismissible mobile menu, project filters, accessible contact form validation, and persistent light/dark mode.

See [REQUIREMENTS-CHECKLIST.md](REQUIREMENTS-CHECKLIST.md) and [TESTING-REPORT.md](TESTING-REPORT.md) for full details.

---

## Internship Task 2 – Advanced CSS3 & Responsive Architecture

Reference tutorial: [CSS Custom Variables & Dark Mode | CSS Tutorial for Beginners (`K_M7D0PfOFM`)](https://youtu.be/K_M7D0PfOFM?si=cne2y9LG2CBGBBEK) (Dave Gray). Note: The video stream was not watched directly in this environment; its documented concepts (CSS custom properties and `prefers-color-scheme` dark mode) were applied alongside all Task 2 assignment specifications.

### CSS Grid Implementation
CSS Grid powers two-dimensional structural layouts in `css/style.css`:
- **Home Hero (`.hero-grid`):** Uses `grid-template-columns`, `grid-template-areas` (`"content"` / `"media"` on mobile -> `"content media"` on tablet/desktop), and `minmax(0, ...)` tracks.
- **Skills Overview (`.skills-grid`):** Fluid `repeat(auto-fit, minmax(min(100%, 250px), 1fr))` grid that automatically adapts column counts from 1 to 4 without overflow at `320px`.
- **Featured Projects & About Grids (`.projects-grid`, `.split-layout`, `.timeline-list`, `.two-col-grid`, `.achievements-grid`):** Progressive multi-column Grid tracks.
- **Projects Case Studies (`.projects-stack`, `.project-entry`):** `grid-template-areas` (`"media"` / `"content"` -> `"media content"`) for balanced two-column desktop case studies.
- **Contact & Footer (`.contact-grid`, `.footer-grid`):** Responsive Grid areas (`"brand"` / `"nav"` / `"contact"` on mobile -> 2-column spanned brand on tablet -> 3-column layout on desktop).

### Flexbox Implementation
Flexbox handles one-dimensional component alignment:
- **Header & Navigation (`.header-inner`, `.header-actions`, `.nav-list`):** Aligns brand mark, responsive navigation links, theme switcher, and mobile menu toggle.
- **Buttons, Tags & Actions (`.button-group`, `.tag-list`, `.filter-bar`, `.project-actions`, `.form-actions`):** Flexible wrapping, `gap` spacing, and consistent `>= 44px` (`2.75rem`) touch targets.
- **Card Internals (`.project-card`, `.project-body`, `.skill-card`):** `flex-direction: column` with `margin-top: auto` on bottom CTAs so cards align neatly inside equal-height Grid rows.

### Mobile-First Responsive Approach & Breakpoints
Base rules in `css/style.css` target narrow mobile viewports starting at `320px` (single-column stacks, full-width mobile buttons, hamburger menu drawer, `min(100% - 1.5rem, var(--container-width))` fluid container, and `clamp()` fluid typography), then progressively enhance via `min-width` media queries:
- `30.0625rem` (`481px+` — Large Mobile): Row button groups and expanded container gutters.
- `48rem` (`768px+` — Tablet): Horizontal primary navigation, 2-column Hero/Projects/About grids, and 2-column spanned Footer.
- `64rem` (`1024px+` — Laptop/Desktop): Full 2-column `.project-entry` case studies, `.timeline-list`, `.contact-grid`, and 3-column `.footer-grid`.
- `80rem` (`1280px+` — Large Desktop): Expanded `--container-width: 78rem` and generous section rhythm.

### CSS Custom Properties & Light/Dark Mode
- **Design System (`:root` & `[data-theme="dark"]`):** Centralizes colors, surfaces, borders, shadows, typography scales (`clamp()`), spacing scale, radii, transitions, and container width in `css/style.css`.
- **Theme Switcher (`#theme-toggle` + `js/script.js`):** Accessible pill button in the shared header displaying the active theme (`☀ Light` / `☾ Dark`), updating `aria-pressed` and `aria-label`, persisting choices in `localStorage` (`portfolio-theme`), and falling back to `window.matchMedia("(prefers-color-scheme: dark)")` when no saved preference exists.
- **Flash Prevention:** A tiny synchronous inline script in `<head>` on all four HTML pages applies `data-theme` before first paint so theme state persists seamlessly across page navigation without flashing.

### How to Test Responsiveness
1. Serve `semantic-portfolio/` over HTTP (`python -m http.server 4173 --bind 127.0.0.1`) and open `http://127.0.0.1:4173/index.html`.
2. Open Chrome DevTools Device Toolbar (`Ctrl+Shift+M`) and verify `320px`, `375px`, `430px`, `768px`, `1024px`, `1440px`, and `1920px` across all four pages.
3. Toggle the Light/Dark theme button in the header and navigate between `Home`, `About`, `Projects`, and `Contact` to confirm theme persistence, readability, and contrast.

### AeroShards WebGPU Background Integration
- **Vanilla JS Port (`js/aero-shards.js` + `js/aero-shaders.js` + `js/vendor/vgpu.js`):** Adapts the React Bits `<AeroShards />` WebGPU glass-ribbon background into a framework-free ES module backed by locally bundled `vgpu@0.6.0` browser exports and pre-compiled `ShaderSource v2` artifacts.
- **Theme-Aware & Accessible:** Renders inside `<div id="aero-shards-bg" class="aero-shards-bg" aria-hidden="true">` (`pointer-events: none`) behind translucent page sections and frosted cards, automatically switches between light (`lightMode: true`) and dark (`#896ABD` / `#A855F7`, `lightMode: false`) palettes when `data-theme` changes, respects `prefers-reduced-motion`, and degrades cleanly to `.aero-shards-fallback` when WebGPU is unavailable.


