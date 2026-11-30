# Ryūmon releases

Installers for Ryūmon, and the signed feed that installed PCs update from. The source code lives elsewhere.

## Install

Download `RyumonSetup-<version>-<build>-x64.exe` from the [latest release](../../releases/latest) and open it.
Windows shows "Windows protected your PC" while the installer is not code-signed: choose **More info > Run anyway**.

The Android app is the `ryumon-<version>-<build>.apk` of the same release.

## Updates

Each release has a `latest.json` (versions, notes, file sizes and SHA-256) and `latest.json.sig`, its signature.
Installed PCs read `releases/latest/download/latest.json`, accept it only when the signature matches the
release key they were built with, and only install files whose SHA-256 matches it.

Releases are published by `packaging/release.sh --publish` from the source repo; nothing here is edited by hand.
