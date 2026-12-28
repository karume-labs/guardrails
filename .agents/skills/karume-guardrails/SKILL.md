---
name: karume-guardrails
description: Apply Karume Labs guardrails to implementation and review tasks in projects that adopt this repository's rules. Use when the task involves TypeScript, React, Next.js, Elysia, oRPC, Drizzle, auth, validation, data fetching, UI styling, or the project toolchain; do not use for unrelated projects.
---

# Karume Guardrails

Route the task to the smallest relevant set of guardrails. This skill complements `AGENTS.md`.

## Goal

Correctly apply the target project's active guardrails based on their defined priority. Project-local instructions always take precedence.

## Preparation

- Locate and review the project's `AGENTS.md` and any domain-specific instructions.
- Identify the project's guardrail source (e.g., `rules/AGENT-USAGE.MD` in this repository, or its mirrored copy in consumers).
- Follow the defined load order from the source: read always-on rules first, followed by relevant stack/task-specific rules.
- Review matching patterns in `examples/` before creating a new architectural shape.

<example>
**Task:** Create a new React component for user settings.
**Action:** The agent reads `AGENTS.md` to understand conventions, checks `rules/AGENT-USAGE.MD` to see the loading priority, then reads `rules/REACT.MD` and `rules/STYLING.MD`. The agent reviews `examples/` for existing UI patterns before writing the component.
</example>

## Repository Setup & Guardrails Enforcement

When setting up or enforcing guardrails in a repository (modeled after `vaunt`):

1. **Mirror the guardrails**: Copy or submodule this repo into `.agents/guardrails/`.
2. **Project-local rules & entry point**:
   - Establish `.agents/RULES.md` pointing to `.agents/guardrails/AGENTS.md`.
   - Create root `AGENTS.md` with the load order, hard rules, layout, and verification commands.
3. **Automated enforcement script (`scripts/guardrails.ts`)**:
   - Use `examples/GUARDRAILS-SCRIPT.MD` as inspiration and tailor it strictly to the repository's actual tooling, libraries, and architecture.
   - **Never enforce rules for libraries the project does not use** (e.g. omit Mantine dot-notation and `no-classname` checks in shadcn or backend-only projects; omit UI checks entirely in API repositories).
   - Add `"guardrails": "bun scripts/guardrails.ts"` to root `package.json`.
   - Wire `guardrails` into pre-commit in `lefthook.yml` alongside Biome and typecheck.

## Editing Guidelines

- Preserve project-local conventions and make the smallest change that solves the task.
- Keep rule files focused and under roughly 150 lines. Update `AGENTS.md` and `README.MD` when adding or splitting a rule.
- Maintain a single, centralized source of truth for all rules across tools and agents.

## Verification & Pre-Commit Cleanup Loop

Before every commit, run an iterative cleanup loop so manual human review is minimized:

1. Read all applicable guardrails `.md` files and inspect all touched code.
2. Fix any violations in code, update `.md` docs/indexes if rules or shapes changed, and keep `scripts/guardrails.ts` aligned.
3. Run the target project's documented verification commands:
   - `bun format`
   - `bun lint`
   - `bun guardrails`
   - `bun typecheck`
4. Repeat steps 1–3 in a loop until no more changes or fixes are needed.
- Only report commands and checks that were successfully executed.
