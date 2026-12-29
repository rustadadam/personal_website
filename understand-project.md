# Understand This Project

## Overview

Adam Rustad's personal site. It is one hand-authored page, `index.html`, rendered in the browser by the vendored dc-runtime (`public/support.js`). Vite's only job is to copy `index.html` and `public/` into `dist/` for Netlify.

## Where to look

| Path | Context |
|------|---------|
| `index.html` | The whole site. Every fact on the page (projects, papers, the path, links) lives in the `SITE` object at the top of its script, and the markup renders from it. Change content there, not in the markup. |
| `public/` | `support.js` (dc-runtime, do not edit), `favicon.svg`, and `assets/` (images and video). |
| `netlify/functions/github-stats.js` | Serverless function behind the "Total commits" stat. Needs a GitHub token in Netlify's environment. |
| `tools/` | Scripts that rebuild the background images and the campfire video. |
| [site-design.md](site-design.md) | Design rules, palette, motion, and the reasons behind them. Read before changing anything visual. |
| [code-review.md](code-review.md) | Review checklist and documentation rules. |
