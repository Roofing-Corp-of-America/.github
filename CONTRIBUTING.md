# Contributing

These are the shared contribution guidelines for all
[Roofing-Corp-of-America](https://github.com/Roofing-Corp-of-America) repositories.
Individual repos may add their own `CONTRIBUTING.md` with stack-specific detail; this
file is the org-wide default.

## Branching

- `main` is the protected, always-deployable branch. Do not commit to it directly.
- Work on short-lived feature branches named by type and scope:
  - `feat/<short-name>` — new functionality
  - `fix/<short-name>` — bug fix
  - `chore/<short-name>`, `docs/<short-name>`, `refactor/<short-name>` — as appropriate
- Rebase or merge `main` into your branch before opening the PR so CI runs against current code.

## Commits

- Use [Conventional Commits](https://www.conventionalcommits.org/): `feat:`, `fix:`, `docs:`,
  `chore:`, `refactor:`, `test:`, `build:`, `ci:`.
- Keep commits focused and messages descriptive. Reference the issue where relevant.

## Pull requests

- Open a PR against `main`. The [PR template](.github/PULL_REQUEST_TEMPLATE.md) is filled in
  automatically — complete every section.
- Keep PRs small and single-purpose. Link the issue the PR closes (`Closes #123`).
- **CI (lint + test + build) must pass before merge.** Do not merge red.
- At least one review approval is expected once more than one person is on the repo.
- Squash-merge by default so `main` history stays a clean list of conventional commits.

## Code quality

- Match the linters/formatters already configured in each repo. Common defaults:
  - **Python:** format/lint with `ruff`; type-check with `mypy`. Add Alembic migrations for any model change.
  - **TypeScript/Frontend:** strict mode; lint with ESLint, format with Prettier.
  - **Terraform / infra:** `terraform fmt` and `terraform validate`; plans reviewed before apply.
- Never commit secrets, credentials, tokens, or customer PII. Use environment variables and the
  approved secret stores. If a secret is committed, rotate it immediately and tell IT/Security.

## Reporting problems

- Bugs and feature requests: open an issue using the provided templates.
- Security vulnerabilities: **do not** open a public issue — follow [SECURITY.md](SECURITY.md).
