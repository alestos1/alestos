# AGENTS.md

Vendor-neutral instructions for AI coding agents working in the `alestos` repository.

## Project Overview

- **Project:** `alestos` (`alestos.com`)
- **Stack:** Svelte 5 (runes mode enforced in `svelte.config.js`), TypeScript, Vite
- **Deployment:** Static build (`dist/`) deployed to GitHub Pages on push to `main` via `.github/workflows/pages.yml` with custom domain `public/CNAME`.

## Start Here (Do Not Scan the Whole Repo)

1. Read `docs/knowledge-base.md` first for the current feature inventory, architecture, conventions, and file map.
2. Only read the specific source files relevant to your task.
3. If your environment supports MCP, `.mcp.json` registers `@sveltejs/mcp` for Svelte 5 documentation and checks. Configure your client to use this registration if needed.

## Commands

- `npm run dev` — Start the Vite dev server.
- `npm run check` — Run `svelte-check --tsconfig ./tsconfig.json && tsc -p tsconfig.node.json`.
- `npm run build` — Run `npm run check` and build production assets into `dist/`.
- `npm run preview` — Preview the production build locally.

Always run `npm run check` (or `npm run build`) after making code changes.

## Git Commit Convention

- **Prefer incremental, atomic commits:** Make one commit per logical, self-contained change (e.g., a feature + its `docs/knowledge-base.md` update), keeping each commit in a passing state (`npm run check` / `npm run build`).
- **Avoid catch-all commits:** Do not bundle unrelated work (such as app features, CI/CD workflows, and standalone tooling/doc refactors) into a single commit.

## Repository Map

- `src/main.ts` — App entry point mounting `App.svelte` to `#app`.
- `src/App.svelte` — Root Svelte component.
- `public/CNAME` — Custom domain configuration (`alestos.com`).
- `docs/knowledge-base.md` — Living project knowledge base (features, architecture, conventions).
- `.agents/skills/project-knowledge/SKILL.md` — Skill for navigating and maintaining the project knowledge base.
- `.github/workflows/pages.yml` — GitHub Pages CI/CD workflow.

## Engineering & Advisory Standards

- **Proactively recommend best practices:** When the user asks for an approach or implementation, always point out the modern, recommended way (industry standards, framework best practices, security, and maintainability) and warn against outdated, deprecated, or insecure alternatives before proceeding.
- **Stay vendor-neutral when reading/writing agent files:** Read from and write to standard, vendor-neutral locations (`AGENTS.md`, `docs/knowledge-base.md`, `.agents/skills/`, `.mcp.json`) and standard Markdown/code formats. Do not introduce vendor-specific agent directories, rules, or tool-specific instructions unless explicitly requested.

## Mandatory Knowledge Base Maintenance

Whenever you add, modify, or remove a feature, component, route, build script, or architectural convention:

1. **Update `docs/knowledge-base.md`** before finishing so future agents have an accurate map without reading all source files.
2. **Update `AGENTS.md`** only if top-level commands, stack, or repository structure change.
