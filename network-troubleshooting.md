# Network & Firewall Troubleshooting

PresentSync connects your phone directly to the Windows or Mac desktop app over your **local network (Wi-Fi / LAN)** for low-latency slide control and on-screen pointing. Mobile cellular data cannot connect directly to the desktop app.

---

## Quick Pre-Meeting Checklist

1. **Same Wi-Fi / Subnet**: Make sure both the computer showing the slides and every presenter's phone are connected to the same local network (not guest Wi-Fi vs. staff Wi-Fi, and not cellular data).
2. **Disable VPN on Phone or PC (if LAN traffic is blocked)**: Some corporate or consumer VPN clients block local-network discovery and LAN connections. Temporarily allow local LAN access or pause the VPN while presenting.
3. **Desktop App Running & Meeting Started**: Confirm the PresentSync desktop app is open and actively hosting a meeting (QR code visible).

---

## Windows Troubleshooting

### 1. Windows Defender Firewall Prompt
When you first start a meeting on Windows, Windows Defender Firewall may ask whether to allow PresentSync on **Private** or **Public** networks:
- Allow PresentSync on the network profile your PC is currently using (for example, office/conference Wi-Fi is often marked **Public** by Windows).
- If you previously dismissed the prompt:
  1. Open **Windows Security → Firewall & network protection → Allow an app through firewall**.
  2. Click **Change settings**, locate **PresentSync**, and ensure both **Private** and **Public** are checked if you present on shared networks.

### 2. Corporate or Campus Wi-Fi (AP / Client Isolation)
Many hotels, universities, and large offices enable **AP Isolation / Client Isolation** on guest Wi-Fi, which blocks devices on the same Wi-Fi from talking to each other directly.
- **Symptom**: Scanning the QR code fails to connect or times out even though both devices have internet access and Windows Firewall allows PresentSync.
- **Fix**: Switch both the computer and phone to an internal/conference Wi-Fi without client isolation, or ask IT to allow local device-to-device traffic on the presentation subnet.

---

## macOS Troubleshooting

### 1. Local Network Permission (macOS 15 Sequoia & later)
- Go to **System Settings → Privacy & Security → Local Network** and make sure **PresentSync** is toggled **On**.
- On **iPhone / iPad**, also check **Settings → Privacy & Security → Local Network → PresentSync** is enabled.

### 2. macOS Application Firewall
- Go to **System Settings → Network → Firewall → Options…** and confirm **PresentSync** is set to **Allow incoming connections**.

### 3. Slide Keys Not Working in Keynote / PowerPoint on Mac
- PresentSync sends standard keyboard keys to the active presentation window.
- Go to **System Settings → Privacy & Security → Accessibility** and enable **PresentSync** (especially required for Apple Keynote).
- Make sure the presentation app (PowerPoint, Keynote, browser running Google Slides, or full-screen PDF viewer) is the active front window.

---

## Still Stuck?

Visit https://presentsync.net/support.html or check the compatibility reference at https://presentsync.net/compatibility.html.
