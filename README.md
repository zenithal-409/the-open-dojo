<div align="center">

# The Open Dojo

**A free martial arts reference library — styles, kata, ranks, terminology and syllabi.**

[![Live site](https://img.shields.io/badge/live-site-2ea44f?logo=githubpages&logoColor=white)](https://zenithal-409.github.io/the-open-dojo/)
![Astro](https://img.shields.io/badge/Astro-BC52EE?logo=astro&logoColor=white) ![HTML](https://img.shields.io/badge/HTML-E34F26?logo=html5&logoColor=white) ![Static site](https://img.shields.io/badge/static-site-2ea44f) ![GitHub Actions](https://img.shields.io/badge/Actions-2088FF?logo=githubactions&logoColor=white)

[![Stars](https://img.shields.io/github/stars/zenithal-409/the-open-dojo?style=flat&logo=github&label=stars)](https://github.com/zenithal-409/the-open-dojo/stargazers) [![Last commit](https://img.shields.io/github/last-commit/zenithal-409/the-open-dojo?style=flat)](https://github.com/zenithal-409/the-open-dojo/commits)

[Live site](https://zenithal-409.github.io/the-open-dojo/) · [Quick start](#quick-start) · [How it works](#how-it-works) · [Features](#features)

</div>

---

Fifteen pages cover roughly **139 martial arts**, **28 in-depth art profiles**
and a searchable library of about **330 entries**: kata and forms, technique
groups, ranks and belts, sparring, self-defence, weapons, history, fitness and
representative syllabi.

Pure static. Open it in a browser and it works.

## Features

| | Feature | What it does |
| --- | --- | --- |
| 🥋 | **139 styles** | Catalogued by region and method, with 28 arts profiled in depth. |
| 📜 | **Kata and syllabi** | Shotokan, Goju-Ryu, Taegeuk, ITF, judo, kobudo and more. |
| 🗣️ | **Terminology** | Counting, commands and ranks in Japanese, Korean and Chinese. |
| 🔎 | **330-entry search** | Client-side search across the whole library. |

## How it works

Each topic is authored as plain HTML and wrapped by Astro:

1. `src/raw/*.html` holds the editable page content.
2. `src/pages/*.astro` wraps each one in the shared dojo layout.
3. Fonts load from Google Fonts when online, with system fallbacks offline.
4. The build is static and deploys straight to Pages.

```mermaid
flowchart LR
  A[src/raw/*.html] --> B[Astro routes]
  C[public/ assets] --> B
  B --> D[static build]
  D --> E[GitHub Pages]
```

## Quick start

**Install and run**

```bash
npm install
npm run dev
```

**Production build**

```bash
npm run build
npm run preview
```

## Project structure

```text
src/raw/     editable HTML pages
src/pages/   Astro routes for all fifteen pages
public/      static assets
```

## Deployment

Every push to `main` builds the site and deploys it to GitHub Pages
through `.github/workflows/deploy.yml`:

**https://zenithal-409.github.io/the-open-dojo/**

The output is fully static — no server, no database, no runtime environment
variables.

## Safety

This is reference information, not instruction. Train under qualified
supervision, and check with a medical professional before starting a contact
art.
