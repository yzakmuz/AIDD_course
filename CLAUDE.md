# CLAUDE.md

## Overview

`aidd_course` is a practice/learning repository built on a freshly bootstrapped
**Next.js 16** app (App Router). It exists to practice workflow (branch → PR →
merge) and dev tooling; there is no real product logic yet.

## Stack

- Next.js 16 (App Router) + React 19
- TypeScript 5 (strict), path alias `@/*` → repo root
- Tailwind CSS v4 (via `@tailwindcss/postcss`)
- Package manager: **pnpm**

## Layout

- `app/layout.tsx` — root layout, Geist fonts, global styles
- `app/page.tsx` — default landing page (only real UI)
- `app/globals.css`— Tailwind + global styles
- `eslint.config.mjs` — ESLint 9 flat config (next core-web-vitals + typescript)
- `public/` — static SVG assets

## Commands (pnpm)

- `pnpm dev` — dev server
- `pnpm build` — production build
- `pnpm lint` — ESLint
- `pnpm start` — serve the production build

> Note: formatter, tests, `typecheck`, and a unified `check` script are being
> added per `PLAN.md`. Once implemented, update this section to include:
> `format` / `format:check`, `test` / `test:watch`, `typecheck`, `check`.

## Conventions

- Conventional Commits.
- Keep this file current when tooling or structure changes.
