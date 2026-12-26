# Blog Agent Context

## Purpose

Personal Hugo blog at `https://blog.yunpiao.site/`.

Special workflows in this repository:
- Encrypted resume page under `static/resume/`
- Cloudflare AI Search page (`content/ai-search.md`)
- Serverless comments & guestbook service (`services/comments/`, `content/gestbook.md`)

## Source Of Truth

- `README.md`: normal blog setup.
- `hugo.toml`: Hugo configuration.
- `content/`: Markdown posts and pages (`content/about.md`, `content/gestbook.md`, `content/ai-search.md`, `content/post/`).
- `themes/simple/`: main theme directory (tracked directly in this repository, not a Git submodule; legacy themes in `.gitmodules` are unused).
- `resume-tool.js`: resume decrypt/encrypt tool.
- `static/resume/index.html`: encrypted resume page.
- `static/robots.txt`: crawler policy.
- `services/comments/2026-10-04-部署与恢复说明.md`: comments backend deployment and recovery runbook.

## Workflows

### Local Preview

```bash
hugo server -D
```

### Production Build

```bash
hugo --printPathWarnings
```

### Resume Update

```bash
node resume-tool.js decrypt
# edit resume_content.html
node resume-tool.js encrypt
hugo server -D
```

`resume_content.html` is plaintext output and must stay untracked.

## Layout & Comments Conventions

- The guestbook reuses `themes/simple/layouts/_default/single.html` to stay consistent with the friends page (navigation, typography, page width, breadcrumbs, content frame).
- `content/gestbook.md` sets `commentStyle: "guestbook"` purely to enable guestbook comment styling — do not override `type`/`layout`. Comment entry is maintained centrally in `themes/simple/layouts/partials/comments.html`.
- Guestbook CSS lives in `static/css/guestbook-comments.css`, scoped under `#blog-comments.guestbook-comments` inheriting theme fonts (only outer rule: `box-sizing: border-box` on `.post-content` containing the comment block below `768px`).
- After modifying comments/guestbook, compare against the friends page and verify mobile layout, Markdown preview, and reply form; after pushing, verify live HTML and CSS asset versions.

## Constraints

- Do not commit decrypted resume plaintext.
- Do not weaken `static/robots.txt` or the `noindex,nofollow` resume meta tag without explicit approval.
- Resume styling lives inline in `static/resume/index.html`; style-only changes do not require decrypt/encrypt.
- Keep `goldmark.renderer.unsafe` disabled; use shortcodes (`anchor`, `br`, `sup`) instead of raw HTML.

## Verification

- For content/theme changes: run `hugo --printPathWarnings` (0 warnings).
- For resume changes: run the decrypt/encrypt flow, then preview `/resume/` with `hugo server -D`.
