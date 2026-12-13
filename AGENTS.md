# AGENTS.md — conventions for coding agents in this repository

## Git workflow

- Never commit to or push `main`. `main` changes only through a merged pull request.
- Work on a topic branch (`chore/…`, `feat/…`, `fix/…`) created from `main`, push it, then open
  the PR with `gh pr create`.
- Prefer `cd <repo> && git …` over `git -C <path> …`: the approval rules in
  `~/.codex/rules/default.rules` match the plain form.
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

- Do not `rm -rf` anything of substance: move it outside the repo (e.g. `/var/mnt/data2/projects/`)
  and let the owner delete it. `build/` is gitignored, so moving it aside for a clean rebuild is fine.
- `.vscode/` stays untouched; update `README.md` whenever a workflow fact changes.
