# Installation

## Supported platforms and package managers

| Platform | Managers                                                              |
| -------- | --------------------------------------------------------------------- |
| Linux    | `apt`, `dnf`, `pacman`, `paru`, `yay`, `linuxbrew`, `flatpak`, `snap` |
| macOS    | `brew` (formulae + casks), `macports`                                 |
| Windows  | WSL2 (targets the Linux userland inside WSL2)                         |

`genv` detects which managers are available on the current host and picks the best one automatically, or uses your preference.

---

## Install

### macOS

```bash
brew tap ks1686/tap
brew install genv
```

### Linux — Arch / Manjaro

```bash
paru -S genv-bin # or: yay -S genv-bin
```

### Linux — other distros

Download a pre-built binary from [Releases](https://github.com/ks1686/genv/releases/latest):

```bash
# example for x86-64 Linux
curl -Lo genv.tar.gz https://github.com/ks1686/genv/releases/latest/download/genv_linux_amd64.tar.gz
tar -xzf genv.tar.gz
sudo mv genv /usr/local/bin/
```

### Windows (WSL2)

Use the Linux instructions above inside your WSL2 shell. See the WSL2 install guide for a full walkthrough.

### Any platform — Go install

```bash
go install github.com/ks1686/genv@latest
```

Requires Go 1.21+. The binary is placed in `$GOPATH/bin`.

---

Verify the installation:

```bash
genv version
```

Release binaries are signed with [cosign](https://docs.sigstore.dev/cosign/overview/) using keyless signing. The signature and certificate are attached to every GitHub release alongside `checksums.txt`.
