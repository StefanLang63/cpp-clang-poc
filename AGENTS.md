# AGENTS.md — conventions for coding agents in this repository

## Git workflow

- Never commit to or push `main`. `main` changes only through a merged pull request.
- Work on a topic branch (`chore/…`, `feat/…`, `fix/…`) created from `main`, push it, then open
  the PR with `gh pr create`.
- Prefer `cd <repo> && git …` over `git -C <path> …`: agent approval rules match the plain form.

## Pull requests

- The PR description must be self-contained: describe the change in terms of this repository —
  which files, which behaviour, which documented workflow. A reviewer must be able to read it
  without knowing which tools, machine or scratch directories were used to produce the change.
- Keep out of the PR description: helper scripts written locally, temporary paths, one-off
  measurements, and anything that only makes sense in the environment where the work happened.
  That detail belongs in working notes, not in the repository record.
- Same structure for every PR body: **What** (files touched and observable effect), **Why**
  (the design choice, e.g. pinned submodule over `FetchContent`), **Verification** (the repository's
  own build and test commands and their outcome).
- One concern per PR; merge from the command line after review. Self-approval is not possible on
  a solo repository, so the merge commit plus the PR link are the audit trail.
- Conventional commit subjects, imperative mood, one concern per commit.

## Third-party code

- `third_party/googletest` is a Git submodule pinned to one upstream commit
  (`v1.17.0` = `52eb8108c5bdec04579160ae17225d66034bd723`). Never edit inside it, never vendor a
  copy; `git submodule update --init --recursive` fills it after a fresh clone.
- No `FetchContent(GIT_TAG=...)`: it needs network on every fresh configure and breaks the offline
  transfer workflow documented in `README.md`.
- `third_party/.clang-tidy` (`Checks: '-*'`) is the only clang-tidy switch that keeps GoogleTest
  out of the report, so it stays in `third_party/` — clang-tidy has no supported subtree exclusion
  for a root config. Project-wide settings live in the repo-root `.clang-tidy`.

## Build and verification

- Toolchain comes from Homebrew: `cmake`, `ninja`, `clang++`, `llvm-cov`, `llvm-profdata`.
- `cmake --preset linux-debug` then `cmake --build --preset linux-debug`;
  `ctest --test-dir build/linux-debug --output-on-failure` must report 5/5 passing.
- Presets select Windows or Linux by `hostSystemName`; keep every preset working on both platforms.

## Housekeeping

- Do not `rm -rf` anything of substance: move it to a location outside the repository and let the
  owner delete it. `build/` is gitignored, so moving it aside for a clean rebuild is fine.
- `.vscode/` stays untouched; update `README.md` whenever a workflow fact changes.
