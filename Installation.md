# Installation

Current release: [v4.7.2](https://github.com/ks1686/genv/releases/tag/v4.7.2). Platform walkthroughs live in the repo under `docs/`.

| Platform | Install |
| -------- | ------- |
| macOS | `brew tap ks1686/tap && brew install --cask genv` |
| Arch / Manjaro | `paru -S genv` or `yay -S genv` (or `genv-bin`) |
| Other Linux | GitHub release tarball |
| Windows | Scoop bucket or GitHub release zip |
| Source | `go install github.com/ks1686/genv@latest` (Go 1.24+) |

The cask is `ks1686/tap/genv`, not a Homebrew formula. winget and Chocolatey do not publish the genv binary. Once genv is on `PATH`, it still manages packages through winget, Scoop, and Chocolatey.

## Linux x86-64

The asset name includes the version. Replace `4.7.2` when a newer release is current.

```bash
curl -Lo genv.tar.gz https://github.com/ks1686/genv/releases/latest/download/genv_4.7.2_linux_amd64.tar.gz
tar -xzf genv.tar.gz
sudo mv genv /usr/local/bin/
genv version
```

## Windows

Scoop, after Scoop itself is installed:

```powershell
scoop bucket add ks1686 https://github.com/ks1686/scoop-bucket
scoop install genv
```

Zip:

```powershell
Invoke-WebRequest -Uri https://github.com/ks1686/genv/releases/latest/download/genv_4.7.2_windows_amd64.zip -OutFile genv.zip
Expand-Archive genv.zip -DestinationPath .
```

## WSL2

Use the Linux install inside the distro. Ubuntu-like WSL2 is the `ubuntu` target. Arch-like WSL2 is `wsl-arch`. WSL2 does not inherit native `arch`.

## Verify

```bash
genv version
```

Release archives ship cosign-signed checksums. Darwin binaries are Developer ID signed and notarized. See [SECURITY.md](https://github.com/ks1686/genv/blob/main/SECURITY.md).
