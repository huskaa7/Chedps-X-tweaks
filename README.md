<div align="center">
  <img src="logo.png" alt="ChedpsXTweaks Logo" width="140" />

  <h1>ChedpsXTweaks</h1>
  <p><strong>Universal Android Gaming Optimization APK (Non-Root + Optional Shizuku + Optional Root)</strong></p>

  <p>
    <img src="https://img.shields.io/badge/Version-1.0.2-22c55e?style=for-the-badge" alt="Version 1.0.2" />
    <img src="https://img.shields.io/badge/Android-7.0%20%E2%80%93%2017-16a34a?style=for-the-badge&logo=android&logoColor=white" alt="Android 7.0 to 17" />
    <img src="https://img.shields.io/badge/Root-Optional-1f6b3b?style=for-the-badge" alt="Root Optional" />
    <img src="https://img.shields.io/badge/Size-2.4%20MB-0a0c0e?style=for-the-badge" alt="APK Size 2.4 MB" />
  </p>

  <p>
    <a href="https://github.com/huskaa7/Chedps-X-tweaks/releases/latest">
      <img src="https://img.shields.io/badge/Download_APK-v1.0.2-22c55e?style=for-the-badge&logo=android&logoColor=white" alt="Download ChedpsXTweaks v1.0.2" />
    </a>
  </p>
</div>

---

## Overview

**ChedpsXTweaks** is a standalone Kotlin + Jetpack Compose Android gaming optimization utility developed by **chedps**. It works immediately on non-root phones and optionally scales up with **Shizuku** or **Root** (Magisk, KernelSU, APatch) — all inside a single lightweight APK (`2.4 MB`) with dark/green Material 3 cards and a real-time terminal execution view.

Designed for universal compatibility across **Snapdragon / Adreno**, **MediaTek / Mali / Immortalis**, **Samsung Exynos / Xclipse**, **Google Tensor**, **Unisoc**, and **Kirin** chipsets on **Android 7.0 – 17** (`minSdk 24`, `targetSdk 36`).

---

## Key Features

- **Main Dashboard:** Live device model, Android version/API, RAM, CPU/SoC, GPU/Vulkan, battery temperature, active & max refresh rate, responsive Root & Shizuku status badges, readiness score, **`OPTIMIZE GAMING`**, and a clean 5×2 Quick Tools grid.
- **Ultra Cleaner (Quick Tools):** Real RAM & Storage usage with safe Non-Root temp cache cleanup, Shizuku `pm trim-caches` (`500M` / `1G`) + optional force-stop for apps you select, and Root `drop_caches=3` (plus `fstrim /data` in Deep Clean when supported).
- **JSON Configs (Export / Import):** Save your active Non-Root tweaks, Root tweaks, Modules, and Pro Suite settings into one validated `.json` file, share it easily, preview cross-device compatibility, and restore your previous setup from an automatic pre-import backup.
- **Community Group & Chedps AI:** Quick buttons to open the official **Chedps Community** APK user group (share/download `.json` configs with other users) and **Chedps AI** assistant in your browser.
- **Installed Games Optimizer:** Automatically detects and shows only the games actually installed on your phone (PUBG Series, Free Fire / MAX, Call of Duty Series, and other installed Android games) with quick Game Mode / priority actions.
- **50 Categorized Tweaks (Strictly Separated):**
  - **Non-Root (`35` Tweaks):** Performance (`#1–#10`), Display & FPS (`#11–#18`), Gaming & System (`#19–#25`), Network (`#26–#29`), Gaming Compatibility (`#30`), and Lag Fixer (`#31–#35`).
  - **Root (`15` Tweaks, Separate Tab `#36–#50`):** Universal sysfs discovery (`policy*` + `cpu*`, KGSL, GED, Mali/Immortalis/Xclipse devfreq, Exynos GPU, `stune`/`uclamp`) with automatic backup/restore and Android Fixed Performance Mode fallback.
- **Pro Tuning Suite (`76` Controls across `7` Sections):** Clearly tagged **Non-Root / Shizuku** vs **Root**:
  1. System Tweaks
  2. RAM & VM Tweaks (incl. ZRAM 4/8/12/16/24 GB, Swappiness, VFS Cache, Trim Caches)
  3. I/O & Storage Tweaks (Queue Depth, Read-Ahead, I/O Scheduler, UFS/KGSL Governors, Bg-Dexopt, Fstrim)
  4. GPU & Display Tweaks (GPU Perf Lock/Max Freq, Vulkan/SkiaGL, 60/90/120/144 Hz, 1080p, Reset Display)
  5. CPU Tweaks (performance/schedutil, Max/Stock profiles, All Cores Online, Deep Idle control)
  6. Network Tweaks (TCP Stack Tune, Wi-Fi Power Save Off, Background Scan Off, Private DNS Cloudflare, Flush DNS, Clear ARP)
  7. Battery & Thermal Tweaks (Powersave, Aggressive Doze, Charge Limit, Thermal On/Off, Game Mode ON/OFF, Touch Boost, Full Revert Rescue)
- **Non-Root Modules (`Modules` tab):** 5 built-in optimization packs plus `.cxmod` / `.json` / `.zip` SAF module import/flasher with strict allowlist preview, backup, and restore.
- **Progressive Terminal Execution Engine:** Real step-by-step logs with exact status codes (`[ SUCCESS ]`, `[ ACTION REQUIRED ]`, `[ UNSUPPORTED ]`, `[ FAILED ]`, `[ CANCELLED ]`), progress bar, Share JSON Config, Cancel, Open Settings, and Return to Dashboard.
- **Live Output & Diagnostics:** Real-time FPS/Hz, RAM, thermal, battery, CPU/GPU telemetry, Touch Response Hz test, Ping & multi-round Network Stability test, and cancellable CPU/memory/frame-pacing benchmark.
- **7 World Languages:** Instant switching across **English**, **中文**, **हिन्दी**, **Español**, **العربية (RTL)**, **Français**, and **Português**.
- **Online Presence & Background Notifications:** Important announcements and update notices appear at the top of your notification shade even when the app is closed (no permanent background bar).

---

## Preview

### Dashboard & About
<p align="center">
  <img src="screenshots/01_dashboard_top.png" alt="Dashboard Status & Shizuku" width="210" />
  <img src="screenshots/02_dashboard_telemetry.png" alt="Live Hardware Telemetry & Quick Tools" width="210" />
  <img src="screenshots/13_about_screen.png" alt="About ChedpsXTweaks" width="210" />
</p>

### Tweaks (Non-Root vs Root) & Non-Root Modules
<p align="center">
  <img src="screenshots/03_non_root_tweaks.png" alt="Non-Root Tweaks (35)" width="210" />
  <img src="screenshots/04_root_tweaks.png" alt="Root Tweaks (15)" width="210" />
  <img src="modules_preview.png" alt="Non-Root Modules" width="210" />
</p>

### Pro Tuning Suite (76 Controls)
<p align="center">
  <img src="screenshots/05_suite_all_root.png" alt="Pro Tuning Suite - All & Root Controls" width="210" />
  <img src="screenshots/06_suite_non_root.png" alt="Pro Tuning Suite - Non-Root & Shizuku" width="210" />
  <img src="screenshots/07_suite_refresh_rate.png" alt="Refresh Rate Lock Selector" width="210" />
</p>

### Terminal Engine & Remote Status
<p align="center">
  <img src="screenshots/08_terminal_running.png" alt="Terminal Execution Running" width="190" />
  <img src="screenshots/09_terminal_optimize_success.png" alt="Optimize Gaming Success" width="190" />
  <img src="screenshots/10_terminal_action_required.png" alt="Action Required Status" width="190" />
  <img src="screenshots/11_terminal_unsupported.png" alt="Unsupported Status" width="190" />
</p>

<p align="center">
  <img src="screenshots/12_maintenance_mode.png" alt="Maintenance Mode Screen" width="210" />
</p>

---

## Package Info & Verification

| Field | Value |
| :--- | :--- |
| **App Name** | ChedpsXTweaks |
| **Developer** | `chedps` |
| **Package ID** | `com.chedps.xtweaks` |
| **Version** | `1.0.2` (`versionCode: 102`) |
| **Minimum Android** | Android 7.0 (`API 24`) |
| **Target SDK** | `API 36` (Android 7 – 17 compatible) |
| **APK Signing** | Verified APK Signature Scheme v2 |
| **APK Size** | ~2.4 MB |
| **SHA-256** | `f15cf81cd0db7c1e23b396e80f8591f5777e2867b341f14b47dc234ac6fb0cdb` |

---

## Installation

1. Download **`ChedpsXTweaks-v1.0.2.apk`** from the [Releases](https://github.com/huskaa7/Chedps-X-tweaks/releases/latest) page.
2. Enable **Install unknown apps** if prompted by Android.
3. Install it over `v1.0.1` — **do not uninstall first** if you want to keep your saved tweaks and settings.
4. *(Optional)* Authorize **Shizuku** for 1-tap system-level non-root controls, or grant **Root** for the dedicated `Root (15)` tab and Root controls in `Suite`.

---

## Developer Links

- **GitHub:** https://github.com/huskaa7
- **TikTok:** https://tiktok.com/@chedps
- **Telegram:** https://t.me/chedps1
- **YouTube:** https://youtube.com/@chedps

<p align="center"><sub>Built by <strong>chedps</strong> • ChedpsXTweaks v1.0.2</sub></p>
