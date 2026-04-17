# AGENTS.md

This file provides guidance for AI coding agents (e.g. Cursor, Codex, Claude, Copilot) working in this repository.

## Repository Overview

This is the `agents` repository. It currently serves as a starting point / template. Update this section as the project evolves.

## Getting Started

```bash
# Clone the repository
git clone <repo-url>
cd agents
```

Add setup steps here as the project grows (e.g. dependency installation, environment configuration, build steps).

## Repository Structure

```
/
├── README.md      # Project overview
└── AGENTS.md      # This file — guidance for AI agents
```

Update this tree as new files and directories are added.

## Development Guidelines

### Branching

- Always work on a feature branch; never commit directly to `main`.
- Branch naming convention: `<prefix>/<short-description>` (e.g. `cursor/fix-login-bug`, `feat/add-auth`).
- Open a pull request against `main` when your changes are ready for review.

### Commits

- Write clear, imperative-mood commit messages (e.g. `Add retry logic for API calls`).
- Keep commits focused and atomic — one logical change per commit.
- Do not force-push or amend commits that have already been pushed.

### Code Style

- Follow the conventions already present in the codebase.
- Do not add comments that simply restate what the code does; only explain non-obvious intent or constraints.
- Remove dead code rather than commenting it out.

### Pull Requests

- Fill out the PR description with what changed and why.
- Ensure lint and tests pass before marking a PR ready for review.

## Running Tests & Lint

Add commands here once a test suite and linter are configured. Example:

```bash
# Run tests
npm test          # or: pytest, go test ./..., cargo test, etc.

# Run linter
npm run lint      # or: ruff check ., golangci-lint run, etc.
```

## Environment Variables / Secrets

Document required environment variables here. Never commit secret values to the repository; use a secrets manager or the CI/CD secrets store.

| Variable | Description | Required |
|----------|-------------|----------|
| _(none yet)_ | | |

## Notes for AI Agents

- Read this file and the `README.md` before making changes.
- Prefer editing existing files over creating new ones.
- Do not introduce new dependencies without a clear reason.
- Avoid generating binary files, large hashes, or non-textual content.
- After completing changes: stage with `git add`, commit with a descriptive message, push the branch, then open or update a pull request.
