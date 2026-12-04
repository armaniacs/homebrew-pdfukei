# homebrew-pdfukei

Homebrew Tap for [pdfukei](https://github.com/armaniacs/pdfukei) — a pure-Rust tool that detects 2-page spreads in scanned PDFs and losslessly splits only the spread pages into single pages.

Supports macOS (Apple Silicon / arm64).

## Install

### CLI (`pdfukei`)

```bash
brew install armaniacs/pdfukei/pdfukei
```

### Desktop GUI (`pdfukei.app`)

```bash
brew install --cask armaniacs/pdfukei/pdfukei
```

Or add the tap once and install either package:

```bash
brew tap armaniacs/pdfukei
brew install pdfukei
brew install --cask pdfukei
```

On Homebrew 7.0+, if Homebrew refuses to load the tap or cask as untrusted, run once:

```bash
brew trust armaniacs/pdfukei
```

## Gatekeeper notice (Desktop GUI)

`pdfukei.app` is currently an unsigned open-source release. If macOS Gatekeeper blocks the first launch:

- Open **System Settings -> Privacy & Security** and click **Open Anyway**, or
- Run `xattr -dr com.apple.quarantine /Applications/pdfukei.app`.

## Upgrade / Uninstall

```bash
# Upgrade
brew upgrade armaniacs/pdfukei/pdfukei
brew upgrade --cask armaniacs/pdfukei/pdfukei

# Uninstall
brew uninstall armaniacs/pdfukei/pdfukei
brew uninstall --cask armaniacs/pdfukei/pdfukei
```

## License

[Apache-2.0](LICENSE)
