# AGENTS.md

Context for AI assistants and coding agents working in this repository.

## Commands

TBD (tech stack not chosen yet)

## Code rules

- Never commit secrets or keys. Use environment variables or GitHub Actions secrets.
- Use synthetic or anonymised data only. No real personal or client data (PDPA).
- Never push to `main`. Work on a branch and open a pull request.
- The author of a pull request is responsible for every line in it and must be able to explain it.
- Project documents are Markdown files under `docs/` and change through pull requests.

## Definition of Done (draft)

Taken from the examples in the course syllabus §6. The team has not agreed it yet; the agreed version will live in `docs/definition-of-done.md`.

- Acceptance criteria of the user story are met and checked.
- Code reviewed and approved in a pull request.
- CI passes: build, linter, automated tests.
- New or changed behaviour has automated tests.
- Deployed to staging and smoke-tested.
- Required documentation updated.
- No secrets, credentials or real personal data committed.
