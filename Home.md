# genv — Global Environment Manager

Track, sync, and reproduce your software environment across Linux, macOS, and WSL2.

## What it is

`genv` is a thin layer on top of your existing package managers. It tracks what you want installed in a single `genv.json` file, then figures out how to install each package on whatever machine you're on.

It works like NixOS's declarative model: **you edit the spec file, and `genv apply` makes reality match it** — installing packages that were added and uninstalling ones that were removed. A `genv.lock.json` file records what genv last applied, so it only acts on the delta.

Move to a new machine? Clone your dotfiles, run `genv apply`, and you're done.

## Quick start

```bash
# Add packages — each one is tracked in genv.json and installed immediately
genv add git
genv add neovim --version "0.10.*"
genv add firefox --manager flatpak:org.mozilla.firefox

# Bulk-adopt all packages already installed on this machine
genv scan

# Adopt a single already-installed package — track it without reinstalling
genv adopt ripgrep

# Disown a package — stop tracking it without uninstalling it
genv disown ripgrep

# Manage shell environment variables
genv env set EDITOR nvim
genv env set MY_TOKEN s3cr3t --sensitive
genv env list

# Manage shell aliases
genv shell alias set ll "ls -la"
genv shell alias set gs "git status" --shell zsh
genv shell status

# Check if genv.json and the lock file are in sync
genv status

# See what is currently tracked by genv (reads genv.lock.json)
genv list

# Edit genv.json directly in your $EDITOR
genv edit

# Reconcile — installs packages, applies env vars and shell aliases
genv apply --dry-run # preview the delta first
genv apply           # apply it (prompts for confirmation)
genv apply --yes     # apply without prompting (for CI / scripts)

# Machine-readable output for pipelines
genv apply --dry-run --json
genv status --json

# Remove a package — uninstalls it and removes it from the spec
genv remove git
```

## How the declarative model works

`genv` maintains two files side by side:

| File            | Default location              | Purpose                                                                                             |
| ---------------- | ------------------------------- | --------------------------------------------------------------------------------------------------- |
| `genv.json`      | `~/.config/genv/genv.json`      | **Desired state** — what you want installed. Edit via `genv add`/`genv remove`/`genv edit`/`genv scan`. |
| `genv.lock.json` | `~/.config/genv/genv.lock.json` | **Applied state** — what genv last installed, via which manager. Auto-managed; do not edit by hand.  |

When you run `genv apply`:

1. genv reads `genv.json` (desired) and `genv.lock.json` (last applied).
2. Packages in desired but not in the lock → **install**.
3. Packages in the lock but not in desired → **uninstall** (using the manager recorded in the lock, then clean cache).
4. Packages in both → **skip** (already up to date).
5. Lock file is updated to reflect what actually succeeded.

## genv.json format

genv.json supports three schema versions. New files created by `genv add` start at v1 and are automatically upgraded to v2 or v3 when `genv env set` or `genv shell alias set` is first used.

### Schema v1 — packages only

```json
{
  "schemaVersion": "1",
  "packages": [
    { "id": "git" },
    { "id": "neovim", "version": "0.10.*", "prefer": "brew" },
    {
      "id": "firefox",
      "managers": {
        "flatpak": "org.mozilla.firefox",
        "brew": "firefox"
      }
    }
  ]
}
```

### Schema v2 — packages + env block

```json
{
  "schemaVersion": "2",
  "packages": [
    { "id": "git" }
  ],
  "env": {
    "EDITOR": { "value": "nvim" },
    "MY_TOKEN": { "value": "s3cr3t", "sensitive": true }
  }
}
```

### Schema v3 — packages + env + shell block

```json
{
  "schemaVersion": "3",
  "packages": [
    { "id": "git" }
  ],
  "env": {
    "EDITOR": { "value": "nvim" }
  },
  "shell": {
    "aliases": {
      "ll": { "value": "ls -la" },
      "gs": { "value": "git status", "shell": "zsh" }
    }
  }
}
```

**Package fields:**

- `id` — canonical name for the package (used by genv)
- `version` — optional version constraint; omit for latest; supports `"x.y.*"` prefix wildcards
- `prefer` — optional hint for which manager to use first
- `managers` — optional map of manager-specific package identifiers

**Env fields:**

- `value` — the variable's value
- `sensitive` — if `true`, value is redacted in `--json` output and logs

**Shell alias fields:**

- `value` — the alias expansion
- `shell` — optional target shell (`bash`, `zsh`, or `fish`); omit to apply to all
