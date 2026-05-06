# drip-releases

Public mirror of release artifacts for:

- [drip-cli](https://github.com/DripYCx26/drip-cli) — local-first messaging CLI (private repo)
- [drip-app](https://github.com/DripYCx26/drip-app) — Drip Mac app (private repo)

Source code stays private. Only signed/built binaries land here so the
[homebrew tap](https://github.com/DripYCx26/homebrew-drip) can fetch
them without auth.

## Install

```sh
brew tap DripYCx26/drip
brew install drip-cli              # CLI for all platforms
brew install --cask drip           # Mac app (.dmg)
```

## Verify

Each release ships a `SHA256SUMS` file. Download a binary and verify:

```sh
shasum -a 256 -c SHA256SUMS --ignore-missing
```
