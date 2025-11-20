# Copilot / AI agent instructions — eBAPL

Purpose: Give immediate, actionable guidance so an AI coding agent can be productive in this repository.
Keep responses concise and make minimal, verifiable edits. Where possible, prefer reading project files over guessing.

1) First steps (always)
- Open `README.md`. If it contains setup/build/test instructions, follow them exactly.
- Detect project language by looking for these files (in order): `package.json`, `pyproject.toml`, `requirements.txt`, `setup.py`, `go.mod`, `Cargo.toml`, `pom.xml`, `build.gradle`, `composer.json`. Use the detected manifest to run install/test commands.
- Inspect `src/` for production code and `tests/` for test code. Prefer preserving existing folder layout.

2) Build / test / debug guidance (project-specific)
- If `package.json` exists: run PowerShell commands `npm install; npm test` (or `pnpm`/`yarn` if those lockfiles are present).
- If `pyproject.toml` or `requirements.txt` exists: use a venv then `pip install -r requirements.txt` or `pip install .` then `pytest`.
- If no manifest is found, search `Makefile` or `.vscode/tasks.json` for explicit commands.
- Always report the exact command you intend to run before running it and ask for permission before installing global tools.

3) Project conventions present in this repo scaffold
- Source files live under `src/` and tests under `tests/`. New modules should follow the existing package/module naming in `src/`.
- Keep implementation changes small and accompanied by unit tests in `tests/` that demonstrate the change.

4) Searching & reasoning rules
- Prefer to reference exact files when making recommendations (e.g., "update `src/foo.py`" or "edit `tests/test_foo.py`").
- When merging with an existing `.github/copilot-instructions.md`, preserve any non-duplicative checklist items. If the file already contains step-by-step checklists, append new notes below an "Agent additions" heading rather than overwriting.

5) Git / commit guidance
- Make small, focused commits. Use messages like: `chore: update copilot instructions` or `fix: correct behavior in src/xxx`.
- If adding or changing tests, run them locally and include their results in the PR description.

6) CI / workflows
- Check `.github/workflows/` for CI definitions. Prefer to align local test commands with the CI job steps.
- If changing CI, modify workflow YAML and add a short justification in the PR body.

7) Integration & external services
- Note external integrations only if they appear in repo files (e.g., references to external APIs, environment variables in `.env.example`, or secrets in workflow YAML). Do not attempt to call external APIs or change secrets.

8) What to include in a returned patch
- Summary: 1-line change summary + rationale.
- Files changed: bullet list of file paths.
- Test status: commands run and pass/fail output summary.
- Next steps / recommendations.

9) When unsure
- Ask the user a single, precise question (e.g., "Do you want me to run tests now?" or "Should I add a `Makefile` with the build steps?").

10) Example quick tasks (typical agent actions)
- Add a missing test: create `tests/test_XXX` and update `src/` accordingly; run `pytest` or `npm test` and include results.
- Small refactor: rename a function and update callers and tests in the same patch.

If anything in this file is unclear or you want repository-specific policies added (commit message format, preferred package manager, CI naming), tell me which area to expand and I will update the file.
