# genv

Track, sync, and reproduce your software environment across macOS, Windows, Arch Linux, Ubuntu-like Linux, and WSL2.

**Current release:** [v4.7.2](https://github.com/ks1686/genv/releases/tag/v4.7.2). Schema **v10** is current (local modules and verified service changes). Schema **v8** portable targets and schema **v9** external releases remain supported.

The repository is the source of truth: [README](https://github.com/ks1686/genv/blob/main/README.md), [SCHEMA](https://github.com/ks1686/genv/blob/main/SCHEMA.md), [CHANGELOG](https://github.com/ks1686/genv/blob/main/CHANGELOG.md). This wiki is a short map of that state.

## What it is

`genv` is a thin layer over the package managers you already use. Desired state lives in one git-friendly `genv.json`. Applied state lives in a machine-local `genv.lock.json`. Run `genv apply` and the machine matches the spec.

Do not commit the lock. It records the target, OS, and manager that last applied on that machine.

## Quick start

```bash
genv init
genv add git
genv add neovim --version "0.10.*"
genv scan
genv status
genv apply --dry-run
genv apply --yes
```

Move an older spec onto portable targets with `genv migrate --write`. `genv export --target ubuntu --out ./u` writes a single-target snapshot. `genv map --target arch` prints manager suggestions and does not edit the spec.

## Schema, short version

- **v8** puts shared desired state in `defaults` and OS-specific state in `targets.*` (`macos`, `windows`, `arch`, `ubuntu`, `wsl-arch`, optional `linux`). Top-level `packages` and per-record `host` are invalid. New empty specs are v8 unless you opt into a newer version.
- **v9** adds managed external releases.
- **v10** adds local module composition and dependency-aware service changes, including `genv service restart`.

`genv migrate` converts v1–v7 specs to v8. It refuses v10.

## Services and clean

`genv service restart <name>` restarts one declared service through brew, launchd, systemd, a declared restart command, or stop-then-start. It refuses scheduled tasks and raw services that have no stop or restart command. Schema v10 dependencies are checked and are not restarted as a side effect.

`genv clean` clears detected manager caches. A busy uv cache is skipped after one second unless `UV_LOCK_TIMEOUT` is already set. An empty pip cache is not a failure.
