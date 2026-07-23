# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

- `npm run dev` — start the Vite dev server with HMR
- `npm run build` — type-check all TS projects (`tsc -b`) then produce a production bundle (`vite build`)
- `npm run lint` — run ESLint over the repo
- `npm run preview` — serve the built `dist/` locally

There is no test framework configured in this project.

## Architecture

Minimal single-page React application bootstrapped from the Vite React+TS template.

- Entry: [index.html](index.html) loads [src/main.tsx](src/main.tsx), which mounts `<App />` into `#root` inside `<StrictMode>`.
- UI lives in [src/App.tsx](src/App.tsx); styles in [src/App.css](src/App.css) and [src/index.css](src/index.css); static assets in [src/assets/](src/assets/) and [public/](public/).

### React Compiler

The React Compiler is enabled through Babel in [vite.config.ts](vite.config.ts) (`@rolldown/plugin-babel` + `reactCompilerPreset()`), on top of `@vitejs/plugin-react`. Components are auto-memoized by the compiler — do not hand-add `useMemo`/`useCallback`/`memo` for optimization without reason. This affects dev and build performance.

### TypeScript

Composite build via [tsconfig.json](tsconfig.json), which references [tsconfig.app.json](tsconfig.app.json) (app code under `src/`) and [tsconfig.node.json](tsconfig.node.json) (Vite/tooling config). Bundler-mode resolution with strict linting flags enabled (`noUnusedLocals`, `noUnusedParameters`, `erasableSyntaxOnly`, `verbatimModuleSyntax`). `noEmit` is set — type-checking is separate from bundling, which Vite handles.

### Linting

Flat-config ESLint ([eslint.config.js](eslint.config.js)) with `js`, `typescript-eslint` recommended, `react-hooks`, and `react-refresh` (Vite) rulesets. `dist/` is globally ignored.
