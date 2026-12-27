# MangaHub

A monochrome manga catalogue and storefront concept — designed and built as my first web project.

**Live demo:** https://amir021b.github.io/Manga-web-project/

MangaHub is a design-first catalogue for discovering manga: a curated home page, genre browsing, search, and detailed title pages, all wrapped in a black-and-white editorial identity inspired by printed manga.

## Features

- **Curated home page** — “The Big Three” hero (Berserk, Vinland Saga, Vagabond), Most Popular and Latest Updates rows, and genre browsing
- **Explore page** — browse the full catalogue of 24 titles with genre filters, status filtering, and sorting
- **Search** — find titles by name (for example, searching “Berserk” returns exactly one result)
- **Title detail pages** — cover art, rating, status, year, chapter and volume counts, synopsis, and genre tags
- **Save titles** — bookmark manga you want to come back to
- **Distinctive design** — starfield black background, grayscale covers, wide letter-spaced section labels, italic serif subtitles, a floating pill header, and a consistent rounded-card system across every page

## Tech Stack

- [Next.js](https://nextjs.org/) 16 (App Router)
- [React](https://react.dev/) 19
- [TypeScript](https://www.typescriptlang.org/)
- [Tailwind CSS](https://tailwindcss.com/) 4
- [TanStack React Query](https://tanstack.com/query) for data fetching and caching
- [Axios](https://axios-http.com/) for HTTP requests
- [Lucide](https://lucide.dev/) icons
- [next-themes](https://github.com/pacocoursey/next-themes) for theme handling

Deployed to GitHub Pages via GitHub Actions.

## Getting Started

```bash
# Install dependencies
npm install

# Run the development server
npm run dev
```

Then open http://localhost:3000 in your browser.

```bash
# Build for production
npm run build
```

## Project Structure

```
src/
  app/         # Routes (home, explore, search, manga detail)
  components/  # Reusable UI components
  constants/   # Shared constants
  context/     # React context providers
  data/        # Catalogue data
  hooks/       # Custom hooks
  lib/         # Library setup and helpers
  services/    # Data services
  types/       # TypeScript types
  utils/       # Utility functions
  views/       # Page-level views
```

## Status

MangaHub is currently a **catalogue and design preview**. Browsing, filtering, searching, and title pages work; the in-app reader is not implemented yet (“Coming Soon” on title pages), and the catalogue is a curated local set of 24 titles.

## Roadmap

- [ ] In-app manga reader with volumes and chapters
- [ ] Comments on title pages
- [ ] Accounts with synced saved titles
- [ ] Mobile layout polish
- [ ] Live catalogue data from an API

## About This Project

This was my first web project. The design — the monochrome identity, typography, and layout — is my own work, and I built and shipped it to GitHub Pages while learning frontend development. I am now studying React fundamentals in depth and plan to keep growing MangaHub as I learn.

---

Built by [amir021b](https://github.com/amir021b)
