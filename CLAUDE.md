# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Working with the owner (อ่านส่วนนี้ก่อน)

- **ตอบเป็นภาษาไทยเสมอ** ศัพท์เทคนิคคงคำอังกฤษไว้ได้ แต่คำอธิบายเป็นไทย
- **อธิบายเป็นขั้นตอนมีเลข สั้นๆ** ถ้าเจ้าของบอกว่า "ไม่เข้าใจ" ให้ตัดขั้นตอนให้น้อยลง ไม่ใช่อธิบายยาวขึ้น
- **เลี่ยงการสั่งให้เจ้าของแก้ไฟล์ config หรือ JSON เอง** ให้เสนอทางที่กดในหน้าจอได้ หรือคำสั่งเดียวจบ ถ้าต้องแก้ไฟล์ ให้ Claude แก้ให้
- **UI ใหม่ใน Admin Panel ต้องมี CSS มือถือมาด้วยทุกครั้ง** ไม่ต้องรอให้สั่ง — เจ้าของใช้งานบนมือถือจริง และเคยต้องตามแก้ย้อนหลังหลายรอบ (ดู commit `ce939a3`, `f2c1b05`, `c3987b7`)
- **งานดีไซน์/จัดหน้า UI ให้ใช้ skill `impeccable`** และบอกเจ้าของหนึ่งบรรทัดว่ากำลังใช้
  งานแก้ bug หรือแก้ข้อความเล็กน้อยไม่ต้องใช้
- ข้อความที่ผู้ใช้เว็บเห็น (error, ปุ่ม, แจ้งเตือน) เขียนเป็นภาษาไทย ตามที่มีอยู่เดิมในโค้ด

## Commands

```bash
npm run build          # = node scripts/inject-env.js — Vercel runs this; see warning below
python3 -m http.server 3456   # static preview only (the .claude/launch.json "web" config)
```

There is no test suite, no linter, and no bundler. Deploy is `git push` to
`origin main` (GitHub → Vercel auto-deploy).

**Do not run `npm run build` locally.** `scripts/inject-env.js` rewrites the
tracked HTML files **in place**, replacing `{{ VITE_SUPABASE_URL }}` /
`{{ VITE_SUPABASE_KEY }}` with real values. Running it locally permanently
destroys those placeholders in source. It is meant to run only in Vercel's
build step.

The static server above serves files only: `/api/*` returns 404, and `/`,
`/about.html` and `/project.html` do not exist as files (see below). The
Vercel CLI is not installed, so previewing the functions locally needs
`npx vercel dev` first.

## Architecture

Vanilla HTML + CSS + JS front end, Supabase (PostgreSQL + REST) as the
database, Vercel Serverless Functions (CommonJS, `module.exports = handler`)
for anything that must not run in the browser. No framework.

### Pages are rendered by functions, not served as files

The repo has **no `index.html`, `about.html` or `project.html`.** Those URLs
are rewritten in `vercel.json` to functions that read a `_*-template.html`
file, inject SEO meta tags from the database, and return the HTML:

| URL | function | template |
|---|---|---|
| `/`, `/index.html` | `api/home-meta.js` | `_home-template.html` |
| `/about.html` | `api/about-meta.js` | `_about-template.html` |
| `/project.html?id=…` | `api/project-meta.js` | `_project-template.html` |
| `/sitemap.xml` | `api/sitemap.js` | — |

To change the homepage, edit `_home-template.html`. `admin.html`,
`login.html` and `work.html` are plain static files, served directly.

Meta injection is done with **regex string replacement** against the exact
one-line form `<meta name="description" content="...">`. Reformatting,
re-ordering attributes or splitting those tags across lines in a template
silently breaks injection — the page still renders, but with the template's
hardcoded fallback meta.

### Vercel Hobby's 12-function cap shapes the API

`api/` currently holds **10 functions; the limit is 12.** Each new file under
`api/` costs a slot. Existing handlers already multiplex instead of splitting:

- `api/auth.js` — login, check and logout in one function, routed by `?action=`
- `api/admin/projects.js` — CRUD plus `?action=reorder` for the bulk sort update

**Add new behaviour as an `?action=` branch in a related handler, not as a new
file,** unless there is a clear reason to spend a slot.

### Two key tiers — the browser never holds a write key

- **anon key** — public by design. Baked into `config.js`, `supabase-client.js`
  and the templates; used for public reads and `api/track.js`.
- **service role key** — `process.env.SUPABASE_SERVICE_ROLE_KEY`, server-side
  only, bypasses RLS. Used by `api/auth.js` and everything in `api/admin/`.

So **every write goes through a session-gated proxy under `api/admin/`.** Never
add a browser-side write against Supabase, and never send the service role key
to the client.

### Admin auth

Stateless signed cookie — no session table. `lib/auth/session.js` makes an
HMAC-SHA256 token (`ADMIN_SESSION_SECRET`) carrying only an expiry; cookie
`tms_session`, 12 h TTL, HttpOnly + SameSite=Strict, Secure in production.

Every protected handler starts with `if (!requireSession(req, res)) return;`
(`lib/auth/verify-session.js`) — it has already sent the 401 when it returns
false. Login compares `ADMIN_USERNAME` / `ADMIN_PASSWORD` with
`crypto.timingSafeEqual`, and rate-limits to 5 failures per IP per 15 minutes
via the `login_attempts` table (needs the service key; silently skipped
without it).

Client side, `auth.js` redirects to `login.html` on page load for
`PROTECTED_PAGES = ['admin.html', 'inbox.html']`.

### Supabase tables

`projects` (public read, `published`, `sort_order`, keyed by `project_id` for
URLs), `site_settings` (per-page SEO, one row per `page`), `job_queue`
(internal calendar — **zero RLS policies, reachable only with the service
key**), `analytics_events`, `login_attempts`.

### Other pieces

- `admin.html` — single ~127 KB file, all CSS and JS inline: a sidebar SPA with
  `navigateTo(page)` over `dashboard | projects | jobs | analytics | seo`, in Thai.
- `api/img.js` — image proxy and optimizer. Accepts `?src=` **only** from the
  Supabase host, caps width at 2000 px, serves WebP when the client accepts it,
  immutable one-year cache. Public images should go through `/api/img?src=…`.
- `api/track.js` — analytics beacon. Swallows every error on purpose: analytics
  must never break a page. Geo comes from `x-vercel-ip-*` headers.
- `i18n.js` — TH/EN dictionary for the public site, swapped in place, choice
  kept in `localStorage['tms_lang']`. The admin panel is Thai-only.

### Environment variables (Vercel project settings)

`SUPABASE_SERVICE_ROLE_KEY`, `ADMIN_USERNAME`, `ADMIN_PASSWORD`,
`ADMIN_SESSION_SECRET`, and optionally `VITE_SUPABASE_URL` /
`VITE_SUPABASE_KEY` (the build script falls back to hardcoded anon values).

## Stale files — do not trust them

`README.md`, `SETUP_GUIDE.md`, `QUICK_START.md`, `DEPLOYMENT.md` and
`NEXT_STEPS.md` date from June 2026 and describe a **Netlify** deployment with
`index.html` / `about.html` as real files. Both are wrong now. `netlify.toml`
and `project.html.bak` are leftovers. Read `vercel.json` and this file instead,
and say so rather than following those guides.

## Conventions

- Commit messages: English conventional commits, lowercase, imperative —
  `feat:`, `fix:`, `refactor:`, `chore:`, `revert:`.
- Code comments explain *why* a non-obvious choice was made (the function-cap
  merges, the swallowed analytics errors). Keep that habit when merging
  handlers or working around a platform limit.
