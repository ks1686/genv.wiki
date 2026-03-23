# Commands

## CLI reference

| Command                  | Description                                                           |
| ------------------------ | --------------------------------------------------------------------- |
| `gpm add <id> [flags]`   | Add package to spec and install it now                                |
| `gpm remove <id>`        | Remove package from spec and uninstall it now (alias: `rm`)           |
| `gpm adopt <id> [flags]` | Track an already-installed package without reinstalling               |
| `gpm disown <id>`        | Stop tracking a package without uninstalling it                       |
| `gpm scan [flags]`       | Bulk-adopt all installed packages into gpm.json                       |
| `gpm status [flags]`     | Show drift between gpm.json and the lock file                         |
| `gpm list`               | List packages currently tracked by gpm (from lock file) (alias: `ls`) |
| `gpm apply [flags]`      | Reconcile system state with gpm.json                                  |
| `gpm clean [--dry-run]`  | Clear the cache of all detected package managers                      |
| `gpm edit`               | Open gpm.json in `$EDITOR`                                            |
| `gpm version`            | Show build version, commit, and date                                  |
| `gpm help`               | Show help text                                                        |

### `gpm add` / `gpm adopt` flags

- `--version <ver>` — version constraint, e.g. `"0.10.*"`
- `--prefer <mgr>` — preferred manager, e.g. `brew`
- `--manager <mgr:name,...>` — manager-specific names, e.g. `flatpak:org.mozilla.firefox`

### `gpm apply` flags

- `--dry-run` — print the reconcile plan without executing
- `--strict` — exit with an error if any package cannot be resolved
- `--yes` — skip the confirmation prompt (for CI and scripts)
- `--json` — emit machine-readable JSON to stdout instead of human-readable text
- `--timeout <duration>` — per-subprocess deadline, e.g. `5m` or `30s` (0 = no timeout)
- `--debug` — emit debug-level structured logs to stderr

### `gpm status` flags

- `--json` — emit machine-readable JSON to stdout
- `--debug` — emit debug-level structured logs to stderr

### `gpm scan` flags

- `--json` — emit machine-readable JSON to stdout
- `--debug` — emit debug-level structured logs to stderr

### `gpm clean` flags

- `--dry-run` — print the clean commands without executing

### Common flag

- `--file <path>` — path to gpm.json (default: `$XDG_CONFIG_HOME/gpm/gpm.json` or `~/.config/gpm/gpm.json`)

---

## Machine-readable output (`--json`)

When `--json` is passed, the command writes a single JSON object to stdout and routes all subprocess output to stderr, keeping stdout clean for piping.

```bash
# Parse the plan in CI
gpm apply --dry-run --json | jq '.data.toInstall[].id'

# Check status in a script
gpm status --json | jq '.ok'

# Non-interactive apply in a bootstrap script
gpm apply --yes --json 2> /dev/null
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

`ok` is `false` when the command encountered an error or found drift (`gpm status`). Exit codes are unchanged regardless of `--json`.

---

## Exit codes

| Code | Meaning                                                                          |
| ---- | -------------------------------------------------------------------------------- |
| 0    | Success                                                                          |
| 1    | Bad arguments or unknown command                                                 |
| 2    | Filesystem or serialisation error                                                |
| 3    | `gpm.json` fails schema validation                                               |
| 4    | Semantic error — also returned by `gpm status` when drift or extra entries exist |
