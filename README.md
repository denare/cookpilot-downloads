# CookPilot — Official Android Downloads

Official public distribution repository for **CookPilot** (`io.cookpilot.app`), an AI-powered kitchen companion that turns photos of your ingredients into tailored recipes in English and Kiswahili.

> **Note:** This repository hosts official signed Android APK releases and verification metadata only. Application source code is maintained privately.

---

## Release Channels: Beta vs. Stable

| Channel | Tag Format | GitHub Label | Intended Audience |
| :--- | :--- | :--- | :--- |
| **Stable** | `vX.Y.Z` (e.g. `v1.0.3`) | **Latest** | General users; fully tested for installation, upgrades, and daily use. |
| **Beta (Pre-release)** | `vX.Y.Z-beta.N` (e.g. `v1.0.3-beta.1`) | **Pre-release** | Early testers evaluating upcoming improvements before stable promotion. |

---

## Installation Instructions (Android)

1. Open the [**Releases**](https://github.com/denare/cookpilot-downloads/releases) page and select the latest **Stable** release (or **Pre-release** if testing beta builds).
2. Download both files from the release assets:
   - `cookpilot-<version>-build<N>-android.apk`
   - `cookpilot-<version>-build<N>-android.apk.sha256`
3. *(Recommended)* Verify the SHA-256 checksum before installing (see below).
4. On your Android device, tap the downloaded `.apk` file.
5. If prompted, allow **Install unknown apps** for your browser or Files app, then tap **Install**.
6. Launch **CookPilot** from your app drawer.

### Updating CookPilot
- Download the newer `.apk` from Releases and tap **Update**. Because all official CookPilot releases share the same signing certificate (`io.cookpilot.app`), updates install directly over previous versions without losing local settings.

---

## Verifying Download Integrity (SHA-256)

Before installing, confirm the APK matches the published SHA-256 checksum:

**Linux / macOS:**
```bash
sha256sum -c cookpilot-<version>-build<N>-android.apk.sha256
# Expected output: cookpilot-<version>-build<N>-android.apk: OK
```

**Windows (PowerShell):**
```powershell
Get-FileHash .\cookpilot-<version>-build<N>-android.apk -Algorithm SHA256
# Compare the Hash value against the .sha256 file.
```

---

## Requirements & Permissions
- **Package ID:** `io.cookpilot.app`
- **Permissions used:**
  - `INTERNET` — recipe generation, sync, and authentication
  - `CAMERA` — photographing ingredients directly in the app
- **Languages:** English and Kiswahili

---

## Version History
See [CHANGELOG.md](CHANGELOG.md).
