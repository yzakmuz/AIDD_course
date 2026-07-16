# PLAN.md — Add linter, formatter, tests, and a unified runner to `aidd_course`

> Execution plan intended to be run by a separate agent (e.g. Sonnet 5).
> Before starting tooling work, ensure `CLAUDE.md` exists (it does) and refresh it in the final phase.

## Context

`aidd_course` is a freshly bootstrapped **Next.js 16** (App Router) app — **React 19**, **TypeScript 5**, **Tailwind CSS v4**, package-managed with **pnpm**. It is a learning/practice repo (the README notes it's used to practice the branch → PR → merge workflow). There is no real application logic yet: only the default `app/page.tsx`, `app/layout.tsx`, and `app/globals.css`.

Current dev-tooling state:

- **Linter** — already present: ESLint 9 flat config in `eslint.config.mjs` (`eslint-config-next` core-web-vitals + typescript), with a `"lint": "eslint"` script. Work here is _formalizing and extending_, not adding from scratch.
- **Formatter** — **missing** (no Prettier).
- **Tests** — **missing entirely** (no runner, no test files).
- **Unified runner** — **missing**.

**Goal:** add a formatter, a test framework with one working test (as infrastructure — not comprehensive coverage), tighten the existing linter, and provide a single `check` script that runs everything. Each phase is a clean, self-contained git commit on a new branch so it can become a practice PR.

### Decisions (already confirmed with the user)

- **Test stack:** Vitest + React Testing Library + jsdom.
- **Git:** new branch `chore/tooling-setup` off `main`; commit after each phase. The **user opens the PR** (do not push or create a PR).
- **Runner:** cross-platform npm script (`pnpm check`) — no shell wrapper.

### Ground rules for the executor

- Use **pnpm** for everything (`pnpm add -D ...`, `pnpm exec ...`). The repo uses pnpm; do not introduce `npm install`/`package-lock.json`.
- After adding each tool, **actually run it** and confirm it passes before committing.
- Keep the default landing page working; if the formatter reflows files, that's expected — commit the reflow.
- Commit messages use Conventional Commits and end with the Co-Authored-By trailer:
  ```
  Co-Authored-By: Claude Opus 4.8 <noreply@anthropic.com>
  ```

---

## Phase 0 — Branch

1. Ensure a clean tree (`git status`). Create the branch off `main`:
   ```bash
   git checkout main
   git checkout -b chore/tooling-setup
   ```
2. `CLAUDE.md` and `PLAN.md` already exist at the repo root. If they are not yet committed, commit them:
   ```
   docs: add CLAUDE.md and PLAN.md
   ```

---

## Phase 1 — Linter (formalize existing ESLint)

ESLint already works; this phase just makes it a first-class, scriptable tool.

1. Add a fix script to `package.json`:
   ```jsonc
   "lint": "eslint",
   "lint:fix": "eslint --fix"
   ```
2. Verify it runs clean:
   ```bash
   pnpm lint
   ```
   Fix any pre-existing violations surfaced (the default template is expected to be clean).
3. Commit:
   ```
   chore(lint): add lint:fix script and verify eslint passes
   ```

---

## Phase 2 — Formatter (Prettier, integrated with ESLint + Tailwind)

1. Install dev deps:
   ```bash
   pnpm add -D prettier eslint-config-prettier prettier-plugin-tailwindcss
   ```
   - `eslint-config-prettier` turns off ESLint rules that conflict with Prettier.
   - `prettier-plugin-tailwindcss` auto-sorts Tailwind class lists (this repo is Tailwind-heavy).
2. Create **`.prettierrc.json`**:
   ```json
   {
     "semi": true,
     "singleQuote": false,
     "trailingComma": "all",
     "plugins": ["prettier-plugin-tailwindcss"]
   }
   ```
3. Create **`.prettierignore`**:
   ```
   node_modules
   .next
   out
   build
   coverage
   pnpm-lock.yaml
   *.svg
   ```
4. Wire Prettier compatibility into `eslint.config.mjs` — append `eslintConfigPrettier` **last** so it wins over stylistic rules:
   ```js
   import eslintConfigPrettier from "eslint-config-prettier";
   // ...
   const eslintConfig = defineConfig([
     ...nextVitals,
     ...nextTs,
     globalIgnores([".next/**", "out/**", "build/**", "next-env.d.ts"]),
     eslintConfigPrettier,
   ]);
   ```
5. Add scripts to `package.json`:
   ```jsonc
   "format": "prettier --write .",
   "format:check": "prettier --check ."
   ```
6. Run the formatter over the repo and confirm the checker passes:
   ```bash
   pnpm format
   pnpm format:check
   pnpm lint        # confirm no eslint/prettier conflicts
   ```
7. Commit (the class-sorting / reflow diff is expected):
   ```
   chore(format): add prettier with tailwind plugin and eslint integration
   ```

---

## Phase 3 — Tests (Vitest infrastructure + one working test)

1. Install dev deps:
   ```bash
   pnpm add -D vitest @vitejs/plugin-react vite-tsconfig-paths jsdom \
     @testing-library/react @testing-library/dom @testing-library/jest-dom
   ```
   - `vite-tsconfig-paths` makes the `@/*` path alias (from `tsconfig.json`) resolve in tests.
   - `@testing-library/dom` is a required peer of `@testing-library/react`.
2. Create **`vitest.config.ts`**:
   ```ts
   import { defineConfig } from "vitest/config";
   import react from "@vitejs/plugin-react";
   import tsconfigPaths from "vite-tsconfig-paths";

   export default defineConfig({
     plugins: [tsconfigPaths(), react()],
     test: {
       environment: "jsdom",
       globals: true,
       setupFiles: ["./vitest.setup.ts"],
     },
   });
   ```
3. Create **`vitest.setup.ts`**:
   ```ts
   import "@testing-library/jest-dom/vitest";
   ```
4. Create the one infrastructure test **`app/page.test.tsx`** (renders the existing `Home` page and asserts on its real heading text):
   ```tsx
   import { render, screen } from "@testing-library/react";
   import Home from "./page";

   describe("Home page", () => {
     it("renders the getting-started heading", () => {
       render(<Home />);
       expect(
         screen.getByText(/to get started, edit the page\.tsx file/i),
       ).toBeInTheDocument();
     });
   });
   ```
   > If `next/image` causes issues under jsdom, prefer asserting on the heading text (as above) rather than the image. Do not weaken the assertion to a trivial always-pass.
5. Add scripts to `package.json`:
   ```jsonc
   "test": "vitest run",
   "test:watch": "vitest"
   ```
6. Run and confirm the test passes:
   ```bash
   pnpm test
   ```
7. Confirm the test file doesn't trip ESLint (Testing Library globals like `describe`/`it`/`expect` come from `globals: true`; if ESLint flags them as undefined, add a small globals block to `eslint.config.mjs` scoped to `**/*.test.{ts,tsx}`).
8. Commit:
   ```
   test: add vitest + rtl infrastructure with one passing page test
   ```

---

## Phase 4 — Unified runner + typecheck

1. Add scripts to `package.json`:
   ```jsonc
   "typecheck": "tsc --noEmit",
   "check": "pnpm typecheck && pnpm lint && pnpm format:check && pnpm test"
   ```
   Order = fastest-failing / most-fundamental first: types → lint → format → tests.
2. Run the whole thing end-to-end and confirm green:
   ```bash
   pnpm check
   ```
3. Commit:
   ```
   chore: add typecheck and unified `pnpm check` runner script
   ```

---

## Phase 5 — Finalize docs

1. Update **`CLAUDE.md`** so the "Commands" section reflects the newly added scripts (`format` / `format:check`, `test` / `test:watch`, `typecheck`, `check`) and add a short "Tooling notes" section covering Prettier and Vitest and the files they use.
2. Optionally add a short "Development / Quality checks" section to `README.md` documenting `pnpm check`.
3. Commit:
   ```
   docs: update CLAUDE.md and README with tooling and check commands
   ```
4. Report to the user that the branch is ready and they can open the PR (do **not** push or run `gh pr create`).

---

## Verification (end-to-end)

After all phases, from a clean tree on `chore/tooling-setup`:

1. `pnpm check` → all four steps pass (typecheck, lint, format:check, test).
2. `pnpm test` alone → the single `app/page.test.tsx` passes.
3. `pnpm format:check` → reports "All matched files use Prettier code style!".
4. `pnpm lint` → no errors.
5. `pnpm build` → confirms the app still builds (sanity check that tooling didn't break the app).
6. `git log --oneline` shows the per-phase commits; working tree is clean.

## Files created / modified (summary)

- **New:** `.prettierrc.json`, `.prettierignore`, `vitest.config.ts`, `vitest.setup.ts`, `app/page.test.tsx` (plus `CLAUDE.md`, `PLAN.md` already at root)
- **Modified:** `package.json` (scripts + devDependencies), `eslint.config.mjs` (prettier compat), `pnpm-lock.yaml`, and formatter reflow across existing files
