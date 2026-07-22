# CLAUDE.md

This file provides guidance to AI assistants (Claude and others) working in this repository.

## Repository Status

This repository is in its initial state. Only a placeholder `README.md` exists. There is no application code, build system, test suite, or configured tooling yet.

**When contributing to this repo, establish conventions early and document them here.**

## Repository Overview

- **Name:** `-` (owner: `slskzp54-del`)
- **Remote:** `slskzp54-del/-` on GitHub
- **Default branch:** `main`
- **Current state:** Freshly initialized — no source code, dependencies, or tooling configured

## Git Workflow

- Default development branch is `main`
- Feature branches follow the pattern: `<type>/<short-description>` (e.g., `feat/user-auth`, `fix/login-bug`)
- Commit messages should be descriptive and in the imperative mood (e.g., "Add login page", not "Added login page")
- Always commit to a feature branch; open a pull request to merge into `main`
- Never force-push to `main`

## Development Setup

> This section should be updated once a tech stack is chosen and tooling is configured.

Until a tech stack is established:

1. Clone the repository
2. Check `README.md` and this file for setup instructions
3. Install dependencies as documented in the project's package manager config (e.g., `package.json`, `pyproject.toml`, `Cargo.toml`)

## Project Structure

> To be updated as the project grows.

```
/
├── README.md       # Project overview (currently placeholder)
└── CLAUDE.md       # This file — guidance for AI assistants
```

## Testing

> No test suite configured yet.

Once tests are added:
- Run tests before committing
- Do not merge code that breaks existing tests
- Aim for meaningful test coverage on new features

## Code Style & Conventions

> No linting or formatting tools configured yet.

When tooling is added, follow these general principles:
- Use the formatter and linter configured for the project (do not skip them)
- Keep functions small and focused
- Prefer clear, self-documenting names over comments
- Write comments only when the **why** is non-obvious

## AI Assistant Guidelines

- **Before making changes:** Read existing code and configuration to understand the project's conventions
- **Do not introduce new dependencies** without a clear reason; prefer the standard library or already-listed dependencies
- **Do not add unnecessary abstractions** — solve the problem at hand, not hypothetical future problems
- **Update this file** when significant new conventions, tooling, or structure is added to the project
- **Check git status** before any destructive git operation
- **Never push to `main` directly** — use pull requests
- **Ask before large refactors** that touch many files

## Common Commands

> To be updated as tooling is configured.

| Task | Command |
|------|---------|
| (none yet) | — |

## Security Notes

- Do not commit secrets, credentials, or API keys
- Add sensitive files to `.gitignore` before committing
- Use environment variables for configuration that varies between environments
