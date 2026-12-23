# Contributing

Thanks for contributing! Since this is a template repository for testing new apps, keep changes lightweight and well-documented.

## Workflow

1. Create a feature branch from `main` (for example: `feat/short-description` or `fix/short-description`).
2. Copy `.env.example` to `.env` if the app uses environment variables.
3. Make your changes following `.editorconfig` formatting defaults.
4. Run any configured tests and CI checks locally before opening a pull request.
5. Open a pull request using the provided PR template.

## Guidelines

- **Keep secrets out of Git:** Never commit `.env` files, tokens, or credentials. Update `.env.example` whenever you introduce a new variable.
- **Small, focused PRs:** One logical change per pull request makes review and rollback easier.
- **Document setup changes:** If you add a runtime, framework, or new command, update `README.md` and `AGENTS.md`.
