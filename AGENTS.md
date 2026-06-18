# AGENTS.md

## Project overview

**Mona Mayhem** is a retro arcade-themed web app, built with [Astro](https://astro.build) v5, that compares the GitHub contribution graphs of two users. This repo is the **scaffold/starting point** — most features are intentionally unimplemented and get built incrementally.

- **Framework**: Astro 5 in **SSR mode** (`output: 'server'`) with the [`@astrojs/node`](https://docs.astro.build/en/guides/integrations-guide/node/) standalone adapter. See [astro.config.mjs](astro.config.mjs).
- **Pages & routes**: live in [src/pages/](src/pages/). `.astro` files are pages; files under [src/pages/api/](src/pages/api/) are API endpoints (e.g. [[username].ts](src/pages/api/contributions/[username].ts)).
- **Static assets**: [public/](public/) is served as-is from the site root.
- **Note**: the [workshop/](workshop/) and [docs/](docs/) folders are workshop content, not app code — ignore them when working on the application.

## Build & dev commands

| Command | Purpose |
|---------|---------|
| `npm install` | Install dependencies |
| `npm run dev` | Start the dev server at `localhost:4321` |
| `npm run build` | Build the production server bundle to `dist/` |
| `npm run preview` | Run the built server locally |

There is currently no test runner or linter configured.

## Astro best practices

- **API routes**: export named HTTP handlers (`GET`, `POST`, …) typed as `APIRoute`. For dynamic SSR endpoints, set `export const prerender = false` (see the existing endpoint). Return a standard `Response` with the correct status and `Content-Type`.
- **Dynamic params**: bracket filenames map to params — `[username].ts` exposes `params.username`.
- **Component script vs. markup**: code in the `---` frontmatter fence runs on the server at request time; only what you render reaches the client. Keep secrets and data fetching in the frontmatter.
- **Prefer `.astro` components** for markup and layouts; share UI via components in `src/components/` (create as needed) rather than duplicating HTML across pages.
- **Use `Astro.url` / `Astro.request`** for request data in SSR rather than reimplementing parsing.
- **Validate external input** (e.g. usernames) before calling third-party APIs like GitHub, and handle non-200 upstream responses gracefully.
- Refer to the [Astro docs](https://docs.astro.build) for routing, endpoints, and SSR specifics.
