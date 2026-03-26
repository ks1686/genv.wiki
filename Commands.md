# Commands

## CLI reference

| Command                               | Description                                                          |
| ------------------------------------- | -------------------------------------------------------------------- |
| `genv add <id> [flags]`               | Add package to spec and install it now                               |
| `genv remove <id>`                    | Remove package from spec and uninstall it now (alias: `rm`)          |
| `genv adopt <id> [flags]`             | Track an already-installed package without reinstalling              |
| `genv disown <id>`                    | Stop tracking a package without uninstalling it                      |
| `genv scan [flags]`                   | Bulk-adopt all installed packages into genv.json                     |
| `genv status [flags]`                 | Show drift between genv.json, the lock file, and the live system     |
| `genv list`                           | List packages currently tracked by genv (alias: `ls`)                |
| `genv apply [flags]`                  | Reconcile system state with genv.json                                |
| `genv clean [--dry-run]`              | Clear the cache of all detected package managers                     |
| `genv edit`                           | Open genv.json in `$EDITOR`                                          |
| `genv init`                           | Interactively create a new genv.json                                 |
| `genv validate`                       | Validate genv.json without installing anything                       |
| `genv upgrade`                        | Re-resolve version constraints and update the lock file              |
| `genv completion <shell>`             | Print a shell completion script (bash, zsh, or fish)                 |
| `genv env set <NAME> <value> [flags]` | Declare a shell environment variable in genv.json                    |
| `genv env unset <NAME>`               | Remove a declared environment variable                               |
| `genv env list [flags]`               | List all declared environment variables                              |
| `genv shell alias set <name> <value>` | Declare a shell alias in genv.json                                   |
| `genv shell alias unset <name>`       | Remove a declared alias                                              |
| `genv shell status [flags]`           | Show drift between declared shell config and last applied state      |
| `genv shell edit`                     | Open genv.json in `$EDITOR` to edit the shell block                 |
| `genv service add <name> --start <cmd> [flags]` | Declare a managed service in genv.json                     |
| `genv service remove <name>`          | Remove a declared service from genv.json                             |
| `genv service list`                   | List all declared services (alias: `ls`)                             |
| `genv service start <name>`           | Start a declared service immediately                                 |
| `genv service stop <name>`            | Stop a declared service immediately                                  |
| `genv service status <name>`          | Check whether a declared service is running                          |
| `genv version`                        | Show build version, commit, and date                                 |
| `genv help`                           | Show help text                                                       |

### `genv add` flags

- `--version <ver>` — version constraint, e.g. `"0.10.*"`
- `--prefer <mgr>` — preferred manager, e.g. `brew`
- `--manager <mgr:name,...>` — manager-specific names, e.g. `flatpak:org.mozilla.firefox`
- `--no-search` — skip interactive package search; use the given id as-is

### `genv adopt` flags

- `--prefer <mgr>` — preferred manager hint

### `genv apply` flags

- `--dry-run` — print the reconcile plan without executing
- `--strict` — exit with an error if any package cannot be resolved
- `--yes` — skip the confirmation prompt (for CI and scripts)
- `--quiet` / `-q` — suppress plan output
- `--json` — emit machine-readable JSON to stdout instead of human-readable text
- `--timeout <duration>` — per-subprocess deadline, e.g. `5m` or `30s` (0 = no timeout)
- `--debug` — emit debug-level structured logs to stderr

### `genv status` / `genv scan` flags

- `--json` — emit machine-readable JSON to stdout
- `--debug` — emit debug-level structured logs to stderr

### `genv env set` flags

- `--sensitive` — mark the variable as sensitive; value is redacted in `--json` output and logs

### `genv shell alias set` flags

- `--shell <bash|zsh|fish>` — target a specific shell; omit to apply to all supported shells

### `genv service add` flags

- `--start <cmd>` — command to start the service (required), e.g. `"node /app/server.js"`
- `--stop <cmd>` — command to stop the service
- `--restart <cmd>` — command to reload/restart the service
- `--status <cmd>` — command to check whether the service is running; exit 0 means running

### `genv clean` flags

- `--dry-run` — print the clean commands without executing

### Common flag

- `--file <path>` — path to genv.json (default: `$XDG_CONFIG_HOME/genv/genv.json` or `~/.config/genv/genv.json`)

---

## Machine-readable output (`--json`)

When `--json` is passed, the command writes a single JSON object to stdout and routes all subprocess output to stderr, keeping stdout clean for piping.

```bash
# Parse the plan in CI
genv apply --dry-run --json | jq '.data.toInstall[].id'

# Check status in a script
genv status --json | jq '.ok'

# Non-interactive apply in a bootstrap script
genv apply --yes --json 2> /dev/null
```

The envelope format:

```
{
  "command": "apply",
  "ok": true,
  "data": { ... },
  "errors": []
}
```

`ok` is `false` when the command encountered an error or found drift (`genv status`). Exit codes are unchanged regardless of `--json`.

---

## Service failure semantics

### What happens when a service fails to start

When `genv apply` starts a service and the start command exits non-zero, the failure is reported at the end of the apply output. Other services in the spec continue to be processed — a single failure does not abort the rest of the apply. The lock file is only updated for services that were successfully started or stopped.

When `genv service start <name>` fails, genv exits with code 4 and prints the error. Subprocess stdout and stderr are forwarded directly so the original failure message is always visible.

**Viewing logs after a failure:**

| Platform | Command |
|----------|---------|
| Linux (systemd) | `journalctl --user -u genv-<name>.service` |
| macOS (launchd) | `log show --predicate 'subsystem == "genv"' --last 1h` |
| Fallback (direct) | Check stderr output from the failed command above |

### Service dependencies

genv does not manage dependencies between services. If service B requires service A to be running first, declare service A's start command so that it completes before B is needed, or use a wrapper script that polls for A's readiness before starting B.

Start/stop ordering during `genv apply` is alphabetical by service name. If order matters, name services accordingly or use the `--start` command of each service to enforce the dependency itself.

### Restart and reload

If a service declares a `restart` command (`--restart <cmd>` in `genv service add`), it is mapped to `ExecReload` in systemd unit files. To trigger a reload, run the restart command directly or use `systemctl --user reload genv-<name>.service` on Linux.

---

## Exit codes

| Code | Meaning                                                                          |
| ---- | -------------------------------------------------------------------------------- |
| 0    | Success                                                                          |
| 1    | Bad arguments or unknown command                                                 |
| 2    | Filesystem or serialization error                                                |
| 3    | `genv.json` fails schema validation                                               |
| 4    | Semantic error — also returned by `genv status` when drift or extra entries exist |
