# Contributing to Vo Enterprises

Thanks for your interest in contributing to **Vo Enterprises, Inc.** projects!

## Where to Start

- **Flagship project:** **OpenCourtVision**, a local tennis & padel match-video engine. Proprietary software, developed privately by the Vo Enterprises, Inc. team.
- **Starter tasks:** For public repositories, look for issues labeled `good first issue` or `help wanted`.
- **Questions or ideas:** Open an issue in the relevant repository before starting large changes so we can align on scope and design.

## Pull Request Workflow

1. **Fork and clone** the repository you want to contribute to.
2. **Create a focused branch** from `main` (e.g., `fix/ball-tracker-threshold` or `feat/multi-angle-sync`).
3. **Follow the repository's local setup and test commands** (for example, `make dev` in `OpenCourtVision`) and make sure tests pass before opening a PR.
4. **Keep diffs clean and focused.** One logical change per pull request makes review fast and clear.
5. **Open a pull request** against `main`, describing *what* changed, *why*, and how you tested it.

## Engineering Principles

Across Vo Enterprises projects, we optimize for:

- **Local-first operation:** Features should run on the user's machine without requiring accounts, cloud uploads, or telemetry.
- **Reproducibility:** Prefer synthetic fixtures and deterministic tests so contributors can run the suite without private media files.
- **Verification over guesswork:** When fusing signals (audio, vision, score), prefer explicit confidence/verification gates over silent heuristics.

## Licensing

Unless a repository specifies otherwise, open-source repositories under `vo-enterprises` are licensed under the **MIT License**. OpenCourtVision is proprietary software, developed privately by the Vo Enterprises, Inc. team. By submitting a pull request, you agree that your contributions will be licensed under the same license as the target repository.

## Code of Conduct

All contributors and maintainers are expected to uphold our [Code of Conduct](./CODE_OF_CONDUCT.md).
