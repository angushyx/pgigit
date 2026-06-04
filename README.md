# git-demo-pgi

A tiny demo repo for a live Git / GitOps talk.

- `index.html` — starts as a plain **hello world** page.
- `welcome.html` — the polished **"Welcome to Taiwan, PGI!"** page (the "after" state).
- `.github/workflows/deploy.yml` — runs **Build → Test → Deploy** automatically on every `git push`, and publishes to GitHub Pages.

The point of the demo: change one file, `git push`, and the whole pipeline runs by itself — no manual deploy.

See `DEMO_GUIDE.md` for step-by-step instructions (中文).
