# 🕹️ Intelligent Automation Suite: Game Emulator Downloader & Updater (v18.30)

<p align="center">
  <a href="README-PT-BR.md"><img src="https://img.shields.io/badge/Documenta%C3%A7%C3%A3o-Portugu%C3%AAs%20(Brasil)-green?style=for-the-badge" alt="PT-BR"></a>
  <a href="README-EN.md"><img src="https://img.shields.io/badge/Documentation-English-blue?style=for-the-badge" alt="EN"></a>
  <a href="CHANGELOG-PT-BR.md"><img src="https://img.shields.io/badge/Changelog-PT--BR-purple?style=for-the-badge" alt="Changelog PT-BR"></a>
  <a href="CHANGELOG-EN.md"><img src="https://img.shields.io/badge/Changelog-EN-darkblue?style=for-the-badge" alt="Changelog EN"></a>
  <a href="#-supported-systems--emulators-56-engines"><img src="https://img.shields.io/badge/Emulators-56%20Engines-cyan?style=for-the-badge" alt="56 Emulators"></a>
</p>

Professional and intelligent **PowerShell** suite designed for autonomous downloading, surgical unpacking, extraction, and silent updating of an ecosystem of **56 game emulators, frontends, and ROM management utilities** on Windows.

---

## 📺 Video Demonstration / Tutorial

<p align="center">
  <a href="https://www.youtube.com/watch?v=nrAXke8yvkQ" target="_blank" rel="noopener noreferrer">
    <img src="https://img.youtube.com/vi/nrAXke8yvkQ/maxresdefault.jpg" alt="Video Demonstration - Emulator Suite by Emerson Teles" width="850" />
  </a>
  <br>
  <em>Watch the hands-on video demonstration and tutorial on YouTube (click the image above to open).</em>
</p>

---

## 📸 Screenshots & Live Terminal Interface

<p align="center">
  <img src="assets/baixador_preview.png" alt="Emulator Downloader 18.30" width="850" />
</p>

<p align="center">
  <img src="assets/atualizador_preview.png" alt="Emulator Updater 18.30" width="850" />
</p>

---

## 🧠 Why is the Suite Intelligent?

The automation suite was engineered with enterprise-grade autonomous mechanisms:
* **Autonomous 7-Zip Detection & Deployment:** Verifies if 7-Zip is installed or outdated. Automatically downloads and installs the official 64-bit version silently (`/S`) in the background before queuing downloads.
* **Resilient Rate-Limit Scraper (HTTP 403):** Integrated web scraping engine (`Get-GitHubReleaseAssetsWeb`) that bypasses GitHub REST API anonymous rate limits (60 requests/hr) by parsing direct links from HTML.
* **Hybrid Failover Shield (MEKA_Dual):** Queries AppVeyor CI for fresh nightly builds. If expired or down, silently switches to official stable GitHub Releases without throwing console errors.
* **Intelligent Session Caching (Nintendo Switch):** Downloads large official Firmware (324 MB) and Keys once per session, distributing locally to `Ryujinx`, `Ryujinx-Canary`, `Eden`, and `Citron-Neo` to eliminate redundant downloads.
* **Surgical User Data Preservation:** In the Updater, only old `.exe` and `.dll` files are deleted before unpacking. Configuration files (`.ini`, `.cfg`, `.json`), saves, states, shaders, BIOS, and controller mappings remain 100% untouched.
* **Instant Download Launch & Native Language Header:** Eliminates redundant `HEAD` pre-requests before downloading, cuts startup latency, and displays only the native language tag (e.g., `[Language: English]`, `[Idioma: Português]`).
* **Atomic File Protection & Persistent Window:** Existing `.exe` and `.dll` files are only replaced after verified non-empty extraction, and the terminal remains open until the user explicitly presses `ENTER`.
* **Automatic VIP Activation:** Directly injects Project64 VIP registration keys into the Windows Registry to permanently silence donation popups.

---

## 📌 Differences Between Scripts

* **`Baixador de Emuladores de Jogos 18.30.ps1` (Downloader - Fresh Setup)**:
  * Uses central root directory variable: `$Base = "C:\Emuladores"`.
  * Dynamically creates the entire folder hierarchy and subfolders if missing.
  * Downloads and extracts everything directly into `C:\Emuladores` without manual configuration.
  * Ideal for setting up a clean portable drive from scratch.
* **`Atualizador de Emuladores de Jogos 18.30.ps1` (Updater - Existing Setup)**:
  * Uses **absolute paths** configured per emulator.
  * Pre-configured with the universal placeholder: **`PUT_YOUR_DIRECTORY_HERE`** (e.g., `"PUT_YOUR_DIRECTORY_HERE\Nintendo Wii U\Cemu"`).
  * **How to configure:** Open the script in Notepad or VS Code, press `Ctrl + H` (Replace), and replace **`PUT_YOUR_DIRECTORY_HERE`** with your local emulators root directory (e.g., `D:\Games\Emulators` or `C:\Emulators`).
  * **How to exclude unused emulators:** If you do not have an emulator installed, simply **comment out its line with `#`** or delete the line at the bottom of the script.

---

## 🌐 Multilingual Support (10 Native Languages)

Version 18.30 **automatically detects** your operating system's language via `[System.Globalization.CultureInfo]::CurrentUICulture`:

* 🇧🇷 **Portuguese (`pt`)**
* 🇺🇸 **English (`en`)** *(Default universal fallback)*
* 🇪🇸 **Spanish (`es`)**
* 🇫🇷 **French (`fr`)**
* 🇩🇪 **German (`de`)**
* 🇮🇹 **Italian (`it`)**
* 🇯🇵 **Japanese (`ja`)**
* 🇨🇳 **Simplified Chinese (`zh`)**
* 🇷🇺 **Russian (`ru`)**
* 🇰🇷 **Korean (`ko`)**

### Manual Language Override:
```powershell
powershell -ExecutionPolicy Bypass -File ".\Atualizador de Emuladores de Jogos 18.30.ps1" -Lang en
powershell -ExecutionPolicy Bypass -File ".\Baixador de Emuladores de Jogos 18.30.ps1" -Lang es
```

---

## 📂 Supported Systems & Emulators (57 Engines)

* **Nintendo (18)**: Citron-Neo, Eden, Ryujinx, Ryujinx-Canary, Cemu, Dolphin, Azahar (3 branches), DeSmuME, FCEUX, bsnes, Snes9x, SuperSnes9x, SuperZSNES, Project64, Rosalie's Mupen GUI (RMG), mGBA, Gearboy, VisualBoyAdvance-M.
* **Sony (8)**: KytyPS5 (PS5), shadPS4 (PS4), RPCS3 (PS3), PCSX2 (PS2), DuckStation (PS1), PCSX-Redux (PS1), PPSSPP (PSP), Vita3K (PS Vita).
* **Microsoft (5)**: Xemu (Xbox), Cxbx-Reloaded (Xbox), Xenia Master (Xbox 360), Xenia Canary (Xbox 360), Xenia Edge (Xbox 360).
* **Sega / Arcade / Retro (19)**: Flycast, Flycast Dojo, Deecy, Ymir (AVX2), Ymir (SSE2), FinalBurn Neo, MAME Official, MAMEUI Classic, MAMEUI Plus!, ARCADE64, MEKA, Mesen, jgenesis, GearSystem, etc.
* **Frontends & Managers (7)**: RetroArch, Playnite, EmulationStation-DE, Attract-Mode Plus, Xenia Manager, ClrMame, ClrMamePro.

---

## 🚀 Usage Guide

1. **Prerequisites**:
   * Windows 10 or 11 (64-bit).
   * PowerShell 5.1 or newer.
   * Internet connection.
2. **Direct Execution**:
   * Double-click `Baixador-de-Emuladores.bat` or `Atualizador-de-Emuladores.bat`, or run from PowerShell:
     ```powershell
     powershell -ExecutionPolicy Bypass -File "Atualizador de Emuladores de Jogos 18.30.ps1"
     powershell -ExecutionPolicy Bypass -File "Baixador de Emuladores de Jogos 18.30.ps1"
     ```

---

## 👨‍💻 About the Author

Developed and maintained by **Emerson Teles** (known in the community as **Emertels**).

Technology, computing, gaming, and system maintenance enthusiast dedicated to software localization into Brazilian Portuguese (PT-BR). Developer focused on practical utilities, productivity tools, intelligent PowerShell automation, and complete technical localization solutions that make modern software accessible to Brazilian users.

### 🛠️ Projects & Contributions

- [AI-Chat-Vault](https://github.com/Emertels/AI-Chat-Vault) — Portable backup and recovery tool for local chat histories across 20+ AI assistants.
- [Antigravity — PT-BR Translation](https://github.com/Emertels/Antigravity-Traducao-PTBR) — Complete Brazilian Portuguese localization package for Google Antigravity Desktop.
- [Codex Router — PT-BR Translation](https://github.com/Emertels/CodexRouter-Traducao-PTBR) — Portable translation and localization package for Codex Router Control Center in PT-BR.
- [Cursor AI — PT-BR Translation](https://github.com/Emertels/Cursor-Traducao-PTBR) — Deep Brazilian Portuguese localization and update suite for Cursor AI.
- [GPU Tweak III — PT-BR Translation](https://github.com/Emertels/GPU-Tweak-III-Traducao-PTBR) — Full PT-BR translation and automated installer for ASUS GPU Tweak III.
- [Microsoft Photos Fix](https://github.com/Emertels/Microsoft-Photos-Fix) — Advanced PowerShell & C# solution fixing fast route startup and photo viewing on Windows.
- [PSBBN-Translator](https://github.com/Emertels/PSBBN-Translator) — Enterprise translation and localization suite for the PS2 PSBBN Definitive Project in 40 languages.
- [Silent Hill: Homecoming — PT-BR Translation](https://github.com/Emertels/Silent-Hill-Homecoming-Traducao-PTBR) — Complete Brazilian Portuguese translation and revision for PC.
- [Suite-Emuladores](https://github.com/Emertels/Suite-Emuladores) — Intelligent PowerShell suite for automated downloads and updates of 56 game emulators & frontends on Windows.
- [ZCode — PT-BR Translation](https://github.com/Emertels/ZCode-Traducao-PTBR) — Full Brazilian Portuguese visual translation and localization for ZCode Desktop.

### 🌐 Connect with Me & Official Communities

<div align="left">

[![GitHub](https://img.shields.io/badge/GitHub-Emertels-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/emertels)
[![Website](https://img.shields.io/badge/Website-Emerson_Teles-0070F3?style=for-the-badge&logo=googlechrome&logoColor=white)](https://emertels.github.io)
[![Discord](https://img.shields.io/badge/Discord-Emertels%20Server-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://emertels.github.io/discord)
[![X / Twitter](https://img.shields.io/badge/X_Twitter-@emertels-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/emertels)
[![YouTube](https://img.shields.io/badge/YouTube-Emerson_Teles-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@emersonteles2379)
[![Telegram](https://img.shields.io/badge/Telegram-Aplicativos%20Mods-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/apksmodsandroid)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-Support%20Project-FF5E5B?style=for-the-badge&logo=kofi&logoColor=white)](https://ko-fi.com/emertels)

</div>
