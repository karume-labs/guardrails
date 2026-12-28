# AGENTS.md

This repository is the **single source of truth** for coding standards across all
projects in the organization. Read it fully before writing code.

Keep this filename exact: Codex discovers `AGENTS.md` as the project instruction
entry point, and Claude Code uses it when the project has no `CLAUDE.md`.

## How to use this

- **Read `rules/AGENT-USAGE.MD` first** - it defines load order and the exact
  task workflow for AI agents. This file is the entry point for agents.
- Then read `rules/*.MD` in order. Each file is self-contained and under 150
  lines.
- Consult `examples/*.MD` for canonical, copy-ready code patterns.
- When a rule and a refactor conflict, follow the rule. If a rule is
  ambiguous, preserve the surrounding code's existing conventions.

## Rules index

| File                                        | Scope                                        |
| :------------------------------------------ | :------------------------------------------- |
| `rules/AGENT-USAGE.MD`                      | How agents load + apply these rules          |
| `rules/SKILL-CREATION.MD`                   | Guidance for creating and maintaining skills |
| `rules/GENERAL.MD`                          | Functions, exports, imports, file size       |
| `rules/FALLBACKS.MD`                        | No `??`/`||`/`as` on already-typed values    |
| `rules/NAMING.MD`                           | Folders, files, symbols naming               |
| `rules/FEATURE-FOLDER.MD`                   | Feature-based folder architecture            |
| `rules/SEEDING.MD`                          | Database seeding pattern                      |
| `rules/DRIZZLE.MD`                          | Drizzle tables, relations, client, migrations|
| `rules/ENV-VARS.MD`                         | Typed env parsing per package                |
| `rules/VALIDATION.MD`                       | TypeBox (Elysia) vs Zod (elsewhere)          |
| `rules/AUTH.MD`                             | Better Auth, admin guards, protected routes  |
| `rules/REACT.MD`                            | Components, props, server/client split       |
| `rules/NEXTJS.MD`                           | App Router, routing, metadata                |
| `rules/REACT-NATIVE.MD`                     | React Native, Expo, app.json plugins         |
| `rules/REACT-NATIVE-REUSABLES.MD`           | React Native Reusables (shadcn style)        |
| `rules/STYLING.MD`                          | Mantine + shadcn, check variants/props first, no overrides |
| `rules/DATA-FETCHING.MD`                    | TanStack Query, keys, service colocation     |
| `rules/API-CONTRACT.MD`                     | End-to-end type safety (shared principles)   |
| `rules/ORPC.MD`                           | oRPC folder structure + client + React Query |
| `rules/ELYSIA-EDEN.MD`                    | Elysia + Eden standalone API stack           |
| `rules/STATE-MANAGEMENT.MD`                 | nuqs, URL-driven state                       |
| `rules/DATA-TABLES.MD`                      | Admin table shell, columns, row actions      |
| `rules/DATA-TABLE-TOOLBAR.MD`               | Admin filter toolbar, fields, sorting        |
| `rules/PRODUCTS-PAGE.MD`                    | Catalog listing + filter panel + mobile      |
| `rules/SEO.MD`                              | SEO config component, OG metadata            |
| `rules/TOOLING.MD`                          | Biome, typecheck, guardrails CLI, lefthook   |

## Examples index

| File                                  | Copy-ready pattern                              |
| :------------------------------------ | :---------------------------------------------- |
| `examples/ORPC-STACK.MD`              | Full oRPC server -> client -> React-Query stack |
| `examples/ELYSIA-EDEN.MD`             | Elysia app assembly + treaty client             |
| `examples/TANSTACK-QUERY.MD`          | keys.ts + queries.ts + mutations.ts             |
| `examples/DATA-TABLE.MD`              | Shared table shell, states, pagination footer    |
| `examples/DATA-TABLE-COLUMNS.MD`      | Column factory with linked + action cells        |
| `examples/DATA-TABLE-INTERACTIVE-CELLS.MD` | Cells that are buttons with row actions     |
| `examples/DATA-TABLE-ROW-ACTIONS.MD`  | Two inline actions + overflow menu + confirm     |
| `examples/DATA-TABLE-TOOLBAR.MD`      | Filter toolbar shell (sort, view, clear)         |
| `examples/DATA-TABLE-TOOLBAR-FIELDS.MD` | Date range, select, multi-select fields        |
| `examples/DATA-TABLE-STATE.MD`        | Shared nuqs list state for admin tables          |
| `examples/DATA-TABLE-VIEW.MD`         | View wiring: toolbar + table + query             |
| `examples/PRODUCTS-PAGE.MD`           | Catalog two-region layout + mobile drawer        |
| `examples/CATALOG-GRID.MD`            | Listing region: chips, filter trigger, grid      |
| `examples/CATALOG-FILTERS.MD`         | One filter panel for sidebar + drawer            |
| `examples/CATALOG-PRICE-FILTER.MD`    | Price slider, inputs, presets + helpers          |
| `examples/CATALOG-FILTER-STATE.MD`    | nuqs catalog state + infinite query              |
| `examples/SEO-METADATA.MD`            | SEO component and generateMetadata              |
| `examples/ERROR-HANDLING.MD`          | Typed error classes + global onError plugin      |
| `examples/GUARDRAILS-SCRIPT.MD`       | Guardrails AST/regex check script (`scripts/guardrails.ts`) |
| `examples/MOBILE-PATTERNS.MD`         | Toasts, haptics, push/live alerts, onboarding, long-press help |

## Hard rules (non-negotiable)

1. No file exceeds `~150` lines. Split on growth.
2. No relative imports. Absolute path aliases only.
3. Components and functions are arrow functions with named exports.
4. Every project is organized feature-first (rails between API and web).
5. Let the UI library own styling. Check available variants and props first; no `className`/`style` overrides.
6. Server state goes through TanStack Query; every rule in
   `rules/API-CONTRACT.MD` and `rules/ORPC.MD` is mandatory for
   end-to-end type safety.
