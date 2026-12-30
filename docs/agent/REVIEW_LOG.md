# Review Log

## 2026-09-08 - Harness setup

- Added repository operating rules, stop conditions, persistent state files, and the `nightly-site-builder` skill.
- Confirmed pre-existing uncommitted Learn/site changes are recorded as a known problem and were not overwritten.
- Build verification for the harness is pending; run the normal Jekyll build before the next implementation task.

## 2026-09-08 - Verification

- `quick_validate.py .codex/skills/nightly-site-builder` passed.
- `bundle exec jekyll build` failed in the pre-existing `assets/css/main.scss` change: missing Sass import `layout/learning`.
- Per stop conditions, no attempt was made to overwrite or repair the overlapping user Learn implementation; the failure is recorded in `STATE.md` for the architecture audit.

## 2026-09-08 - Verification rerun

- The current tree included the previously missing user-created `_sass/layout/_learning.scss` and `assets/js/learning.js` files.
- `bundle exec jekyll build` then passed successfully (Jekyll 3.9.0); only environment warnings were emitted.
- The harness remains limited to setup; the next recommended roadmap task is P0-1.

## 2026-09-09 - Architecture audit and course IA

- Confirmed the site remains Academic Pages/Jekyll with `_learning` as an output collection at `/learn/:path/`; existing collections, GitHub Pages configuration, and Learn navigation remain intact.
- Replaced the 64-entry provisional curriculum with a data-driven 25-lesson structure across Modules 0-6. The three existing routes remain `/learn/python/course-guide/`, `/learn/python/variables/`, and `/learn/python/lists/`.
- Updated lesson numbering metadata and replaced progress-count hardcoding with `site.data.python_course.total_lessons` plus a DOM-derived JS fallback.
- Verification: YAML count check reported `25` configured and `25` listed lessons; `node --check assets/js/learning.js` passed; `bundle exec jekyll build` passed with only existing environment warnings.
- Review finding: only three lesson pages are currently published; remaining curriculum entries intentionally stay planned until their original Chinese lesson content is implemented.

## 2026-09-09 - Infrastructure and Module 0 verification

- Revalidated the data-driven progress total after the 25-lesson restructure; course home and lesson shell now report `0 / 25`, and JS derives the total from the data attribute with a DOM fallback.
- Fixed completion-button label targeting so the completed state preserves its check icon instead of replacing the first decorative span.
- Desktop review at 1280px showed the full curriculum and no horizontal overflow. Mobile review at 390px showed the collapsed course navigation, hidden desktop sidebar, and no horizontal overflow.
- Added the original Chinese `01` environment/workflow lesson covering terminal execution, venv, pip, VS Code, Jupyter, exercises, and D2L context. Build and route checks passed; the new lesson's next link resolves to the existing variables lesson.

## 2026-09-09 - Module 1 lesson implementation

- Added original Chinese lessons for strings, dictionaries/sets, and indexing/slicing; connected the existing variables and lists lessons into the new sequence without changing their established URLs.
- Added exercises, answer checks, AI-context examples, and D2L connections for each new lesson. The indexing lesson intentionally ends at the course fallback until Module 2 is published, avoiding a circular next link.
- Verification: Jekyll build passed; `node --check assets/js/learning.js` passed; YAML count remained 25; all 7 published curriculum URLs resolved under `_site`.

## 2026-09-09 - Module 2 and Module 3 implementation

- Added original Chinese control-flow lessons for conditions, loops, loop tools, and comprehensions, followed by functions, flexible parameters, modules/scope, and readable Pythonic patterns.
- Connected all new pages with linear previous/next navigation; the final published page currently falls back to the course index until Module 4 is available.
- Verification: Jekyll build passed, `node --check assets/js/learning.js` passed, curriculum count remained 25, and all 15 published URLs resolved. A responsive regression check on a representative control-flow lesson reported no horizontal overflow.
- Accessibility review fixed static completion labels by making the checkmark decorative (`aria-hidden`); completion state remains represented by the live progress UI.

## 2026-09-09 - Final Python for AI course review

- Completed Modules 4-6: files/JSON, exceptions/debugging, AI-oriented classes, type hints/dataclasses/testing, NumPy foundations and operations, Matplotlib/Jupyter practice, Tensor basics, autograd/DataLoader preview, and the D2L readiness checkpoint.
- Final curriculum contains 25 lessons and all 25 have published routes. Internal Learn links checked: 26 unique links, no missing targets. No stale `64` progress counters or `Lesson 63` references remain outside ordinary code examples.
- Representative NumPy code ran successfully (`shape=(2, 2)`, centered column sums zero); representative PyTorch autograd code ran successfully (`loss=25.0`, gradient `30.0`).
- Final visual regression: course home and lesson shell were checked at desktop 1280px and mobile 390px; no horizontal overflow, mobile navigation collapsed correctly, and the final readiness page exposed the `READY` checkpoint and previous link.
- Final verification: `bundle exec jekyll build` passed; `node --check assets/js/learning.js` passed. Only existing Jekyll environment warnings were emitted.

## 2026-09-09 - Quality repair phase opened

- An independent audit scored the course C / 44 for structural completeness with shallow pedagogy. The prior COMPLETE/READY conclusion is revoked for this repair cycle.
- Added bounded quality-repair tasks QR-1 through QR-4. Current state is `PYTHON FOR AI - REPAIR IN PROGRESS`; no D2L readiness claim is valid until the repair is independently audited.

## 2026-09-09 - QR-1 scientific/PyTorch repair

- Expanded Lessons 19-24 with shape-first NumPy teaching, ndim/dtype/axis/reshape, boolean indexing, broadcast compatibility and errors, view/copy, a NumPy-to-Matplotlib mini-project, Tensor creation/device/reshape, element-wise vs matrix multiplication, non-zero autograd, a concrete Dataset/DataLoader, and a scored 14-point readiness gate.
- Representative checks passed: NumPy shape/reshape/indexing/broadcast/aggregation, Tensor `@` and `*`, non-zero gradient (`loss=0.5`, gradient `-4.0`), and DataLoader batch shapes `(2, 1)`/`(2,)`.
- `bundle exec jekyll build`, `node --check assets/js/learning.js`, and `git diff --check` passed. QR-2 is now the active repair task.

## 2026-09-09 - QR-2 Python backbone repair

- Rewrote Course Guide, Variables, and List lessons in Simplified Chinese; List now teaches tuple creation, immutability, indexing, unpacking, and why shapes use tuples.
- Expanded Functions with docstrings, input boundaries, multiple returns, tuple unpacking, composition, and graded exercises; expanded Classes with instantiate/call/read flow, inheritance/super instance, and a minimal `MyModel(nn.Module)` preview; expanded pytest guidance with a runnable test function and graded practice.
- Repaired prerequisite order by labeling range/for/raise/dict-unpacking examples as Preview where they intentionally appear early, removing the conditional-expression challenge, and making external-module examples explicit and runnable.
- Expanded files/JSON and exceptions/debugging lessons with complete examples, boundaries, graded exercises, and reference answers. Added ★/★★/★★★ exercise progression to the core control-flow/container lessons.
- Fixed 00-24 navigation metadata so every previous/next link forms one continuous chain. All 126 fenced Python blocks compile successfully; Jekyll build, JS syntax check, and chain validation passed.

## 2026-09-09 - QR-3 navigation, metadata, and UI language review

- Verified the complete 00-24 front matter chain after repairing Lessons 06, 10, and 14; no module boundary returns to the course page.
- Replaced stale `/learn/` copy (`3 lessons ready`, old current-release list) with data-driven `25 / 25 lessons published` and explicit repair/re-audit status.
- Translated lesson shell, progress controls, navigation labels, roadmap status, and course overview copy to Simplified Chinese while preserving existing route and layout structure.
- Desktop 1280px and mobile 390px browser checks passed with no horizontal overflow; mobile course navigation remained visible as a collapsed disclosure and desktop lesson TOC remained visible.

## 2026-09-09 - QR-4 final repair review

- Hardened local progress: stored values are normalized to strings, filtered to lesson IDs present in the current DOM curriculum, deduplicated, capped at the configured total, and rendered with a 0-100% percentage clamp.
- Added graded ★/★★/★★★ exercises and complete reference answers across the repaired substantive lessons; verified all 126 fenced Python blocks compile.
- Re-ran Jekyll build, JS syntax, curriculum route and 00-24 chain checks after the final UI-language and progress changes. All passed; only existing environment warnings remain.
- Scientific runtime verification remains green: NumPy shape/reshape/indexing/broadcast/aggregation, Matplotlib workflow data generation, Tensor `*` vs `@`, non-zero autograd, and DataLoader batch shape checks.
- Final state intentionally changed to `READY FOR INDEPENDENT RE-AUDIT`; no COMPLETE or READY learning claim is made by this task.

## 2026-09-09 - Independent re-audit and targeted corrections

- Re-read all 25 lesson sources and independently checked front matter, exercise progression, answer coverage, preview labels, standalone/continuation code notes, and the complete 00-24 navigation chain.
- Corrected Lesson 03's string-slice answer (the original indices were off by one) and corrected Lesson 20's "按样本中心化" answer to subtract each sample's mean across axes 1 and 2.
- Added complete folded reference answers for the substantive Functions, Modules/Scope, Classes, and pytest lessons; verified the new Python blocks parse successfully.
- Improved Simplified Chinese consistency in the Learn landing page, course catalog, module labels, and scientific/readiness headings without changing routes or architecture.
- Verification passed: 25 lesson files, 130 fenced Python blocks parse, NumPy/function answer assertions run, 00-24 chain passes, 26 Learn internal links resolve, desktop 1280px page has no horizontal overflow, and `bundle exec jekyll build` passes with only existing environment warnings.
- PyTorch runtime examples were re-executed successfully (`loss=0.500`, non-zero `gradient=-4.000`, DataLoader batch shapes `(2, 1)` and `(2,)`); the pytest test suite remains unavailable because `pytest` is not installed in the current Python runtime. State remains `READY FOR INDEPENDENT RE-AUDIT`; no completion claim is made.

## 2026-09-09 - QR-5 final D2L bridge targeted repair

- Lesson 12 now maps positional, keyword, default, `*args`, and `**kwargs` definitions to calls, with separate basic/application/integrated exercises and explanations.
- Lesson 13 now explains local scope, global lookup, module/file boundaries, both import styles, `__name__` protection, and a runnable `metrics.py` → `train.py` AI-style example with graded exercises.
- Lesson 14 now presents ordinary loop code alongside equivalent Pythonic forms for unpacking, `enumerate`, `zip`, comprehensions, `lambda`, sorting, `any`, and `all`, plus a normalize → summarize function chain and graded answers.
- Lesson 17 now teaches `nn.Module`, `super().__init__()`, `forward`, callable `model(X)`, registered submodules, and parameter inspection with an executable `TinyModel` example.
- Lesson 23 now includes a runnable Dataset → DataLoader → model → prediction → scalar loss → `zero_grad` → `backward` → `optimizer.step` training step, including shape and parameter-change assertions.
- Lesson 24 now includes the 14-question Before D2L Mini Challenge and complete per-checkpoint answers, with the challenge required as an additional readiness gate.
- Verification passed: PyTorch model output `(3, 1)`, non-zero loss, non-zero gradients, parameter update, and batch shapes `(2, 1)`/`(2, 1)`; 142 Python blocks parse; Jekyll build, JS syntax, diff check, 25 routes, 00-24 chain, 26 Learn links, and desktop/mobile responsive spot checks passed. `pytest` remains unavailable but is explicitly recorded as non-blocking.
- QR-5 is complete. State is now `READY FOR FINAL INDEPENDENT AUDIT`; no course completion or D2L readiness claim is made.

## 2026-09-09 - Final independent audit and release preflight

- Recorded the independent audit result: 85/100, verdict B (Good, ready for D2L with minor issues), no P0 findings, and `READY FOR D2L`.
- Updated the public Learn and About status labels so they no longer describe the completed course as under repair or in progress.
- Release preflight passed: `bundle exec jekyll build`, `node --check assets/js/learning.js`, and `git diff --check` all completed successfully; Jekyll emitted only the existing Logger/Faraday environment warnings.
- Verified all 25 configured lesson routes, the complete 00-24 Previous/Next chain in source and rendered HTML, and 1,401 Learn-link references across 26 unique internal targets with no missing destination.

## 2026-09-09 - Minimal public homepage refinement

- Reduced the visible top navigation to the brand, Learn, and the existing theme toggle. Publications, Talks, Teaching, Portfolio, Blog Posts, CV, and Guide entries remain commented in `_data/navigation.yml`; their pages, collections, routes, and files were not deleted.
- Replaced the root page's Academic Pages welcome/template copy with a concise Simplified Chinese profile, Current Focus list, and a single Python for AI learning entry at `/learn/python/`.
- Updated the sidebar author bio to the user-provided USTC/AI identity and removed the template placeholder location `Earth`; existing verified email and GitHub links were retained.
- Verification passed: Jekyll build, `node --check assets/js/learning.js`, and `git diff --check`; `/`, `/learn/`, and `/learn/python/` generated successfully, homepage links resolve, and template-residual scanning passed.
- Responsive spot checks passed at 1280px desktop and 390px mobile. Both viewports have no horizontal overflow; mobile navigation remains usable and Learn is visible.

## 2026-09-09 - Release push blocked

- Local release commit `d0b5dd5` was created successfully with message `feat: launch personal homepage and Python for AI course`.
- Two unchanged ordinary push attempts to `origin master` failed before remote update: first `Recv failure: Connection was reset`, then `Failed to connect to github.com port 443 after 21211 ms: Could not connect to server`.
- No force push, history rewrite, remote/configuration change, workflow change, or deployment attempt was made. Actions/Pages status remains pending until network access is restored.

## 2026-09-09 - Home/Learn information architecture

- Removed the homepage `Current Learning` course section and the remaining Python-to-D2L route wording from `Current Focus`, keeping the page identity and contact focused.
- Replaced `/learn/`'s linear AI roadmap with a dedicated `learning-catalog` layout backed by `_data/learning_catalog.yml`; only visible catalog items render, currently one Python for AI card under Programming & Foundations.
- Reserved future catalog entries (C++, Machine Learning, D2L, Deep Learning, LLM, Multimodal, AI Systems, English/IELTS) in data with `visible: false`; no empty categories are shown.
- Verification passed: `bundle exec jekyll build`, `node --check assets/js/learning.js`, `git diff --check`, generated routes `/`, `/learn/`, `/learn/python/`, and all 25 lesson directories. Responsive visual checks passed at 1280px and 390px; no horizontal overflow observed.
- No commit, push, deploy, Python lesson edits, collection-data edits, or navigation changes were made.

## 2026-09-19 - Codex Engineering Harness setup

- Confirmed local Codex CLI version `0.155.0-alpha.9`, stable `multi_agent` feature, no configured MCP servers, and no existing `~/.agents/skills/` directory.
- Added the Boss/Lead full-cycle orchestration policy to the repository `AGENTS.md` and copied the same policy to global `C:\Users\ROG\.codex\AGENTS.md` without changing existing site safety rules.
- Prepared auditable staging copies for `full-cycle-engineering`, `bugfix`, `code-review`, and `experiment` under `docs/agent/harness/`.
- Persistent global `config.toml` and new global Skill directories were protected by the current filesystem policy; no unsafe overwrite, MCP installation, Hook installation, model change, push, deploy, or blog-content change was made.
- Official Codex manual retrieval was attempted but blocked by the local TLS/automatic-review environment; configuration claims are limited to capabilities verified from the installed CLI and binary schema.

- Verification: sanitized Harness TOML draft parsed successfully with Python `tomllib`; `git diff --check` passed after trimming STATE.md. `bundle exec jekyll build` was attempted and failed on the pre-existing missing `vendor/breakpoint/breakpoint` Sass import; no site source was changed to mask it.

## 2026-09-19 - Harness v1 official path recheck

- Retried the official global Skill path `C:\Users\ROG\.agents\skills`; creation was denied by the current filesystem ACL.
- Created the project `.agents\skills` root as the requested fallback, but its ACL denies creating Skill subdirectories or writing files.
- Retried project and global custom-agent locations under `.codex\agents`; both are protected and unavailable. Prepared final three-field `planner.toml` and `reviewer.toml` staging drafts using `name`, `description`, and `developer_instructions` only.
- No `.codex\config.toml` change, MCP, Hook, model, or blog-content change was made. The remaining blocker is official-path filesystem permission plus the unavailable automatic approval reviewer (HTTP 404).

- Added the explicit Boss orchestration sequence, built-in Explorer/Worker routing, fresh-review requirement, overlap rule, trivial-task exception, and two-cycle repair limit to the project AGENTS.md. The already-populated global AGENTS.md could not be rewritten a second time because its protected ACL now denies writes; the complete wording remains in docs/agent/harness/AGENTS.global.md for the next permitted installation.

## 2026-09-24 - Engineering & Agent for AI course

- Added a visible `Engineering & Agent for AI` catalog entry with an isolated `engineering-agent-for-ai-progress-v1` storage key and a six-module, 16-lesson path from Git and Windows/WSL/Linux through Python/CUDA, Docker, Agent Engineering, and a reusable AI Project Template capstone.
- Generalized the lesson shell and course home to read per-course metadata while retaining the Python compatibility include and Python defaults; no existing Python routes or progress keys were changed.
- Link-checked official Git, GitHub, Microsoft WSL, Python Packaging, uv, Conda, PyTorch, NVIDIA, Docker, OpenAI Codex, and MCP reference pages.
- Verification passed: `bundle exec jekyll build`, `node --check assets/js/learning.js`, `git diff --check`, all 16 engineering lesson routes, Python home/course-guide routes, generated sidebar links, and distinct Python/engineering storage keys. Jekyll emitted only the existing Logger/Faraday warnings.
- Docker/GPU/pytest execution was unavailable in this runtime; those examples remain statically reviewed with safe CPU alternatives. No push or deploy was attempted.

## 2026-09-27 - Final course UI smoke check

- Rendered the generated Engineering & Agent for AI course home through a local browser preview. The page showed the course title, goals, prerequisites, progress bar, start link, six module sections, and all 16 lesson links without a visible layout failure.
- Closed the temporary preview and stopped the local server after the check. No external site was contacted and no deployment action was taken.

## 2026-09-27 - Independent audit repair and quality gate

- Repaired the audit P1 findings: corrected the CUDA CPU probe and toolkit/runtime explanation, established the `main` branch before later Git exercises, created the SSH log directory, made the Compose example runnable with a health endpoint, aligned Skills with `.agents/skills`, and added executable Agent/Harness/MCP/Eval practice.
- Added `docs/engineering-agent-template/` with a CPU-first package, tests, checker, current Skill path, harness evidence files, Docker/Compose files, smoke log, diagnostic report, and disposable eval fixtures for missing `AGENTS.md` and ignored `.env`.
- Verification passed: `bundle exec jekyll build`, `node --check assets/js/learning.js`, `git diff --check`, template `check_env.py`, unit smoke test, `check_project.py`, `evals/run_evals.py`, Python compileall, 17 Engineering generated pages, 26 Python generated pages, complete navigation chain, and isolated progress keys.
- Fresh independent review returned **A — no P0/P1/P2 findings**. Docker runtime remains unexecuted because Docker is unavailable; Compose was statically reviewed and the limitation is documented. No push or deploy was attempted.

## 2026-09-29 - Release and Pages verification

- Pushed release commit `a4c63d9f6dca6ca618dfb22e24c215b492dc9f1b` to `master` using the already-running local SSRDOG HTTP proxy as a command-scoped Git setting; no Git, Windows, DNS, firewall, TLS, or system proxy configuration changed.
- GitHub Actions run `36525182514` completed successfully for both build and deploy jobs; Pages deployment `6727233424` targets the release SHA and environment `github-pages`.
- Live checks passed through the same proxy for `/`, `/learn/`, `/learn/python/`, Engineering course home, representative early and middle lessons, and the capstone. Direct outbound Git TCP 443 remains unavailable; the local command-scoped proxy is the documented non-global workaround.

## 2026-09-29 - Homepage profile text update

- Updated `_pages/about.md` with the requested Chinese display name `Dilzat（迪里扎提）`, USTC sentence, and `AI for Science（RNA 相关）` research focus.
- Removed the homepage greeting, prior broad-interest paragraph, current-stage paragraph, and `Current Focus / 当前关注` section. Sidebar profile content and unrelated `talkmap_out.ipynb` work were preserved.
- Verification passed: `bundle exec jekyll build` and `git diff --check`; generated `_site/index.html` contains the new title and text and no longer contains the removed homepage section or greeting.

## 2026-09-29 - Header and sidebar profile update

- Changed only the visible masthead brand label to `profile` in `_includes/masthead.html`; the site and SEO title in `_config.yml` remain unchanged.
- Replaced the sidebar author bio in `_config.yml` with the requested USTC BS/MS education lines and rendered line breaks.

## 2026-09-29 - Homepage profile update pushed

- Committed the homepage/profile changes as `50da33b` (`Update homepage profile content`) and pushed `master` to `origin` through the existing command-scoped local proxy.
- Confirmed `origin/master` resolves to `50da33b0b76188fd5a13da101e4c3bea5d696fb0`; unrelated `talkmap_out.ipynb` remains uncommitted.

## 2026-09-29 - Learn catalog layout repair

- Removed the visible `/learn/` intro header while retaining page metadata for SEO.
- Tightened catalog top spacing, category separation, grid gaps, and card padding so published courses start near the top and planned categories remain visually separated.
- Verification passed: `bundle exec jekyll build`, `git diff --check`, generated `/learn/` content checks, and a local desktop browser preview; both published course links remain visible and functional.

## 2026-09-30 - Custom domain configuration

- Added the four GitHub Pages apex A records for `dilzat.com` in Aliyun DNS and saved `www CNAME -> dilzatazat.github.io` with both records enabled.
- Updated Jekyll `url` to `https://dilzat.com` and added the root `CNAME` file containing `dilzat.com`.
- GitHub Pages settings could not yet be opened because the browser session is logged out; GitHub returned 404 for the settings URL. The repository change was pushed separately; the Pages custom-domain setting remains pending.
- `talkmap_out.ipynb` remains unrelated and unstaged.

## 2026-09-30 - Custom domain release verification

- Pushed commit `41ea7e95d5666fd5935fa693f68c1238fdef9272` to `origin/master` through the command-scoped local proxy; `talkmap_out.ipynb` was not staged.
- GitHub Actions run `36609941670` and the `github-pages` deployment for that commit completed successfully. The default `https://dilzatazat.github.io/` site renders the updated build.
- DNS resolves correctly, but the Pages deployment environment still reports `https://dilzatazat.github.io/`; `https://dilzat.com` currently returns HTTP 404 and HTTPS certificate-name mismatch while the custom-domain setting/certificate is pending.
- Remaining human step: authenticate to GitHub, set repository Pages custom domain to `dilzat.com`, then enable Enforce HTTPS after certificate issuance.

## 2026-09-30 - Custom domain activation and live verification

- GitHub Pages settings now show custom domain `dilzat.com`, `DNS check successful`, and `Enforce HTTPS` enabled. The Pages site is deployed from the GitHub Actions workflow in run `36610424746`, which completed successfully for commit `e881580e711758337c0a954836f520d880fa5fc1`.
- DNS resolves `dilzat.com` to all four GitHub Pages A records (`185.199.108.153` through `185.199.111.153`) and `www.dilzat.com` to `dilzatazat.github.io`.
- Live HTTPS checks returned `200` for `/`, `/learn/`, `/learn/python/`, the Engineering & Agent for AI course home, and the representative Harness/Subagents lesson. `www.dilzat.com` redirects to `https://dilzat.com/`; both HTTP hostnames return the expected HTTPS `301` redirect. Page markers for the homepage, Python course, Engineering course, and Harness lesson are present.
- `git ls-remote origin refs/heads/master` resolves to `e881580e711758337c0a954836f520d880fa5fc1`. No global/system proxy, DNS, firewall, or TLS configuration changed; the command-scoped local proxy remains required for GitHub API/Git operations.
- Verification preserved the unrelated unstaged `talkmap_out.ipynb` change.

## 2026-12-24 - Minimal editorial homepage redesign & repository cleanup

- Removed legacy `_learning/` courses, `docs/engineering-agent-template/`, and all unused AcademicPages template files (dummy `_posts/`, `_publications/`, `_talks/`, `files/`, `talkmap*`, `markdown_generator/`, `scripts/`, `_sass/`, unused `_pages/`, `_layouts/`, `_includes/`, `assets/js/`, `assets/fonts/`, and unused images) per explicit user request.
- Simplified `_config.yml` and added `_data/home.yml` as the single bilingual (EN/ZH) data source for Hero, Updates, Experience (VAST / Tripo AI internship & Peture co-founder), Selected Projects (PaperVocab & Peture), Education (USTC B.S. & admitted M.S.), and Contact.
- Built minimal `_layouts/home.html`, `_layouts/homepage.html`, `_includes/head.html`, `_includes/seo.html` (Open Graph + Twitter Card + Schema.org JSON-LD), `_pages/404.md`, and upgraded `assets/css/home.css` with a 960px warm editorial canvas, light/dark themes, sticky nav with active section highlighting, `localStorage` persistence for language and theme, one-click copy email, and responsive tablet/mobile breakpoints.
- Compressed homepage images to WebP (`peture-product-overview.webp` reduced from 1.3 MB to 58 KB; `papervocab-social-card.webp` 39 KB; `dilzat-portrait.webp` 47 KB).
- Verification: Ruby YAML parsing, Liquid tag balance, asset existence checks, `node --check` on inline JS, `git diff --check`, and headless Chrome 159 visual verification across EN, ZH, dark mode, and tablet viewports passed. Local Ruby 2.6 does not include Jekyll 3.9, so full `bundle exec jekyll build` was not executed locally and will run in GitHub Actions (Ruby 3.1) when the user pushes.

## 2026-12-24 - Local Ruby 3.3 & Jekyll build verification

- Installed Homebrew `ruby@3.3` (`3.3.14`) and bundled project gems into gitignored `vendor/bundle` (`jekyll 3.10.0`, `github-pages 233`).
- `JEKYLL_ENV=production bundle exec jekyll build --trace` passed in 0.424s with zero errors.
- Confirmed `_site/sitemap.xml` lists only `https://dilzat.com/` and `_site/` contains only the homepage, `404.html`, `/about/` redirects, `CNAME`, `assets/css/home.css`, `images/manifest.json`, favicons, and WebP homepage images.
- Started local live-reload preview server at `http://127.0.0.1:4000/`.

## 2026-12-24 - User feedback refinement (v2 copy & visual cleanup)

- Removed brand green dot, Hero status summary pill, and Updates section/nav link per user feedback.
- Simplified VAST (Tripo AI) internship entry to concise Developer Intern copy; reframed Peture (智宠合生) around its startup co-founder identity (with USTC Eagle Fund as supporting backing rather than primary framing).
- Expanded PaperVocab (Rust, 6,300+ offline academic lexicon, BYOK OpenAI/Claude/Gemini, SQLite, FSRS-5 cloze review, Obsidian/Anki export) and Peture (AI Care Assistant, Digital Health Passport & reminders/expense tracking, Growth Diary & AI Creative Studio) with concrete highlights backed by their public product sites/repos.
- Rewrote Chinese and English prose for natural human tone; disabled oblique italic rendering on Chinese headings/meta (`html[lang="zh-CN"]`).
- Verified with `JEKYLL_ENV=production bundle exec jekyll build` (0.051s) and Chrome EN/ZH screenshots.

## 2026-12-24 - Tri-agent cross-review (Rounds 1 & 2)

- Installed four review skills across all three agents (`impeccable`, `humanizer-zh`, `web-design-guidelines`, `frontend-design`).
- Round 1 independent reviews: Claude Code (`T-1224-01`) audited aesthetic craft & bilingual anti-AI-slop copy; Codex (`T-1224-02`) audited Web Design Guidelines, responsive/keyboard/scroll-spy/copy-email logic, and SEO/JSON-LD.
- Consolidated Round 1 redesign: removed all boxed cards/shadows/card-in-card borders, switched to true warm archival paper (`#f7f4ee` / `#171512`) with AA+ contrast (5.41–15.46:1), removed `.reveal` fade-ins and eyebrow/interest pills, narrowed editorial canvas to 820px, dropped monospace costume, unified Chinese sans headings, merged USTC education block, deduplicated Peture across Bio/Experience/Projects, removed VAST summary bloat, added Skip Link / `:focus-visible` / explicit project image dimensions (0px CLS) / deterministic scroll-spy / clean JSON-LD / bilingual 404.
- Round 2 cross-review: Claude Code (`T-1224-04`) and Codex (`T-1224-03`) re-verified via Playwright/Chrome and flagged final micro-issues (unconfirmed "上线" wording, "高频需求/平台" phrasing, Chinese heading 600 vs Inter 500 faux-bold, 320px dynamic header height & pinned anchor scroll-spy, isolated `user-select: all` email fallback, fixed-width copy button without wrapping jump, Peture link underline + touch target, shared OS dark-mode listener in `head.html` for 404). All resolved.
- Final verification: `JEKYLL_ENV=production bundle exec jekyll build --trace` passed; inline JS syntax (`node --check`), JSON-LD cleanliness, live HTTP 200 on `/` and `/404.html`, and `git diff --check` all passed.

## 2026-12-24 - Formal register, logos, and alignment upgrade (v5)

- Removed Quantitative Systems from interests/SEO, added Peture period (`2025.08–2026.06`), unified USTC degree names to `Computer Science`, and removed spare-time open-source mention from Hero bio per user feedback.
- Upgraded all EN/ZH copy to a restrained, formal written register (avoiding both AI buzzwords and casual spoken phrasing).
- Added official VAST (`vast-logo.webp`, 1.2 KB) and Peture (`peture-logo.webp`, 5.8 KB) logos at 48px beside Experience entries and enlarged USTC emblem to 52px beside Education.
- Widened editorial canvas to 940px; aligned Hero portrait flush top-to-bottom with Name/Bio/Links; enlarged project visuals to 380px and centered them vertically against project text blocks.
- Verified via `JEKYLL_ENV=production bundle exec jekyll build --trace` (0.067s) and Chrome EN/ZH screenshots.

## 2026-12-24 - Projects full-width editorial showcase redesign (v6)

- Redesigned Projects section to full-width showcase visuals (`100%` of the 940px editorial column) stacked cleanly above a single title/meta/links header row and a tight 1–2 sentence technical description.
- Removed verbose bullet lists from PaperVocab and Peture to let the high-resolution product visuals lead without redundant text.
- Removed Peture Experience summary so both Experience entries (`VAST (Tripo AI)` and `Peture`) share identical two-line visual weight with vertically centered 48px logos.
- Verified with `JEKYLL_ENV=production bundle exec jekyll build --trace` (0.054s) and Chrome EN/ZH screenshots.

## 2026-12-25 - English-only homepage simplification

- Removed Chinese language toggle, bilingual `data-en`/`data-zh` attributes, `dilzat-lang` persistence, and `html[lang="zh-CN"]` CSS overrides per user request; site is now a clean English-only personal homepage.
- Simplified `_data/home.yml` to flat English strings (retaining `alternateName` in Schema.org JSON-LD for search discoverability) and streamlined `_layouts/homepage.html`, `_includes/head.html`, `_includes/seo.html`, and `_pages/404.md`.
- Verified with `JEKYLL_ENV=production bundle exec jekyll build --trace`, inline JS `node --check`, JSON-LD parsing, live HTTP 200 checks, and `git diff --check`.

## 2026-12-25 - Logo integration & bespoke project showcase upgrade (v7)

- Replaced hardcoded white/black logo boxes across Experience (`VAST`, `Peture`) and Education (`USTC`) with transparent alpha-extracted marks inside a unified 44px warm-paper tile (`var(--surface-subtle)` + `var(--line)`), aligning Experience and Education titles on the exact same vertical axis and adapting cleanly to dark mode.
- Art-directed two bespoke 16:9 studio showcase visuals (`papervocab-showcase.webp` 48 KB, `peture-showcase.webp` 52 KB, 1440×810) harmonized to the warm archival paper palette; removed superseded marketing cards.
- Upgraded Projects presentation with an editorial lead thesis, concise prose, and a clean hairline-separated monograph colophon (`Stack / Platform / Role` and `Scope / Support / Role`).
- Verified with `JEKYLL_ENV=production bundle exec jekyll build --trace` (0.081s) and Chrome Light/Dark full-page screenshots.

## 2026-12-25 - Frameless theme-paired logos & bowenxue.me-modeled Projects (v9)

- Installed `logo-brand-designer` skill across Antigravity, Claude Code, and Codex.
- Stripped hardcoded white circle, drop shadow, and 167 KB of off-canvas banner paths from `ustc-emblem.svg` (201 KB → 33 KB transparent vector) and generated dark-mode counterpart `ustc-emblem-dark.svg`.
- Extracted frameless transparent light/dark marks for VAST (`vast-mark*.webp`, 240×72) and Peture (`peture-mark*.webp`, 220×160, dark alpha fringe cleaned), displayed directly on the page background at 56–60px inside a unified 64px column across Experience and Education.
- Rebuilt Projects to follow `bowenxue.me`'s clean Works architecture: 310px 16:9 left preview, title + role badge (`Individual Developer` / `Startup Co-founder`), subtitle, credit line, concise single-sentence description, and compact chip links (`Project`/`Code`, `Website`/`GitHub`), removing the bottom summary spec bar.
- Verified with `JEKYLL_ENV=production bundle exec jekyll build --trace` (0.054s) and Chrome Light/Dark full-page screenshots.

## 2026-12-25 - Official Tripo AI V+T logo & enlarged 68px USTC emblem (v10)

- Extracted the iconic V+T geometric mark from the user-supplied official `tripo_icon-text_white_square.png` (1065×1065) via exact white-background alpha unmixing into transparent light (`tripo-mark.webp`, warm charcoal V + Tripo gold T, 5.5 KB) and dark (`tripo-mark-dark.webp`, warm ivory V + Tripo gold T, 5.8 KB) WebP assets.
- Enlarged USTC emblem to 68×68px (56px mobile) and aligned Experience + Education on a unified 72px mark column.
- Verified with `JEKYLL_ENV=production bundle exec jekyll build --trace` (0.054s) and Light/Dark Chrome screenshots.

## 2026-12-25 - Final hero icon bar & production release

- Replaced Hero contact line with minimalist solid icon links (Email + GitHub) optically aligned with Hero title/bio and portrait bottom; switched VAST (Tripo AI) logo to pure vector `tripo-mark.svg` / `tripo-mark-dark.svg` extracted from official brand SVG (< 1 KB each).
- Verified pre-release build (`JEKYLL_ENV=production bundle exec jekyll build --trace`, 0.08s), asset integrity, `CNAME` (`dilzat.com`), `sitemap.xml` (1 URL), JSON-LD validity, and `git diff --check`.
- Committed and pushed release to `origin/master` upon user approval.

## 2026-12-25 - Minimal single-line footer & Gmail primary email

- Set `rolanddilzat@gmail.com` as primary email (Hero envelope icon, JSON-LD, `_config.yml`) and `dilzat@mail.ustc.edu.cn` as secondary email.
- Collapsed footer into a single minimal line (`© 2026 Dilzat Azat` on left, subtle muted `rolanddilzat@gmail.com · dilzat@mail.ustc.edu.cn` on right), removing redundant prompt and duplicate GitHub link.
- Verified with `JEKYLL_ENV=production bundle exec jekyll build`, `git diff --check`, and pushed to `origin/master`.

## 2026-12-25 - Post-release hardening & tri-agent audit fixes

- Self-hosted Latin WOFF2 fonts (`assets/fonts/inter-latin.woff2`, `newsreader-normal-500.woff2`, `newsreader-italic-400.woff2`) and removed render-blocking Google Fonts stylesheet and unused Newsreader 400 normal weight.
- Updated `images/favicon.svg` with `prefers-color-scheme: dark` media query and reordered `head.html` favicon links so modern browsers select the adaptive SVG.
- Fixed navigation scroll-spy edge cases: ignored modified/non-primary clicks (`⌘/Ctrl/Shift/Alt/middle-click`), cleared `pinnedNavId` with immediate `scheduleSpy()` on user scroll/key navigation, and synced `popstate`/`hashchange` when returning to an empty hash.
- Replaced hidden duplicate `<a class="work-media" tabindex="-1" aria-hidden="true">` with non-interactive `<div class="work-media">` preserving descriptive `alt` text; softened dark-mode showcase images (`brightness(0.82) saturate(0.92)`, transparent border).
- Unified both project link chips to `Project` and `Code` while retaining `Individual Developer` and `Startup Co-founder` badges per user decision; added non-breaking typography (`FSRS‑5`, `USTC Eagle Fund`), USTC SVG viewBox left-edge safety margin, coarse-pointer 40px chip targets, and narrow-mobile (`<= 380px`) stacked footer emails without dangling separator.
- Removed unused `jekyll-feed` and `jemoji` gems (eliminating empty `_site/feed.xml`), removed dead CSS (`.sr-only`, `.inline-link--action`, `.entry-row__summary`), removed duplicate `_pages/about.md` description and unused `github_handle`, and updated `README.md`, `ROADMAP.md`, and `DECISIONS.md`.

## 2026-12-25 - Remove project subtitle and credit lines

- Removed `subtitle` and `credit` lines from both `PaperVocab` and `Peture` in `_data/home.yml`, `_layouts/homepage.html`, and `assets/css/home.css` per user screenshot feedback, keeping title + role badge, description, and `Project`/`Code` chips.
- Refined `Peture` description grounded in `PetureZCHS/Peture` (`develop`) to clarify its positioning and architecture (cross-platform Flutter mobile app with Supabase Edge Functions and Dify AI workflows covering AI care consultation, medical records, reminders, expense tracking, AI growth diaries, styled photo generation, and topic communities).
- Rewrote both `PaperVocab` and `Peture` descriptions to lead with higher-level thesis/venture positioning and frame `Peture` from a founder/CEO perspective (product strategy, USTC Eagle Fund seed financing, and team execution shipping AI triage, digital health passports, care reminders, nutrition and expense tracking, AI growth diaries and photo studio, community, and in-app commerce on Flutter, Supabase, and LLMs).

## 2026-12-28 - Hero portrait update

- Replaced `images/home/dilzat-portrait.webp` and `images/home/dilzat-portrait.jpg` (`1080×1224`) with the new user-provided portrait, updated `width`/`height` attributes, `portrait_alt`, cache-busting query `?v=2`, and `.hero__media img` `object-position` across desktop, tablet, and mobile viewports.

## 2026-12-29 - Remove Peture links across Experience and Projects

- Removed `url` from `Peture` under `experience` and removed `primary_url` plus `Project`/`Code` link chips from `Peture` under `projects` in `_data/home.yml` (closed-source startup project), and made `project.primary_url` and `.work-links` conditional in `_layouts/homepage.html` so projects without links render cleanly without empty link markup.

## 2026-12-29 - Add Glasspipe open-source project to homepage

- Added `Glasspipe` (`https://github.com/DilzatAzat/glasspipe`) as the lead entry under `projects` in `_data/home.yml` with a bespoke warm-paper `16:9` studio showcase visual (`images/home/glasspipe-showcase.webp`, `1440×810`) harmonized with `PaperVocab` and `Peture`.
- Generalized Schema.org JSON-LD `SoftwareSourceCode` generation in `_includes/seo.html` across all open-source projects with repository links (`Glasspipe` and `PaperVocab`).

## 2026-12-29 - Code-rendered authentic UI showcases for Glasspipe, PaperVocab, and Peture

- Replaced all three AI-illustrated project showcases (`glasspipe-showcase.webp`, `papervocab-showcase.webp`, `peture-showcase.webp`, all `1440×810` 2× supersampled WebP) with precision HTML/CSS/SVG renders built directly from each repository's real UI components, tokens, brand SVGs, and workflows (`glasspipe` VS Code sidebar + `server/src/files.ts:127` source jump + inline `REQ-01` `git diff` review; `PaperVocab v0.4.0` macOS `CapturePopup` with cross-paper encounter timeline + `ReviewPage` FSRS-5 sentence review; `Peture` Flutter liquid-glass `HomeScreen` + `DiagnosticReportCard` + `PetPassportPage`).
- Reframed `Glasspipe` description in `_data/home.yml` around its source-linked interactive map, scoped node change requests, in-place `git diff` review, and native `VS Code`/Cursor, MCP Apps, and 2D terminal TUI surfaces.
- Added `?v=2` cache-busting query string to project showcase `<img>` tags in `_layouts/homepage.html` and verified the built homepage across Light and Dark modes prior to pushing to `origin/master`.
