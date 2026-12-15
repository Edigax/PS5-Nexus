<p align="center">
  <img src="./assets/icon.svg" width="128" alt="PS5 Nexus" />
</p>
<h1 align="center">PS5 Nexus</h1>
<p align="center">
  Unified 100% offline PS5 jailbreak &amp; homebrew ecosystem &mdash; engineered to keep your console disconnected and safe from accidental firmware updates.<br>
  Supports firmwares <b>3.00&ndash;13.60</b> &bull; Created by <b><a href="https://github.com/Edigax">Edigax</a></b>.
</p>

> [!WARNING]
> **Testing Disclaimer:** Please test carefully before relying on new builds on your console. Jailbreak payloads interact directly with low-level PS5 kernel and system services and may cause **system instability, unexpected reboots, or kernel panics**.

<p align="center">
  <a href="https://github.com/Edigax/PS5-Nexus-WebKit/releases/latest"><img src="https://img.shields.io/badge/WebKit-3.00--13.60-00A4FF?style=flat-square" alt="WebKit" /></a>
  <a href="https://github.com/Edigax/PS5-Nexus-Y2JB/releases/latest"><img src="https://img.shields.io/badge/Y2JB-4.03--13.60-FB2C36?style=flat-square" alt="Y2JB" /></a>
  <a href="https://github.com/Edigax/PS5-Nexus-Loader/releases/latest"><img src="https://img.shields.io/badge/Loader-Unified_ELF-BBF451?style=flat-square" alt="Loader" /></a>
  <a href="https://github.com/Edigax/PS5-Nexus-Manager/releases/latest"><img src="https://img.shields.io/badge/Manager-100%25_Offline-7C86FF?style=flat-square" alt="Manager" /></a>
  <a href="https://github.com/Edigax/PS5-Nexus-Mirrors/releases/latest"><img src="https://img.shields.io/badge/Mirrors-Offline_Pack-53EAFD?style=flat-square" alt="Mirrors" /></a>
</p>

<p align="center">
  <b>Ecosystem UI/UX Preview</b><br>
  <img src="./.github/media/preview.png" width="760" alt="PS5 Nexus Ecosystem Preview" />
</p>

## Why PS5 Nexus?

**PS5 Nexus** unifies every stage of the PS5 homebrew chain under a **100% offline, standalone architecture** so your console stays completely disconnected from Sony / external servers and protected against accidental firmware updates:

- **100% offline by design.** Neither the entrypoints nor **PS5 Nexus Manager** connect to external mirrors or remote servers — zero internet required on PS5.
- **Standalone isolation.** Dedicated Title IDs (`NEXW00001`, `NEXM00001`), isolated storage (`/data/nexusmgr`, `nexus_autoloader`), dedicated ports (`8085`, `18183`), and process names (`nexusmgr.elf`, `nexuswk.elf`) avoid conflicts with other setups.
- **Unified ELF loader.** Both `PS5-Nexus-WebKit` (`3.00–13.60`) and `PS5-Nexus-Y2JB` (`4.03–13.60`) launch quickly and hand off cleanly to `PS5-Nexus-Loader`.
- **Offline Manager + USB / LAN control.** Launch local payloads, manage `autoload.txt`, import from USB, or send `.elf`/`.bin` payloads over local Wi-Fi.
- **Offline Starter Downloads.** `PS5-Nexus-Mirrors` offers 15 verified payloads and `ps5-nexus-mirrors-pack-v1.0.0.zip` to download separately on your PC/phone.

---

## Setup Instructions

### Option 1: WebKit Entrypoint (`3.00 – 13.60`)

1. Download `ps5-nexus-webkit-v1.0.0.elf` or the PC host (`ps5-nexus-webkit-host-v1.0.0.exe` / `.py`) from [**PS5-Nexus-WebKit Releases**](https://github.com/Edigax/PS5-Nexus-WebKit/releases/latest).
2. Run the local setup host via **Settings &rarr; User's Guide** once (or send the installer ELF via `elfldr`), then reboot once and launch **PS5 Nexus WebKit** (`NEXW00001`) completely offline from your homescreen.

### Option 2: Y2JB Entrypoint (`4.03 – 13.60`)

1. Download `download0.dat` from [**PS5-Nexus-Y2JB Releases**](https://github.com/Edigax/PS5-Nexus-Y2JB/releases/latest) (or `y2jb_update.zip` for USB/internal updates).
2. Install YouTube (`PPSA01650` / `PPSA01651` / `PPSA01652`) and deploy `download0.dat` directly via [**jamesst20/ps5-y2jb-installer**](https://github.com/jamesst20/ps5-y2jb-installer) or FTP into `/user/download/PPSA0165*/download0.dat`.

---

## How It Connects

```text
  [ PS5-Nexus-WebKit (3.00–13.60) ]     [ PS5-Nexus-Y2JB (4.03–13.60) ]
                 \                                   /
                  v                                 v
            Localhost elfldr  ──►  PS5-Nexus-Loader (ps5-nexus-loader-v1.0.0.elf)
                                      ├── nexus_autoloader/autoload.txt ─► Run USB / /data chain
                                      └── No autoload.txt ─► PS5-Nexus-Manager (100% Offline, :8085)

  [ Separate Offline Downloads ]  PS5-Nexus-Mirrors (Download on PC/Phone -> USB / Local Wi-Fi)
```

---

## PS5 Nexus Ecosystem

| Project | Role | Supported FW | Latest Release |
| :--- | :--- | :--- | :--- |
| **[PS5-Nexus-WebKit](https://github.com/Edigax/PS5-Nexus-WebKit)** | Offline WebKit tile installer + Wobkot Relapse &amp; PC setup host | `3.00 – 13.60` | [Releases](https://github.com/Edigax/PS5-Nexus-WebKit/releases/latest) |
| **[PS5-Nexus-Y2JB](https://github.com/Edigax/PS5-Nexus-Y2JB)** | Offline YouTube (`download0.dat` &amp; `y2jb_update.zip`) entrypoint | `4.03 – 13.60` | [Releases](https://github.com/Edigax/PS5-Nexus-Y2JB/releases/latest) |
| **[PS5-Nexus-Loader](https://github.com/Edigax/PS5-Nexus-Loader)** | Unified native ELF autoloader + embedded offline Manager fallback | `All` | [Releases](https://github.com/Edigax/PS5-Nexus-Loader/releases/latest) |
| **[PS5-Nexus-Manager](https://github.com/Edigax/PS5-Nexus-Manager)** | Standalone 100% offline payload manager (`NEXM00001`, port `8085`) | `All` | [Releases](https://github.com/Edigax/PS5-Nexus-Manager/releases/latest) |
| **[PS5-Nexus-Mirrors](https://github.com/Edigax/PS5-Nexus-Mirrors)** | Curated offline payload download catalog &amp; `ps5-nexus-mirrors-pack-v1.0.0.zip` | `All` | [Releases](https://github.com/Edigax/PS5-Nexus-Mirrors/releases/latest) |

---

## Credits

Code references and foundational tooling used across the ecosystem:

- **[itsPLK](https://github.com/itsPLK)** &mdash; Upstream architectures for `ps5-payload-manager`, `ps5-unified-autoloader`, `ps5-webkit-autoloader`, `ps5-y2jb-autoloader`, hardened `elfldr`, and `ps5-payloads-mirror`
- **[Gezine](https://github.com/Gezine)** &mdash; Original [Y2JB](https://github.com/Gezine/Y2JB)
- **[ufm42](https://github.com/ufm42)** &mdash; [Wobkot](https://github.com/ufm42/wobkot) &amp; [kexp](https://github.com/ufm42/kexp)
- **[john-tornblom](https://github.com/john-tornblom)** &amp; **[EchoStretch](https://github.com/EchoStretch)** &mdash; [ps5-payload-sdk](https://github.com/ps5-payload-dev/sdk) &amp; [elfldr](https://github.com/ps5-payload-dev/elfldr)
- **[edisnord](https://github.com/edisnord)**, **[notmaj0r](https://github.com/notmaj0r)**, **[soniciso1](https://github.com/soniciso1)**, **[ntfargo](https://github.com/ntfargo)** &mdash; Relapse kernel exploit
- **[abc](https://github.com/abc)** &amp; psfree team &mdash; Lapse kernel exploit
- **[Edigax](https://github.com/Edigax)** &mdash; **PS5 Nexus** 100% offline architecture, UI/UX redesign, custom icons &amp; release automation

---

## Disclaimer

This project is provided as-is for research and educational use only. Use at your own risk. The developers are not responsible for any damage, data loss, or consequences resulting from the use of this software.

## License

Components follow their respective repository licenses (**GPL-3.0** / **MIT**). See [LICENSE](./LICENSE).
