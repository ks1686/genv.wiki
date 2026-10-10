# Releasing genv

The release procedure is [RELEASING.md](https://github.com/ks1686/genv/blob/main/RELEASING.md) in the repository. This page only records what a stable tag publishes.

Pushing an annotated `v*` tag runs the Release workflow. A stable tag publishes:

- a GitHub Release with linux, darwin, and windows archives plus checksums
- the Homebrew **cask** in `ks1686/homebrew-tap` (not a formula)
- `genv.json` in the Scoop bucket `ks1686/scoop-bucket`
- AUR packages `genv-bin` and `genv`

Pre-release tags skip the Homebrew, Scoop, and AUR publishers. If GitHub and Homebrew succeed and only AUR fails, repair AUR alone. Do not re-run the whole Release workflow after GoReleaser has published.

Current release: [v4.7.2](https://github.com/ks1686/genv/releases/tag/v4.7.2).
