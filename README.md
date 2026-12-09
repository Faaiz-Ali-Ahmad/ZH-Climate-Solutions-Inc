<div align="center">

<a href="https://zh-climate-solutions-inc.vercel.app"><picture><source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Faaiz-Ali-Ahmad/Faaiz-Ali-Ahmad/main/assets/project-zh-climate-light.svg"/><img src="https://raw.githubusercontent.com/Faaiz-Ali-Ahmad/Faaiz-Ali-Ahmad/main/assets/project-zh-climate.svg" width="560" alt="ZH Climate Solutions Inc. website"/></picture></a>

# ❄️🔥 ZH Climate Solutions Inc.: Website

**Business website for a heating, cooling, plumbing and electrical company serving Brampton, the GTA and Ontario, built to get appointments booked.**

### [▶ Visit the live site](https://zh-climate-solutions-inc.vercel.app)

![HTML](https://img.shields.io/badge/HTML-E34F26?logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-339933?logo=nodedotjs&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-000?logo=threedotjs&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000?logo=vercel)

</div>

## ✨ Highlights
- **3-step booking flow** (service → day and arrival window → contact details) on every page
- **64+ generated pages:** 10 services, 54 job pages and 50+ searchable service areas
- **Chat assistant** that answers questions, gives safety guidance and can fill in the booking form
- **3D homepage** with a gradient scene and chrome logo
- **Security-first:** strict headers, an allowlisted server, rate-limited chat API, no stored personal data

## 🚀 Run it
    npm start      →  http://127.0.0.1:4173   (Ctrl+C to stop)
No npm install needed. You can also open `public/index.html` directly in a browser.

## 📁 Project structure
```
public/                      the website (this is the folder you host)
  index.html                 homepage with booking in the hero
  book.html                  booking page
  service-areas.html         50+ Ontario communities, with search
  privacy.html
  config.js                  form endpoint, chat setting, phone and email
  robots.txt, _headers       crawler rules, security headers for static hosts
  services/<service>/
    index.html               service overview (10 services)
    <job>.html               one page per job (54 pages)
  assets/
    css/                     style.css, fonts.css
    js/                      main.js, chat.js, kb.js (generated), app.bundle.js (generated)
    img/                     optimised photos
    favicon.svg
server/
  server.mjs                 local and production server for public/ and /api/chat
  chat-core.mjs              AI chat backend (reads the API key from the environment)
  kb.json                    chat knowledge base (generated)
  netlify-chat.mjs           optional Netlify Function wrapper
src/
  content/data.mjs           all site text: services, areas, brands, FAQs, trust points
  content/subpages.mjs       text for each job page
  build/build.mjs            page generator (writes public/*.html and the knowledge base)
  build/icons.mjs            icon set
  3d/                        homepage 3D gradient and chrome logo (source of app.bundle.js)
```

## ✏️ Editing content
Edit the text in `src/content/`, then run:
    npm run build
This regenerates every page in `public/`. Styling is in `public/assets/css/style.css`. To change the homepage 3D, edit `src/3d/` and run `npm run build:3d`.

## 🧩 Features in detail
- **Booking form** on the homepage, booking page and every service page, in 3 steps: service, then day and arrival window, then contact details. There's an "urgent" option that tells people to call.
- **Two-level Services menu**: hover a service to see its job pages. On phones, each service expands.
- **"Book a free consultation" panel**: an orange tab on the right edge of every page opens a quick call-back form.
- **Chat assistant** on every page:
  - Built-in mode (default) answers about services, areas, brands, FAQs and pricing policy, gives safety guidance for gas smells, CO alarms, sparks and floods, and can fill in the booking form.
  - AI mode: set an Anthropic API key before starting the server:
        Windows (Command Prompt):  set ANTHROPIC_API_KEY=your-key  then  npm start
        Windows (PowerShell):      $env:ANTHROPIC_API_KEY="your-key" ; npm start
        Mac/Linux:                 ANTHROPIC_API_KEY=your-key npm start
    Optional CLAUDE_MODEL overrides the default model (claude-haiku-5-5). On static hosting without a server, the chat uses built-in mode automatically.
  - Safety questions are always answered by the built-in rules.

## 📬 Receiving bookings
By default a booking opens the visitor's email app with everything filled in, addressed to zhclimatesolutions@gmail.com.
**Recommended before launch:** create a free form at https://formspree.io (or https://web3forms.com) and paste the URL into `public/config.js` → `formEndpoint`. Bookings will then go straight to the inbox.

## ☁️ Deploying
- **Vercel** (set up in `vercel.json`): import this repo at vercel.com/new and click Deploy, with no settings to change. Every push to `main` redeploys automatically. While the site is a prototype, `vercel.json` sends `X-Robots-Tag: noindex` so search engines don't list it. Remove that header at launch.
- **Static host** (Netlify, Cloudflare Pages, Vercel): publish the `public/` folder. Security headers come from `public/_headers`.
- **Node host** (for AI chat): run `npm start` with HOST=0.0.0.0 behind HTTPS, and set ANTHROPIC_API_KEY in the host's environment settings (plus ALLOWED_ORIGINS=https://your-domain, and TRUST_PROXY=1 behind a reverse proxy).

## ✅ Launch checklist
- The claims used come from ZH's own flyers: licensed and insured, free estimates, 24/7 emergency service.
- Confirm the service-area list and that every listed service is offered.
- Add real Google reviews, licence numbers and any warranty or financing details once you have them.

## 🔒 Security
- **No secrets in the code.** The API key is read only from the environment on the server and is never sent to the browser. `.gitignore` blocks `.env` files.
- **The server only serves files in public/**, through an allowlist. Source code, server files and dot-files return 404, including upper/lower-case tricks on Windows.
- **Headers**: CSP, X-Frame-Options, nosniff, Referrer-Policy and Permissions-Policy (plus HSTS on static hosts).
- **Chat API**: same-site requests only, JSON only, 16 KB body limit, 12 messages per minute per visitor, a site-wide hourly cap (AI_HOURLY_LIMIT, default 300) and a 20-second timeout.
- **Forms**: length limits, a phone check, a spam honeypot, and everything shown back is escaped. They only post to https form services.
- **No logins, accounts, database or stored personal data.**

---

<div align="center">

Made by **[Faaiz Ali Ahmad](https://github.com/Faaiz-Ali-Ahmad)** · [Portfolio](https://faaiz-ali-ahmad-portfolio.vercel.app) · [Pixel room](https://faaiz-ali-ahmad.github.io/) · [LinkedIn](https://www.linkedin.com/in/faaiz-ali-ahmad/) · [Let's collaborate](https://faaiz-ali-ahmad.github.io/Faaiz-Ali-Ahmad/)

</div>
