# Repository Guidelines

## Project Structure & Module Organization

This repository is currently in a bootstrap state. The root contains [AGENT.md](/Users/sajjadhekmat/Desktop/DMP_Codex/AGENT.md), which defines how coding agents should operate. As the project grows, keep source code in `src/`, tests in `tests/`, and static assets in `assets/`. Place project-level configuration files at the repository root and keep modules small and purpose-specific.

Example layout:
```text
src/
tests/
assets/
AGENT.md
AGENTS.md
```

## Build, Test, and Development Commands

No build system is configured yet. When tooling is added, expose it through standard top-level commands and document it here.

Recommended conventions:
- `make test` or `npm test`: run the full automated test suite.
- `make lint` or `npm run lint`: run formatting and lint checks.
- `make dev` or `npm run dev`: start a local development workflow.

Prefer a single obvious command per task rather than ad hoc scripts.

## Coding Style & Naming Conventions

Follow the existing style in the repository before introducing new patterns. Until language-specific rules exist:
- Use 2 or 4 spaces consistently; do not mix indentation styles.
- Use descriptive names such as `user_service.py` or `auth-client.ts`.
- Name tests after behavior, for example `test_login_rejects_invalid_token`.
- Keep files focused and avoid large multi-purpose modules.

If formatters or linters are added, run them before submitting changes and document their commands here.

## Testing Guidelines

Add tests for behavior changes and bug fixes. Mirror the source layout under `tests/` when practical. Prefer fast, deterministic tests over broad manual-only checks. If coverage tooling is introduced, treat new and changed code as the priority area for coverage.

## Commit & Pull Request Guidelines

Git history is not available yet, so use a simple conventional style for now: `feat:`, `fix:`, `docs:`, `refactor:`, `test:`. Keep each commit scoped to one logical change.

Pull requests should include:
- A short description of the problem and solution.
- Testing notes with exact commands run.
- Linked issue or task reference when available.
- Screenshots only for user-facing UI changes.

## Agent-Specific Notes

Read [AGENT.md](/Users/sajjadhekmat/Desktop/DMP_Codex/AGENT.md) before making automated changes. Keep diffs minimal, avoid unrelated edits, and state assumptions when repository context is missing.
