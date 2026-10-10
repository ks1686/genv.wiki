# API Stability, Deprecation Policy, and Security

Two different version numbers show up in genv:

- **Spec schema** (`schemaVersion` in `genv.json`) is at **v10** as of release v4.7.2. v8 and v9 specs still load. See [SCHEMA.md](https://github.com/ks1686/genv/blob/main/SCHEMA.md).
- **JSON command envelope** (`--json` stdout) is a separate contract. Its `version` field is still `"1"`, described below.

## JSON Output Schema (`--json`)

All commands that accept `--json` emit a versioned envelope on stdout:

```json
{
  "version": "1",
  "command": "apply",
  "ok": true,
  "data": { ... },
  "errors": []
}
```

### Fields

| Field     | Type            | Notes                                              |
| --------- | --------------- | -------------------------------------------------- |
| `version` | string          | Schema version. Always present; currently `"1"`.   |
| `command` | string          | The genv subcommand that produced this output.      |
| `ok`      | boolean         | `true` when the command succeeded without errors.   |
| `data`    | object or null  | Command-specific payload; omitted when empty.       |
| `errors`  | array of string | Non-empty only when `ok` is `false`.               |

The `version` field lets consumers detect schema changes without parsing
command output. Always check `version` before relying on `data` field names.

### Data Payloads by Command

| Command                  | `data` type       | Stable since |
| ------------------------ | ----------------- | ------------ |
| `genv apply --dry-run`   | `PlanResult`      | v1.0.0       |
| `genv apply`             | `ApplyResult`     | v1.0.0       |
| `genv status`            | `StatusResult`    | v1.0.0       |
| `genv scan`              | `ScanResult`      | v1.0.0       |
| `genv env list`          | `EnvListResult`   | v2.0.0       |
| `genv shell status`      | `ShellStatusResult` | v2.0.0     |

`ApplyResult` was extended in v2.0.0 with `envApplied`, `envRemoved`, `shellApplied`, and `shellRemoved` fields (additive; not a breaking change).

Full schema documentation: `internal/output/json.go`.

---

## Deprecation Policy

genv follows **semantic versioning** with these guarantees:

### Patch releases (`v1.x.Y → v1.x.Y+1`)
- No breaking changes.
- New optional JSON fields may be added (additive only).
- Bug fixes and performance improvements.

### Minor releases (`v1.X.y → v1.X+1.0`)
- No breaking changes to stable commands or JSON schema.
- New commands and flags may be added.
- Deprecated features are marked in help text and release notes;
  they continue to work.

### Major releases (`vX.y.z → vX+1.0.0`)
- Breaking changes are permitted.
- Every breaking change is documented in the changelog with a migration guide.
- At least one minor release must mark a feature deprecated before it is
  removed in a major release (except for security fixes).

### What "breaking" means

A change is **breaking** if it:
- Removes or renames a stable CLI flag or subcommand.
- Removes or renames a field in the `--json` output envelope.
- Changes the exit code of a stable command.
- Changes the `genv.json` or `genv.lock.json` schema in a backwards-incompatible way.

A change is **not breaking** if it:
- Adds a new optional field to `--json` output.
- Adds a new subcommand or flag.
- Fixes an incorrect exit code (bug fix).
- Improves error messages.

---

## Security Audit: Shell Invocation Review

All adapter `PlanInstall`, `PlanUninstall`, and `PlanClean` methods return
`[]string` (an argv slice), **not** a shell command string. These slices are
passed directly to `exec.Command(argv[0], argv[1:]...)`, which never invokes
a shell interpreter.

**Consequence**: package names from `genv.json` cannot inject shell metacharacters
(`;`, `|`, `$()`, backticks, etc.) because they are passed as individual
arguments to the package manager binary — the OS kernel splits them at the
`execve` boundary, not via shell word-splitting.

### Reviewed functions

| Package             | Function                                      | Injection safe? |
| ------------------- | --------------------------------------------- | --------------- |
| `internal/adapter`  | `Apt.PlanInstall / PlanUninstall`             | ✓ argv only     |
| `internal/adapter`  | `Dnf.PlanInstall / PlanUninstall`             | ✓ argv only     |
| `internal/adapter`  | `Pacman.PlanInstall / PlanUninstall`          | ✓ argv only     |
| `internal/adapter`  | `Paru.PlanInstall / PlanUninstall`            | ✓ argv only     |
| `internal/adapter`  | `Yay.PlanInstall / PlanUninstall`             | ✓ argv only     |
| `internal/adapter`  | `Flatpak.PlanInstall / PlanUninstall`         | ✓ argv only     |
| `internal/adapter`  | `Snap.PlanInstall / PlanUninstall`            | ✓ argv only     |
| `internal/adapter`  | `Brew.PlanInstall / PlanUninstall`            | ✓ argv only     |
| `internal/adapter`  | `MacPorts.PlanInstall / PlanUninstall`        | ✓ argv only     |
| `internal/adapter`  | `Linuxbrew.PlanInstall / PlanUninstall`       | ✓ argv only     |
| `internal/adapter`  | `runQuery / runListOutput / runVersionOutput` | ✓ argv only     |
| `internal/resolver` | `Execute / ExecuteApply`                      | ✓ argv only     |

**No shell injection vectors were found.** All subprocess invocations use
`exec.Command` with explicit argument lists; no `exec.Command("sh", "-c", ...)`
patterns exist in the codebase.

### Sudo usage

Several adapters (`apt`, `dnf`, `pacman`, `snap`, `macports`) prepend `sudo`
to their install/uninstall commands. This is expected — the package managers
require root privileges. Users who wish to avoid sudo prompts should configure
`/etc/sudoers` with `NOPASSWD` for the specific package manager commands, or
use a manager that handles privilege escalation internally (e.g., `paru`, `yay`).

### Input validation

Package IDs from `genv.json` are validated at parse time by
`internal/schema.ParseAndValidate`, which rejects unknown fields and requires
`schemaVersion: "1"`. Package name values are not restricted to a character
allowlist, but this is safe because they are passed as argv elements (not
interpolated into shell strings).

Shell fragment files (`env.sh`, `shell.sh`) are generated by genv from validated spec data and written atomically. User-supplied alias values and env variable values are written verbatim into the fragment but are never executed via `exec.Command("sh", "-c", value)` — they are emitted as static `export` or `alias` statements only.
