# PresentSync Compatibility Matrix

Official reference for supported operating systems, presentation software, and known limitations.
Live web version: https://presentsync.net/compatibility.html

---

## 1. Operating Systems

| Component | Supported Platforms | Notes |
|---|---|---|
| **Desktop App (Required)** | Windows 10 (1809+) / Windows 11 (x64) | Available as Installer (`.exe`), Portable (`.zip`), and Microsoft Store (`9NFQZ6SKJDDF`) |
| **Desktop App (Required)** | macOS 13 Ventura or later (Apple Silicon & Intel) | Universal binary, Apple notarized |
| **Mobile App** | iPhone & iPad (App Store), Android (Google Play) | HarmonyOS / Huawei AppGallery supported in mainland China |

---

## 2. Presentation Software

PresentSync sends standard keyboard slide keys (`Left` / `Right` / `PageUp` / `PageDown`) to the active front window and renders an on-screen pointer overlay on the slideshow display.

| Presentation Software | Windows | macOS | Slide Keys | On-Screen Pointer / Ripple / Temp Lines | Notes |
|---|---|---|---|---|---|
| **Microsoft PowerPoint** | Yes | Yes | Yes | Yes | Keep PowerPoint as the active front window |
| **Apple Keynote** | N/A | **Yes (Mac only)** | Yes | Yes | Requires macOS **Accessibility** permission for PresentSync |
| **Google Slides** (Chrome / Edge / Safari / Firefox) | Yes | Yes | Yes | Yes | Enter Slideshow mode and keep the browser window focused |
| **WPS Presentation** | Yes | Yes | Yes | Yes | Works in full-screen presentation mode |
| **Full-Screen PDF Viewers** (Adobe Acrobat, Preview, Edge/Chrome PDF) | Yes | Yes | Yes | Yes | Must be in full-screen presentation view so arrow keys turn pages |

---

## 3. Display & Multi-Presenter Behavior

- **Extended Displays**: The pointer, double-tap ripple, and temporary drawn lines appear on the display showing the slideshow. With an extended display, PresentSync automatically follows the slideshow screen, and you can manually choose the target display in desktop **Settings**.
- **Multiple Presenters**: Multiple phones in the same room can join the same meeting by scanning the QR code (up to **5 devices** on Free/Personal, **10 devices** on Pro). Participants do **not** need an account.

---

## 4. What PresentSync Does Not Do (Honest Limits)

See also: https://presentsync.net/unsupported-features.html

- **No speaker notes on the phone**: The mobile app focuses on slide navigation and on-screen pointing rather than mirroring presenter notes.
- **No browser-only join**: Participants install the phone app and scan the meeting QR code; joining via a mobile web browser is not supported.
- **Same local network required**: The phone and computer must be on the same local network (Wi-Fi / LAN). Mobile cellular data cannot connect directly to the desktop app.
- **Desktop app is required**: PresentSync cannot control a computer without the Windows or Mac desktop companion running on that computer.
- **Mirrored displays / single-window screen sharing**: Do not rely on mirrored displays or single-window screen sharing for the overlay; use an extended display and **share the entire screen** in video meetings (see [Screen Sharing Guide](./screen-sharing-guide.md)).
