# TwitchViewer

Lightweight desktop utility for Windows and Linux with a built-in self-hosted Web UI for tracking Twitch Drops, channel points, watch streaks, and real-time chat giveaway alerts.

- **Official Website & Pro Portal**: [https://tv-api.duckdns.org/](https://tv-api.duckdns.org/)
- **Free Edition Downloads**: [Latest GitHub Release](https://github.com/sonny3828/TwitchViewer-Public/releases/latest)

---

## Overview

TwitchViewer is built with Rust and Tauri v2 to run quietly in the background without embedded video playback or heavy browser processes. It can run as a minimal Windows desktop application in the System Tray or as a headless Linux service controlled from any desktop or mobile browser via its built-in `--web-ui` dashboard.

---

## Free vs Pro

TwitchViewer is available in two editions:

| Feature | Free | Pro |
| :--- | :---: | :---: |
| Windows Desktop (System Tray) & Linux `x86_64` | Included | Included |
| Built-in Self-Hosted Web Dashboard (`--headless --web-ui`) | Included | Included |
| Twitch Drops Catalog, Progress Tracking & Auto-Claim | Included | Included |
| Channel Points, Bonus Chests & Watch Streak Priority | Included | Included |
| Custom Channel Priority Order | Included | Included |
| Discord Webhooks (Visual Embed Editor) & `ntfy` Push Alerts | Drops & Channels | All Events |
| Real-Time Chat Giveaway Detection & Custom Filters | — | Included |
| Giveaways Radar (Read-Only Multi-Channel & Category Monitor) | — | Included |
| Dedicated Giveaway Notifications (Toast, Discord, `ntfy`) | — | Included |
| Automatic SHA-256 Verified Updates | GitHub Releases | Dedicated Pro Channel |

- **Free**: Available directly on [GitHub Releases](https://github.com/sonny3828/TwitchViewer-Public/releases/latest) with no account required.
- **Pro**: Lifetime license, pay what you want starting at **€2** via [Gumroad](https://tv-api.duckdns.org/) (valid on up to 2 devices). Your license key is delivered automatically by email — no Discord account required.

---

## Quick Installation

### Windows (10 / 11)

1. Download the latest installer (`TwitchViewer-<version>-x64-setup.exe`) or standalone portable executable (`TwitchViewer-<version>-x64-portable.exe`) from [Releases](https://github.com/sonny3828/TwitchViewer-Public/releases/latest).
2. Optional: verify the file checksum against `SHA256SUMS.txt`:
   ```powershell
   Get-FileHash .\TwitchViewer-<version>-x64-portable.exe -Algorithm SHA256
   ```
3. Launch the application and connect your Twitch account.

> **Note on Windows SmartScreen**: Because binaries are distributed independently without a commercial code-signing certificate, Windows may show a generic SmartScreen prompt on first launch. Click **More info** then **Run anyway**.

### Linux / VPS (`x86_64`, Headless `--web-ui`)

1. Download `TwitchViewer-<version>-linux-x86_64` from [Releases](https://github.com/sonny3828/TwitchViewer-Public/releases/latest) and make it executable:
   ```bash
   chmod +x ./TwitchViewer-<version>-linux-x86_64
   ```
2. Set a password for the Web UI and start in headless mode (no X11/GTK display required):
   ```bash
   ./TwitchViewer-<version>-linux-x86_64 --set-web-password "YourStrongPassword"
   ./TwitchViewer-<version>-linux-x86_64 --headless --web-ui --web-host 127.0.0.1 --web-port 8787
   ```
3. Open `http://127.0.0.1:8787` in your browser (or bind to your private VPN interface such as Tailscale or WireGuard).

---

## Screenshots

| Channels & Drops Dashboard | Web UI & Settings |
| :---: | :---: |
| ![Channels and Drops](docs/screenshots/dashboard.png) | ![Settings and Notifications](docs/screenshots/settings.png) |

---

## Community & Support

- **Discord Server**: [Join the community](https://tv-api.duckdns.org/) *(Discord link available on the official website)*
- **Pro Portal & Downloads**: [https://tv-api.duckdns.org/download](https://tv-api.duckdns.org/download)

---

## Security & Privacy

- **Local-first**: Your configuration, channel lists, and notification settings stay on your own machine or server.
- **No telemetry**: TwitchViewer does not collect analytics, usage metrics, or tracking data.
- **Protected credentials**: Twitch sessions are stored using Windows Credential Manager on Windows and restricted `0600` local files on Linux.
- **Verifiable builds**: Every release is built via automated CI and includes `SHA256SUMS.txt` checksums.

---

## Disclaimer

TwitchViewer is an independent utility and is not affiliated with, endorsed by, or connected to Twitch Interactive, Inc.
