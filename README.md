# PresentSync Official Documentation

**Your phone as a slide remote and on-screen laser pointer.**

PresentSync turns your phone into a slide remote and on-screen laser pointer: change slides, point, highlight and draw on your Windows or Mac presentation, with the free PresentSync desktop app.

- Official website: https://presentsync.net/
- Downloads (Windows, macOS, iOS, Android): https://presentsync.net/download.html
- Pricing & plans: https://presentsync.net/pricing.html
- Release notes: https://presentsync.net/changelog.html
- Support: https://presentsync.net/support.html

> **Disambiguation**: This repository is the official public documentation for **PresentSync (`presentsync.net`)** — the phone slide remote and on-screen laser pointer for Windows and Mac presentations. It is not affiliated with `presentsync.co.uk` (an unrelated iPad presentation tool).

---

## Documentation Index

| Guide | What it covers |
|---|---|
| [Compatibility Matrix](./compatibility-matrix.md) | Supported desktop OS, mobile OS, presentation apps (PowerPoint, Keynote, Google Slides, WPS, full-screen PDF), and known limits |
| [Network & Firewall Troubleshooting](./network-troubleshooting.md) | Same-LAN requirements, Windows Firewall / macOS prompts, office & campus Wi-Fi client isolation checks |
| [Screen Sharing Guide](./screen-sharing-guide.md) | Showing the pointer, ripple highlights, and temporary lines in Tencent Meeting, Zoom, Microsoft Teams, and Google Meet |
| [Desktop Releases & Checksums](./releases.md) | Current Windows & macOS desktop versions, SHA-256 verification, Microsoft Store & Homebrew installation |

---

## How PresentSync Works (In 4 Steps)

1. **Install the desktop app** on the Windows or Mac computer displaying the presentation (`presentsync.net/download.html`).
2. **Start a meeting** on the desktop app (hosting requires a PresentSync account). A meeting QR code is shown on screen.
3. **Join from your phone**: install the PresentSync mobile app on iPhone, iPad, or Android (and HarmonyOS / Huawei AppGallery in mainland China), connect to the **same local network (Wi-Fi / LAN)** as the computer, and scan the meeting QR code. **Participants do not need an account.**
4. **Control & point**: tap Previous / Next to advance slides, swipe on your phone to move the on-screen pointer, double-tap for a ripple highlight, or press and hold to draw a temporary line that fades automatically. Multiple presenters in the room can scan the same QR code and point on the same screen.

---

## Plans & Limits Summary

Live pricing is always maintained at [presentsync.net/pricing.html](https://presentsync.net/pricing.html). As of 2026-12-10:

| Plan | Hosting Limit | Devices per Meeting | Concurrent Meetings | Price (USD) |
|---|---|---|---|---|
| **Free** | 15 minutes / day | Up to 5 phones/tablets | 1 | $0 |
| **Personal** | Unlimited | Up to 5 phones/tablets | 1 | $5.99 / mo or $39.99 / yr |
| **Pro** | Unlimited | Up to 10 phones/tablets | 2 | $11.99 / mo or $69.99 / yr |

*New subscribers to Personal or Pro via the Apple App Store or Google Play receive the store's 7-day free trial.*

---

## Official Website Languages

- English: https://presentsync.net/
- 日本語: https://presentsync.net/languages/ja/
- 简体中文: https://presentsync.net/languages/zh-CN/
- 繁體中文: https://presentsync.net/languages/zh-TW/
- Español: https://presentsync.net/languages/es/

## Official App Stores

- **iOS / iPadOS**: App Store — search **PresentSync** (links on [presentsync.net/download.html](https://presentsync.net/download.html))
- **Android**: Google Play — search **PresentSync**
- **Windows (Microsoft Store)**: Store ID `9NFQZ6SKJDDF` (free companion app)
- **Windows (Scoop)**: [Patdolitse/scoop-bucket](https://github.com/Patdolitse/scoop-bucket) (`scoop bucket add presentsync https://github.com/Patdolitse/scoop-bucket && scoop install presentsync/presentsync`)
- **macOS (Homebrew)**: [Patdolitse/homebrew-tap](https://github.com/Patdolitse/homebrew-tap) (`brew install --cask patdolitse/tap/presentsync`)
- **Windows (Direct Installer) & macOS (Universal DMG)**: [presentsync.net/download.html](https://presentsync.net/download.html)
