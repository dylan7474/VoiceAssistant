# AGENTS.md

Guidance for AI coding agents working in this repository.

## Project Overview

- This is a static, front-end-only voice assistant prototype.
- Primary app file: `index.html`.
- Documentation files: `README.md`, `LICENSE`, and this file.

## Working Guidelines

1. Keep changes small and focused.
2. Prefer simple, dependency-free solutions.
3. If you change UI behavior, also update `README.md` controls/notes as needed.
4. Do not add build tooling unless explicitly requested.
5. Keep the app runnable by opening `index.html` directly in a browser.

## API and Security Notes

- The current app stores API key input in client-side code for local demo use.
- If asked to improve security, prefer moving model calls to a backend proxy.
- Never commit real secrets.

## Validation Checklist

Before finishing, run:

- `git status --short`
- `git diff -- README.md LICENSE AGENTS.md index.html`

If behavior/UI was changed, verify manually in a browser.

## Commit / PR Expectations

- Use clear, conventional commit messages (e.g., `docs: update README controls`).
- PR descriptions should include:
  - What changed
  - Why it changed
  - Any manual verification performed
