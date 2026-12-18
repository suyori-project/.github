# Contributing to Suyori

Thanks for your interest in contributing to `suyori-project`.

## Guidelines

- Track all work through GitHub Issues on the public [Suyori Roadmap](https://github.com/orgs/suyori-project/projects/1).
- Keep each repository focused on its own scope and keep source modules small and maintainable.
- Start API or schema changes in [`suyori-project/contracts`](https://github.com/suyori-project/contracts) so downstream clients and plugins stay consistent.
- Official public plugins under `suyori-project` implement open protocols and official APIs. Independent third-party plugins can be developed in separate repositories against our permissively licensed contracts and SDKs.
- Never ship simulated backends or stubbed health/readiness checks in production paths; fail closed when dependencies or capabilities are unavailable.
- Follow each repository's license and update `THIRD_PARTY_NOTICES.md` when dependencies change.

## Pull Request Workflow

1. Start from an open GitHub Issue (or file one first) in the target repository.
2. Fork the repository and create a focused branch off `main`.
3. Write clear, signed commits following Conventional Commits (`feat:`, `fix:`, `docs:`, `refactor:`, `chore:`).
4. Run the repository's local formatters, linters, and real tests before pushing.
5. Open a pull request against `main` linking the tracking issue (`Closes #N`, `Fixes #N`, or `Refs #N`) and pasting concrete verification evidence in `## Verification Evidence`.
6. Ensure all required CI checks pass; PRs are merged via squash or rebase to keep history linear.

By submitting a contribution, you agree that it is licensed under the repository's license.
