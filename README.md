<div align="center">

<img src="docs/preview.jpg" alt="Saksham's portfolio on desktop and mobile" width="100%" />

# Saksham — AI Engineer Portfolio

**I build intelligent software that turns data and models into products people can trust and enjoy using.**

[![Live demo](https://img.shields.io/badge/Live_demo-saksham--portfolio--beige.vercel.app-2563eb?style=for-the-badge&logo=vercel&logoColor=white)](https://saksham-portfolio-beige.vercel.app)

[![Next.js](https://img.shields.io/badge/Next.js-15-000000?style=flat-square&logo=nextdotjs&logoColor=white)](https://nextjs.org)
[![React](https://img.shields.io/badge/React-19-149eca?style=flat-square&logo=react&logoColor=white)](https://react.dev)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-v4-38bdf8?style=flat-square&logo=tailwindcss&logoColor=white)](https://tailwindcss.com)
[![GSAP](https://img.shields.io/badge/GSAP-animations-88ce02?style=flat-square&logo=greensock&logoColor=white)](https://gsap.com)
[![Deployed on Vercel](https://img.shields.io/badge/Deployed_on-Vercel-000000?style=flat-square&logo=vercel&logoColor=white)](https://vercel.com)
[![CI](https://github.com/sakshaaamm/saksham-portfolio/actions/workflows/ci.yml/badge.svg)](https://github.com/sakshaaamm/saksham-portfolio/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue?style=flat-square)](./LICENSE)

### 🌐 [saksham-portfolio-beige.vercel.app](https://saksham-portfolio-beige.vercel.app)

</div>

---

## ✨ Highlights

- **Cinematic, scroll-driven home page.** A fixed video background that scrubs forward and backward as you scroll, tinted to a deep blue theme.
- **Real projects with their own pages.** Each project has a hero, description, tech, services and links to GitHub, live apps and dashboards.
- **An Experience page with a "growth mindset" tab view**, introducing two AI products I'm building: an **AI Interviewer** and an **AI Mentor**.
- **A built-in "let's talk" form** plus an email / WhatsApp contact popup.
- **Smooth, polished motion.** GSAP animations, Lenis smooth scrolling and a custom cursor.
- **Responsive.** A dedicated mobile layout with a scroll-driven image swipe in place of the video.
- **Runs with zero configuration.** Supabase and Resend are optional and fail safely when they aren't set up.
- **SEO-ready.** Per-page metadata, Open Graph tags, sitemap, robots.txt and an `llms.txt` for AI crawlers.

## 📸 Screenshots

| Home | Projects |
| :---: | :---: |
| <img src="docs/screenshots/home.jpg" alt="Home page" /> | <img src="docs/screenshots/projects.jpg" alt="Projects gallery" /> |

| Project detail | Experience |
| :---: | :---: |
| <img src="docs/screenshots/project-detail.jpg" alt="Project detail page" /> | <img src="docs/screenshots/experience.jpg" alt="Experience page with AI Interviewer and AI Mentor" /> |

| About | Contact |
| :---: | :---: |
| <img src="docs/screenshots/about.jpg" alt="About page" /> | <img src="docs/screenshots/contact.jpg" alt="Contact page" /> |

<details>
<summary><b>📱 Mobile views</b></summary>
<br />

| Home | Experience | About |
| :---: | :---: | :---: |
| <img src="docs/screenshots/mobile-home.jpg" width="240" alt="Mobile home" /> | <img src="docs/screenshots/mobile-experience.jpg" width="240" alt="Mobile experience" /> | <img src="docs/screenshots/mobile-about.jpg" width="240" alt="Mobile about" /> |

</details>

## 🧭 Pages

| Route | What's there |
| --- | --- |
| `/` | Hero, short intro, and sections that flow into About, Projects and Contact |
| `/projects` | An interactive gallery of my work with LLM / Data / Apps filters |
| `/project/[id]` | Full write-up for each project |
| `/experience` | Credentials, plus the **AI Interviewer** and **AI Mentor** growth campaigns, and a "let's talk" form |
| `/about` | Bio, profile card, tech stack and tools |
| `/contact` | Contact form (email or WhatsApp) |
| `/admin` | Optional admin panel (needs Supabase), for managing projects, inquiries and analytics |

## 🚀 Featured projects

| Project | What it is | Stack |
| --- | --- | --- |
| [**IntentFlow**](https://github.com/sakshaaamm/IntentFlow) | Captures user behavior from AI chat providers (ChatGPT, Claude, Perplexity, Grok) through a Chrome extension and turns it into structured SEO campaign data. I built the backend and data pipelines. | TypeScript, Node.js, Express, PostgreSQL, Redis, React |
| [**Chocolate Sales Analytics**](https://github.com/sakshaaamm/SectionB_G-17_ChocolateSalesDataset) | A data visualization capstone at Newton School of Technology. Five raw retail datasets became business intelligence in Python and Tableau. I was the Visualization Lead on a team of six. | Python, Jupyter, Tableau |
| [**SnapFree**](https://github.com/sakshaaamm/SnapFree) | A fast, native macOS screenshot and screen-recording app with scrolling capture, an annotation editor and OCR. | Swift, SwiftUI, ScreenCaptureKit |

## 🛠 Tech stack

| Layer | Tools |
| --- | --- |
| Framework | Next.js 15 (App Router), React 19 |
| Styling | Tailwind CSS v4 |
| Motion | GSAP + ScrollTrigger, Lenis, Framer Motion |
| Visuals | Custom canvas / WebGL effects (OGL, Three.js) |
| Backend (optional) | Supabase (Postgres), Resend (email), JWT-secured admin |
| Hosting | Vercel |

## 📁 Project structure

```text
src/
├── app/                 Routes (App Router) and API routes
│   ├── experience/      Experience page + content.js (edit the copy here)
│   ├── about/  work/  contact/    Page routes + content.js files
│   ├── project/[id]/    Project detail pages
│   ├── admin/           Optional admin panel
│   └── api/             Contact, subscribe, analytics, works...
├── components/          Navbar, Hero, VideoScrub, ProfileCard, popups...
├── views/               Page-level client views
└── lib/
    ├── site.js          Name, role, email, phone (single source of truth)
    └── theme.js         Background tint and accent colours
docs/                    Setup guide + screenshots
public/                  Images, project art, background video, llms.txt
supabase/                Database migrations (optional)
```

## 💻 Run it locally

```bash
git clone https://github.com/sakshaaamm/saksham-portfolio.git
cd saksham-portfolio
npm install
npm run dev
```

Open <http://localhost:3000>. No environment variables are needed.

```bash
npm run build   # production build
npm run start   # serve the production build
```

### Optional features

Copy `.env.example` to `.env.local` to turn on Supabase (admin panel, analytics, saved projects)
and Resend (contact + newsletter email). Every variable is explained in **[docs/SETUP.md](docs/SETUP.md)**.

## ✏️ Make it yours

Most copy lives in small content files, so you can edit text without touching components:

| File | Controls |
| --- | --- |
| `src/lib/site.js` | Name, role, email, phone |
| `src/app/about/content.js` | Bio, tech list, tools |
| `src/app/experience/content.js` | Experience tabs and the two growth campaigns |
| `src/app/work/content.js` | Projects and their links |
| `src/lib/theme.js` | Background tint and accent colours |

## ☁️ Deploy

The site is deployed on [Vercel](https://vercel.com). To deploy your own copy, import the repo at
<https://vercel.com/new>. The defaults work without changes. Add the variables from `.env.example`
only for the optional features.

## 🙏 Credits and license

Built on the MIT-licensed [Nextjs-cinematic-portfolio](https://github.com/5araang/Nextjs-cinematic-portfolio)
template by Sarang. Content, colour theme, projects, About card and the Experience page are my own.

Released under the [MIT License](./LICENSE).

<div align="center">

**Want to build something with AI?** Say hello at [narotrasaksham0@gmail.com](mailto:narotrasaksham0@gmail.com)

</div>
