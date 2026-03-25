# Changelog

All notable changes to this project will be documented in this file.

## v2.0.1 - 2026-03-25

Patch release. Fixes `genv clean` producing spurious `Error reading fd 7` errors on Arch Linux when stale temporary download files are present in `/var/cache/pacman/pkg/`. The pacman adapter now removes these orphaned `download-*` files before running `pacman -Sc`. Comprehensive adapter test coverage added for all `Plan*` commands and search output parsers.

---

## v2.0.0 - 2026-03-25

Third major release of `genv`. Milestones M8 and M9 are complete. The full environment — packages, shell environment variables, and shell configuration — is now managed as a single declarative spec.

### New: environment variable management (M8)

- **`genv env set <NAME> <value>`** — declare a shell environment variable in `genv.json`.
- **`genv env unset <NAME>`** — remove a declared variable.
- **`genv env list`** — show all declared variables with their values.
- `genv apply` now writes a managed `~/.config/genv/env.sh` fragment and injects a source line into `~/.bashrc` and `~/.zshrc` exactly once.
- Declared variables are tracked in `genv.lock.json`; `genv status` surfaces drift between the spec and the last applied state.
- Variables marked `sensitive: true` are redacted in `--json` output and logs.
- `genv.json` schema upgraded to **v2** (`"schemaVersion": "2"`).

### New: shell configuration management (M9)

- **`genv shell alias set <name> <value> [--shell bash|zsh|fish]`** — declare a shell alias.
- **`genv shell alias unset <name>`** — remove a declared alias.
- **`genv shell status`** — diff between declared shell config and the last applied state.
- **`genv shell edit`** — open `genv.json` in `$EDITOR` to edit the shell block directly.
- `genv apply` writes a managed `~/.config/genv/shell.sh` fragment; per-shell targeting is respected so bash-only aliases are not emitted for zsh and vice versa.
- Applied shell config is tracked in the lock file.
- `genv.json` schema upgraded to **v3** (`"schemaVersion": "3"`).

### New: interactive package search

- `genv add <id>` now searches all available package managers when stdin is a terminal and no `--prefer` or `--manager` flag is given. A numbered list of candidates is presented for disambiguation (e.g. resolving `firefox` to `flatpak:org.mozilla.firefox`).
- Pass `--no-search` or set `GENV_NO_INTERACTIVE=1` to skip the picker and use the id as-is.

### Shell completions improvements

- bash, zsh, and fish completions now complete manager names and tracked package IDs from the active `--file` path.

---

## v1.0.1 - 2026-03-24

Patch release. No user-facing changes; internal refactor of `upgradeCmd` and `initCmd` to reduce code duplication.

---

## v1.0.0 - 2026-03-24

First stable major release of `genv`. Milestones M6 and M7 are complete. The `--json` output schema is now versioned and stable, and all internal packages meet the ≥80% test coverage gate.

### API stability (M6)

- `--json` output now includes a `"version"` field (currently `"1"`) on every envelope; consumers can check this field to detect schema changes without parsing command output.
- Formal deprecation policy documented: no breaking changes within a major version; breaking changes require a major bump with a migration guide.
- Full security audit of all adapter shell invocations — no injection vectors found; all subprocess calls use `exec.Command` with explicit argv slices.
- Property-based and fuzz tests added for version constraint logic and the resolver.
- All internal packages reach ≥80% line coverage (`go test -cover`).
- Resolver + manager detection benchmarked; CI enforces a <200 ms cold-start budget.

### Developer and user experience (M7)

- **`genv completion <shell>`** — print a shell completion script for `bash`, `zsh`, or `fish`.
- **`genv validate`** — validate `genv.json` against the schema without installing anything; exits 3 on validation errors.
- **`genv upgrade`** — re-resolve all pinned version constraints and update installed versions in the lock file.
- **`genv init`** — interactive wizard to create a new `genv.json` from scratch.
- `genv apply --quiet` / `-q` — suppress plan output; useful alongside `--yes` in scripts.
- All error messages now include a corrective action or a relevant flag hint.

### Shell completions

- bash, zsh, and fish completion scripts installed via `genv completion <shell>`.

---

## v0.2.0 - 2026-03-23

Second stable release of `genv`. Milestones M3, M4, and M5 are complete. All five delivery milestones are now done.

### New commands

- **`genv scan`** — discovers every package installed across all available managers and bulk-adopts them into `genv.json` and the lock file. Deduplicates packages that appear in multiple managers (e.g. `paru` and `yay` both surface the pacman DB).
- **`genv status`** — compares `genv.json` against `genv.lock.json` and reports drift, missing installs, and orphaned lock entries. Exits with code 4 when actionable drift is found, making it usable as a CI gate.

### New flags

- `genv apply --yes` — skips the confirmation prompt; safe for CI pipelines and bootstrap scripts.
- `genv apply --json`, `genv status --json`, `genv scan --json` — emits a stable JSON envelope to stdout and routes subprocess output to stderr, keeping stdout clean for `jq` and other tools.
- `genv apply --timeout <duration>` — sets a per-subprocess deadline (e.g. `--timeout 5m`); the process is canceled cleanly when the deadline fires.
- `genv apply --debug`, `genv status --debug`, `genv scan --debug` — enables debug-level structured logging to stderr via `log/slog`, including subprocess spawn events with elapsed duration.

### Reproducibility

- Lock file now records `installedVersion` after each successful install (best-effort via per-adapter `QueryVersion`).
- `genv apply` detects version drift: if the recorded version no longer satisfies the spec constraint, the package is queued for reinstall.
- Packages with no recorded version (old lock entries) are never treated as drifted — full backward compatibility with existing lock files.

### Release hardening

- Binaries are built with `-trimpath` for reproducible output across machines.
- `checksums.txt` is signed with [cosign](https://docs.sigstore.dev/cosign/overview/) using keyless (OIDC) signing. The `.sig` and `.pem` files are attached to every GitHub release.

### Cross-platform (M5)

- macOS `brew` and `macports` adapters validated in the `macos-latest` CI runner.
- WSL2 detection sanitizes `$PATH` to strip Windows-host binary paths, preventing Windows binaries from shadowing Linux ones.
- Install guides added for [macOS](https://github.com/ks1686/genv/blob/main/docs/macos-install.md) and [WSL2](https://github.com/ks1686/genv/blob/main/docs/wsl2-install.md).

### Internal

- New `internal/logging` package: calls `slog.SetDefault` so all packages use the global logger without import coupling.
- New `internal/output` package: stable `Envelope`, `PlanResult`, `StatusResult`, `ScanResult`, and `ApplyResult` JSON types.
- `resolver.Execute` and `resolver.ExecuteApply` now accept `context.Context` as the first argument.
- Each adapter implements `ListInstalled() ([]string, error)` and `QueryVersion(pkgName string) (string, error)`.
- New `internal/version` package: `Satisfies(constraint, installed string) bool` with wildcard prefix support.
- New `internal/commands/status.go`: `Status(f, lf)` pure function, fully unit-tested.

---

## v0.1.0 - 2026-03-18

First stable release of `genv`. Milestones M1 and M2 are complete and validated on Linux.

Highlights:

- core CLI commands: `add`, `remove`, `adopt`, `disown`, `list`, `apply`, `edit`, `clean`, and `version`
- `genv.json` schema v1 with line-aware validation errors
- declarative apply flow backed by `genv.lock.json`
- `genv adopt` — track an already-installed package without reinstalling it
- `genv disown` — stop tracking a package without uninstalling it
- resolver and adapter support for `apt`, `dnf`, `pacman`, `paru`, `yay`, `flatpak`, `snap`, `brew`, `macports`, and `linuxbrew`
- Docker-based integration tests validating all Linux adapters in CI
- Homebrew tap and AUR (`genv-bin` pre-compiled, `genv` source) distribution

Notes:

- macOS (`brew`, `macports`) and WSL2 adapters are implemented but not yet validated in automated CI — tracked in Milestone M5
- `go install github.com/ks1686/genv@latest` works on any platform with Go installed

## v0.1.0-beta.1 - 2026-03-17

First public pre-release of `genv`.

Highlights:

- core CLI commands: `add`, `remove`, `list`, `apply`, `edit`, `clean`, and `version`
- `genv.json` schema v1 and validation
- declarative apply flow backed by `genv.lock.json`
- resolver and adapter support for Linux, macOS, and WSL2-oriented environments
- GitHub release automation with versioned binaries and checksums
