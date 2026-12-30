# GitHub Repository Setup Template

Reusable baseline configuration and setup cheat sheet for new projects. Copy the `.github/` folder into your repository root (or use this repository as a GitHub Template) to standardize Pull Requests, Issues, and branch protection from day one.

---

## `.github/` Folder Overview

```text
.github/
├── CODE_OF_CONDUCT.md
├── CONTRIBUTING.md
├── PULL_REQUEST_TEMPLATE.md
└── ISSUE_TEMPLATE/
    ├── bug_report.yml
    ├── feature_request.yml
    └── config.yml
```

### 1. `.github/PULL_REQUEST_TEMPLATE.md`
Automatically populates the description whenever a Pull Request is opened. Designed to be lean and high-signal:
- **Issue Link at the top (`Closes #`)**: Lets reviewers immediately jump to the related issue/ticket and auto-closes GitHub Issues on merge.
- **`Summary` vs `Changes`**: `Summary` explains *why* the change is needed; `Changes` lists *what* changed technically (optional for small PRs).
- **Optional `Risk / Breaking Changes` prompt**: Included as an HTML comment between `Changes` and `Verification` so authors are reminded to call out breaking changes, migrations, or rollback notes when needed without cluttering rendered descriptions on routine PRs.
- **`Verification`**: Shows *how* the author proved the change works (unit tests, manual checks, screenshots) instead of repetitive setup steps.
- **Minimal `Checklist`**: Kept to 2 non-automated checks (self-review & tests/docs) to avoid checkbox fatigue.
- **No `Type of Change` section**: Intentionally omitted because PR titles follow Conventional Commits.

### 2. `.github/ISSUE_TEMPLATE/bug_report.yml`
GitHub Issue Form for structured bug reports:
- Enforces required fields (`Describe the Bug`, `Steps to Reproduce`, `Expected/Actual Behavior`, `Severity`, `Environment`) to avoid back-and-forth triage.
- Separates `Relevant Logs / Error Output` (`render: shell`) from `Screenshots / Screen Recording` so pasted images render properly.
- Automatically prepends `[Bug]: ` to the title and applies `bug` and `needs-triage` labels.

### 3. `.github/ISSUE_TEMPLATE/feature_request.yml`
Problem-first GitHub Issue Form for feature proposals:
- Focuses on `Problem Statement (User Story)` before `Proposed Solution`, plus `Acceptance Criteria (Definition of Done)` and `Out of Scope`.
- Automatically prepends `[Feature Request]: ` to the title and applies `enhancement` and `needs-triage` labels.

### 4. `.github/ISSUE_TEMPLATE/config.yml`
Controls the **New Issue** chooser page:
- Sets `blank_issues_enabled: false` so contributors must pick a structured form.
- Includes commented-out `contact_links` for GitHub Discussions and Private Vulnerability Reporting (uncomment and update `OWNER/REPO` if used).

### 5. `.github/CONTRIBUTING.md`
Stack-agnostic contributing guide matching the conventions in this repository:
- Covers structured issue reporting (with a note not to report security issues publicly), branch/PR workflow, Conventional Commits, and PR expectations.
- Includes clearly marked placeholders for project-specific setup, test, lint, and build commands (plus an optional `CODE_OF_CONDUCT.md` link).
- Placed in `.github/` so copying `.github/` includes it automatically. GitHub resolves `CONTRIBUTING.md` in `.github/` -> repository root -> `docs/` order and automatically links it on new issues, new PRs, and `/contribute`. **After copying `.github/`, you can move it to the repository root (`CONTRIBUTING.md`) or `docs/CONTRIBUTING.md` as needed.**

### 5. `.github/CODE_OF_CONDUCT.md`
Reusable community Code of Conduct based on [Contributor Covenant v2.1](https://www.contributor-covenant.org/version/2/1/code_of_conduct.html) with proper source attribution:
- Includes an `[INSERT CONTACT METHOD]` placeholder in the **Enforcement** section — replace it before publishing, or remove the file if you are not ready to enforce it.
- Placed in `.github/` so copying `.github/` includes it automatically. GitHub resolves `CODE_OF_CONDUCT.md` in `.github/` -> repository root -> `docs/` order. **After copying `.github/`, you can move it to the repository root (`CODE_OF_CONDUCT.md`) or `docs/CODE_OF_CONDUCT.md` as needed.**

---

## Commit & PR Title Standard (Conventional Commits)

Both **commit messages** and **PR titles** follow [Conventional Commits](https://www.conventionalcommits.org/):

```text
<type>[optional scope][!]: <short imperative description>
```

| Type | Purpose |
| :--- | :--- |
| `feat` | New feature |
| `fix` | Bug fix |
| `refactor` | Code restructuring with no behavior change |
| `perf` | Performance improvement |
| `docs` | Documentation only |
| `test` | Adding or updating tests |
| `chore` | Maintenance, tooling, dependency updates |
| `ci` | CI/CD workflow changes |

- Use `!` before `:` (e.g., `feat(api)!: change response schema`) for breaking changes.
- Keep descriptions lowercase, imperative (`add`, not `added`), and under 72 characters without a trailing period.

---

## Protect `main` Branch — Minimal Settings

Configure these settings in your repository right after creating it.

### General (`Settings` -> `General`)
- **Default branch:** `main`
- **Pull Requests:** Check `Automatically delete head branches` (automatically removes merged feature branches to keep the repo tidy)

### Ruleset (`Settings` -> `Rules` -> `Rulesets` -> `New branch ruleset`)
- **Target branch:** Default branch (`main`)
- **Enforcement status:** `Active`

#### Branch lifecycle
- [x] **Block force pushes** — Prevent users with push access from force pushing to matching refs.
- [x] **Restrict deletions** — Only allow users with bypass permissions to delete matching refs.

#### Peer review
- [x] **Require a pull request before merging** — Require all commits to be made to a non-target branch and submitted via a pull request before they can be merged.

---

## New Repository Quickstart Checklist

1. Copy the `.github/` folder to the root of your repository and push it to `main` (GitHub only activates templates on the default branch).
2. Go to **Issues -> Labels** and create the `needs-triage` label (`bug` and `enhancement` exist by default; GitHub only auto-applies labels that already exist).
3. Apply the **General** and **Ruleset** settings listed above.
4. *(Optional)* In `.github/ISSUE_TEMPLATE/config.yml`, uncomment `contact_links` and replace `OWNER/REPO` if you enable GitHub Discussions or Private vulnerability reporting (enable **Private vulnerability reporting** in repository Security settings for `/security/advisories/new`).
5. Customize the project-specific placeholders in `.github/CONTRIBUTING.md` (and optionally move it to the repository root or `docs/`).
6. Replace `[INSERT CONTACT METHOD]` in `.github/CODE_OF_CONDUCT.md` before publishing (or remove the file if you are not ready to enforce it). You can also move it to the repository root or `docs/` after copying.

