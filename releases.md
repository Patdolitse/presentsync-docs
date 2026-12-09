# PresentSync Desktop Releases & Verification

Official desktop download page: https://presentsync.net/download.html
Full changelog: https://presentsync.net/changelog.html

---

## Current Desktop Versions (Verified 2026-12-10)

### Windows — v0.3.5 (Released 2026-11-27)
- **Requirements**: Windows 10 (1809+) / Windows 11 (x64)
- **Installer (Recommended)**: `https://presentsync.net/downloads/PresentSync-Setup-0.3.5.exe`
  - Size: `56,998,570` bytes
  - SHA-256: `a288f1f88e1a7315193ba7cbea467be7461f57b484a068f665e34828991963ba`
- **Portable (ZIP)**: `https://presentsync.net/downloads/PresentSync-Portable-0.3.5-win-x64.zip`
  - SHA-256: `b79f60f03db407335dc45885fbe8dd457801deb95f6f0dd326f617a91778a2ba`
- **Microsoft Store (Free)**: Store ID `9NFQZ6SKJDDF`
- **Highlights**:
  - Displays a 3-minute wrap-up countdown on the meeting page when the daily free hosting limit (15 minutes) is reached.

### macOS — v0.3.6 (Released 2026-11-27)
- **Requirements**: macOS 13 Ventura or later (Universal binary: Apple Silicon & Intel, Apple notarized)
- **DMG Installer**: `https://presentsync.net/downloads/macos/PresentSync-0.3.6-build20261126.1-universal-macos13.dmg`
  - Size: `54,602,832` bytes
  - SHA-256: `fb4defcbdc22dde9f28d4260a749480088139cead49a4dd4903ed33d90a5a352`
- **ZIP Archive**: `https://presentsync.net/downloads/macos/PresentSync-0.3.6-build20261126.1-universal-macos13.zip`
  - SHA-256: `4ca3e00a29a421fd9e2efed8ae593dc9aed2366931163a10418fea74d068504a`
- **Homebrew (Official Tap)**:
  ```bash
  brew install --cask patdolitse/tap/presentsync
  ```

---

## Verify SHA-256 Checksum

**Windows (PowerShell):**
```powershell
Get-FileHash .\PresentSync-Setup-0.3.5.exe -Algorithm SHA256
```

**macOS (Terminal):**
```bash
shasum -a 256 PresentSync-0.3.6-build20261126.1-universal-macos13.dmg
```
