# Portfolio — Saleh Muamar

A single-page, dependency-free developer portfolio. Dark UI with a neon-aurora
palette, hand-built motion, and zero build step.

**Live:** https://salehmuamar.github.io/ — GitHub Pages, no custom domain active.
`svle7.dev` is prepared but needs the domain registered + DNS (see below).

**Preview locally:** open `index.html` in a browser, or serve the folder:

```bash
cd D:\Portfolio
python -m http.server 8099
# → http://localhost:8099
```

---

## What's inside

```
Portfolio/
├─ index.html              # all content lives here (semantic, no JS needed to read it)
├─ assets/
│  ├─ css/style.css        # tokens + layout + components (~1 file, documented sections)
│  ├─ js/main.js           # progressive enhancements only
│  ├─ cv/                  # Saleh_Muamar_CV.docx (updated with the live Taskly link)
│  └─ img/                 # og-image.png + unused reference screenshots
└─ README.md
```

### Sections & real content (from CV)

| Section | Content |
|---|---|
| Hero | Saleh Hisham Khalil Muamar, "Open to junior roles · Amman, Jordan", authenticated `server.ts` Socket.io snippet, stats (GPA 80%, 4 task views, 3 certifications) |
| Work | **Taskly** case study with the live app embedded as an interactive demo (login inside the page) + source/video links |
| Stack | Next.js, React, TypeScript, Prisma/PostgreSQL, Socket.io, REST APIs, Docker/Node.js, C++/C# |
| Process | Schema first → typed contracts → live, then tested |
| About | CS student @ Jerash Private University (GPA 80%, Very Good, Feb 2023 – present), certs (TCM Help Desk, Cisco Networking Basics, NCSC Cyber Warriors), downloadable CV |
| Contact | `salehmuammr30@gmail.com`, `+962 78 041 6659`, GitHub (`salehmuamar`) |

### Features

| Area | Detail |
|---|---|
| Hero | aurora blobs + perspective grid, animated gradient name, rotating role, code panel with 3D tilt, floating chips |
| Navigation | sticky blurred header, scroll progress bar, sliding active-section pill, full-screen mobile menu |
| Command palette | `Ctrl/⌘ + K` or `/` — filter, arrow-key navigation, focus trap, `Esc` to close |
| Work | full-width case study with a live Taskly iframe, copy-login helper and CSS capability cards |
| Stack | mixed-width bento grid with CSS-only graphics; the skills marquee uses an inline SVG logo sprite |
| Extras | pointer spotlight, magnetic buttons, scroll reveals, counters, live Amman clock, copy-email toast |
| A11y | skip link, real focus rings, `aria-pressed`/`aria-expanded`/`aria-activedescendant`, inert background for modals, `prefers-reduced-motion`, AA contrast |
| Perf | no framework, no icon font, inline SVG sprite, `font-display: swap`; the demo iframe is `loading="lazy"` |

---

## Editing content

Everything is plain HTML — search for the text and replace it.

| What | Where in `index.html` |
|---|---|
| Name / title / meta | `<title>`, `<meta name="description">`, `<h1 class="hero-title">`, JSON-LD block |
| Email | `salehmuammr30@gmail.com` (hero CTA, contact panel, footer, mobile menu, `main.js` palette) |
| Phone | `+962 78 041 6659` (`tel:+962780416659`) |
| WhatsApp | `https://wa.me/962780416659` |
| LinkedIn | `https://www.linkedin.com/in/saleh-muamar` |
| Taskly live demo | `https://taskly-p5h4.onrender.com` (sign in: `demo@example.com` / `Demo123!`) |
| Taskly demo video | `https://www.youtube.com/watch?v=WTpwOrH1K-0` |
| GitHub | `https://github.com/salehmuamar` |
| Project | `<article class="proj proj-featured">` — the live demo is `<iframe id="tasklyFrame">`; credentials are shown in `.live-tools` |
| CV | `assets/cv/Saleh_Muamar_CV.docx` — linked from the header icon, hero button, About section and command palette |
| Screenshots | `assets/img/og-image.png` for social shares; older Taskly screenshots remain in `assets/img/` as reference only |
| Capability cards | `.work-facets` — copy a `.facet` block to add one |
| Process steps | `<ol class="timeline">` items |
| Principles / about | `.about-copy` and `.principles` |
| Tech marquee | `.marquee-track` — `<svg class="skill-logo"><use href="#sk-…"/></svg>` marks come from the sprite near `<body>`; the list is duplicated for the seamless loop, keep both halves identical |

Then in `assets/js/main.js`, update the `commands` array (email, project and social URLs used by the palette).

> The embedded demo only renders if Taskly allows this origin in its CSP
> (`frame-ancestors 'self' https://salehmuamar.github.io`) and uses
> `SameSite=None; Secure` auth cookies for the cross-site iframe. Both are set
> in `salehmuamar/taskly` (`src/middleware.ts` and `src/shared/lib/auth.ts`).

### Design tokens

`assets/css/style.css`, section 1: colours (`--violet`, `--cyan`, `--lime`), radii,
fonts and easing. Change `--grad` to re-skin every gradient at once.

---

## Live deployment

- **Live now (free, permanent):** https://salehmuamar.github.io/
- **Custom domain (after registration + DNS):** https://salehmuamar.github.io/
- **Repo for the custom domain:** https://github.com/salehmuamar/svle7-portfolio
- **User-site repo:** https://github.com/salehmuamar/salehmuamar.github.io
- **Hosting:** GitHub Pages, branch `master`, root `/` (status: built)
- **Re-deploy:** run `powershell -ExecutionPolicy Bypass -File .\deploy.ps1` after `gh auth login -h github.com`

DNS at the domain registrar (apex + www):

| Type | Name | Value |
|---|---|---|
| A | `@` | `185.199.108.153` |
| A | `@` | `185.199.109.153` |
| A | `@` | `185.199.110.153` |
| A | `@` | `185.199.111.153` |
| CNAME | `www` | `salehmuamar.github.io` |

Then in GitHub: Settings → Pages → Custom domain = `svle7.dev` → tick **Enforce HTTPS**
(the certificate is issued automatically once DNS resolves).

## Notes

- Fonts load from Google Fonts (`Space Grotesk`, `Inter`, `JetBrains Mono`) with system fallbacks, so the layout holds up offline.
- All motion is disabled under `prefers-reduced-motion: reduce`.
- No analytics, cookies or third-party scripts.
