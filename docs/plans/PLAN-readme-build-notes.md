# Plan: README build notes from macOS build session

Lessons from setting up a local build on macOS (Homebrew, arm64,
wxWidgets 3.4.0) that are worth documenting for other builders.

## Findings

1. `make install` into the default prefix `/usr/local` fails with
   "Permission denied" without `sudo` (or a user-writable `--prefix`).
2. After upgrading dependencies (here wxWidgets 3.2/3.3 → 3.4), `make`
   only recompiled the changed source file; stale object files from the
   old wxWidgets caused linker errors (`WXReservedWindow1`, `wxOnAssert`,
   `wxListBase` …). `make clean` before `make` fixes it.
3. With diff-pdf also installed via Homebrew, `/opt/homebrew/bin` precedes
   `/usr/local/bin` in `PATH`, so the Homebrew binary shadows the self-built
   one. `brew unlink diff-pdf` (undo: `brew link diff-pdf`) resolves it;
   `which -a diff-pdf` shows which binary is used.
4. A Homebrew `autoconf` bottle installed on an older macOS can carry the
   shebang `#!/usr/bin/perl5.30`, which newer macOS no longer ships
   (`bad interpreter`); `brew reinstall autoconf` fixes it.

Not documented (machine-specific): locale settings (`LC_TIME=en_DK.UTF-8`
unavailable on macOS), PHP upgrade notes.

## Changes to README.md

- *Compiling from sources*: show `sudo make install` for the default
  prefix and mention `./configure --prefix=…` as alternative; add a note to
  run `make clean` after upgrading dependencies.
- *macOS* subsection: add a troubleshooting note for the `autoconf`
  `bad interpreter` error, and a note on Homebrew's diff-pdf shadowing the
  self-built binary.
- *Installing*: mention `sudo` / `--prefix`.

Out of scope: MacPorts package names (`wxWidgets-3.0`) are unverified and
left unchanged; adding a macOS CI job is a separate task.
