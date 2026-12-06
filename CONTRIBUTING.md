# Contributing to EntraApp

Thanks for taking the time to contribute! This guide explains how to report problems, suggest changes and open pull requests.

By taking part in this project you agree to follow the [Code of Conduct](CODE_OF_CONDUCT.md).

## Reporting Bugs

1. Search [existing issues](https://github.com/consultomer/EntraApp/issues) first to avoid duplicates.
2. Open a new issue with the **Bug report** template.
3. Include steps to reproduce, what you expected, what happened, and your environment.

Do **not** report security vulnerabilities in public issues. See the [Security Policy](SECURITY.md).

## Suggesting Features

Open an issue with the **Feature request** template. Explain the problem you want to solve before the solution you have in mind.

## Development Setup

Follow **Locally Deployment** in the README. Copy `.env.example` to `.env` with your Entra ID app registration values.

## Pull Requests

1. Fork the repository and create a branch from `main` (for example `fix/login-redirect` or `feat/export-csv`).
2. Keep each pull request focused on one change.
3. Follow the style of the existing code and keep secrets, `.env` files and credentials out of commits.
4. Before opening the pull request: Run the app locally, and run `terraform fmt -check` and `terraform validate` in `iac/` if you change infrastructure.
5. Update the README or docs if your change affects how the project is installed, configured or used.
6. Open the pull request, fill in the template, and link the related issue (for example `Closes #12`).

The CI workflows must pass before a pull request can be merged.

## Commit Messages

Write short, imperative summaries, such as `Fix pagination on the tasks page` or `Add CSV export`. Add detail in the body if the reason for the change is not obvious.

## Questions

If something is unclear, open an issue and ask.
