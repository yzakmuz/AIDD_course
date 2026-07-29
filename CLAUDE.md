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
- `pnpm lint:fix` — ESLint with autofix
- `pnpm format` — Prettier, writes changes
- `pnpm format:check` — Prettier, check only
- `pnpm test` — Vitest, single run
- `pnpm test:watch` — Vitest, watch mode
- `pnpm typecheck` — `tsc --noEmit`
- `pnpm check` — typecheck + lint + format:check + test, in that order
- `pnpm start` — serve the production build

## Tooling notes

- **Prettier** — config in `.prettierrc.json` (double quotes off, i.e.
  double-quoted strings; trailing commas), ignores in `.prettierignore`.
  Uses `prettier-plugin-tailwindcss` to auto-sort Tailwind class lists.
  `eslint-config-prettier` is appended last in `eslint.config.mjs` so
  Prettier and ESLint never disagree on formatting.
- **Vitest** — config in `vitest.config.ts` (jsdom environment, globals
  on, `vite-tsconfig-paths` so the `@/*` alias resolves in tests).
  `vitest.setup.ts` wires up `@testing-library/jest-dom` matchers.
  `tsconfig.json` includes `"types": ["vitest/globals"]` so `describe`
  / `it` / `expect` typecheck without per-file imports.

## CI

- `.github/workflows/check.yml` — GitHub Actions workflow that runs
  `pnpm check` on every push to `main` and on all pull requests. Installs
  dependencies with the `packageManager`-pinned pnpm version via
  `pnpm/action-setup` + `actions/setup-node`.

## Conventions

- Conventional Commits.
- Keep this file current when tooling or structure changes.
