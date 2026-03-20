# Mona Mayhem Copilot Instructions

## Build, run, and verification commands
- Install dependencies: `npm install`
- Start local dev server: `npm run dev` (Astro dev server at `http://localhost:4321`)
- Production build: `npm run build`
- Preview production build locally: `npm run preview`

There are currently no dedicated lint or test scripts in `package.json`. For targeted verification, run a single API route check against the dev server:
- `curl http://localhost:4321/api/contributions/octocat`

## High-level architecture
- Runtime app code lives in `src/` as an Astro server output project (`astro.config.mjs` sets `output: 'server'` with `@astrojs/node` standalone adapter).
- UI entry point is `src/pages/index.astro`.
- Server API surface is file-routed under `src/pages/api/**`; `src/pages/api/contributions/[username].ts` is the contribution-proxy endpoint intended to fetch `https://github.com/{username}.contribs` and return JSON.
- `docs/` contains static workshop pages and assets used for GitHub Pages publishing, separate from the Astro runtime app.
- Deployment workflow (`.github/workflows/deploy.yml`) currently publishes `docs/` content to GitHub Pages by copying to `_site`, rather than deploying Astro `dist/`.

## Repository-specific conventions
- This repository is a workshop starter: core app files are intentionally scaffolded with TODOs/placeholders (for example, API route returns `501 Not implemented` initially). Keep iterative, instructional structure intact unless asked to fully complete features.
- TypeScript strictness is inherited from `astro/tsconfigs/strict` (`tsconfig.json`), so prefer explicit interfaces/types and avoid `any` shortcuts.
- Keep route and page behavior aligned with workshop flow:
  - API route path format: `/api/contributions/:username`
  - Main page (`index.astro`) is the battle UI host that progressively gains client-side behavior.
- When editing deployment behavior, treat Astro app runtime and `docs/` static workshop site as separate delivery paths; confirm which target the change should affect before altering workflows.
