# Agent Usage Rule

How an AI agent loads and applies these guardrails when working in a project.

Keep the repository entry point named exactly `AGENTS.md`. Codex discovers that
filename directly, and current Claude Code releases use it when no
`CLAUDE.md` exists. A project-local `CLAUDE.md` remains that project's
entry point; rely on the existing file if present.

## Why this file

Reading correct, complete rules at the start of a task changes the code an
agent produces. This file defines the loading order and the task workflow so
the same behavior happens regardless of which agent (opencode, Cursor, Claude,
Codex, ...) is running.

## 1. Surface the rules into context & setup

Agents only follow rules that are actually in their context. Follow the standard setup pattern (as implemented in `vaunt`):

1. **Mirror the guardrails:** Copy or submodule this repository into `.agents/guardrails/` in the target project.
2. **Project-local rules & entry point:**
   - Define project-specific constraints in `.agents/RULES.md` pointing to `.agents/guardrails/AGENTS.md` as the single source of truth.
   - Maintain a root `AGENTS.md` specifying the agent load order, non-negotiable rules, project layout, and verification commands.
3. **Automated guardrails script (`scripts/guardrails.ts`):**
   - Adapt the enforcement script from `examples/GUARDRAILS-SCRIPT.MD` to fit the repo's actual tooling and libraries. **Do not enforce rules for libraries not present** (e.g. no Mantine dot-notation or `no-classname` checks in shadcn repos; no UI checks in backend-only projects).
   - Add `"guardrails": "bun scripts/guardrails.ts"` to root `package.json`.
   - Wire `guardrails` into `lefthook.yml` alongside `biome check` and `bun typecheck`.
4. **Skill discovery:** Link or copy `.agents/skills/karume-guardrails/` into `.agents/skills/` (and `.claude/skills/` if using Claude Code).

## 2. Load order (before writing code)

1. Read `AGENTS.md` - the index + hard rules.
2. Read the **always-on** set:
   - `GENERAL.MD` (baseline TS, imports, arrow functions, 150-line cap)
   - `NAMING.MD` (kebab-case, PascalCase components)
   - `FEATURE-FOLDER.MD` (feature-first rails between API and web)
   - `FALLBACKS.MD` (no `??`/`||`/`as` on already-typed values)
   - `TOOLING.MD` and `ENV-VARS.MD` (commands + typed env)
3. Read the **stack-specific** file(s) for the project:
   - Elysia standalone API → `ELYSIA-EDEN.MD` + `VALIDATION.MD` (TypeBox)
   - oRPC + Next.js → `ORPC.MD` + `VALIDATION.MD` (Zod)
   - Mantine UI → `STYLING.MD` (Mantine sections)
   - shadcn UI → `STYLING.MD` (shadcn sections)
   - React Native / Expo → `REACT-NATIVE.MD`
   - React Native Reusables → `REACT-NATIVE-REUSABLES.MD`
4. Read **task-dependent** files when the task touches that concern:
   `REACT.MD`, `NEXTJS.MD`, `DATA-FETCHING.MD`, `STATE-MANAGEMENT.MD`,
   `DATA-TABLES.MD`, `DATA-TABLE-TOOLBAR.MD`, `PRODUCTS-PAGE.MD`, `SEO.MD`,
   `AUTH.MD`, `DRIZZLE.MD`, `SEEDING.MD`, `API-CONTRACT.MD`.
5. Mirror shapes from `examples/*.MD` that match the task.

## 3. Task workflow

1. **Survey first.** Read the relevant rules, then the surrounding repo code.
   Match existing conventions instead of guessing.
2. **Apply while writing.**
   - Use absolute aliases for all imports.
   - Arrow functions + named exports (`export const`).
   - Keep files under 150 lines; split on growth.
   - All data fetching through the typed client + TanStack Query.
   - Trust validated env or contract-typed data types natively without `??`/`||`/`as` fallbacks
     (`rules/FALLBACKS.MD`).
   - Restrict `process.env` usage to `env/index.ts`; consume the validated `env`
     object everywhere else.
   - Filter/page/sort state lives in nuqs URL params.
   - Admin grids use the shared table shell + toolbar; row actions are two
     inline actions plus an overflow menu that lists every action.
   - Let the UI library own styling - check available component variants and props before styling, and rely on built-in configuration over `className`/`style` overrides.
3. **Verify before finishing (Mandatory Pre-Commit Cleanup Loop):**
   Before committing, run a full cleanup loop to minimize manual human review:
   1. Read all relevant guardrails `.md` files and changed/touched code.
   2. Enforce every rule and update any non-compliant code, `.md` files, or guardrail scripts.
   3. Run `bun format`, `bun lint`, `bun guardrails`, and `bun typecheck` (exact commands may differ per project - check `package.json` and `AGENTS.md`).
   4. Repeat steps 1–3 in a loop until a full pass produces **zero** further changes or violations.
4. **Report honestly.** If a rule could not be followed (framework constraint,
   missing config), say so explicitly rather than silently deviating.

## 4. Precedence

- Project-local `AGENTS.md` / `.agents/RULES.md` > guardrails. The project
  may tighten or override a stacked rule; defaults here are the floor.
- Guardrails > generic assistant behavior. These rules win over "best
  practices" the model invented on its own.
- If two guardrail rules conflict, the more specific one wins (e.g. a
  stack-specific file beats `GENERAL.MD`).

## 5. When the repo evolves

- Rules are split so a 150-line cap applies per file. When adding a rule,
  update `AGENTS.md` (the index) and `README.MD` (the human summary).
- Re-run the guardrails synchronisation (section 1) after changes so every
  consuming project picks them up.
