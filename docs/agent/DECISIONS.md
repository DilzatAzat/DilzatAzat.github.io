# Architecture Decisions

## 2026-09-08

- **Retain Jekyll:** The site remains on its existing Jekyll/Academic Pages architecture. A migration requires explicit approval.
- **Learn as a collection:** Learning content uses the existing `_learning` collection and `/learn/:path/` permalink convention, with layouts and data kept separate from unrelated collections.
- **Data-driven course navigation:** Course/module ordering belongs in `_data/python_course.yml`; lesson pages remain independently reviewable.
- **Local progress only:** Any lesson progress feature must be browser-local and must not introduce accounts, analytics requirements, or secrets.
- **Deployment boundary:** Autonomous work may build and review locally, but must not publish, push, or deploy.
- **Content originality:** Learning material must be concise, technically accurate, and original; copyrighted textbook prose is out of scope.

## 2026-12-24 – 2026-12-25 (Homepage Redesign & Hardening)

- **Minimal Jekyll personal homepage:** Retired the legacy AcademicPages template and `_learning/` courses per explicit user request while retaining Jekyll and GitHub Pages (`dilzat.com`).
- **Single-source English data:** `_data/home.yml` drives all homepage content in English; `_layouts/home.html`, `_layouts/homepage.html`, `_includes/head.html`, `_includes/seo.html`, and `assets/css/home.css` form the entire presentation layer.
- **Self-hosted fonts & zero external render-blocking requests:** Inter (variable `400 500`) and Newsreader (normal `500`, italic `400`) Latin WOFF2 files are served locally from `assets/fonts/`.
- **Minimal plugin footprint:** Removed unused `jekyll-feed` and `jemoji` gems so no empty `feed.xml` is emitted.
