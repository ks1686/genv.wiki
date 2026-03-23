# Commands

## CLI reference

| Command                  | Description                                                           |
| ------------------------ | --------------------------------------------------------------------- |
| `genv add <id> [flags]`   | Add package to spec and install it now                                |
| `genv remove <id>`        | Remove package from spec and uninstall it now (alias: `rm`)           |
| `genv adopt <id> [flags]` | Track an already-installed package without reinstalling               |
| `genv disown <id>`        | Stop tracking a package without uninstalling it                       |
| `genv scan [flags]`       | Bulk-adopt all installed packages into genv.json                       |
| `genv status [flags]`     | Show drift between genv.json and the lock file                         |
| `genv list`               | List packages currently tracked by genv (from lock file) (alias: `ls`) |
| `genv apply [flags]`      | Reconcile system state with genv.json                                  |
| `genv clean [--dry-run]`  | Clear the cache of all detected package managers                      |
| `genv edit`               | Open genv.json in `$EDITOR`                                            |
| `genv version`            | Show build version, commit, and date                                  |
| `genv help`               | Show help text                                                        |

### `genv add` / `genv adopt` flags

- `--version <ver>` — version constraint, e.g. `"0.10.*"`
- `--prefer <mgr>` — preferred manager, e.g. `brew`
- `--manager <mgr:name,...>` — manager-specific names, e.g. `flatpak:org.mozilla.firefox`

### `genv apply` flags

- `--dry-run` — print the reconcile plan without executing
- `--strict` — exit with an error if any package cannot be resolved
- `--yes` — skip the confirmation prompt (for CI and scripts)
- `--json` — emit machine-readable JSON to stdout instead of human-readable text
- `--timeout <duration>` — per-subprocess deadline, e.g. `5m` or `30s` (0 = no timeout)
- `--debug` — emit debug-level structured logs to stderr

### `genv status` flags

- `--json` — emit machine-readable JSON to stdout
- `--debug` — emit debug-level structured logs to stderr

### `genv scan` flags

- `--json` — emit machine-readable JSON to stdout
- `--debug` — emit debug-level structured logs to stderr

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

```json
{
  "command": "apply",
  "ok": true,
  "data": { ... },
  "errors": []
}
```

`ok` is `false` when the command encountered an error or found drift (`genv status`). Exit codes are unchanged regardless of `--json`.

---

## Exit codes

| Code | Meaning                                                                          |
| ---- | -------------------------------------------------------------------------------- |
| 0    | Success                                                                          |
| 1    | Bad arguments or unknown command                                                 |
| 2    | Filesystem or serialisation error                                                |
| 3    | `genv.json` fails schema validation                                               |
| 4    | Semantic error — also returned by `genv status` when drift or extra entries exist |
