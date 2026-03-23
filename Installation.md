# Installation

## Supported platforms and package managers

| Platform | Managers                                                              |
| -------- | --------------------------------------------------------------------- |
| Linux    | `apt`, `dnf`, `pacman`, `paru`, `yay`, `linuxbrew`, `flatpak`, `snap` |
| macOS    | `brew` (formulae + casks), `macports`                                 |
| Windows  | WSL2 (targets the Linux userland inside WSL2)                         |

`gpm` detects which managers are available on the current host and picks the best one automatically, or uses your preference.

---

## Install

### macOS

```bash
brew tap ks1686/tap
brew install gpm
```

### Linux — Arch / Manjaro

```bash
paru -S gpm-bin # or: yay -S gpm-bin
```

### Linux — other distros

Download a pre-built binary from [Releases](https://github.com/ks1686/gpm/releases/latest):

```bash
# example for x86-64 Linux
curl -Lo gpm.tar.gz https://github.com/ks1686/gpm/releases/latest/download/gpm_linux_amd64.tar.gz
tar -xzf gpm.tar.gz
sudo mv gpm /usr/local/bin/
```

### Windows (WSL2)

Use the Linux instructions above inside your WSL2 shell. See the WSL2 install guide for a full walkthrough.

### Any platform — Go install

```bash
go install github.com/ks1686/gpm@latest
```

Requires Go 1.21+. The binary is placed in `$GOPATH/bin`.

---

Verify the installation:

```bash
gpm version
```

Release binaries are signed with [cosign](https://docs.sigstore.dev/cosign/overview/) using keyless signing. The signature and certificate are attached to every GitHub release alongside `checksums.txt`.
