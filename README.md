# Dilzat Azat · Personal Homepage

[![Deploy Jekyll site to Pages](https://github.com/DilzatAzat/DilzatAzat.github.io/actions/workflows/pages.yml/badge.svg)](https://github.com/DilzatAzat/DilzatAzat.github.io/actions/workflows/pages.yml)
[![Website](https://img.shields.io/badge/website-dilzat.com-3a6859)](https://dilzat.com/)

Personal homepage of **Dilzat Azat** ([dilzat.com](https://dilzat.com/)), built with a minimal, data-driven Jekyll setup and deployed via GitHub Actions to GitHub Pages.

## Structure

```text
_data/home.yml          Single source of truth for homepage content
_layouts/               Minimal HTML layouts (home, homepage)
_includes/              Head metadata, SEO / Open Graph / JSON-LD
_pages/                 Homepage (about.md -> /) and 404.md
assets/css/home.css     Warm editorial stylesheet with light/dark themes
assets/fonts/           Self-hosted Inter & Newsreader WOFF2 Latin fonts
images/home/            WebP portrait, project showcases, and theme-paired SVG/WebP marks
_config.yml             Jekyll configuration
CNAME                   Custom domain (dilzat.com)
```

## Updating Content

Edit [`_data/home.yml`](_data/home.yml) to update bio, interests, experience, projects, or education.

## Local Preview

```bash
bundle install
bundle exec jekyll serve --livereload --host 127.0.0.1
```

Or build production output:

```bash
JEKYLL_ENV=production bundle exec jekyll build
```
