# nguyenquocthinh.cv — Personal Website

The personal site of Nguyen Quoc Thinh, AI Engineer. It is live at **https://nguyenquocthinh.cv**.

GitHub Pages serves this static site directly from the root of the main branch. Edit the relevant page and push to main to publish.

---

## 1. How it works

```
 Visitor's browser
        │  https://nguyenquocthinh.cv
        ▼
 Ola.cv DNS  (name servers ns1/ns2.hola.cv)
        │  A     @   → 185.199.108–111.153   (GitHub Pages)
        │  CNAME www → skipclassgogym.github.io
        ▼
 GitHub Pages  (free hosting + automatic HTTPS certificate)
        │  serves the `main` branch, root folder
        ▼
 Repo: github.com/SkipClassGoGym/nguyenquocthinh.cv
        ├── index.html   ← portfolio homepage
        ├── lessons/     ← interactive lesson library
        │   ├── LLmops/    ← LLMOps lesson and 117 WebP slides
        │   └── PEFT_MCQA/ ← PEFT lesson and 60 WebP slides
        ├── CNAME        ← tells GitHub Pages the custom domain
        ├── analytics/   ← /analytics → redirects to the GoatCounter dashboard
        └── README.md    ← this file
```

| Part | Service | Managed with |
|---|---|---|
| Domain registration (auto-renew on) | Ola.cv | ola.cv dashboard or the **Ola.cv MCP server** (`ola-cv`) in Claude Code |
| DNS records | Ola.cv | same as above |
| Hosting + HTTPS | GitHub Pages | `git push`, repo **Settings → Pages** or `gh api` |
| Fonts | Google Fonts (Outfit, Share Tech Mono) | the `<link>` in `<head>` |
| Analytics | GoatCounter (`nguyenquocthinh.goatcounter.com`) | https://nguyenquocthinh.cv/analytics (login required) |

> **Do not delete the `CNAME` file.** Without it, GitHub Pages stops serving the custom domain.

---

## 2. Inside `index.html`

The file has three parts, always in this order. Every part is marked with a comment, so search for the comment text to jump to it.

### 2.1 `<head>`
- `<title>`, `description` and `og:*` meta tags control browser tabs, Google results and link previews. Update them when the headline changes.
- The favicon is an inline SVG: a coral circle with the letters "QT".
- Google Fonts: **Outfit** for body text and headings, **Share Tech Mono** for HUD/terminal labels.

### 2.2 CSS (`<style>`)

| Block (search for this comment) | What it styles |
|---|---|
| `:root { … }` | **Design tokens**: all colours and the radius, in one place |
| `Top bar` | Hamburger, tagline, "Open to opportunities" pill, avatar |
| `Hero` | Label beside your name, big name, CTA button, CV circle |
| `Stage` | Two-column layout: sticky side nav on the left, content on the right; also section titles and ghost words |
| `About` / `Experience` / `Projects gallery` / `Skills` / `Contact` | One block per section |
| `Mobile` | Everything ≤ 900 px wide: one column, hamburger menu, stacked gallery |
| `Cyber FX` | All animation effects (see §4). Removing this block leaves the plain, static design. |

### 2.3 HTML components

| Component | Selector | Notes |
|---|---|---|
| Header | `header.topbar` | The tagline is hidden on mobile |
| Status ticker | `.ticker` | Write the text once; JS duplicates it so the scroll loops |
| Hero | `.hero` | The name appears **twice**: as text and in `data-text` (used by the glitch effect). Change both. |
| Side nav | `aside.side` | Each link's `href="#id"` must match a `<section id="id">` |
| About | `section#about` | Lead paragraph and 3 focus `.card`s |
| Experience | `section#experience` | `<ol class="timeline">`: one `<li>` per role, newest first |
| Projects | `section#projects` | One `<article class="proj">` per project. Thumbnails, dots, counter and the targeting reticle are **generated automatically**. |
| Skills | `section#skills` | One `.card` per group, `.tags` for chips |
| Contact | `section#contact` | Email link and button |
| Footer | `footer` | The year fills in automatically |

### 2.4 JavaScript (three `<script>` blocks at the end)

1. **Basics**: footer year, mobile menu toggle, highlighting the side-nav link for the section on screen (`IntersectionObserver`).
2. **Projects gallery**: builds the thumbnails, dots and "01 — 04" counter from the `.proj` articles; handles the prev/next buttons.
3. **Cyber FX**: ticker loop, glitch on project numbers, targeting reticle, cursor glow, text decode, scroll reveal and boot screen.
   Every effect is skipped when the visitor's system has *Reduce motion* turned on (`prefers-reduced-motion`).

---

## 3. Common edits

All placeholder content is marked with `<!-- EDIT -->`. Search for it to find everything still to fill in.

| Task | How |
|---|---|
| **Change text** | Edit it in place. For the name, also update `data-text` on the `<h1>`, the `<title>` and the footer. |
| **Add a job** | Copy one `<li>` in `.timeline` and paste it at the top (newest first). |
| **Add a project** | Copy one `<article class="proj">…</article>`. Change the number in `.visual span`, the title, text, tags and link. Set `style="--x:40%;--y:60%"` on `.visual` to move the red glow and the reticle's resting spot. Nothing else needs changing. |
| **Project screenshot** | Put the image in an `img/` folder and add `<img src="img/project1.webp" alt="…">` inside that project's `.visual`. Keep it under 200 KB and about 1200 px wide. |
| **Add a skill group** | Copy a `.card` inside `.skills`. |
| **CV download** | Add `cv.pdf` to the repo and set the CV circle's `href="cv.pdf"`. |
| **Socials / email** | `.socials` links in the side nav and the `mailto:` links in `#contact`. |
| **New section** | 1) add `<section id="talks">…</section>` inside `<main>`; 2) add `<a href="#talks">Talks</a>` to the side nav. Scroll reveal and nav highlighting pick it up automatically. |
| **Ghost background word** | `<span class="ghost">Engineer</span>` at the top of a section. Change, add or remove it freely. |
| **Ticker / boot text** | Ticker: the `.ticker` markup. Boot screen: the `lines = [...]` array in the Cyber FX script. |

### Change the look

All colours are tokens in `:root`:

| Token | Use | Default |
|---|---|---|
| `--accent` | Coral: buttons, highlights, reticle ring | `#f26457` |
| `--neon` | Cyan: HUD lines, ticker, nav glow | `#2de2e6` |
| `--bg` `--panel` `--panel-2` | Page and panel backgrounds | dark greys |
| `--text` `--muted` `--dim` | Text levels | white → grey |

Change one value and it updates everywhere.

---

## 4. Animation effects: where to tune them

| Effect | CSS (search for) | What to change |
|---|---|---|
| Scanlines | `body::before` | `rgba(0,0,0,.14)`: higher = stronger lines |
| Moving scan bar | `body::after` | Its alpha `.025`; speed in `scanbar 8s` |
| Cursor light + click burst | `.glow` | 48px circle (same size as the cursor), brightness `.16`; held-down state `.glow.down`; click ring `burst .5s` grows to `scale(1.9)` |
| Boot screen | `#boot` + JS `lines` | Total time `1300` ms in JS; shown once per browser session |
| Glitch (name, project numbers) | `.glitch`, `@keyframes g1/g2` | `5s` cycle; glitching happens in the last ~15% of it |
| Ticker | `.ticker div` | Speed `marquee 40s` |
| Heading decode | JS `scramble()` | `total = 26` frames |
| Scroll reveal | `.reveal` | Distance `26px`, duration `.7s`; stagger `90` ms in JS |
| Angled corners | `--cut: 14px` | `0` gives square corners |
| Project scanner line | `.visual::after` | `opacity: .22`, speed `scanv 4.5s` |
| Targeting reticle | `.reticle` | Size `150px` (`110px` on mobile); ring speeds `14s` / `3.5s`; lock-on `lock .9s`; follow lag `.08s` |
| Cyber cursor | `cyber cursor` comment (`html` and `a, button` rules) | Inline SVGs, 48×48 (about 2× a normal cursor; browsers allow up to 128). Change `width`/`height` **and** the hotspot numbers after `)` together. Over project images the cursor is hidden and the reticle acts as the pointer. While the button is held, `html:active` / `a:active` swap in neon (blurred-glow) versions of both shapes. |

**Readability rule:** effects sit *behind* or *beside* text, never on top of it at full strength. If you raise any brightness above, check that body text still reads easily.

---

## 4b. Analytics

**Open:** https://nguyenquocthinh.cv/analytics (redirects to the GoatCounter dashboard; only you can log in).

GoatCounter is cookieless and stores no personal data, so the site needs no consent banner. You see **how many** people visit and **from where** (country, referrer such as Google or LinkedIn, browser, device, screen size), but **not who** they are.

| Event name in the dashboard | Fired when someone… |
|---|---|
| *(page path `/`)* | opens the site |
| `project-view: <title>` | switches to a project in the gallery (thumbnail or arrows) |
| `project-link: <title>` | clicks "View project →" |
| `contact: get-in-touch` | clicks the hero "Get in touch" button |
| `contact: email` | clicks any email link |
| `social: GitHub` / `social: LinkedIn` | clicks a social icon |
| `cv-download` | clicks the CV button |
| `link: <url>` | clicks any other external link |

- Event names are built from the project `<h3>` titles automatically, so new projects and links need no extra code. The logic is the `Analytics events` block in the first `<script>`.
- **Don't count your own visits:** open https://nguyenquocthinh.cv/#toggle-goatcounter once in each browser you use.
- Local previews (`file://`, `localhost`) are never counted.
- To switch provider, replace the `data-goatcounter` script tag at the end of `index.html` and the one-line `track()` function.

---

## 5. Deploying

```bash
git add -A
git commit -m "Describe the change"
git pull --rebase   # GitHub sometimes commits to CNAME itself (see §8)
git push
```

GitHub Pages rebuilds in about a minute. Check it at https://nguyenquocthinh.cv (hard refresh: `Ctrl+F5`).

### With Claude Code (recommended)

Open Claude Code in this folder and ask in plain language, for example:
- *"Add my project X with this description and link …"*
- *"Replace the experience section with this CV"* (attach a PDF)
- *"Make the reticle smaller"* / *"change the accent colour to purple"*
- *"Check the DNS for nguyenquocthinh.cv"*

Claude edits `index.html`, previews it, commits and pushes. For domain and DNS tasks it uses the **Ola.cv MCP server** (`ola-cv`, set up for your user account; it needs a one-time `/mcp` → Authenticate).

---

## 6. Domain and DNS

| Type | Name | Value | Proxied |
|---|---|---|---|
| A | @ | 185.199.108.153 | **off** |
| A | @ | 185.199.109.153 | **off** |
| A | @ | 185.199.110.153 | **off** |
| A | @ | 185.199.111.153 | **off** |
| CNAME | www | skipclassgogym.github.io | **off** |

- **Keep proxying off.** GitHub must reach the domain directly to renew the HTTPS certificate.
- In the Ola.cv tools, give record names in full (`www.nguyenquocthinh.cv`) or as `@`. A bare `www` is rejected.
- The domain renews automatically. Check the expiry date on ola.cv once a year anyway.
- HTTPS is enforced in GitHub Pages settings, so `http://` redirects to `https://`.

---

## 7. Before you publish a bigger change

- [ ] Desktop (≥ 1200 px) and phone (≈ 375 px) widths: nothing cut off on the right
- [ ] With *Reduce motion* turned on in the OS: the page is fully visible, with no blank sections
- [ ] All `<!-- EDIT -->` placeholders for the parts you changed are replaced
- [ ] Links work (projects, socials, CV, email)
- [ ] New images are compressed (WebP, < 200 KB)

Quick headless screenshot on Windows (Edge):

```bash
"/c/Program Files (x86)/Microsoft/Edge/Application/msedge.exe" --headless=new --hide-scrollbars \
  --window-size=1400,2700 --virtual-time-budget=5000 --screenshot=shot.png "file:///D:/cv/index.html"
```

(Headless Edge won't go below ~490 px wide. To test phone width, load the page in a 375 px `<iframe>`.)

---

## 8. Troubleshooting

| Problem | Cause → fix |
|---|---|
| `git push` rejected ("fetch first") | GitHub committed to `CNAME` itself (it does this when the domain is changed in Settings). Run `git pull --rebase`, then `git push`. |
| Site shows the old version | Browser or CDN cache. Hard refresh, or wait about 10 minutes. |
| HTTPS certificate missing | DNS must point straight at GitHub (proxying off). In Settings → Pages, remove the custom domain, save, add it back and wait up to an hour. |
| Domain shows a GitHub 404 | The `CNAME` file is missing, or the Pages source isn't `main` / root. |
| Animations not running | The visitor has *Reduce motion* on. This is intended. |

---

## 9. Scaling: when and how to grow

The single-file setup is deliberate: it is the fastest to load and the easiest to change. Move to the next step only when its trigger actually happens.

| When this happens | Do this |
|---|---|
| `index.html` passes ~1,500 lines, or several people edit it | Split into `css/site.css` and `js/site.js` and link them. The HTML stays the same. |
| More than ~8 projects | Give each project a page in `projects/<name>.html` and link to it from its card. Keep the gallery for the top 4–6. |
| You want a blog or write-ups | For 1–5 posts, add plain `posts/<slug>.html` files that copy the page shell. Past that, move to a static site generator (**Astro** or **Eleventy**) that reads Markdown, and keep this design as its layout. GitHub Pages hosts either one via an Actions workflow. |
| Content changes often but layout doesn't | Move the projects and experience lists into `data.json` and render them with a small script, so edits never touch the HTML. |
| A Vietnamese version | Add `vi/index.html` and a language toggle link, plus `<link rel="alternate" hreflang="vi">` tags. |
| You want a contact form | Use a hosted form endpoint (e.g. Formspree), so you don't need a backend. |
| GoatCounter's dashboard isn't enough (funnels, session replays) | Move to Umami or PostHog: swap the script tag and `track()`. |
| Better search and sharing | Add an `og:image` (1200×630 PNG), `sitemap.xml`, `robots.txt`, and JSON-LD `Person` data in `<head>`. |
| You need server code (AI demos, APIs) | Keep the site static. Host the demo separately (e.g. Hugging Face Spaces, Vercel or Cloud Run) on a subdomain such as `demo.nguyenquocthinh.cv` (a CNAME record in Ola.cv) and link to it. |

### Performance budget (keep it fast)
- First load under 300 KB, not counting project images.
- No JS frameworks for this page; everything runs on native browser features.
- Images in WebP with `loading="lazy"` on anything below the hero.
