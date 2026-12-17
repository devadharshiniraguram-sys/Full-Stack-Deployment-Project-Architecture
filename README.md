# Aetheris Digital — React + Vite Web Application

A modular, responsive single-page application built with **React 19**, **React Router**, and **Vite**, featuring light/dark mode, route-level code splitting, SEO configuration, and deployment-ready configs for Vercel and Netlify.

## Architecture

```text
src/
├── components/
│   ├── common/      # Reusable UI primitives (Button, Card, Badge, Icon, Reveal, PageLoader)
│   ├── features/    # Interactive domain modules (ProjectCard, ProjectModal, ServiceEstimator, etc.)
│   └── layout/      # Application shell (Navbar, Footer, Layout)
├── context/         # ThemeContext (light/dark persistence + system preference)
├── data/            # Structured domain data (projects, services, team, FAQs)
├── hooks/           # Custom hooks (useDocumentTitle, useInView)
├── pages/           # Lazy-loaded route views (Home, About, Services, Projects, Contact, 404)
├── styles/          # Design tokens, global resets, layout shell, and page grids
└── utils/           # Pure formatting and validation helpers
```

## Local Development

```bash
npm install
npm run dev
```

## Production Build

```bash
npm run build
npm run preview
```

## Deploying for a Public Website URL

### Option A: Vercel (Recommended)
1. Push this folder to a GitHub, GitLab, or Bitbucket repository.
2. Import the repository at [vercel.com/new](https://vercel.com/new) — `vercel.json` automatically configures the Vite build (`npm run build`), output directory (`dist`), cache headers, and SPA fallback rewrites.
3. Click **Deploy** to receive your live `https://<project-name>.vercel.app` URL.

Or deploy directly via CLI:
```bash
npx vercel --prod
```

### Option B: Netlify
1. Push this folder to GitHub/GitLab, or drag and drop the generated `dist/` folder into [app.netlify.com/drop](https://app.netlify.com/drop).
2. `netlify.toml` and `public/_redirects` automatically configure SPA routing (`/* -> /index.html 200`), security headers, and build settings.
3. Your live `https://<site-name>.netlify.app` URL is generated immediately after deploy.

Or deploy directly via CLI:
```bash
npx netlify-cli deploy --prod --dir=dist
```
