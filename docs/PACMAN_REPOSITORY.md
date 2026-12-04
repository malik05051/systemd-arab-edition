---
title: The malik05 pacman repository
category: Arab edition
layout: default
SPDX-License-Identifier: LGPL-2.1-or-later
---

# The malik05 pacman repository

How this fork is turned into Arch packages and published, how to drive that by hand, and what has
gone wrong before. For installing the packages rather than making them, see `README.md`.

The packages live in a release of a second repository,
[malik05051/malik05-repo](https://github.com/malik05051/malik05-repo), as the assets of one release
tagged `repo`. pacman is pointed at `releases/latest/download`, so there is no server to run: every
publish replaces that release wholesale.

## The pieces

| | |
| --- | --- |
| `pkg/arch/PKGBUILD` | Arch's own systemd packaging, cloned by mkosi, never edited in place |
| `mkosi/mkosi.images/build/mkosi.conf.d/arch/mkosi.build.chroot` | patches that PKGBUILD and runs `makepkg` |
| `mkosi/mkosi.images/build/mkosi.conf.d/arch/rename-packages.py` | renames the packages for a separate repository |
| `mkosi/mkosi.conf.d/rename-packages.conf` | stops mkosi building images it could no longer populate |
| `tools/publish-arch-repo.sh` | assembles the repository, signs the database, replaces the release |
| `.github/workflows/publish-arch-repo.yml` | does all of the above on a runner, on demand |

The build script patches the PKGBUILD through `sed` into `/tmp/PKGBUILD` and bind-mounts it over the
original, so the packaging checkout stays clean. It renames the power-off command to `bismillah` in
the file lists, drops the sysvinit path options, and sets `pkgver` and `pkgrel`.

## Running the workflow

**Actions → Publish Arch repository → Run workflow.**

| field | |
| --- | --- |
| **version** | `<pkgver>-<pkgrel>`, e.g. `262.1-1`. Empty follows `meson.version`. |
| **dry-run** | builds the packages and stops; the release is untouched |

Two jobs. `build` runs on the Ubuntu runner the way `.github/workflows/mkosi.yml` already builds
this repository, and hands the packages to the second job as an artifact. `publish` runs in an
`archlinux` container, because `repo-add` ships with pacman and exists nowhere else.

Always take a dry run first after changing anything in the list above. A real run deletes the
current release before creating the new one, so a failure halfway leaves the repository with no
release at all and every machine syncing it getting a 404.

### Repository settings it needs

| | |
| --- | --- |
| `secrets.GPG_PRIVATE_KEY` | `gpg --export-secret-keys --armor <fingerprint>`, the whole armored block |
| `secrets.GPG_PASSPHRASE` | only if the key has one; omit it entirely otherwise |
| `secrets.PACMAN_REPO_TOKEN` | a token with **Contents: Read and write** on `malik05051/malik05-repo` |
| `vars.GPGKEY` | that key's 40-character fingerprint, no spaces |

The token cannot be `GITHUB_TOKEN`: the release is in a different repository, which `GITHUB_TOKEN`
never reaches. Fine-grained tokens expire, and the publish job starts failing with a 403 the day
they do.

## Doing it by hand

Build the packages:

```sh
mkosi -d arch -E RENAME_PACKAGES=1 -E PACKAGE_VERSION=262.1 -E PACKAGE_RELEASE=1 -t none -f
```

The `-E` is not decoration. mkosi passes scripts only the variables it was told about, so
`RENAME_PACKAGES=1 mkosi …` sets nothing the build can see and you get packages called `systemd`.
`-t none` skips the images; `-f` forces a rebuild.

The packages land in `build/mkosi.builddir` as uncompressed `.pkg.tar` — mkosi builds them that way
for speed, and the publish script compresses them before `repo-add`, because the database records
the file names it is handed.

Then publish:

```sh
tools/publish-arch-repo.sh
```

Everything it does is overridable from the environment, with these defaults:

| | | |
| --- | --- | --- |
| `REPO_NAME` | `malik05` | the `pacman.conf` section name, hence `malik05.db` |
| `REPO_DIR` | `/srv/malik05` | where the repository is assembled |
| `GITHUB_REPO` | `malik05051/malik05-repo` | where the release goes |
| `RELEASE_TAG` | `repo` | the tag that release carries |
| `BUILD_DIR` | `build/mkosi.builddir` | where the packages are looked for |
| `GPGKEY` | from `makepkg.conf` | the key the database is signed with |

`GPGKEY` is read from the environment, then from `/etc/makepkg.conf`,
`$XDG_CONFIG_HOME/pacman/makepkg.conf` and `~/.makepkg.conf`, in makepkg's own order.

Do not run the script under `sudo`. gpg would read root's keyring, where the signing key is not, and
the script stops on that rather than producing an unsigned database. If `$REPO_DIR` belongs to root,
hand it over once with `sudo chown -R "$USER" /srv/malik05`.

## Versions

`meson.version` says `263~devel` between releases. Published as-is that is wrong twice over: GitHub
rewrites the `~` in a release asset's name, so the database asks for a file name that answers 404,
and the sanitized `263.devel` sorts *above* the `263` it precedes, so anyone who installed it needs
`pacman -Syuu` to come back down once 263 ships.

So pick the version. `262.1-1` sits above `262` and below `263`, which is what a fork shipping fixes
on top of a release wants. `vercmp` is the arbiter:

```sh
vercmp 262 262.1    # -1, so 262.1 is newer
vercmp 262.1 263    # -1, so 263 supersedes it
```

The workflow rejects a version carrying `-`, `:` or `~`: the first would be read as the start of
`pkgrel`, the second as an epoch, the third is the 404 above.

## What has gone wrong before

| | |
| --- | --- |
| `error: target not found: systemd` | the renamed packages cannot populate an image; `rename-packages.conf` sets `Bootable=no`, check it still matches |
| `Neither source directory … contain a build file` | `pkgbase` was renamed. It is a path, not a package — leave it alone |
| 404 on a package pacman asks for | a character GitHub rewrites survived into the file name |
| 404 on `malik05.db` | the `pacman.conf` section name and `REPO_NAME` disagree; pacman fetches `<section>.db` |
| `signature from … is invalid` | the database was signed by a key the machine has not locally signed, or not signed at all |
| `Subvolumes requested but … is not located on a btrfs filesystem` | mkosi's workspace is not on the btrfs mount; CI sets `WorkspaceDirectory` |
| `invalid armor header` then exit 2 | cosmetic: gpg imports the key and still exits non-zero. The job checks the keyring instead |
| `PKGBUILD does not mention bismillah after patching` | Arch moved the file lists; the `sed` expressions need re-anchoring |

That last one is a guard rather than a failure: without it the build gets much further and dies with
`rm: cannot remove …/poweroff`, which says nothing about the real cause.
