# Guardrails Enforcement Script

Automated AST and regex-based guardrails verification script (`scripts/guardrails.ts`). Run via `bun guardrails`.

## Purpose & Agent Guidance

This script is a **baseline and inspiration**. When setting up or enforcing guardrails in a target repository, the agent **MUST tailor and fit the script to the repo's actual tooling, dependencies, and architecture**:

- **Strictly match the repository's UI library**:
  - **Mantine projects**: Include `no-mantine-dot-notation` and `no-classname` (since Tailwind/classNames are banned in Mantine).
  - **shadcn / Tailwind projects**: **Do NOT include `no-mantine-dot-notation` or `no-classname`**. `className` with `cn()` / `cva()` is shadcn's standard mechanism. Only enforce `no-inline-style` and read-only UI primitives.
  - **React Native projects**: Check for inline styles / style objects according to React Native rules; strip web-only checks.
  - **Backend-only / API projects**: Strip out all UI-related checks entirely (`no-classname`, `no-inline-style`, `no-mantine-dot-notation`).
- **Match the API stack**:
  - In Elysia Eden or oRPC frontends, enforce `no-raw-fetch` outside of explicitly allowed server-side files (like proxying or image generation).
  - If the project doesn't use these contracts or is an API itself, adjust or omit `no-raw-fetch`.
- **Match folder layouts & paths**:
  - Adjust `apps/web/`, `apps/api/`, or `src/` scopes and `SKIP_DIRS` to match the target repository layout.
- **Support documented exemptions**:
  - Support file-level (`// guardrails-ignore-file <rule>: <reason>`) and line-level (`// guardrails-ignore-next-line <rule>: <reason>`) exemptions.

## Setup in Target Repository

1. Place the adapted script at `scripts/guardrails.ts`.
2. Add the script to root `package.json`:
   ```json
   {
     "scripts": {
       "guardrails": "bun scripts/guardrails.ts"
     }
   }
   ```
3. Wire into `lefthook.yml` pre-commit:
   ```yaml
   pre-commit:
     commands:
       check:
         glob: "*.{js,ts,cjs,mjs,d.cts,d.mts,jsx,tsx,json,jsonc}"
         run: bunx biome check --write --no-errors-on-unmatched --files-ignore-unknown=true {staged_files}
         stage_fixed: true
       typecheck:
         run: bun typecheck
       guardrails:
         run: bun run guardrails
   ```
4. Add `bun guardrails` to the repo's mandatory verification commands in `AGENTS.md`.

## Implementation (`scripts/guardrails.ts`)

```typescript
// guardrails-ignore-file max-file-lines: single-file bun CLI; scripts/ has no absolute alias, so splitting would add illegal relative imports.
import { readdirSync, readFileSync } from "node:fs";
import path from "node:path";

interface Violation {
  rule: string;
  file: string;
  line: number;
  message: string;
}

const ROOT = path.resolve(import.meta.dir, "..");
const SKIP_DIRS = new Set([
  ".git",
  ".next",
  "build",
  "coverage",
  "dist",
  "migrations",
  "node_modules",
]);
const CODE_EXTENSIONS = new Set([".ts", ".tsx"]);
const ROUTE_FILE =
  /^(page|layout|template|error|global-error|not-found|loading|route|robots|sitemap|opengraph-image|twitter-image|icon|apple-icon|manifest)\.(ts|tsx)$/;
const CONFIG_FILE = /\.config\.(ts|cjs|js|mjs)$/;
const ENV_MODULE = /(^|\/)env\/index\.ts$/;
const SERVER_FETCH = new Set([
  "apps/web/src/features/shared/api/index.ts",
  "apps/web/src/proxy.ts",
  // Node-runtime OG helper: fetches remote product images for satori, not client data fetching.
  "apps/web/src/app/(storefront)/products/[slug]/og-image-loader.ts",
]);
const MANTINE_DOT =
  /<(Accordion|AppShell|Card|Carousel|Combobox|Grid|List|Menu|NavLink|Spotlight|Table|Tabs|Timeline)\./;
const SEVERITY: Record<string, "error" | "warn"> = {
  "max-file-lines": "warn",
  "no-inline-style": "warn",
  "no-process-env": "error",
  "no-relative-import": "error",
  "no-type-casts": "error",
  "no-function-declaration": "error",
  "no-default-export": "error",
  "no-classname": "error",
  "no-mantine-dot-notation": "error",
  "no-raw-fetch": "error",
  "file-naming": "error",
};

const files: string[] = [];
const walk = (dir: string) => {
  for (const entry of readdirSync(dir, { withFileTypes: true })) {
    if (entry.isDirectory()) {
      if (!SKIP_DIRS.has(entry.name)) walk(path.join(dir, entry.name));
      continue;
    }
    const full = path.join(dir, entry.name);
    if (CODE_EXTENSIONS.has(path.extname(entry.name))) files.push(full);
  }
};
walk(ROOT);

const violations: Violation[] = [];
const exemptions: { rule: string; file: string; line: number }[] = [];
const report = (rule: string, file: string, line: number, message: string) => {
  violations.push({ rule, file: path.relative(ROOT, file), line, message });
};
/**
 * Platform constraints (satori image responses, the provider-free 404) can
 * require styles Mantine cannot express. A file may opt out of one rule with a
 * reason; a single line may opt out with `guardrails-ignore-next-line`.
 */
const IGNORE = /guardrails-ignore(?:-file|-next-line)?\s+([a-z-]+)\s*:\s*\S/;
const ignoredRules = /guardrails-ignore-file\s+([a-z-]+)\s*:\s*\S/g;

const checkNaming = (file: string) => {
  const name = path.basename(file);
  const _dir = path.dirname(file);
  const isKebab = /^[a-z0-9]+(-[a-z0-9]+)*(\.test|\.spec)?\.(ts|tsx)$/.test(
    name,
  );
  const isComponent =
    /^[A-Z][A-Za-z0-9]*\.tsx$/.test(name) ||
    /^[A-Z][A-Za-z0-9]*\.ts$/.test(name);
  const isRoute = ROUTE_FILE.test(name) || CONFIG_FILE.test(name);
  const isDts = name.endsWith(".d.ts") || name.endsWith(".d.cts");
  if (name === "index.ts" || name === "index.tsx") return;
  if (isDts || isRoute || isComponent) return;
  if (!isKebab) {
    report(
      "file-naming",
      file,
      1,
      `${name} must be kebab-case outside of components`,
    );
  }
};

for (const file of files) {
  const relative = path.relative(ROOT, file);
  const lines = readFileSync(file, "utf8").split("\n");
  const name = path.basename(file);
  checkNaming(file);

  const fileWideIgnores = new Set(
    [...lines.slice(0, 5).join("\n").matchAll(ignoredRules)].map(
      (match) => match[1],
    ),
  );
  const reportIfAllowed = (
    rule: string,
    line: number,
    message: string,
    previousLine?: string,
  ) => {
    const lineIgnore = previousLine?.match(IGNORE)?.[1];
    if (fileWideIgnores.has(rule) || lineIgnore === rule) {
      exemptions.push({ rule, file: path.relative(ROOT, file), line });
      return;
    }
    report(rule, file, line, message);
  };

  if (lines.length > 150) {
    reportIfAllowed(
      "max-file-lines",
      lines.length,
      `${lines.length} lines (max 150)`,
    );
  }

  lines.forEach((line, index) => {
    const lineNumber = index + 1;
    if (/\bfrom\s+"\.\.?\//.test(line)) {
      report("no-relative-import", file, lineNumber, line.trim());
    }
    if (/^\s*(export\s+)?(async\s+)?function\s/.test(line)) {
      report("no-function-declaration", file, lineNumber, line.trim());
    }
    if (
      /^export default\s/.test(line) &&
      !ROUTE_FILE.test(name) &&
      !CONFIG_FILE.test(name)
    ) {
      report("no-default-export", file, lineNumber, line.trim());
    }
    if (/\bas any\b|\bas unknown as\b/.test(line)) {
      report("no-type-casts", file, lineNumber, line.trim());
    }
    if (
      /\bprocess\.env\b/.test(line) &&
      !ENV_MODULE.test(relative) &&
      !CONFIG_FILE.test(name)
    ) {
      report("no-process-env", file, lineNumber, line.trim());
    }
    if (relative.startsWith("apps/web/")) {
      const previousLine = lines[index - 1];
      if (/\bclassName=/.test(line)) {
        reportIfAllowed("no-classname", lineNumber, line.trim(), previousLine);
      }
      if (/\bstyle=\{\{/.test(line)) {
        reportIfAllowed(
          "no-inline-style",
          lineNumber,
          line.trim(),
          previousLine,
        );
      }
      if (MANTINE_DOT.test(line)) {
        reportIfAllowed(
          "no-mantine-dot-notation",
          lineNumber,
          line.trim(),
          previousLine,
        );
      }
      if (
        /\bfetch\(/.test(line) &&
        !SERVER_FETCH.has(relative) &&
        !ROUTE_FILE.test(name)
      ) {
        report("no-raw-fetch", file, lineNumber, line.trim());
      }
    }
  });
}

const strict = process.argv.includes("--strict");
const failures = violations.filter(
  (violation) => strict || SEVERITY[violation.rule] === "error",
);

const byRule = new Map<string, Violation[]>();
for (const violation of violations) {
  byRule.set(violation.rule, [
    ...(byRule.get(violation.rule) ?? []),
    violation,
  ]);
}

for (const [rule, items] of [...byRule].sort()) {
  const level = SEVERITY[rule] ?? "error";
  console.log(`\n${level === "error" ? "✖" : "⚠"} ${rule} (${items.length})`);
  for (const item of items.slice(0, 10)) {
    console.log(`  ${item.file}:${item.line}  ${item.message}`);
  }
  if (items.length > 10) console.log(`  …and ${items.length - 10} more`);
}

if (exemptions.length > 0) {
  const byFile = new Map<string, Set<string>>();
  for (const exemption of exemptions) {
    const rules = byFile.get(exemption.file) ?? new Set<string>();
    rules.add(exemption.rule);
    byFile.set(exemption.file, rules);
  }
  console.log(`\n↷ documented exemptions (${exemptions.length})`);
  for (const [file, rules] of byFile) {
    console.log(`  ${file}  ${[...rules].join(", ")}`);
  }
}

console.log(
  `\n${failures.length === 0 ? "Guardrails satisfied." : `${failures.length} guardrail violation(s).`}${strict ? "" : " Run with --strict to include warnings."}`,
);
process.exit(failures.length === 0 ? 0 : 1);
```
