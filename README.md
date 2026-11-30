**English** | [العربية](./README.ar.md)

# 🛡️ AJYAL FlowGuard — Real-Time Network Monitor & Bandwidth Controller for Windows

A native Windows desktop application that monitors real-time download and upload speeds across your entire PC and per individual application, allowing you to cap or block traffic globally or per process. Built on **Tauri 2**, version **0.1.0** combines low-overhead local monitoring with a packet-level bandwidth shaper — fast, private, and fully bilingual.

🌐 **Official Website:** [ajyal-flowguard.netlify.app](https://ajyal-flowguard.netlify.app)

<a href="https://t.me/ajyal_s">
  <img src="https://upload.wikimedia.org/wikipedia/commons/8/82/Telegram_logo.svg" width="24" height="24" alt="Telegram"> Join our Community on Telegram
</a>

---

## ✨ Key Features

### 📊 Live Network Monitoring
Gain clear visibility into your bandwidth usage before making any adjustments.
- **System-wide download and upload rates**, updated every second alongside a **60-second live chart**.
- **Per-application traffic accounting** powered by a real-time ETW `Microsoft-Windows-Kernel-Network` session: displays process name, PID, icon, live transfer rates, and session totals in a unified table.
- **Hardware-filtered interface totals via IP Helper** (`GetIfTable2`), restricted to active physical adapters so virtual miniports and loopback interfaces never inflate readings.
- **True elapsed-time rate calculations** rather than fixed-tick assumptions, preventing delayed or coalesced samples from skewing throughput numbers.
- **Loopback exclusion** and ETW duplicate filtering ensure table metrics align accurately with actual link activity.
- **Dashboard / Applications view toggle** expands the process table to fill the entire window whenever needed.

### 🚦 Global & Per-App Bandwidth Limits
Two directions, two scopes, one unified rule set.
- Set independent **download and upload caps** for the entire system, a single process, or both simultaneously.
- All limits are stored in **KiB/s** and enforced via a token-bucket shaper: packets within budget are re-injected, while excess packets are dropped to naturally throttle TCP throughput.
- **Per-app rules match by both executable path *and* process name** rather than PID — ensuring saved rules persist seamlessly across application restarts.
- Newly launched processes are **detected, bound, and throttled in real time** while FlowGuard is active.
- **Unlimited** and **Blocked (0 KB/s)** are represented as explicit states in the UI rather than ambiguous magic values.
- Disabling the **Global Limit** removes only the system-wide cap while keeping all active per-app rules intact.
- **Automatic settings migration on load** guarantees legacy configuration files never silently convert a speed limit into a full block.

### ⛔ One-Click Internet Blocking
- Every row in **Applications** includes a network toggle icon: one click blocks the process, and a second click restores access.
- The icon turns **red when blocked** and teal when allowed; states persist across restarts and sync across the app-rules list, system tray menu, and taskbar widget badge.
- Blocking enforces a `0 / 0` cap while preserving previously configured speed limits, so unblocking immediately restores your exact prior thresholds.

### ⏱️ Temporary Limits with Auto-Revert
- Both the Global panel and the per-app limit modal support **timed durations**: no timer, 15m, 30m, 1h, 2h, or custom minutes.
- FlowGuard records the expiration timestamp alongside a snapshot of the prior state and displays a **live countdown** directly on the row.
- Once the timer expires, the previous rule is automatically restored, saved, and re-applied, accompanied by a confirmation toast.
- Closing the main window does not interrupt active timers — restoration is handled reliably by the background sampler.

### 🎛️ Quick Profiles
- Includes three built-in presets: **Normal / Unlimited**, **Gaming / Low Latency** (20 MB/s down · 4 MB/s up), and **Strict Saver** (1 MB/s down · 256 KB/s up).
- Save your current rule configuration as a custom profile using the **+** button in the Profiles panel.
- Switching profiles applies the **global limit and all per-app rules atomically**, refreshes the dashboard immediately, and marks the active profile in both the tray and widget menus.
- Built-in profiles are protected from deletion; manually adjusting any rule automatically switches the active state to **Custom**.

### 🔔 Session Data Alerts
- Configure a **global data threshold** under Settings → Shaping, or a **per-app threshold** inside the limit modal (in MB).
- Reaching a threshold highlights the corresponding row and session counter, triggers a toast notification, and displays an amber badge on the taskbar widget.
- Optional **auto-block** immediately cuts internet access for an application the moment its threshold is exceeded.
- Alerts fire once per session without spamming; clicking **Reset session counters** clears both usage totals and alert acknowledgements.

### 🖥️ Taskbar Speed Widget & System Tray Menu
- A compact, two-line, clock-style widget **docks cleanly beside the notification area** on any taskbar edge, monitor, and DPI scaling setting.
- Borderless, transparent, always on top, and flagged as a tool window so it never clutters `Alt+Tab` or steals window focus.
- **Automatically re-docks every 1.5 seconds**, adapting seamlessly to display resolution, taskbar position, or multi-monitor changes.
- Disable docking at any time to convert the widget into a **draggable floating pill**.
- Clicking the widget opens a **themed upward popup menu** with quick actions: Open FlowGuard, **Profiles ▸**, Toggle Global Limit, Reset session counters, and Exit.
- The **system tray icon** mirrors these controls, complete with a Profiles submenu and active state checkmarks.

### 🎨 Interface & Localisation
- Native **Tauri 2** window featuring a custom frameless title bar and smooth edge resizing.
- Supports **Dark and Light** themes alongside **Small / Medium / Large** text scaling.
- Full **English** and **العربية** interfaces with native **RTL layout support** — mirroring tables, menus, and the widget popup cleanly.
- A collapsible sidebar and collapsible speed overview keep the interface comfortable at any window size.
- Built with logical CSS properties throughout, making RTL layout structural rather than patched.

### ⚙️ Settings & Persistence
- `%APPDATA%\AJYAL FlowGuard\settings.json` is written **atomically** (via temp file + rename) and stores your language, theme, startup preferences, global limit, per-app rules, blocked processes, profiles, active profile, timers, and alert thresholds.
- Saved rules and per-process monitoring initialize **immediately at launch, before the UI is opened**.
- **Start with Windows** registers an elevated logon task (`ONLOGON` + `HIGHEST`) with `--minimized`, gracefully falling back to the per-user `Run` registry key if task creation is restricted — with the active method clearly indicated in Settings.
- **Repair startup entry** re-registers the launch path if the executable is moved.

### 🔐 Privileges & Privacy
- FlowGuard requests administrator privileges via its application manifest, enabling per-app counters and packet shaping without repeated UAC prompts.
- **No accounts, no sign-ins, and zero telemetry.** All counters, rules, and preferences remain strictly inside a single local JSON file.
- The shaper driver loads **dynamically at runtime**; if absent, FlowGuard continues functioning as a full-featured network monitor and displays *WinDivert missing* in the status bar.
- Zero data ever leaves your machine; all measurement and enforcement happen 100% locally.

---

## 💻 System Requirements

| Requirement | Details |
|---|---|
| **Operating System** | Windows 10 / Windows 11 (64-bit) |
| **Installation** | Standalone installer (`AJYAL_FlowGuard_Setup_v0.1.0.exe`) |
| **Privileges** | Administrator — required for per-app counters and traffic shaping |
| **Shaping Driver** | WinDivert 2.x (bundled with the installer) |
| **Runtime** | WebView2 — pre-installed on Windows 11 and up-to-date Windows 10 |
| **Internet Access** | Required only for downloading the application and checking for updates |

---

## 🚀 Download

📥 **[Download Latest Release](https://github.com/ajyal130s/flowguard/releases/latest)**

---

## 🧩 Enabling Bandwidth Limiting (WinDivert)

Because Windows does not expose a user-mode API to throttle arbitrary processes, FlowGuard relies on [WinDivert](https://reqrypt.org/windivert.html) — the industry-standard kernel-assist packet divert driver used by Windows traffic-shaping utilities.

The official installer automatically places **`WinDivert.dll`** and **`WinDivert64.sys`** alongside `ajyal-flowguard.exe`. For manual or development builds:

1. Download the **WinDivert 2.2 x64** package from <https://reqrypt.org/windivert.html>.
2. Copy **`WinDivert.dll`** and **`WinDivert64.sys`** into the directory containing `ajyal-flowguard.exe`.
3. Launch FlowGuard (it will self-elevate), then apply a bandwidth cap or block any application.

Because the driver is loaded dynamically, the project builds and runs all monitoring features even without WinDivert present. If the driver files are missing, the app remains fully operational as a monitor and indicates *WinDivert missing* in the status bar.

> WinDivert is dual-licensed under the GNU Lesser General Public License v3 (LGPLv3) or GNU General Public License v2 (GPLv2), and is used here under the terms of LGPLv3.
---

## 📁 Configuration Storage

```
%APPDATA%\AJYAL FlowGuard\settings.json
```

This file stores your language, theme, startup preferences, global limit, per-app rules, blocked processes, profiles, temporary-limit states, and alert thresholds. Atomic file writes ensure an unexpected shutdown or power loss never leaves behind a corrupted configuration.

---

## 📞 Technical Support / الدعم التقني

📧 **Email:** [ajyalsupport@gmail.com](mailto:ajyalsupport@gmail.com)

💬 **Telegram Support Bot:** [t.me/ajyal_support_bot](https://t.me/ajyal_support_bot)

👥 **Community:** [t.me/ajyal_s](https://t.me/ajyal_s)

🌐 **Official Website:** [ajyal-flowguard.netlify.app](https://ajyal-flowguard.netlify.app)

---

## 📜 Copyright & License

**© 2024–2026 Ajyal Stationery & Copy Center. All Rights Reserved.**

AJYAL FlowGuard is proprietary software. Unauthorized copying, modification, distribution, reverse engineering, decompilation, or resale of this software — in whole or in part — is strictly prohibited without prior written permission from the publisher (Ajyal Stationery & Copy Center).

This software is licensed, not sold. Your use is governed by the terms of the [Ajyal End-User License Agreement.](./EULA.md)

For licensing, commercial use, or partnership inquiries: **ajyalsupport@gmail.com**

---

<p align="center">
  <sub>© Ajyal Stationery & Copy Center — Built with precision for people who want to know where their bandwidth goes.</sub><br>
  <sub>All Rights Reserved © 2024–2026 Ajyal Stationery & Copy Center.</sub>
</p>
