<p align="center">
  <img src="./assets/icon.svg" width="128" alt="PS5 Nexus" />
</p>
<h1 align="center">PS5 Nexus</h1>
<p align="center">
  Unified, low-memory PS5 jailbreak &amp; homebrew ecosystem.<br>
  Supports firmwares <b>3.00&ndash;13.60</b> &bull; Created by <b><a href="https://github.com/Edigax">Edigax</a></b>.
</p>

> [!WARNING]
> **Beta / Pre-release Notice:** All **PS5 Nexus** projects are currently in **Beta / Pre-release**. Kernel exploits and homebrew payloads interact with low-level PS5 services and may cause **system instability, unexpected reboots, or kernel panics**. Expect occasional reboots while testing and keep backups.

<p align="center">
  <a href="https://github.com/Edigax/PS5-Nexus-WebKit/releases"><img src="https://img.shields.io/badge/WebKit-v1.0.1--beta-00A4FF?style=flat-square" alt="WebKit" /></a>
  <a href="https://github.com/Edigax/PS5-Nexus-Y2JB/releases"><img src="https://img.shields.io/badge/Y2JB-v1.0.1--beta-FB2C36?style=flat-square" alt="Y2JB" /></a>
  <a href="https://github.com/Edigax/PS5-Nexus-Loader/releases"><img src="https://img.shields.io/badge/Loader-v1.0.1--beta-BBF451?style=flat-square" alt="Loader" /></a>
  <a href="https://github.com/Edigax/PS5-Nexus-Manager/releases"><img src="https://img.shields.io/badge/Manager-v1.0.1--beta-7C86FF?style=flat-square" alt="Manager" /></a>
  <a href="https://github.com/Edigax/PS5-Nexus-Manager-App/releases"><img src="https://img.shields.io/badge/Manager_App-PPSA69500-7C86FF?style=flat-square" alt="Manager App" /></a>
  <a href="https://github.com/Edigax/PS5-Nexus-Mirrors/releases"><img src="https://img.shields.io/badge/Mirrors-v1.0.1--beta-53EAFD?style=flat-square" alt="Mirrors" /></a>
</p>

<p align="center">
  <b>Ecosystem UI/UX Preview</b><br>
  <img src="./.github/media/preview.png" width="760" alt="PS5 Nexus Ecosystem Preview" />
</p>

## Why PS5 Nexus?

**PS5 Nexus** unifies every stage of the PS5 homebrew chain under one lightweight, **completely standalone** architecture so every Nexus tool runs side-by-side with upstream `itsPLK` tools with zero path, port, or title ID conflicts:

- **100% Standalone Isolation.** Dedicated Title IDs (`NEXW00001`, `NEXM00001`, `PPSA69500`), isolated storage (`/data/nexusmgr`, `/data/nexus_autoloader`), dedicated ports (`8085`, `18183`), and process names (`nexusmgr.elf`, `nexuswk.elf`).
- **Offline entrypoints with zero bloat &amp; virtually instantaneous launch.** Strictly flat `#041016` dark base with zero blurred shadows or heavy compositor effects inside PS5 WebKit and YouTube Cobalt, plus near-instant payload handoff.
- **Unified ELF loader.** Both `PS5-Nexus-WebKit` (`3.00–13.60`) and `PS5-Nexus-Y2JB` (`4.03–13.60`) hand off cleanly to `PS5-Nexus-Loader`.
- **Web Dashboard OR Native Offline App.** Use browser-based `PS5-Nexus-Manager` (`http://<ps5-ip>:8085`) wired to `PS5-Nexus-Mirrors`, or install the completely offline native app `PS5-Nexus-Manager-App` (`PPSA69500`).
- **Curated essentials only.** `PS5-Nexus-Mirrors` delivers 15 verified payloads plus `ps5-nexus-mirrors-pack-v1.0.1.zip`.

---

## Setup Instructions

### Option 1: WebKit Entrypoint (`3.00 – 13.60`)

1. Download `ps5-nexus-webkit-v1.0.1.elf` or the PC host (`ps5-nexus-webkit-host-v1.0.1.exe` / `.py`) from [**PS5-Nexus-WebKit Pre-releases**](https://github.com/Edigax/PS5-Nexus-WebKit/releases).
2. Run the setup host via **Settings &rarr; User's Guide** once (or send the installer ELF via `elfldr`), then reboot once and launch **PS5 Nexus WebKit** (`NEXW00001`) from your homescreen.

### Option 2: Y2JB Entrypoint (`4.03 – 13.60`)

1. Download `download0.dat` from [**PS5-Nexus-Y2JB Pre-releases**](https://github.com/Edigax/PS5-Nexus-Y2JB/releases) (or `y2jb_update.zip` for USB/internal updates).
2. Install YouTube (`PPSA01650` / `PPSA01651` / `PPSA01652`) and deploy `download0.dat` directly via [**jamesst20/ps5-y2jb-installer**](https://github.com/jamesst20/ps5-y2jb-installer) or FTP into `/user/download/PPSA0165*/download0.dat`.

---

## How It Connects

```text
  [ PS5-Nexus-WebKit (3.00–13.60) ]     [ PS5-Nexus-Y2JB (4.03–13.60) ]
                 \                                   /
                  v                                 v
            Localhost elfldr  ──►  PS5-Nexus-Loader (ps5-nexus-loader-v1.0.1.elf)
                                      ├── nexus_autoloader/autoload.txt ─► Run USB / /data chain
                                      └── No autoload.txt ─► PS5-Nexus-Manager (Web UI :8085)
                                                                        ▲
                                                                        │ Syncs catalog + icons
                                                                PS5-Nexus-Mirrors

  [ Offline Native App ]  PS5-Nexus-Manager-App (PPSA69500, zero network, reads /data/nexusmgr)
```

---

## PS5 Nexus Ecosystem

| Project | Role | Supported FW | Palette | Pre-release |
| :--- | :--- | :--- | :--- | :--- |
| **[PS5-Nexus-WebKit](https://github.com/Edigax/PS5-Nexus-WebKit)** | Offline WebKit tile installer + Wobkot Relapse &amp; PC setup host | `3.00 – 13.60` | `#041016` / `#155DFC` | [Pre-releases](https://github.com/Edigax/PS5-Nexus-WebKit/releases) |
| **[PS5-Nexus-Y2JB](https://github.com/Edigax/PS5-Nexus-Y2JB)** | Offline YouTube (`download0.dat` &amp; `y2jb_update.zip`) entrypoint | `4.03 – 13.60` | `#041016` / `#FB2C36` | [Pre-releases](https://github.com/Edigax/PS5-Nexus-Y2JB/releases) |
| **[PS5-Nexus-Loader](https://github.com/Edigax/PS5-Nexus-Loader)** | Unified native ELF loader + embedded Manager fallback | `All` | `#041016` / `#BBF451` | [Pre-releases](https://github.com/Edigax/PS5-Nexus-Loader/releases) |
| **[PS5-Nexus-Manager](https://github.com/Edigax/PS5-Nexus-Manager)** | Indigo web UI payload manager (`NEXM00001`, port `8085`) | `All` | `#041016` / `#7C86FF` | [Pre-releases](https://github.com/Edigax/PS5-Nexus-Manager/releases) |
| **[PS5-Nexus-Manager-App](https://github.com/Edigax/PS5-Nexus-Manager-App)** | Native offline folder title (`PPSA69500`, zero network) | `All` | `#041016` / `#7C86FF` | [Pre-releases](https://github.com/Edigax/PS5-Nexus-Manager-App/releases) |
| **[PS5-Nexus-Mirrors](https://github.com/Edigax/PS5-Nexus-Mirrors)** | Curated payload feed (`payloads_v2.json`) + `ps5-nexus-mirrors-pack-v1.0.1.zip` | `All` | `#041016` / `#53EAFD` | [Pre-releases](https://github.com/Edigax/PS5-Nexus-Mirrors/releases) |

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
