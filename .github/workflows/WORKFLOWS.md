# Workflows

This folder contains GitHub Actions workflow definitions.

## Security and Quality Gate

`security-quality.yml` runs on pushes to `main`/`master` and pull requests.

Checks:

- install backend dependencies,
- run Ruff linting,
- run mypy type checking,
- run Bandit static security checks,
- run pip-audit with the documented unfixed `ecdsa` exception,
- run backend tests.
