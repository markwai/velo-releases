# Velo Releases

Public distribution repository for signed and Apple-notarized macOS beta builds of **Velo** (Apple Silicon).

## Install on macOS

**Download DMG (recommended):**
- [Latest Velo DMG (Apple Silicon)](https://github.com/markwai/velo-releases/releases/latest/download/Velo-macos-arm64.dmg)
- [All Releases](https://github.com/markwai/velo-releases/releases)

Open the DMG and drag **Velo** into **Applications**. Subsequent updates install directly from inside Velo (**Settings → Updates**).

**Or install from Terminal:**
```sh
curl -fsSL https://raw.githubusercontent.com/markwai/velo-releases/main/scripts/velo/install-mac-release.sh | sh
```

## Migrating from pre-rename mTalk

If a Mac still has `mTalk.app` (or a Velo build from before 2026-12-18 using `com.markwai.mtalk`), run the one-time migration script from Terminal.app:
```sh
curl -fsSL https://raw.githubusercontent.com/markwai/velo-releases/main/scripts/velo/migrate-to-velo.sh | bash
```

More info: [markwai.com/velo](https://markwai.com/velo)
