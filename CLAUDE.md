# CLAUDE.md — Astro-Vision

This file provides guidance to AI assistants (Claude, etc.) working in this repository. It documents the project's current state, intended structure, development workflows, and conventions.

---

## Project Overview

**Repository:** `bhat-karthik/Astro-Vision`
**Status:** Newly initialized — no application code exists yet.

This repository was initialized with a single placeholder commit. When development begins, this file should be updated to reflect the actual architecture, stack, and conventions adopted.

---

## Repository State

As of the initial commit, the repository contains only:

```
.gitkeep      # placeholder to initialize the repo
CLAUDE.md     # this file
```

No source code, configuration files, build tooling, package managers, or CI pipelines have been added yet.

---

## Branch Strategy

| Branch | Purpose |
|---|---|
| `master` | Stable, production-ready code |
| `claude/<task-id>` | AI-assisted feature/fix branches (auto-created per session) |

All AI-assisted development happens on `claude/` prefixed branches. PRs are raised from these branches into `master`.

---

## Development Setup

> **Note:** This section should be updated once the tech stack and tooling are decided.

Until the stack is established, no setup steps exist. When added, document here:

- **Prerequisites** (Node version, Python version, etc.)
- **Install dependencies** (`npm install`, `pip install -r requirements.txt`, etc.)
- **Environment variables** (list required `.env` keys)
- **Run locally** (start command, default port)
- **Run tests** (test command)
- **Build for production** (build command)

---

## AI Assistant Conventions

When working in this repository, follow these rules:

### General Rules

1. **Read before modifying.** Always read any file before editing it.
2. **Minimal changes.** Only change what is needed to satisfy the task. Do not refactor unrelated code.
3. **No speculative features.** Do not add functionality not explicitly requested.
4. **No unnecessary files.** Avoid creating documentation files, READMEs, or helpers unless explicitly asked.
5. **Delete dead code.** If removing functionality, delete the code entirely rather than commenting it out or adding `// removed` markers.

### Git Workflow

- Always develop on the designated `claude/<session-id>` branch.
- Write clear, descriptive commit messages that explain *why*, not just *what*.
- Push with: `git push -u origin <branch-name>`
- Never push directly to `master`.
- Branch names must start with `claude/` and end with the session ID.

### Code Style

> **Note:** Update this section once a linter/formatter is configured.

Until a linter is configured:
- Match the style of existing files in the repo.
- Use consistent indentation (prefer spaces unless the project uses tabs).
- Keep functions small and single-purpose.
- Prefer clarity over brevity.

### Testing

> **Note:** Update this section once a test framework is chosen.

- Write tests for new functionality when a test framework is present.
- Run the full test suite before committing.
- Do not mark tasks complete if tests are failing.

### Security

- Never commit secrets, API keys, or credentials.
- Never add `.env` files to version control.
- Validate all user input at system boundaries.
- Avoid introducing OWASP Top 10 vulnerabilities (XSS, SQLi, command injection, etc.).

---

## Updating This File

This `CLAUDE.md` should be updated whenever:

- The tech stack or framework is decided
- Build/test/lint commands are established
- Project structure (directory layout) is created
- New conventions or patterns are adopted
- Dependencies or environment requirements change

Keep it accurate. Outdated guidance is worse than no guidance.

---

## Quick Reference (to be filled in)

| Task | Command |
|---|---|
| Install deps | _TBD_ |
| Run dev server | _TBD_ |
| Run tests | _TBD_ |
| Run linter | _TBD_ |
| Build | _TBD_ |
| Format code | _TBD_ |
