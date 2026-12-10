<p align="center">
  <img src="./assets/icon.svg" width="128" alt="PS5 Nexus" />
</p>
<h1 align="center">PS5 Nexus</h1>
<p align="center">
  Unified, low-memory PS5 jailbreak &amp; homebrew ecosystem.<br>
  Supports firmwares <b>3.00&ndash;13.60</b> &bull; Created by <b><a href="https://github.com/Edigax">Edigax</a></b>.
</p>

<p align="center">
  <a href="https://github.com/Edigax/PS5-Nexus-WebKit/releases/latest"><img src="https://img.shields.io/badge/WebKit-3.00--13.60-00A4FF?style=flat-square" alt="WebKit" /></a>
  <a href="https://github.com/Edigax/PS5-Nexus-Y2JB/releases/latest"><img src="https://img.shields.io/badge/Y2JB-4.03--13.60-FB2C36?style=flat-square" alt="Y2JB" /></a>
  <a href="https://github.com/Edigax/PS5-Nexus-Loader/releases/latest"><img src="https://img.shields.io/badge/Loader-Unified_ELF-BBF451?style=flat-square" alt="Loader" /></a>
  <a href="https://github.com/Edigax/PS5-Nexus-Manager/releases/latest"><img src="https://img.shields.io/badge/Manager-Web_UI-7C86FF?style=flat-square" alt="Manager" /></a>
  <a href="https://github.com/Edigax/PS5-Nexus-Mirrors/releases/latest"><img src="https://img.shields.io/badge/Mirrors-15_Payloads-53EAFD?style=flat-square" alt="Mirrors" /></a>
</p>

<p align="center">
  <b>Ecosystem UI/UX Preview</b><br>
  <img src="./.github/media/preview.png" width="760" alt="PS5 Nexus Ecosystem Preview" />
</p>

## Why PS5 Nexus?

**PS5 Nexus** unifies every stage of the PS5 homebrew chain under one lightweight, cohesive architecture engineered to avoid browser memory bloat while keeping offline jailbreak entrypoints, payload chaining, browser-based payload management, and a curated payload pack cleanly connected:

- **Offline entrypoints with zero bloat & virtually instantaneous launch.** Strictly flat `#041016` dark base with zero blurred shadows or heavy compositor effects inside PS5 WebKit and YouTube Cobalt, plus near-instant payload handoff with zero post-jailbreak pause.
- **Unified ELF loader.** Both `PS5-Nexus-WebKit` (`3.00–13.60`) and `PS5-Nexus-Y2JB` (`4.03–13.60`) hand off cleanly to `PS5-Nexus-Loader`.
- **Zero-config Manager or custom queues.** Automatically opens `PS5-Nexus-Manager` over LAN when no `autoload.txt` queue is found.
- **Curated essentials only.** `PS5-Nexus-Mirrors` delivers 15 verified payloads plus the one-click `ps5-nexus-mirrors-pack-v1.0.0.zip` starter archive.

---

## Setup Instructions

### Option 1: WebKit Entrypoint (`3.00 – 13.60`)

1. Download `ps5-nexus-webkit-v1.0.1.elf` or the PC host (`ps5-nexus-webkit-host-v1.0.1.exe` / `.py`) from [**PS5-Nexus-WebKit Releases**](https://github.com/Edigax/PS5-Nexus-WebKit/releases/latest).
2. Run the setup host via **Settings &rarr; User's Guide** once (or send the installer ELF via `elfldr`), then reboot once and launch **PS5 Nexus WebKit** from your homescreen.

### Option 2: Y2JB Entrypoint (`4.03 – 13.60`)

1. Download `ps5-nexus-y2jb-v1.0.0.dat` from [**PS5-Nexus-Y2JB Releases**](https://github.com/Edigax/PS5-Nexus-Y2JB/releases/latest).
2. Install YouTube (`PPSA01650` / `PPSA01651` / `PPSA01652`) and deploy `ps5-nexus-y2jb-v1.0.0.dat` (or rename to `download0.dat` when prompted) via [**jamesst20/ps5-y2jb-installer**](https://github.com/jamesst20/ps5-y2jb-installer) or FTP into `/user/download/PPSA0165*/`.

---

## How It Connects

```text
  [ PS5-Nexus-WebKit (3.00–13.60) ]     [ PS5-Nexus-Y2JB (4.03–13.60) ]
                 \                                   /
                  v                                 v
            Localhost elfldr  ──►  PS5-Nexus-Loader (ps5-nexus-loader-v1.0.0.elf)
                                      ├── autoload.txt present ─► Run custom USB / /data chain
                                      └── No autoload.txt      ─► PS5-Nexus-Manager (Web UI)
                                                                        ▲
                                                                        │ Syncs catalog + icons
                                                                PS5-Nexus-Mirrors
```

---

## PS5 Nexus Ecosystem

| Project | Role | Supported FW | Palette | Latest Release |
| :--- | :--- | :--- | :--- | :--- |
| **[PS5-Nexus-WebKit](https://github.com/Edigax/PS5-Nexus-WebKit)** | Offline WebKit tile installer + Wobkot Relapse &amp; PC setup host | `3.00 – 13.60` | `#041016` / `#155DFC` | [Releases](https://github.com/Edigax/PS5-Nexus-WebKit/releases/latest) |
| **[PS5-Nexus-Y2JB](https://github.com/Edigax/PS5-Nexus-Y2JB)** | Offline YouTube (`ps5-nexus-y2jb-v1.0.0.dat` &amp; `.zip`) entrypoint | `4.03 – 13.60` | `#041016` / `#FB2C36` | [Releases](https://github.com/Edigax/PS5-Nexus-Y2JB/releases/latest) |
| **[PS5-Nexus-Loader](https://github.com/Edigax/PS5-Nexus-Loader)** | Unified native ELF loader + embedded Manager fallback | `All` | `#041016` / `#BBF451` | [Releases](https://github.com/Edigax/PS5-Nexus-Loader/releases/latest) |
| **[PS5-Nexus-Manager](https://github.com/Edigax/PS5-Nexus-Manager)** | Indigo web UI payload manager wired to `PS5-Nexus-Mirrors` | `All` | `#041016` / `#7C86FF` | [Releases](https://github.com/Edigax/PS5-Nexus-Manager/releases/latest) |
| **[PS5-Nexus-Mirrors](https://github.com/Edigax/PS5-Nexus-Mirrors)** | Curated 15-payload feed (`payloads_v2.json`) + `ps5-nexus-mirrors-pack-v1.0.0.zip` | `All` | `#041016` / `#53EAFD` | [Releases](https://github.com/Edigax/PS5-Nexus-Mirrors/releases/latest) |

---

## Credits

- **[Edigax](https://github.com/Edigax)** &mdash; **PS5 Nexus** architecture, flat low-memory UI design, custom icons, and release automation
- **[itsPLK](https://github.com/itsPLK)** &mdash; Upstream architectures for Payload Manager, Unified Autoloader, WebKit/Y2JB Autoloaders, hardened `elfldr`, and Payloads Mirror
- **[Gezine](https://github.com/Gezine)** &mdash; Original [Y2JB](https://github.com/Gezine/Y2JB)
- **[ufm42](https://github.com/ufm42)** &mdash; [Wobkot](https://github.com/ufm42/wobkot) &amp; [kexp](https://github.com/ufm42/kexp)
- **[john-tornblom](https://github.com/john-tornblom)** &amp; **[EchoStretch](https://github.com/EchoStretch)** &mdash; [ps5-payload-sdk](https://github.com/ps5-payload-dev/sdk) &amp; [elfldr](https://github.com/ps5-payload-dev/elfldr)
- **[edisnord](https://github.com/edisnord)**, **[notmaj0r](https://github.com/notmaj0r)**, **[soniciso1](https://github.com/soniciso1)**, **[ntfargo](https://github.com/ntfargo)** &mdash; Relapse kernel exploit
- **[abc](https://github.com/abc)** &amp; psfree team &mdash; Lapse kernel exploit
- **[jamesst20](https://github.com/jamesst20)**, **[Feyzee61](https://github.com/Feyzee61)**, and payload maintainers across the PS5 R&amp;D community

---

## Disclaimer

This project is provided as-is for research and educational use only. Use at your own risk. The developers are not responsible for any damage, data loss, or consequences resulting from the use of this software.

## License

Components follow their respective repository licenses (**GPL-3.0** / **MIT**). See [LICENSE](./LICENSE).
