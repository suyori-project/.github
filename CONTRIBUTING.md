# Contributing to Suyori

Thanks for your interest in contributing to `suyori-project`.

## Guidelines

- Keep each repository focused on its own scope.
- Start API or schema changes in [`suyori-project/contracts`](https://github.com/suyori-project/contracts) so downstream clients and plugins stay consistent.
- Official public plugins under `suyori-project` implement open protocols and official APIs. Independent third-party plugins can be developed in separate repositories against our permissively licensed contracts and SDKs.
- Follow each repository's license and update `THIRD_PARTY_NOTICES.md` when dependencies change.

## Pull Request Workflow

1. Fork the repository and create a focused branch off `main`.
2. Write clear, signed commits following Conventional Commits (`feat:`, `fix:`, `docs:`, `chore:`).
3. Run the repository's local formatters, linters, and tests before pushing.
4. Open a pull request against `main` and make sure all required CI checks pass.
5. Keep history linear (PRs are merged via squash or rebase).

By submitting a contribution, you agree that it is licensed under the repository's license.
