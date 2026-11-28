# CLAUDE.md — Son Le academic website

Hugo site for Son Le. Built with **Hugo Extended v0.170.1** (pin this version on GitHub Pages and Cloudflare Pages).

## Purpose & audience
- Supports Son's application for a master's programme in China.
- Main readers: admissions committees and professors → academic, clear, concise tone.

## Topics
- ESG, green finance, circular economy — seen from Vietnam and Southeast Asia.
- Tagline: "Green Finance & ESG in Southeast Asia" (`params.tagline` in `hugo.toml`), shown under the
  site title in the header and on Home.

## Languages
- **en** — default language, every page. Served at `/`.
- **zh-cn** — ONLY a short About page plus menu/button labels (`i18n/zh-cn.toml`). Served at `/zh-cn/`.
  - Chinese name: **黎山** (full Vietnamese name: Lê Vũ Hoàng Sơn). The zh-cn site title is "黎山 Son Le"
    (`languages.zh-cn.title` in `hugo.toml`); the Chinese About page opens with "黎山 (Lê Vũ Hoàng Sơn)".
    The English site title stays "Son Le".
  - Do not translate the CV; do not add Chinese summaries to posts.
  - The Chinese About page must carry the note "本页中文内容由AI辅助翻译"
    (set `aiTranslated: true` in its front matter; `layouts/single.html` renders the note).
- **vi** — configured in `hugo.toml` but `disabled = true`. Enable it only when Son has the first
  Vietnamese post. Do not create Vietnamese placeholders.
- File naming: `index.en.md`, `index.zh-cn.md`, `index.vi.md` (or `name.<lang>.md`, `_index.<lang>.md`).
- Never show a link to a translation that does not exist: the switcher (`layouts/_partials/lang-switch.html`)
  greys out missing languages, and the menu (`layouts/_partials/menu.html`) falls back to the English page.

## Sections
Home, About, Research, Insights, Paper Notes, Contact. CV is an English page at `/cv/`, linked from About
(not in the main menu).

## Mainland-China friendly (hard rules)
- NO Google Fonts, Google Analytics, YouTube, Disqus, or any external script/CSS/CDN/iframe.
- System fonts, with ONE exception: at most one self-hosted Latin font file (.woff2, SIL OFL licence) in
  `static/fonts/`, licence file alongside. Currently `BeVietnamPro-SemiBold.woff2` (Be Vietnam Pro 600,
  subset to Latin + Vietnamese, ~27 KB) + `OFL.txt`, used for headings/UI only. Body text and all Chinese
  text use system fonts (stacks in `assets/css/main.css`); /zh-cn/ must look right with system CJK fonts.
  Do not add more font files or weights.
- Keep pages light: no JavaScript unless truly necessary; compress images; self-host everything.

## Theme
- Hand-written, minimal theme in the project's `layouts/` and `assets/css/`. No external themes or modules.
- Design: one bold element — the red 黎山 seal (`layouts/_partials/seal.html`); everything else quiet.
  Palette (CSS vars): paper #FFFFFF, celadon #EDF1EC, ink #1C2B27, mangrove #2D5F4C (links),
  seal red #AE2F1C (seal + keyboard focus ring ONLY), ash #5C6964 (meta).
- English body: system serif; headings: Be Vietnam Pro. Chinese: system sans, justified, line-height 1.85.
- Markdown tables render booktabs-style (top/mid/bottom rules, right-aligned numbers) via
  `layouts/_markup/render-table.html`; use `--:` columns for numbers.
- No animation, no JS. Keep visible focus outlines and the skip link.

## Privacy
- Never publish a home address or phone number. Email only (`params.email` in `hugo.toml`).

## Content ownership
- Son writes all content. Claude only builds structure and placeholders marked
  `[Placeholder — Son to write]`. Claude does not write analysis or substantive content.

## Deployment
- Deployed to both GitHub Pages (repo `leson0411.github.io`, served at root `/`) and Cloudflare Pages
  (root `/`) from this same repo.
- Always use `relURL` / `relLangURL` / `.RelPermalink` in templates; never hard-code `/` paths.
- Pass the base URL at build time where it differs: `hugo --baseURL https://<host>/`.
- Hugo version: **v0.170.1 extended**, pinned as `HUGO_VERSION` in `.github/workflows/hugo.yaml`.
  When upgrading Hugo locally, update the workflow and the version line at the top of this file too.

### GitHub Pages
- Workflow `.github/workflows/hugo.yaml` (based on the official Hugo guide) builds and deploys on every
  push to `main`; it can also be run manually from the Actions tab (`workflow_dispatch`).
- The base URL comes from `actions/configure-pages` (`--baseURL` overrides `baseURL` in `hugo.toml`).
- Repo setting required once: Settings → Pages → Source = **GitHub Actions**.
- Never commit `public/`; the workflow builds it.

## Workflow
- Preview: `hugo server` → http://localhost:1313/
- New post: `hugo new content research/my-post.en.md` (uses `archetypes/default.md`).
- **Before every commit: run `hugo` and make sure it builds with no errors or warnings.**
- `public/` and `resources/_gen/` are build output (git-ignored).
