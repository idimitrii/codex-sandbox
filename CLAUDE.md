# CLAUDE.md — AI Assistant Guide for codex-sandbox

## Repository Overview

**codex-sandbox** is a sandbox/experimentation repository owned by `idimitrii` on GitHub. It is intentionally minimal and serves as a working space for exploring ideas, testing tools, and prototyping features.

Current state (as of 2026-03-29):
- Single branch on remote: `main`
- Only file on `main`: `README.md` (placeholder content)
- No source code, build system, tests, or CI/CD configured yet

---

## Repository Structure

```
codex-sandbox/
└── README.md        # Placeholder — title only
```

As the project grows, update this section to reflect the actual structure.

---

## Development Workflow

### Branching

- **Never push directly to `main`** unless explicitly instructed.
- All work happens on feature branches, named descriptively:
  - `claude/<short-description>-<id>` — AI-driven feature/doc branches
  - `feat/<short-description>` — new features
  - `fix/<short-description>` — bug fixes
  - `chore/<short-description>` — maintenance tasks

### Git Operations

```bash
# Create and switch to a new branch
git checkout -b <branch-name>

# Push and set upstream tracking
git push -u origin <branch-name>
```

If a push fails due to a network error, retry up to 4 times with exponential backoff (2 s, 4 s, 8 s, 16 s).

### Commit Messages

Use clear, descriptive commit messages:
- Lead with a short imperative summary (≤72 chars): `Add CLAUDE.md with repo conventions`
- Optionally add a body for non-obvious context
- Do not use emoji unless the repo style adopts them

### Pull Requests

- Do **not** open a PR unless the user explicitly requests one.
- PR titles should be short (≤70 chars); details go in the body.

---

## Key Conventions for AI Assistants

### General Principles

1. **Read before editing** — always read a file before modifying it.
2. **Minimal changes** — only change what the task requires; do not refactor surrounding code.
3. **No speculative abstractions** — don't add helpers, utilities, or comments for hypothetical future needs.
4. **No backwards-compatibility shims** — if something is unused, remove it cleanly.
5. **Security first** — never introduce command injection, XSS, SQL injection, or other OWASP Top 10 vulnerabilities.

### File Management

- Prefer editing existing files over creating new ones.
- Do not create documentation files (`.md`) unless explicitly asked.
- Do not add error handling for scenarios that cannot occur; trust framework guarantees.

### Risky Actions — Always Confirm First

Before taking any of the following actions, confirm with the user:
- Deleting files or branches
- Force-pushing (`push --force`)
- Hard-resetting (`git reset --hard`)
- Modifying CI/CD pipelines
- Pushing to `main`
- Creating or closing GitHub issues/PRs without explicit request

---

## Adding a Tech Stack

When a language/framework is chosen, update this file with:
- **Build commands** (e.g., `npm run build`, `cargo build`)
- **Test commands** (e.g., `npm test`, `pytest`, `cargo test`)
- **Lint/format commands** (e.g., `eslint`, `ruff`, `clippy`)
- **Dev server** (if applicable)
- **Environment setup** (env vars, secrets, toolchain versions)

---

## GitHub Integration

- Repository: `idimitrii/codex-sandbox`
- Use GitHub MCP tools (`mcp__github__*`) for all GitHub interactions — not the `gh` CLI.
- Scope all MCP calls to `idimitrii/codex-sandbox` only.

---

## Notes for Future Contributors

- This file should be kept up to date as the project evolves.
- When adding a new technology, add its conventions here so future AI sessions have context.
- The sandbox nature of this repo means experiments are welcome — but keep `main` stable.
