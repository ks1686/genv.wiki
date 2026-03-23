# gpm — Global Package Manager

Track, sync, and reproduce your software environment across Linux, macOS, and WSL2.

## What it is

`gpm` is a thin layer on top of your existing package managers. It tracks what you want installed in a single `gpm.json` file, then figures out how to install each package on whatever machine you're on.

It works like NixOS's declarative model: **you edit the spec file, and `gpm apply` makes reality match it** — installing packages that were added and uninstalling ones that were removed. A `gpm.lock.json` file records what gpm last applied, so it only acts on the delta.

Move to a new machine? Clone your dotfiles, run `gpm apply`, and you're done.

## Quick start

```bash
# Add packages — each one is tracked in gpm.json and installed immediately
gpm add git
gpm add neovim --version "0.10.*"
gpm add firefox --manager flatpak:org.mozilla.firefox

# Bulk-adopt all packages already installed on this machine
gpm scan

# Adopt a single already-installed package — track it without reinstalling
gpm adopt ripgrep

# Disown a package — stop tracking it without uninstalling it
gpm disown ripgrep

# Check if gpm.json and the lock file are in sync
gpm status

# See what is currently tracked by gpm (reads gpm.lock.json)
gpm list

# Edit gpm.json directly in your $EDITOR
gpm edit

# Reconcile — installs newly added packages, removes deleted ones
gpm apply --dry-run # preview the delta first
gpm apply           # apply it (prompts for confirmation)
gpm apply --yes     # apply without prompting (for CI / scripts)

# Machine-readable output for pipelines
gpm apply --dry-run --json
gpm status --json

# Remove a package — uninstalls it and removes it from the spec
gpm remove git
```

## How the declarative model works

`gpm` maintains two files side by side:

| File            | Default location              | Purpose                                                                                             |
| --------------- | ----------------------------- | --------------------------------------------------------------------------------------------------- |
| `gpm.json`      | `~/.config/gpm/gpm.json`      | **Desired state** — what you want installed. Edit via `gpm add`/`gpm remove`/`gpm edit`/`gpm scan`. |
| `gpm.lock.json` | `~/.config/gpm/gpm.lock.json` | **Applied state** — what gpm last installed, via which manager. Auto-managed; do not edit by hand.  |

When you run `gpm apply`:

1. gpm reads `gpm.json` (desired) and `gpm.lock.json` (last applied).
2. Packages in desired but not in the lock → **install**.
3. Packages in the lock but not in desired → **uninstall** (using the manager recorded in the lock, then clean cache).
4. Packages in both → **skip** (already up to date).
5. Lock file is updated to reflect what actually succeeded.

## gpm.json format

```json
{
  "schemaVersion": "1",
  "packages": [
    {
      "id": "git"
    },
    {
      "id": "neovim",
      "version": "0.10.*",
      "prefer": "brew"
    },
    {
      "id": "firefox",
      "managers": {
        "flatpak": "org.mozilla.firefox",
        "brew": "firefox",
        "snap": "firefox"
      }
    }
  ]
}
```

**Fields:**

- `id` — canonical name for the package (used by gpm)
- `version` — optional version constraint; omit for latest; supports `"x.y.*"` prefix wildcards
- `prefer` — optional hint for which manager to use first
- `managers` — optional map of manager-specific package identifiers (for packages with different names across managers)
