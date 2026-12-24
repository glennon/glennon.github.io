# Personal Webpage

Repository for my personal website at **[alanglennon.com](https://alanglennon.com)** (and **[glennon.github.io](https://glennon.github.io)**).

## Where to Edit Content

- **Journal / Blog posts:** `blogData.tsx`
- **Projects:** `pages/Projects.tsx`
- **About & Resume card:** `pages/About.tsx`
- **Sidebar & Navigation:** `Sidebar.tsx`
- **Images, PDFs, & static files:** `public/`

## Preview Locally

First time on a new machine:
```bash
npm install
```

Start the local dev server (auto-reloads as you edit):
```bash
npm run dev
```

## Deploy

Pushing to `master` automatically builds and deploys the site via GitHub Actions (`.github/workflows/deploy.yml`).

*(If you ever want to deploy manually from your terminal to the `gh-pages` branch instead, run `npm run deploy`.)*

## Built With

React, TypeScript, Vite, and Tailwind CSS. Converted from the original Jekyll site with Google Gemini.
