# Contributing to Mazzika_app

## Workflow (branches + PRs)
- `main` is the stable branch. Never commit directly to `main`.
- Every change goes on its own branch:
  - `feat/<short-name>` new feature
  - `fix/<short-name>` bug fix
  - `chore/<short-name>` tooling, docs, refactors
  - `release/<version>` release preparation
- Open a Pull Request into `main`, fill the PR template, wait for CI green, review, then merge (squash or merge commit).
- Delete the branch after merge.

## Commits
- Conventional Commits: `feat(scope): ...`, `fix(scope): ...`, `chore(scope): ...`, `test(scope): ...`, `docs(scope): ...`
- Small, grouped commits. One logical change per commit, not one giant commit.

## Rules
- Never commit secrets, `.env` files, signing keys, or API keys.
- Verify before claiming done: build/typecheck/tests actually run, artifact/link actually checked.
- This repo is for releases/downloads only. Never push source code here.
- Release assets use fixed names `Mazzika.apk` and `Mazzika-Setup.exe` so latest/download links never break.
