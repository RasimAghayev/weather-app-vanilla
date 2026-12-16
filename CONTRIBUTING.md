# Contributing to weather-app-vanilla

Thank you for your interest in contributing.

## How to Report Bugs

Open an issue using the bug template (.github/ISSUE_TEMPLATE/bug.md) with steps to reproduce, expected vs actual behavior, environment, and redacted evidence. Never include secrets.

## How to Request Features

Open an issue using the feature template with the problem, proposed solution, alternatives, and acceptance criteria.

## How to Submit a Pull Request

- Branch naming: `<type>/<issue>-<slug>` (for example `fix/12-forecast-units`), where `<type>` is one of `feat fix chore docs test refactor perf ci build style security sync` (`sync/*` is used by the back-merge automation).
- All feature/issue PRs open into `test`; promotion is `test -> preview -> main`.
- Use Conventional Commits, one logical change per commit.
- This is a static page with no build step or test suite yet: verify locally by opening `index.html` in a browser and checking the browser console for errors before opening a PR, and never use `--no-verify`.
- Dependabot targets `preview` (Monday 06:00 UTC).

## Review Process

Maintainers merge after CI is green. No direct pushes to `test`, `preview`, or `main`.

## AI Attribution Rule

No AI co-author trailers or generated-by markers in commits, PR titles, descriptions, or comments.

## License

By contributing, you agree that your contributions are licensed under the MIT License.
