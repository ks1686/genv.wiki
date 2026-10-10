# Commands

Command behavior and flags are maintained in the [README CLI reference](https://github.com/ks1686/genv/blob/main/README.md#cli-reference) and `man genv`. This page is the index as of v4.7.2.

| Command | Purpose |
| ------- | ------- |
| `add` / `remove` (`rm`) | Track and install, or untrack and uninstall |
| `adopt` / `disown` | Track without install, or untrack without uninstall |
| `scan` | Bulk-adopt user-facing installs. `--all` / `--deps` includes dependency trees |
| `list` (`ls`) | Show lock-tracked packages |
| `status` | Spec versus lock drift |
| `apply` | Reconcile. `--json` wet runs require `--yes` |
| `config` / `explain` | Show the composed environment, or where one resource comes from |
| `validate` | Validate the spec, modules, and genv-managed agent executables |
| `upgrade` | Upgrade tracked packages, then OS vendor updates for the active target |
| `updates` | Background checker: `check`, `start`, `stop`, `status` |
| `profile` | Named overlays. Refused on schema v8 and newer |
| `pull` | Fetch the spec and relative file assets from `repo` |
| `migrate` | Convert a v1–v7 spec to v8 targets. Refuses v10 |
| `export` / `map` | Single-target snapshot, or assist-only manager suggestions |
| `init` / `edit` | Wizard, or open the spec in `$EDITOR` |
| `env` / `shell` / `service` / `files` | Env vars, aliases, user services, and managed files |
| `service restart <name>` | Restart one declared service. Does not restart its dependencies |
| `completion` | bash, zsh, fish, or powershell |
| `clean` | Clear detected manager caches. A busy uv cache is skipped. An empty pip cache is not a failure |
| `version` / `help` | Build info, or usage |

Common flags: `--file`, `--target`, `--json`, `--yes`, `--dry-run`.

`genv add` writes the spec only after the install succeeds. A failed resolve or install leaves `genv.json` unchanged.
