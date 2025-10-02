
# SecuraFAITH-AI Mobile Prototype

This folder contains a minimal, mobile-optimized GitHub Pages site:

- `index.html` — splash → links to `login.html`
- `login.html` — captures Name & Church; saves to `localStorage`; routes to `dashboard.html`
- `dashboard.html` — reads stored values and displays them in the header
- `.nojekyll` — ensures GitHub Pages serves files as-is (no Jekyll processing)

## Hosting Options

**A) Project site (recommended)**
1. Create **public** repo named `mobile-prototype`.
2. Add these files at the **repo root**.
3. Settings → Pages → Source: *Deploy from a branch* → `main` + `/`.
4. Visit: https://<your-username>.github.io/mobile-prototype/

**B) Subfolder in your user site**
1. In your repo `kymfeltus-oss.github.io`, create folder `mobile-prototype/`.
2. Put these files inside that folder.
3. Commit to the branch used by Pages (usually `main`).
4. Visit: https://kymfeltus-oss.github.io/mobile-prototype/
