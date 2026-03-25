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

## Exit codes

| Code | Meaning                                                                          |
| ---- | -------------------------------------------------------------------------------- |
| 0    | Success                                                                          |
| 1    | Bad arguments or unknown command                                                 |
| 2    | Filesystem or serialization error                                                |
| 3    | `genv.json` fails schema validation                                               |
| 4    | Semantic error — also returned by `genv status` when drift or extra entries exist |
