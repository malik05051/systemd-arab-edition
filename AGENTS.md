---
SPDX-License-Identifier: MIT-0
---

# AGENTS.md

This file provides guidance to AI coding agents when working with code in this repository. Only add
instructions to this file if you've seen an AI agent mess up that particular bit of logic in practice.

## Key Documentation

Always consult these files as needed:

- `docs/ARCHITECTURE.md` — code organization and component relationships
- `docs/HACKING.md` — development workflow with mkosi
- `docs/CODING_STYLE.md` — full style guide (must-read before writing code)
- `docs/CONTRIBUTING.md` — contribution guidelines and PR workflow
- `docs/PACMAN_REPOSITORY.md` — how this fork is packaged and published (read before touching any of that)

## Running arbitrary commands

- Never use `mkosi box` to wrap commands. You are either already running inside an mkosi box environment or
running outside of it — use the tools available in your current environment directly.

## Build and Test Commands

- Never compile individual files. Always run `meson compile -C build <target>` to build the target you're
working on. Meson handles incremental compilation automatically.
- Never run `meson compile` followed by `meson test` as separate steps. Always run
`meson test -C build -v <TEST-NAME>` directly. Meson will automatically rebuild any required targets before
running tests.
- Never invent your own build commands or try to optimize the build process.
- Never use `head`, `tail`, or pipe (`|`) the output of build or test commands. Always let the full output
display. This is critical for diagnosing build and test failures.

## Integration Tests

- Never use `grep -q` in pipelines; use `grep >/dev/null` instead (avoids `SIGPIPE`)

## This is a fork

systemd-arab-edition is a joke fork, for entertainment, and its changes are the point of the
repository rather than noise around it. Never "fix" one back towards upstream, and never widen one
beyond what is listed here.

- `README.md` is the fork's own. Upstream's is `README`, without the extension. Do not merge them,
and do not add review checklists or confirmation lines to `README.md`.
- At boot, `[OK]` reads `[ HALAL ]` and `[FAILED]` reads `[HARAM]`, in `job_done_messages[]` in
`src/core/job.c`. **Every other word in that table is upstream's, byte for byte** — `[ TIME ]`,
`[DEPEND]`, `[ INFO ]` were widened to match once and had to be reverted. `HARAM` is five
characters with no padding; `HALAL` is padded to seven.
- `status_indent` in `src/core/show-status.c` is ten spaces, one more than upstream, so blank-status
lines line up under `[ HALAL ]`. It is also the width the ellipsizer subtracts, so changing the
status words means changing it too.
- `systemctl status` says `halal`, `Arabs`, `Walks` and `Haram` where upstream says `running`,
`Units`, `Jobs` and `Failed`, in `show_system_status()` in `src/systemctl/systemctl-show.c`.
- `poweroff` is renamed `bismillah`: the verb, the `action_table[]` entry, the sbin symlink in
`src/systemctl/meson.build`, and `man/bismillah.xml`. **The rename is the command only.** The
logind D-Bus protocol strings stay `poweroff` on the wire, which is why
`src/systemctl/systemctl-logind.c` translates in both directions. Renaming those breaks scheduled
shutdowns against an unmodified logind.
- The upstream birthDate feature is deliberately absent. It comes back with every merge that
touches `user-record` or `parse_birth_date`; take it out again.

## Merging upstream

Expect conflicts in `src/systemctl/meson.build` (the sbin symlinks, where `bismillah` lives),
`man/rules/meson.build`, and `README.md`. Resolve onto upstream's new shape and carry the fork's
change into it, rather than keeping the old shape because it is the side that still mentions
`bismillah`.

GitHub's "Sync fork" opens a pull request whose head is `systemd/systemd:main`. When that conflicts
its web editor cannot push a resolution, because the head is not a branch of this repository. Merge
locally and push to a branch here instead.

## The Arch repository

Full guide in `docs/PACMAN_REPOSITORY.md`; the parts that have caught agents out:

- Build the published packages with
`mkosi -d arch -E RENAME_PACKAGES=1 -t none -f`. mkosi passes scripts **only** the variables it was
told about with `-E` or `Environment=`, so `RENAME_PACKAGES=1 mkosi …` silently does nothing and you
get packages named `systemd`.
- `rename-packages.py` deliberately leaves `pkgbase` and `makedepends` alone. `pkgbase` is used as a
directory path by the packaging, and renaming it breaks `meson setup`.
- Never publish a tilde version. GitHub rewrites `~` in a release asset's name, so the database asks
for a name that 404s. Choose the version instead: the workflow takes it as `<pkgver>-<pkgrel>`.
- `tools/publish-arch-repo.sh` must not run under `sudo`: gpg would read root's keyring and the
database would go out unsigned or not at all.

