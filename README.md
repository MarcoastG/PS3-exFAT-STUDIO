# PS3-exFAT-STUDIO
<img width="2067" height="310" alt="Logo" src="https://github.com/user-attachments/assets/7fa4c9ab-fd67-4858-9c69-6132a3f26524" />


![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11%20(64--bit)-0078D6?style=flat-square)
![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=flat-square)
![Latest Release](https://img.shields.io/badge/Release-v0.04-brightgreen?style=flat-square)

<img width="3432" height="1372" alt="image" src="https://github.com/user-attachments/assets/5d6f2930-b786-43b4-ac59-7aff4e053015" />

A standalone Windows desktop manager and toolbox for **PS3 CFW / PS3HEN exFAT external drives**, **webMAN MOD**, and **PC emulators** (`RPCS3`, `PCSX2`, `DuckStation`, `PPSSPP`).

> **Zero Setup:** Download **`0.05_PS3ExFATManager.exe`** from the [Releases](https://github.com/MarcoastG/PS3-exFAT-STUDIO/releases) page and run it directly on Windows 10/11 (64-bit)—Python and all dependencies are bundled inside.

<!-- Optional: Drag and drop a screenshot of the main XMB UI or Big Picture Mode here on GitHub! -->

## Key Features

### Multi-System Drive & Library Management
- **Multi-System exFAT Support:** Scans and organizes `PS3ISO`, `GAMES` (JB Folders), `PS2ISO`, `PSXISO` (`.bin`/`.cue`, `.iso`, `.chd`), `PSPISO`, and `PKG` directories across connected drives.
- **Virtualized Library Grid:** Smoothly renders and scrolls massive game collections (500 to 5,000+ titles) without lag or memory spikes.
- **Drag & Drop Game Importer with Preview Table:** Drag `.iso`, `.chd`, `.cue` + `.bin`, `.pbp`, `.cso`, `.pkg`, or PS3 JB folders anywhere onto the window to review a detailed import breakdown (track count, size, destination folder, and action) before copying with live MB/s progress.
- **Multi-BIN → Single BIN + CUE Merger:** Merges multi-track `.bin` dumps into a single `.bin` + `.cue` pair with exact 2,352-byte sector `MM:SS:FF` timecode recalculation.
- **Smooth XMB-Inspired UI & Big Picture Mode (Beta):** Hardware-inspired **Carbon & Gold** default theme (plus `PS1 Warm Titanium`, `Emerald Graphite`, `CFW Rebug Red`, `OLED Black`, and `PS3 XMB Blue`), animated XMB header, **Box Art / 3D Case / XMB Preview** modes, a controller-friendly **Big Picture Mode (Beta)**, and a multi-disc switcher.
- **Non-Destructive Clean Title Sorting & File Cleaning:** Displays and sorts games **A–Z** by clean title in the UI without touching disk filenames—or use **Clean File Names...** for conflict-safe batch renaming (with OPL/webMAN conventions, automatic title recovery from `ps3tdb.txt`, and one-click undo).

### Title IDs, Covers, Updates & Homebrew
- **Automatic Title IDs & Cover Art:** Resolves Title IDs for **PS3** (`ps3tdb.txt`), **PS1** (DuckStation `gamedb.yaml`), and **PS2** (PCSX2 `GameIndex.yaml`), and fetches cover art from GameTDB and Libretro with local or drive caching.
- **Sony Update Manager:** Checks official Sony `-ver.xml` patches per game or across your whole PS3 library, downloads `.pkg` updates into `/PKG/`, and supports **Push & Install PS3** (FTP + webMAN) or **Install in RPCS3** (`--installpkg`).
- **Integrated PS3 Homebrew Store:** Browse, filter, download, and push homebrew `.pkg` releases directly to your PS3.
- **Built-In ISO / PKG Tools:** Decrypt Redump ISOs, convert JB Folders ↔ ISOs, convert `.pkg` files, inspect `.pkg` headers, and verify dumps against `.ird` or Redump `.dat` hashes (CRC32 / MD5 / SHA-1).

### Two-Way PC ↔ PS3 Save, Trophy & License Sync (FTP)
- **Two-Way PS3 Save Sync with Built-In `PARAM.PFD` Crypto:**
  - **PS3 → RPCS3:** Automatically decrypts `PARAM.PFD`-protected PS3 saves on FTP pull (and before launching RPCS3) using Apollo's `games.conf` key database so saves load without corruption errors.
  - **RPCS3 → PS3:** Automatically stages, patches `ACCOUNT_ID` into `PARAM.SFO`, re-encrypts, and rebuilds `PARAM.PFD` when pushing saves back to your PS3.
- **PS1, PS2, PSP & Trophy Sync:** Syncs `PCSX2` (`.ps2`), `DuckStation` (`.mcd`/`.vm1`), `PPSSPP` (`SAVEDATA/`), and PS3 Trophies over FTP, plus a built-in **PS2 Memory Card Browser** to inspect individual saves inside `.ps2`/`.VM2` cards.
- **License & DLC Matcher:** Matches `.rap`/`.rif`/`.edat` files across your exFAT drive, cache, and RPCS3 `exdata/`, with one-click **Sync .rap → RPCS3** and **Push .rap → PS3 (FTP)**.

### One-Click Emulator & Console Launching
- **Direct PC Emulator Launch:** Double-click any game or click **PLAY** to launch directly in `RPCS3`, `PCSX2`, `Play!`, `DuckStation`, `ePSXe`, `Mednafen`, `PPSSPP`, or `RetroArch` (with custom per-system CLI flags/cores).
- **webMAN MOD & FTP Integration:** Mount games remotely on your PS3, push ISOs/JB folders straight to `/dev_hdd0/`, monitor CPU/RSX temps, adjust fan curves, grab XMB screenshots, and run a built-in LAN PKG server or `ps3netsrv`.

## Quick Start

1. Download **`0.05_PS3ExFATManager.exe`** from the [Releases](https://github.com/MarcoastG/PS3-exFAT-STUDIO/releases) page.
2. *(First Launch)* If Windows SmartScreen appears on the unsigned `.exe`, click **More info → Run anyway**.
3. Plug in your exFAT drive and select it from the **Drive** dropdown (or drag & drop games straight onto the window).
4. *(Optional)* Open **Save Sync (FTP)** or **exFAT Toolbox...** and enter your PS3's local IP address for wireless FTP transfers and webMAN MOD controls.

## Running from Source

Requires **Python 3.10+** (Windows 10/11):

```bash
pip install pillow cryptography
pyinstaller --onefile --windowed ps3_exfat_manager.py
