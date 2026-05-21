# Agentic AI Security

A professional reference website on the security risks of autonomous AI agents, the emerging standards landscape, documented real-world incidents, and practical deployment guidance for organisations.

**Live site:** https://apomonosi.github.io/agentic/

---

## Purpose

This site was built to raise awareness of the risks associated with autonomous AI coding agents (Cursor, Claude Code, Codex, Replit, GitHub Copilot and similar tools), explain why a formal autonomy taxonomy is needed, and give IT teams, security professionals, and researchers practical tools to deploy AI agents safely — without banning a genuinely valuable technology.

The content is grounded in publicly documented incidents from 2025–2026 and the standards frameworks that emerged in response: NIST CAISI, OWASP Top 10 for Agentic Applications, Cloud Security Alliance MAESTRO/CBRA, and the Knight/Columbia autonomy taxonomy.

---

## Site Structure

```
/
├── index.html            Landing page — overview, stats, level summary, standards timeline
├── incidents.html        Documented real-world incidents (4 categories + LPE arsenal)
├── levels.html           L1–L5 autonomy taxonomy with full environment requirements
├── standards.html        Current and emerging standards landscape
├── recommendations.html  Practical deployment guidance, checklists, red lines
├── resources.html        Curated reference library
├── assets/
│   ├── css/style.css     Shared stylesheet — design tokens, components, responsive layout
│   └── js/main.js        Navigation, back-to-top, smooth scroll, read-time
└── .nojekyll             Disables Jekyll processing on GitHub Pages (serves raw HTML)
```

### Page Summaries

| Page | Content |
|------|---------|
| `index.html` | Hero with key statistics, problem statement, autonomy level overview table, standards development timeline, audience guide |
| `incidents.html` | 11+ documented incidents in 5 categories: destructive actions, data theft/exfiltration, confinement escape, autonomous exploitation, and the 2026 Linux LPE cluster (6 CVEs) |
| `levels.html` | L1–L5 definitions, environment requirement cards per level, full comparison matrix, three-axis risk model |
| `standards.html` | NIST CAISI, OWASP Agentic Top 10, CSA MAESTRO, Knight/Columbia framework; regulatory landscape; gaps in current standards |
| `recommendations.html` | Five immediate actions, non-negotiable red lines, L2/L3/L4 deployment checklists, governance model, tool-specific controls (VS Code, Cursor, Claude Code, multi-agent), incident response procedure |
| `resources.html` | 25+ curated references in six categories: standards bodies, frameworks, security research, incident tracking, vendor docs, security tools |

---

## Technical Choices

### Framework: Plain HTML/CSS/JS

The site uses no build framework. Each page is a self-contained HTML file referencing a shared stylesheet (`assets/css/style.css`) and a small vanilla JS file (`assets/js/main.js`).

**Rationale:**
- Deploys directly on GitHub Pages with no CI pipeline or build step
- Zero runtime dependencies — nothing to update, break, or audit
- All content is in plain HTML, readable and editable without tooling
- Can be migrated to Jekyll, Hugo, or Astro at any point without losing content

### GitHub Pages

The site is served as a **project site** under `https://apomonosi.github.io/agentic/`. This allows additional repositories/sites to coexist under the same GitHub account.

A `.nojekyll` file in the root prevents GitHub Pages from running Jekyll transformation, which speeds up deployments and avoids conflicts with the `assets/` directory naming.

### Design System

All visual tokens are defined as CSS custom properties in `assets/css/style.css` under `:root`. The colour system is **semantically meaningful** and must be preserved in any derivative work:

| Token | Hex | Meaning |
|-------|-----|---------|
| `--l1` | `#38C98A` | L1 — safe / acceptable |
| `--l2` | `#4FA8E8` | L2 — managed |
| `--l3` | `#E8B84A` | L3 — elevated / caution |
| `--l4` | `#E8704A` | L4 — high risk |
| `--l5` | `#E84A4A` | L5 — prohibitive / red line |

---

## GitHub Pages Setup

> The site files live in the root of `main`. GitHub Pages is configured to serve from `main / (root)`.

### First-time activation

1. Merge PR #1 (or whichever PR contains the site files) into `main`
2. Go to **Settings → Pages** in the repository
3. Under **Source**, select **Deploy from a branch**
4. Set **Branch** to `main` and folder to `/ (root)`
5. Click **Save**

The site will build and be live at `https://apomonosi.github.io/agentic/` within 1–2 minutes. Subsequent pushes to `main` trigger an automatic rebuild — no further configuration needed.

### Verifying the deployment

GitHub Actions will show a `pages build and deployment` workflow run under the **Actions** tab. When it shows a green checkmark the site is live.

---

## Local Development

No build step is required. Open any HTML file directly in a browser, or serve the root with any static file server:

```bash
# Python (built-in)
python3 -m http.server 8000

# Node (npx)
npx serve .

# VS Code: use the Live Server extension
```

The site uses Google Fonts (Inter, JetBrains Mono) loaded over a CDN. These will not render in a fully offline environment, but the site falls back gracefully to system fonts.

---

## Adding or Updating Content

### Editing an existing page

Each page is a standalone HTML file. Content sections are clearly commented (e.g. `<!-- CATEGORY 1 — DESTRUCTIVE ACTIONS -->`). Edit the relevant HTML directly.

### Adding a new incident

Copy an existing `<article class="incident-card ...">` block in `incidents.html` and update:
- The category class (`cat-destructive`, `cat-theft`, `cat-escape`, `cat-vuln`)
- The badge class and label
- The `h3` title, date, tool, body text, detail boxes, lesson, and source links

### Adding a new page

1. Copy the shell of any existing page (nav + footer are identical across all pages)
2. Add a link in the `<ul class="nav-links">` in every page's `<nav>` block
3. Add a link in every page's `<footer>` column

### Extending to a static site generator

If content volume grows, the site structure maps cleanly to Jekyll:
- HTML files → `_layouts/default.html` template + Markdown content files
- `<nav>` and `<footer>` → `_includes/nav.html` and `_includes/footer.html`
- `assets/css/style.css` → move to `assets/css/` (no change needed)

No content would need to be rewritten — only the templating structure would change.

---

## Content Basis

All incident descriptions are based on publicly reported, verifiable sources cited inline in `incidents.html`. Key reference frameworks:

- **Knight/Columbia** — Feng et al., "Levels of Autonomy for AI Agents", July 2025
- **OWASP Top 10 for Agentic Applications**, December 2025
- **Cloud Security Alliance CBRA + MAESTRO**, January 2026
- **NIST CAISI**, February 2026
- **Chhabra et al.**, arXiv:2510.23883 (updated February 2026)

Content reflects the documented state of incidents and standards as of **May 2026**.

---

## Non-Negotiable Design Positions

These are carried over from the original framework design and must be preserved in any derivative work:

- **The autonomy level colour system is semantically meaningful.** Do not reassign colours to different levels.
- **The root privilege red line is a non-negotiable boundary**, not a recommendation. It must not be softened in derivative content.
- **Autonomy level is distinct from risk level.** Risk = Autonomy × Action Domain × Data Sensitivity (CSA CBRA three-axis model). This must be preserved when extending the framework.
- **L5 is not deployable** in any organisational context as of 2026. It receives a "not deployable" verdict, not deployment guidance with caveats.
