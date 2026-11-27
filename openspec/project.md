# Project: TabSpace

## Overview

TabSpace (package name `nextn`, v0.1.2) is a Chrome MV3 extension that turns the
new-tab page and toolbar popup into a project-oriented workspace: links are
organized into **projects → collections → links**, with tasks, notes, todos,
and a calendar scoped per project. It is local-first (data persists in
`chrome.storage`) and fully functional without a backend; an optional
self-hosted Cloudflare backend adds project sync across browsers/devices with
passwordless email-code sign-in, role-based sharing, and an activity feed.
An optional Next.js web frontend (`tabspace-web`) is deployed to Cloudflare.

## Tech Stack

- **Extension / web UI**: TypeScript, Next.js 15 (static export for the
  extension), React 18, Zustand stores, Tailwind CSS 3, Radix UI, dnd-kit,
  react-hook-form + zod (v3), hotkeys-js; tests with Jest + Testing Library
  (jsdom).
- **Backend**: Cloudflare Worker (module service worker), D1 (SQLite),
  Wrangler/Miniflare, zod (v4); tests with Vitest via
  `@cloudflare/vitest-pool-workers`.
- **Tooling**: pnpm workspaces (single root lockfile), ESLint 9 flat config +
  Prettier, esbuild (background service worker build), patch-package.

## Repository Layout

pnpm workspace members:

- **root** (`nextn`) — the Chrome extension: Next.js-based UI (`src/` with
  `app/`, `components/`, `hooks/`, `lib/`, `stores/`, `background/`), jest
  tests, build/packaging scripts (`scripts/`, `post-build.js`), and
  `public/manifest.json` (MV3).
- **`backend/`** (`tab-manager-cloudflare-backend`) — Cloudflare Worker + D1
  sync backend; `wrangler.toml`, D1 migrations, vitest integration tests.
- **`frontend/`** (`tabspace-web`) — web frontend; reuses the extension's
  non-shared `src/` tree via a tsconfig path alias (`@/*` → `../src/*`) and
  imports shared code from `@tabspace/shared`.
- **`packages/shared/`** (`@tabspace/shared`) — TS source package with code
  canonical to both extension and web frontend (`src/lib`, `src/stores`).

Non-workspace dirs: `openspec/` (spec-driven workflow), `scripts/`.

## Build & Verification

Project gates (run from repo root):

- `pnpm run lint` — ESLint over the repo
- `pnpm run typecheck` — `tsc --noEmit`
- `pnpm test` — Jest (extension)
- `pnpm run test:backend` — backend typecheck + Vitest
- `pnpm run build` — lint + typecheck + `next build` + background worker build
  + post-build steps (`pnpm run package` zips; `pnpm run release` = build + package)

OpenSpec work: `openspec status --change <name>` must show all artifacts
complete; `openspec validate <name>` must pass.

## Conventions

- TypeScript throughout; pnpm workspaces with a single root lockfile
  (`pnpm-workspace.yaml` records explicit `allowBuilds` decisions).
- State lives in Zustand stores (`src/stores/`).
- Tests are co-located in `__tests__/` directories next to the code they test.
- Source files target ≤ ~400 lines; large files are split into cohesive
  modules while keeping original import paths re-exported (see
  `code-organization` spec).
- Shared code has one canonical home in `@tabspace/shared`; CI fails if a
  module path exists in both the extension and frontend trees
  (`scripts/check-no-duplicated-frontend-modules.sh`).
- All functional changes go through the OpenSpec workflow: propose a change
  under `openspec/changes/`, implement its `tasks.md`, then archive it into
  `openspec/specs/`. Schema: `spec-driven` (`openspec/config.yaml`).

## Current Capabilities

Capability specs live in `openspec/specs/<name>/spec.md` (24 specs):

- **Extension UX & performance**: `accessible-ui`, `first-run-onboarding`,
  `lazy-loading`, `list-virtualization`, `loading-skeletons`,
  `render-memoization`, `ui-resilience`
- **Extension architecture**: `cross-context-state-sync`,
  `bookmark-mirror-sync`
- **Cloud sync & auth**: `auth-code-flow`, `token-lifecycle`,
  `sync-authorization`, `sync-concurrency`, `sync-error-handling`,
  `sync-performance`, `cloud-reconcile`, `change-log-retention`
- **Backend protection**: `abuse-protection`, `api-rate-limiting`,
  `usage-quotas`
- **Engineering & quality**: `ci-pipeline`, `code-organization`,
  `regression-test-suite`, `release-engineering`
