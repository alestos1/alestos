---
name: project-knowledge
description: Use at the start of tasks to locate project context quickly via AGENTS.md and docs/knowledge-base.md, and at the end of tasks whenever features, components, or architecture change to keep docs/knowledge-base.md up to date.
---

# Project Knowledge Navigation & Maintenance

Follow this workflow to orient quickly without reading every file in the repository, and to keep the project's knowledge base accurate for future agents.

## 1. Finding What You Need (Start of Task)

1. Read `AGENTS.md` (if not already in context) for commands, stack, and top-level map.
2. Read `docs/knowledge-base.md` to see the current **Feature & Component Inventory**, conventions, and build/deployment setup.
3. Open only the files listed for the feature or area you are changing.
4. If you need Svelte 5 API or runes guidance and `@sveltejs/mcp` is available, prefer querying it over guessing.

## 2. Writing & Updating Knowledge (End of Task)

Whenever you add, modify, or remove a feature, component, route, dependency, or workflow:

1. Run `npm run check` (or `npm run build`) to verify types and Svelte compilation.
2. Update `docs/knowledge-base.md`:
   - Add/update the **Feature & Component Inventory** table with the feature name, exact file paths, and a brief description of implemented behavior.
   - Update **Architecture & Conventions** or **Build, CI/CD & Tooling** if dependencies, styling systems, scripts, or workflows changed.
   - Remove references to deleted files or retired features.
3. Update `AGENTS.md` only if top-level commands, core stack, or primary directories changed.
4. Keep descriptions concise and grounded in the actual files you edited or verified.
5. Keep all agent documentation, skills, and config vendor-neutral (use `AGENTS.md`, `docs/knowledge-base.md`, `.agents/skills/`, and `.mcp.json`; avoid vendor-specific files or instructions unless requested).
6. Commit changes incrementally: group each self-contained, verified change (along with its `docs/knowledge-base.md` update) into its own logical commit rather than bundling unrelated changes together.
