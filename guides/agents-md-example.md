# Sample AGENTS.md

`AGENTS.md` is an open convention for giving coding agents (Claude Code, Codex,
Cursor, and others) the project-specific context they need before they start
making changes -- how to find packages, how to run tests, and what a PR should
look like. Agents read it automatically from the repo root.

Below is a sample `AGENTS.md` for a pnpm + Turborepo + Vite/React workspace.
Copy it into the root of a similar project and adjust the commands to match
your own scripts.

```markdown
# AGENTS.md

## Dev environment tips
- Use `pnpm dlx turbo run where <project_name>` to jump to a package instead of scanning with `ls`.
- Run `pnpm install --filter <project_name>` to add the package to your workspace so Vite, ESLint, and TypeScript can see it.
- Use `pnpm create vite@latest <project_name> -- --template react-ts` to spin up a new React + Vite package with TypeScript checks ready.
- Check the name field inside each package's package.json to confirm the right name--skip the top-level one.

## Testing instructions
- Find the CI plan in the .github/workflows folder.
- Run `pnpm turbo run test --filter <project_name>` to run every check defined for that package.
- From the package root you can just call `pnpm test`. The commit should pass all tests before you merge.
- To focus on one step, add the Vitest pattern: `pnpm vitest run -t "<test name>"`.
- Fix any test or type errors until the whole suite is green.
- After moving files or changing imports, run `pnpm lint --filter <project_name>` to be sure ESLint and TypeScript rules still pass.
- Add or update tests for the code you change, even if nobody asked.

## PR instructions
- Title format: [<project_name>] <Title>
- Always run `pnpm lint` and `pnpm test` before committing.
```

## What makes a good AGENTS.md

- **Be specific.** Exact commands (`pnpm turbo run test --filter <pkg>`) are
  far more useful to an agent than general advice ("run the tests").
- **Point at ground truth.** Link to the real CI config (`.github/workflows`)
  instead of duplicating it, so the doc can't drift out of sync.
- **Cover the whole loop.** Environment setup, testing, and PR conventions are
  the three sections agents rely on most.
- **Keep it short.** This file is read on every session -- a few dozen lines
  beats a wall of prose.

## See also

- [skills/](../skills/) -- reusable SKILL.md instruction sets
- [subagents/](../subagents/) -- specialized agent definitions
- [tools/](../tools/) -- CLI utilities for agent workflows
