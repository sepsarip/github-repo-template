# Contributing

Thanks for contributing! Keep changes focused, easy to review, and aligned with the conventions below.

<!-- Customize this file with project-specific links, setup commands, and review norms. -->

## Reporting Issues

- **Bugs:** Open an issue using the **Bug Report** form and include clear reproduction steps, expected vs. actual behavior, and relevant logs.
- **Feature Requests:** Open an issue using the **Feature Request** form. Focus on the problem you are trying to solve before proposing a solution.
- **Security Vulnerabilities:** Do **not** open a public issue. Use private vulnerability reporting or contact the maintainers directly. <!-- Link your security policy or private reporting URL if enabled -->

## Development & PR Workflow

1. Fork the repository (if you don't have push access) and create a branch from `main`:
   ```bash
   git checkout main
   git checkout -b <type>/<short-description>
   ```
2. Keep each pull request focused and atomic — one logical change per PR.
3. Keep your branch up to date with `main` before requesting review.

## Commit Messages & PR Titles

Follow [Conventional Commits](https://www.conventionalcommits.org/) for both commit messages and PR titles:

```text
<type>[optional scope][!]: <short imperative description>
```

Common types: `feat`, `fix`, `refactor`, `perf`, `docs`, `test`, `chore`, `ci`.

- Use `!` before `:` for breaking changes (e.g., `feat(api)!: change response schema`).
- Keep descriptions lowercase, imperative (`add`, not `added`), and under 72 characters with no trailing period.

## Pull Request Expectations

- Fill out the PR template: link the related issue (`Closes #<issue>`), explain *why* in **Summary**, list key changes in **Changes**, and include **Verification** evidence (tests, manual checks, or screenshots).
- Self-review your diff before opening the PR — no stray debug logs, unused code, or secrets.
- Update documentation and tests when behavior changes.

## Project-Specific Setup

<!-- Replace the placeholders below with your project's actual requirements and commands. -->

- **Prerequisites:** `[e.g., Node.js 22+, Python 3.12+, Go 1.23+]`
- **Install dependencies:** `[e.g., npm install / uv sync / go mod download]`
- **Run tests:** `[e.g., npm test / pytest / go test ./...]`
- **Run linter / typecheck / build:** `[e.g., npm run lint && npm run build]`

<!-- Optional: link to your Code of Conduct once configured. -->
<!-- ## Code of Conduct -->
<!-- Please follow our [Code of Conduct](CODE_OF_CONDUCT.md) when participating in this project. -->
