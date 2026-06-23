# Bookmarker for Mac — Releases

Public release artifacts and the auto-update manifest for **Bookmarker**, a
local-first bookmark manager for macOS.

The application source is private; this repository hosts only the signed,
notarized distributables and the updater manifest (`latest.json`).

## Download

Grab the latest `Bookmarker_<version>_aarch64.dmg` from the
[**Releases**](https://github.com/boraoztunc/bookmarker-releases/releases/latest)
page (Apple Silicon).

## Auto-updates

The app checks `releases/latest/download/latest.json` and verifies each update's
signature against an embedded public key before installing.
