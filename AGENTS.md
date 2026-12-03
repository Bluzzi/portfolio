# AGENTS.md

## Stack

- React Router v8 framework mode with SSR (`ssr: true`, app directory is `src`, not `app`), on Vite + React 19 + Tailwind CSS v4.
- Package manager is pnpm. Always start by installing packages.
- Testing is Playwright e2e only, with no unit test framework.

## Before finishing changes

Load the `check` skill and run its verification steps, fixing any failure. Never run bare `tsc`: `.react-router/` is gitignored and route modules import `Route.*` types from `./+types/*` that only exist after typegen.

## Conventions

- Segment code into logical blocks with a short English comment ending in a colon, like `// Navigate to the home page:` in `e2e/home.ts` or `// Plugins:` in `src/utils/day-js.ts`. This exact style is used across the repo.
- Import app code with the `#/*` alias (maps to `src/*`).
- Tailwind default theme tokens are wiped in `src/styles/tailwind.css` (`--text-*`, `--color-*`, `--shadow-*`, `--radius-*: initial`). Only the explicitly listed tokens exist, so `text-4xl` or `text-red-500` won't resolve; add tokens there instead of assuming defaults.
- Never search or read `node_modules/`, `build/`, `.react-router/`, `playwright-report/` or `test-results/`: build artifacts and generated code, searching them only wastes context.
- ESLint runs `@bluzzi/eslint-config`, which also enforces stylistic code-style rules; the exact active rule list is documented at https://eslint.camilledugas.me/rules.
- When a GitHub workflow (`.github/workflows/ci.yml`) or a package script changes, update the CI-related verification steps, and the `check` skill (`.agents/skills/check/SKILL.md`) accordingly.
- Do not attach screenshots or browser previews of layout work: the result is always checked by hand at every breakpoint by running the project locally by the user.

## Installation requires user approval

Never install, upgrade or downgrade anything (project dependencies, global tools, system software, extensions, runtimes) without explicit user approval. This covers both the project and the computer.

To ask, give the exact command, package name and version, and source (registry or URL). Once approved, run only that command. Any change, or any later install, needs a new approval. If the user refuses, do not work around it.

## Skills for Claude agents

**This section applies only to Claude agents (Claude Code).** If you are any other agent (Codex, Gemini, Cursor, Copilot, etc.), skip this section and do nothing about it.

If you are a Claude agent, check whether `.agents/skills/` exists at the project root:

- **If `.agents/skills/` does not exist**, do nothing. Create no folder, link or `.gitignore` entry, and say nothing to the user about skills.
- **If `.agents/skills/` exists**, it holds the project skills, but Claude Code only discovers skills in `.claude/skills/`. If `.claude/skills` does not exist yet, link it to `.agents/skills` before starting the task, then tell the user that the skills will load in the next session:
  - macOS and Linux: `mkdir -p .claude && ln -s ../.agents/skills .claude/skills`
  - Windows (PowerShell, a directory junction needs no administrator rights): `New-Item -ItemType Directory -Force .claude; New-Item -ItemType Junction -Path .claude\skills -Target "$PWD\.agents\skills"`

  Then make sure the root `.gitignore` contains `**/.claude/` (add it if missing), so the link stays local. Never commit it, and never copy the skills instead of linking them.
