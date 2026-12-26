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
  <a href="https://github.com/Edigax/PS5-Nexus/releases/latest"><img src="https://img.shields.io/github/v/release/Edigax/PS5-Nexus?style=flat-square&color=00A4FF" alt="Latest Release" /></a>
  <a href="https://github.com/Edigax/PS5-Nexus-WebKit/releases/latest"><img src="https://img.shields.io/badge/WebKit-3.00--13.60-00A4FF?style=flat-square" alt="WebKit" /></a>
  <a href="https://github.com/Edigax/PS5-Nexus-Y2JB/releases/latest"><img src="https://img.shields.io/badge/Y2JB-4.03--13.60-FB2C36?style=flat-square" alt="Y2JB" /></a>
  <a href="https://github.com/Edigax/PS5-Nexus-Loader/releases/latest"><img src="https://img.shields.io/badge/Loader-Unified_ELF-BBF451?style=flat-square" alt="Loader" /></a>
  <a href="https://github.com/Edigax/PS5-Nexus-Manager/releases/latest"><img src="https://img.shields.io/badge/Manager-100%25_Offline-7C86FF?style=flat-square" alt="Manager" /></a>
  <a href="https://github.com/Edigax/PS5-Nexus-Files/releases/latest"><img src="https://img.shields.io/badge/Files-File_Manager-F59E0B?style=flat-square" alt="Files" /></a>
  <a href="https://github.com/Edigax/PS5-Nexus-Mirrors/releases/latest"><img src="https://img.shields.io/badge/Mirrors-Offline_Packs-53EAFD?style=flat-square" alt="Mirrors" /></a>
</p>

<p align="center">
  <b>Ecosystem Overview</b><br>
  <img src="./.github/media/preview.png" width="760" alt="PS5 Nexus Ecosystem Preview" />
</p>

## Why PS5 Nexus?

**PS5 Nexus** unifies every stage of the PS5 homebrew chain under a **100% offline, standalone architecture** so your console stays completely disconnected from Sony / external servers and protected against accidental firmware updates:

- **100% offline by design.** Neither the entrypoints nor **PS5 Nexus Manager** connect to external mirrors or remote servers &mdash; zero internet required on PS5.
- **All-in-one release bundles.** Grab everything you need in one ZIP from [**PS5-Nexus Releases**](https://github.com/Edigax/PS5-Nexus/releases/latest) &mdash; one bundle for **WebKit** and one bundle for **Y2JB** &mdash; including the entrypoint, **Loader**, **Manager**, and **Files**.
- **Standalone isolation.** Dedicated Title IDs (`NEXW00001`, `NEXM00001`, `NEXF00001`), isolated storage (`/data/nexusmgr`, `nexus_autoloader`), dedicated ports (`8085`, `5905`, `18183`), and dedicated ELF names avoid conflicts with other setups.
- **Complete offline toolkit.** **PS5 Nexus Manager** (`:8085`) launches local payloads and manages `autoload.txt`, **PS5 Nexus Files** (`:5905`) handles on-console browsing, archives, and `.pkg` installs, and **PS5 Nexus Mirrors** provides 39 payloads in ready-made offline packs.

---

## Release Bundles

Download the bundle matching your entrypoint from [**PS5-Nexus Releases**](https://github.com/Edigax/PS5-Nexus/releases/latest):

| Bundle | Included Components | Best For |
| :--- | :--- | :--- |
| **`ps5-nexus-webkit-bundle-v1.0.1.zip`** | PC/Mac host (`ps5-nexus-webkit-host-v1.0.1.exe` &amp; `.py`), `ps5-nexus-webkit-v1.0.1.elf`, `ps5-nexus-loader-v1.0.1.elf`, `ps5-nexus-manager-v1.0.1.elf`, `ps5-nexus-files-v1.0.0.elf` | First-time WebKit jailbreak (`3.00–13.60`) or injecting WebKit on an already jailbroken PS5 |
| **`ps5-nexus-y2jb-bundle-v1.0.1.zip`** | `download0.dat`, `y2jb_update.zip`, `ps5-nexus-loader-v1.0.1.elf`, `ps5-nexus-manager-v1.0.1.elf`, `ps5-nexus-files-v1.0.0.elf` | YouTube (`4.03–13.60`) Y2JB entrypoint &amp; offline updates |

---

## Setup Instructions

### Path 1: Not Yet Jailbroken (`3.00 – 13.60`)

Use **PS5 Nexus WebKit** first to jailbreak your console from a PC or Mac, then optionally install **Y2JB** if your firmware is `4.03–13.60`:

#### Step A &mdash; Jailbreak with PS5 Nexus WebKit
1. Download **`ps5-nexus-webkit-bundle-v1.0.1.zip`** from [**Releases**](https://github.com/Edigax/PS5-Nexus/releases/latest) and extract it on your PC/Mac.
2. Start the local setup host:
   - **Windows:** Run `ps5-nexus-webkit-host-v1.0.1.exe`
   - **macOS / Linux:** Run `sudo python3 ps5-nexus-webkit-host-v1.0.1.py`
3. On your PS5, set your network **Primary DNS** to the IP address shown by the host tool, then open **Settings &rarr; User's Guide** to run the exploit and install the **PS5 Nexus WebKit** (`NEXW00001`) homescreen tile.
   - *Tip: Depending on firmware timing, User's Guide may take a couple of tries &mdash; press **&triangle; Reload** or reboot cleanly and retry.*
4. **Reboot once**, disconnect your PS5 from the internet / clear DNS, and launch **PS5 Nexus WebKit** completely offline from your homescreen.
5. Once in **PS5 Nexus Manager** (`http://<ps5-ip>:8085`), copy `ps5-nexus-files-v1.0.0.elf` (and offline payload packs from [**PS5 Nexus Mirrors**](https://github.com/Edigax/PS5-Nexus-Mirrors/releases/latest)) to USB or `/data/nexusmgr/` to launch **PS5 Nexus Files** (`NEXF00001`, `http://<ps5-ip>:5905`) and your payloads offline.

#### Step B &mdash; Optional: Install Y2JB (`4.03 – 13.60`)
1. Download **`ps5-nexus-y2jb-bundle-v1.0.1.zip`** from [**Releases**](https://github.com/Edigax/PS5-Nexus/releases/latest) and extract it.
2. While jailbroken via Step A, install the YouTube `.pkg` (`PPSA01650` / `PPSA01651` / `PPSA01652`; `v01.000.003` for `4.03–12.40` or `v01.000.030` for `12.60–13.60`) using [**jamesst20/ps5-y2jb-installer**](https://github.com/jamesst20/ps5-y2jb-installer) or **PS5 Nexus Files** PKG installer.
3. Replace `/user/download/PPSA0165*/download0.dat` with the `download0.dat` from the Y2JB bundle (via **ps5-y2jb-installer**, **PS5 Nexus Files**, or FTP), then launch YouTube offline to run **PS5 Nexus Y2JB**.

---

### Path 2: Already Jailbroken

If your PS5 already has payload injection (`elfldr` / existing payload manager) or an existing Y2JB setup:

- **WebKit Tile Setup:** Download **`ps5-nexus-webkit-bundle-v1.0.1.zip`**, send `ps5-nexus-webkit-v1.0.1.elf` to your PS5 using your existing payload manager or `elfldr` (port `9021`), wait for caching &amp; tile installation to complete, and **reboot once**. Launch **PS5 Nexus WebKit** (`NEXW00001`) offline from your homescreen, then add `ps5-nexus-files-v1.0.0.elf` and your offline payloads to USB (`nexus_autoloader/`) or `/data/nexusmgr/`.
- **YouTube (Y2JB) Setup:** Download **`ps5-nexus-y2jb-bundle-v1.0.1.zip`**, and replace `/user/download/PPSA0165*/download0.dat` via **PS5 Nexus Files**, FTP, or `ps5-y2jb-installer` (if YouTube already has Y2JB installed, copy `y2jb_update.zip` to USB `/mnt/usb0/y2jb_update.zip` or `/data/y2jb_update.zip` and launch YouTube to update offline).

---

## How It Connects

```text
  [ PS5-Nexus-WebKit (3.00–13.60) ]     [ PS5-Nexus-Y2JB (4.03–13.60) ]
                 \                                   /
                  v                                 v
            Localhost elfldr  ──►  PS5-Nexus-Loader (ps5-nexus-loader-v1.0.1.elf)
                                      ├── nexus_autoloader/autoload.txt ─► Run USB / /data chain
                                      └── No autoload.txt ─► PS5-Nexus-Manager (100% Offline, :8085)
                                                                  └─► PS5-Nexus-Files (:5905) / Payloads

  [ Separate Offline Downloads ]  PS5-Nexus-Mirrors (Download on PC/Phone -> USB / Local Wi-Fi)
```

---

## PS5 Nexus Ecosystem

| Project | Role | Supported FW | Latest Release |
| :--- | :--- | :--- | :--- |
| **[PS5-Nexus-WebKit](https://github.com/Edigax/PS5-Nexus-WebKit)** | 100% offline WebKit tile installer + Wobkot Relapse &amp; PC setup host (`NEXW00001`) | `3.00 – 13.60` | [Releases](https://github.com/Edigax/PS5-Nexus-WebKit/releases/latest) |
| **[PS5-Nexus-Y2JB](https://github.com/Edigax/PS5-Nexus-Y2JB)** | 100% offline YouTube (`download0.dat` &amp; `y2jb_update.zip`) entrypoint | `4.03 – 13.60` | [Releases](https://github.com/Edigax/PS5-Nexus-Y2JB/releases/latest) |
| **[PS5-Nexus-Loader](https://github.com/Edigax/PS5-Nexus-Loader)** | 100% offline unified ELF autoloader + embedded Manager fallback | `All` | [Releases](https://github.com/Edigax/PS5-Nexus-Loader/releases/latest) |
| **[PS5-Nexus-Manager](https://github.com/Edigax/PS5-Nexus-Manager)** | Standalone 100% offline payload manager (`NEXM00001`, port `8085`) | `All` | [Releases](https://github.com/Edigax/PS5-Nexus-Manager/releases/latest) |
| **[PS5-Nexus-Files](https://github.com/Edigax/PS5-Nexus-Files)** | Standalone 100% offline web file manager, archive extractor &amp; PKG installer (`NEXF00001`, port `5905`) | `3.00 – 13.60` | [Releases](https://github.com/Edigax/PS5-Nexus-Files/releases/latest) |
| **[PS5-Nexus-Mirrors](https://github.com/Edigax/PS5-Nexus-Mirrors)** | Curated 39-payload offline catalog, pack zips &amp; Custom Pack Builder | `All` | [Releases](https://github.com/Edigax/PS5-Nexus-Mirrors/releases/latest) |

---

## Credits

Code references and foundational tooling used across the ecosystem:

- **[itsPLK](https://github.com/itsPLK)** &mdash; Upstream architectures for `ps5-payload-manager`, `ps5-unified-autoloader`, `ps5-webkit-autoloader`, `ps5-y2jb-autoloader`, hardened `elfldr`, and `ps5-payloads-mirror`
- **[ItsBlurf](https://github.com/ItsBlurf)** &mdash; [BFpilot](https://github.com/ItsBlurf/BFpilot) upstream PS5 file manager, archive worker, and web UI architecture used in **PS5 Nexus Files**
- **[Gezine](https://github.com/Gezine)** &mdash; Original [Y2JB](https://github.com/Gezine/Y2JB)
- **[ufm42](https://github.com/ufm42)** &mdash; [Wobkot](https://github.com/ufm42/wobkot) &amp; [kexp](https://github.com/ufm42/kexp)
- **[john-tornblom](https://github.com/john-tornblom)** &amp; **[EchoStretch](https://github.com/EchoStretch)** &mdash; [ps5-payload-sdk](https://github.com/ps5-payload-dev/sdk) &amp; [elfldr](https://github.com/ps5-payload-dev/elfldr)
- **[edisnord](https://github.com/edisnord)**, **[notmaj0r](https://github.com/notmaj0r)**, **[soniciso1](https://github.com/soniciso1)**, **[ntfargo](https://github.com/ntfargo)** &mdash; Relapse kernel exploit
- **[abc](https://github.com/abc)** &amp; psfree team &mdash; Lapse kernel exploit
- **[Edigax](https://github.com/Edigax)** &mdash; **PS5 Nexus** 100% offline architecture, UI/UX redesign, custom icons &amp; release automation

---

## Support My Work

If this project helped you or saved you time, you can support ongoing development and hardware testing:

| 🇮🇳 India | 🌍 International |
| :---: | :---: |
| <a href="https://buymeachai.ezee.li/Edigax"><img src="https://buymeachai.ezee.li/assets/images/buymeachai-button.png" height="44" alt="Buy Me A Chai (India)" /></a> | <a href="https://buymeacoffee.com/amithedigax"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" height="44" alt="Buy Me A Coffee (International)" /></a> |
| **[Buy Me A Chai](https://buymeachai.ezee.li/Edigax)** &mdash; For Indian users | **[Buy Me A Coffee](https://buymeacoffee.com/amithedigax)** &mdash; For International users |

---

## Disclaimer

This project is provided as-is for research and educational use only. Use at your own risk. The developers are not responsible for any damage, data loss, or consequences resulting from the use of this software.

## License

Components follow their respective repository licenses (**GPL-3.0** / **MIT**). See [LICENSE](./LICENSE).
