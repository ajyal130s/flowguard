**English** | [العربية](./README.ar.md)

# 🛡️ AJYAL FlowGuard — Real-Time Network Monitor & Bandwidth Controller for Windows

A native Windows desktop application that shows live download and upload speeds for the whole PC and for every application, then caps or blocks that traffic globally or per process. Version **0.1.0** runs on a Tauri 2 shell with local monitoring and a packet-level shaper — fast, local, and fully bilingual.

🌐 **Official Website:** [ajyal-flowguard.netlify.app](https://ajyal-flowguard.netlify.app)

<a href="https://t.me/ajyal_s">
  <img src="https://upload.wikimedia.org/wikipedia/commons/8/82/Telegram_logo.svg" width="24" height="24" alt="Telegram"> Join our Community on Telegram
</a>

---

## ✨ Key Features

### 📊 Live Network Monitoring (New in 0.1)
Know what the connection is doing before you change anything.
- **Whole-PC download and upload rates**, refreshed every second, with a **60-second chart**.
- **Per-application accounting** through a real-time ETW `Microsoft-Windows-Kernel-Network` session: process name, PID, icon, live rates and session totals in one table.
- **Interface totals from IP Helper** (`GetIfTable2`), filtered to adapters that are up and flagged as hardware — virtual miniports and loopback cannot multiply the reading.
- **Rates from measured elapsed time**, not from an assumed tick, so a delayed or coalesced sample cannot distort the number.
- **Loopback excluded** and ETW duplicates dropped, so the table agrees with the link.
- **Dashboard / Applications switch** gives the process table the whole window when you need it.

### 🚦 Global & Per-App Bandwidth Limits
Two directions, two scopes, one rule set.
- Set a **download cap** and an **upload cap** for the whole PC, for a single process, or for both at once.
- Every value is stored in **KiB/s** and enforced with a token bucket: packets within budget are re-injected, over-budget packets are dropped, which is how TCP is slowed.
- **Per-app rules are matched by executable path *and* process name**, not by PID — a rule saved today catches the next launch of that app with a new PID.
- A process started while FlowGuard runs is **bound and enforced in real time**.
- **Unlimited** and **Blocked (0 KB/s)** are explicit states, not magic numbers hidden in the UI.
- Turning the **global limit off** removes only the global rule; active per-app limits stay exactly as they were.
- Settings are **migrated on load**, so an older file can never silently turn a limit into a block.

### ⛔ Block Internet Instantly
- Every row in **Applications** has a network icon button: one click blocks that process, another restores it.
- The icon turns **red when blocked** and teal when allowed; the state is persisted, mirrored in the app-rules list, the tray menu and the widget badge.
- Blocking is enforced as `0 / 0`; the previously stored caps are kept, so unblocking restores the exact limit you had.

### ⏱️ Temporary Limits with Auto-Revert
- The Global panel and the app-limit modal both offer a **duration**: no timer, 15m, 30m, 1h, 2h or custom minutes.
- FlowGuard stores the expiry and a snapshot of the previous state, then shows a **live countdown** on the row.
- When the timer passes, the previous rule is restored, persisted and re-applied, and a toast confirms it.
- Nothing is left behind if you close the window — the restore is driven by the background sampler.

### 🎛️ Quick Profiles
- Three built-in profiles: **Normal / Unlimited**, **Gaming / Low Latency** (20 MB/s down · 4 MB/s up) and **Strict Saver** (1 MB/s down · 256 KB/s up).
- Save the current rule set under your own name with **+** in the Profiles panel.
- Switching a profile applies its **global limit and every per-app rule atomically**, updates the dashboard immediately, and marks the active profile in the tray and widget menus.
- Built-in profiles cannot be deleted; editing rules by hand switches the selection to **Custom**.

### 🔔 Session Data Alerts
- Set a **global threshold** in Settings → Shaping, or a **per-app threshold** in the limit modal, in MB.
- When a threshold is reached, the row and its session counter are highlighted, a toast appears, and the widget shows an amber badge.
- Optional **auto-block** cuts the app's internet at the same moment.
- Alerts are dismissed once and do not repeat for the session; **Reset session counters** clears counters and acknowledgements together.

### 🖥️ Taskbar Speed Widget & Tray Menu
- A compact, two-line, clock-style widget **docks next to the notification area**, on any taskbar edge, display and DPI.
- It is borderless, transparent and always on top, and is marked as a tool window so it never appears in Alt+Tab and never steals focus.
- **Re-docks itself every 1.5 s**, so resolution, taskbar and multi-monitor changes are picked up automatically.
- Turn docking off and it becomes a **draggable floating pill**.
- Clicking the widget opens a **themed popup that grows upward** from it: Open FlowGuard, **Profiles ▸**, Toggle Global Limit, Reset session counters, Exit.
- A **system tray icon** mirrors the same actions, with a Profiles submenu and checkmarks.

### 🎨 Interface & Localisation
- Native **Tauri 2** window with a frameless custom title bar and edge resizing.
- **Dark and Light** themes, plus **Small / Medium / Large** text scaling.
- Full **English** and **العربية** interfaces with proper **RTL** layout — the table, menus and the widget popup all mirror.
- A collapsible sidebar and a collapsible speed overview keep the window usable at any size.
- Spacing uses logical CSS properties throughout, so RTL is a layout, not a patch.

### ⚙️ Settings & Persistence
- `%APPDATA%\AJYAL FlowGuard\settings.json` is written **atomically** (temp file + rename) and holds everything: language, theme, startup options, global limit, per-app rules, blocked processes, profiles, active profile, timers and alert thresholds.
- The saved rule set and the per-process trace are restored **at launch, before the UI is used**.
- **Start with Windows** registers an elevated logon task (`ONLOGON` + `HIGHEST`) with `--minimized`, falling back to the per-user Run key if the task cannot be created — and the Settings tab tells you which mechanism is active.
- **Repair startup entry** re-registers the entry if the executable moved.

### 🔐 Privileges & Privacy
- FlowGuard requests administrator rights through its application manifest, which is what makes per-app counters and shaping work without a second prompt.
- **No account, no sign-in and no telemetry.** Counters, rules and settings stay in one local JSON file.
- The shaper driver is loaded **dynamically at runtime**; without it the app stays fully usable as a monitor and the status bar says *WinDivert missing*.
- Nothing is uploaded anywhere; the app only measures and enforces locally.

---

## 🛠️ What's New in 0.1.0

- **Live monitoring** for the whole PC and for every application, sampled once per second.
- **Per-app table** with names, icons, PIDs, live rates, session totals and inline limit controls.
- **Global and per-app caps** in both directions, enforced with token buckets.
- **One-click internet blocking** per process, restorable to the previous limit.
- **Temporary limits** with countdowns and automatic restore.
- **Quick profiles**: Normal, Gaming, Strict Saver and your own saved sets.
- **Session data alerts** with optional auto-block.
- **Taskbar speed widget** with an upward popup menu and a matching tray menu.
- **Elevated autostart** and a system tray icon.
- **English / Arabic** UI with full RTL, dark and light themes.

---

## 💻 System Requirements

| | |
|---|---|
| **Operating System** | Windows 10 / Windows 11 (64-bit) |
| **Installation** | Standalone setup (`AJYAL_FlowGuard_Setup_v0.1.0.exe`) |
| **Privileges** | Administrator — required for per-app counters and for enforcing limits |
| **Shaping driver** | WinDivert 2.x (installed with the app) |
| **Runtime** | WebView2 — pre-installed on Windows 11 and current Windows 10 |
| **Internet** | Only for downloading the app and checking for updates |

---

## 🚀 Download

📥 **[Download Latest Release](https://github.com/ajyal130s/flowguard/releases/latest)**

---

## 🧩 Enabling bandwidth limiting (WinDivert)

Windows has no user-mode API that can throttle an arbitrary process, so FlowGuard uses [WinDivert](https://reqrypt.org/windivert.html) — the same kernel-assist packet divert driver used by most Windows traffic-shaping tools.

The installer places **`WinDivert.dll`** and **`WinDivert64.sys`** next to `ajyal-flowguard.exe`. For a manual or development build:

1. Download the **WinDivert 2.2 x64** package from <https://reqrypt.org/windivert.html>.
2. Copy **`WinDivert.dll`** and **`WinDivert64.sys`** into the folder containing `ajyal-flowguard.exe`.
3. Start the app (it elevates itself), then set a limit or block an app.

The driver is loaded dynamically, so the project compiles and every other feature works without it. If the files are missing, the app stays fully usable and the status bar shows *WinDivert missing*.

> WinDivert is dual-licensed (LGPLv3 / commercial) and is **not** part of this repository's source.

---

## 📁 Where your settings live

```
%APPDATA%\AJYAL FlowGuard\settings.json
```

This file holds your language, theme, startup options, global limit, per-app rules, blocked processes, profiles, temporary-limit state and alert thresholds. It is written atomically, so an interrupted save cannot leave a half-written rule set.

---

## 📞 Technical Support / الدعم التقني

📧 **Email:** [ajyalsupport@gmail.com](mailto:ajyalsupport@gmail.com)

💬 **Telegram Support Bot:** [t.me/ajyal_support_bot](https://t.me/ajyal_support_bot)

👥 **Community:** [t.me/ajyal_s](https://t.me/ajyal_s)

🌐 **Official Website:** [ajyal-flowguard.netlify.app](https://ajyal-flowguard.netlify.app)

---

## 📜 Copyright & License

**© 2024–2026 Ajyal Stationery & Copy Center. All Rights Reserved.**

AJYAL FlowGuard is proprietary software. Unauthorized copying, modification, distribution, reverse engineering, decompilation, or resale of this software — in whole or in part — is strictly prohibited without prior written permission from the author (Ajyal Stationery & Copy Center).

This software is licensed, not sold. Your use is governed by the terms of the AJYAL End-User License Agreement (`EULA_EN.rtf` / `EULA_AR.rtf`).

For licensing, commercial use, or partnership inquiries: **ajyalsupport@gmail.com**

---

<p align="center">
  <sub>© Ajyal Stationery & Copy Center — Built with precision for people who want to know where their bandwidth goes.</sub><br>
  <sub>All Rights Reserved © 2024–2026 Ajyal Stationery & Copy Center.</sub>
</p>
