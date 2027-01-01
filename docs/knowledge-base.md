# Project Knowledge Base — `alestos`

This document is the living source of truth for `alestos` (`alestos.com`). Read this first to understand what exists, where it lives, and how the project is structured—without scanning every file.

## 1. Architecture & Conventions

- **Framework:** Svelte 5 with `runes: true` enforced globally in `svelte.config.js`. Use Svelte 5 runes (`$state`, `$derived`, `$effect`, `$props`) rather than legacy Svelte 4 reactive syntax.
- **Language:** TypeScript (`tsconfig.json` for app code, `tsconfig.node.json` for Vite/Node config).
- **Bundler:** Vite (`vite.config.ts`) with `@sveltejs/vite-plugin-svelte`.
- **Entry Point:** `index.html` -> `src/main.ts` -> mounts `src/App.svelte` into `#app`.
- **Styling:** Component-scoped `<style>` blocks in `.svelte` files (currently minimal, using logical CSS properties such as `min-block-size`).
- **Verification:** `npm run check` runs both `svelte-check` and `tsc`; `npm run build` runs `npm run check` followed by `vite build`.
- **Git Commits:** Use incremental, atomic commits—one commit per logical, buildable change (including its `docs/knowledge-base.md` update), rather than bundling unrelated changes together.

## 2. Feature & Component Inventory

| Feature / Area | Files | Description |
| --- | --- | --- |
| App Bootstrap | `index.html`, `src/main.ts` | Mounts root `App.svelte` into `#app`. |
| Launch Milestone Checklist | `src/App.svelte` | Displays a centered checklist of site launch milestones using Svelte 5 `$state` and disabled checkboxes. |
| Custom Domain | `public/CNAME` | Configures GitHub Pages custom domain (`alestos.com`). |

## 3. Build, CI/CD & Tooling

- **CI/CD (`.github/workflows/pages.yml`):**
  - Triggers on push to `main` or manual `workflow_dispatch`.
  - Uses Node.js 24, runs `npm ci` and `npm run build`, and deploys `dist/` to the `github-pages` environment via GitHub's official Actions artifact flow (`actions/configure-pages`, `actions/upload-pages-artifact`, `actions/deploy-pages`)—not a `gh-pages` branch (requires GitHub **Settings -> Pages -> Source: GitHub Actions**).
- **MCP Configuration:**
  - `.mcp.json` registers `@sveltejs/mcp` for Svelte 5 documentation and diagnostics. Clients that do not discover this file can configure the same server in their own settings.

## 4. Maintenance Protocol (For Agents)

When adding or changing features in this repository:

1. **Before coding:** Check Section 2 above to locate relevant files instead of reading the entire codebase.
2. **After coding:** Run `npm run check` (or `npm run build`).
3. **Update this file:**
   - Add or update rows in **Section 2 (Feature & Component Inventory)** with the feature name, file paths, and concise behavior summary.
   - Update **Section 1** or **Section 3** if new libraries, routing, state patterns, scripts, or workflows are introduced.
   - Keep entries concise and factual—document what is implemented, not speculative plans.
