# GalaxLens Desktop — Releases

Public release feed for the [GalaxLens Desktop](https://github.com/COMPATTANA-RISE/galaxlens-desktop) app
(source repo is private).

Releases here are produced automatically by the desktop repo's CI workflow
on each `v*` tag push.

## What's in each release

Per platform, electron-builder publishes the installer **plus the auto-update
metadata** that `electron-updater` reads at runtime:

| File | Platform | Purpose |
|---|---|---|
| `GalaxLens-x.y.z-arm64.dmg` | macOS (Apple Silicon) | First-install image |
| `GalaxLens-x.y.z.dmg` | macOS (Intel x64) | First-install image |
| `GalaxLens-x.y.z-arm64-mac.zip` / `*-mac.zip` | macOS | Used by auto-updater |
| `latest-mac.yml` | macOS | Auto-update feed metadata |
| `GalaxLens-Setup-x.y.z.exe` | Windows (x64) | NSIS installer |
| `GalaxLens-Setup-x.y.z.exe.blockmap` | Windows | Delta-update map |
| `latest.yml` | Windows | Auto-update feed metadata |

## How auto-update works

Installed apps poll this repo every 4 hours (and ~10 s after each launch).
When `latest-mac.yml` / `latest.yml` advertises a higher version than the
running app, electron-updater downloads the new bundle in the background and
prompts the user to restart.

See the source repo's `RELEASE.md` for the full build/release workflow.
