<p align="center">
  <img src="screenshots/logo.png" width="120" alt="Corvex logo">
</p>

<h1 align="center">Corvex</h1>

<p align="center">
  <b>All-in-one PC tuning suite for Windows 10 and 11</b><br>
  Read your specs, check your PC's health, and apply real, reversible tweaks to Windows, your network and your games.
</p>

<p align="center">
  <a href="https://github.com/BoingooTV/Corvex/releases/latest"><b>⬇ Download the latest version</b></a><br>
  Installer or portable: run it from a USB stick without installing
</p>

---

![Corvex welcome tour](screenshots/tour0.png)

## Features

| | |
|---|---|
| **Command palette** | Press Ctrl+K anywhere to jump to any page, tweak or action |
| **Dashboard** | Health score, live CPU / GPU / RAM graphs, one-click boost. Shows GPU temperature, fan and power, and warns when your CPU or GPU slows itself down from heat or power limits |
| **System Specs** | CPU, GPU, memory, storage, motherboard, displays and network in one place. Share my PC makes an image of your specs and scores, ready to paste into Discord or Reddit |
| **Health Check** | Finds problems with power, gaming settings, drivers, stability, security and storage, with one-click fixes. Explains blue-screen stop codes in plain English |
| **Benchmark** | 40-second CPU, memory and disk test with one score, compared run to run |
| **Optimize** | Real Windows tweaks for performance, gaming, input, network, privacy and services. Every tweak explains why it works, what it costs and its current value. Options that don't fit your PC are hidden |
| **NVIDIA driver settings** | The NVIDIA Control Panel settings that matter for games: power mode, Low Latency Mode, shader cache, refresh rate, threaded optimization, V-Sync and a G-SYNC frame cap worked out from your monitor. Exports an NVIDIA Profile Inspector file (.nip). Only shown on PCs with an NVIDIA graphics card |
| **Power & Gaming** | Corvex Gaming, Balanced and Quiet power plans. Switches to Gaming when a game starts, and a gaming session pauses notifications and Windows Update and closes apps you pick. Quiet mode makes the PC cooler and quieter, including a lower GPU power limit on NVIDIA. Battery health on laptops |
| **Appearance & Display** | Visual-effects presets or per-effect switches, Explorer and taskbar tweaks, max refresh rate, HDR and Night light |
| **Game Tweaker** | Finds your games through Steam, Epic, EA, Ubisoft, GOG and Battle.net and tunes their settings files for FPS and lower input lag. Picks which GPU each game runs on |
| **Game Lab** | Measures real FPS, 1% lows and stutter in DirectX 9 to 12 games, then compares before and after a tweak and offers to undo it if the game got worse. Per-game profiles switch on when a game starts. Mouse polling rate and monitor refresh rate tests |
| **Network** | Tunes your Ethernet or Wi-Fi adapter, then runs a before-and-after speed test and undoes anything that made it worse. Pings the cloud regions online games run in, and scans Wi-Fi channels to find the least crowded one |
| **Apps & Startup** | Startup manager, program uninstaller, preinstalled-app remover (reinstall from the Store any time), app updates through winget, GPU driver age, and a boot timeline showing how long Windows takes to start and what slows it down |
| **Debloat** | One-click debloat with a full preview and a restore point first. Removes preinstalled apps, turns off telemetry, ads and suggestions, Copilot and AI features and Edge running in the background, stops Windows reinstalling promoted apps, and uninstalls OneDrive safely. Everything can be undone |
| **Windows Update** | Pause updates for a day, a week or 5 weeks, set active hours, stop surprise restarts, keep your own GPU driver, delay big Windows upgrades, and see what Windows installed |
| **Privacy** | Which apps used your camera, microphone and location and when, which programs are online right now, a privacy score, and the privacy tweaks in one place |
| **Processes, Cleaner & Disk Space** | Why is my PC slow? finds what is slowing your PC down right now and explains it in plain words. See what's using your PC, clear temp files and caches, deep-clean old drivers, Windows.old and the update store, find which folders fill your drives and find duplicate files. Optimize drives defragments hard drives with a progress bar and a Stop button and sends TRIM to SSDs (an SSD is never defragmented), using Windows' own optimizer. Drive health shows each drive's wear, temperature and errors. The Cleaner suggests Steam games you haven't played in months, old installers and big forgotten downloads |
| **Backup & Restore** | Every change is saved with the value it replaced. A timeline groups changes by day next to your restore points. Undo one tweak, one day or everything |
| **Safety Center** | Keeps System Restore on, checks for updates, finds settings other optimizers and debloat scripts left behind with a one-click reset, and explains the risks of every kind of tweak |
| **Settings** | System tray with quick actions, light theme, text size, weekly maintenance, health alerts (failing drive, new blue screen, tweaks Windows undid), profile export/import, and sync between your PCs through OneDrive or any folder |

![Game Lab](screenshots/gamelab.png)

![Optimize page](screenshots/optimize.png)

![Command palette](screenshots/palette.png)

![Windows Update page](screenshots/updates.png)

![Debloat page](screenshots/debloat.png)

![NVIDIA driver settings](screenshots/nvidia.png)

## Install

1. Download **Corvex-Setup-x.y.z.exe** from the [latest release](https://github.com/BoingooTV/Corvex/releases/latest).
2. Run it and accept the disclaimer. Corvex installs to Program Files and adds Start menu and desktop shortcuts.
3. Corvex asks for administrator rights when it starts, because most tweaks change system settings.

Corvex updates itself: when a new version is out, it asks before installing it. Every download is checked against the SHA-256 checksum GitHub publishes for the release.

**Requirements:** Windows 10 or 11, 64-bit.

## Portable version

Run Corvex from a USB stick or any folder, without installing it.

1. Download **Corvex-Portable-x.y.z.zip** from the [latest release](https://github.com/BoingooTV/Corvex/releases/latest).
2. Copy the **Corvex** folder from the zip to your USB stick or wherever you like.
3. Run **Corvex.exe**. Like the installed version, it asks for administrator rights.

Keep **Corvex.portable** next to Corvex.exe: that file is what makes it portable. Corvex then saves its settings, logs and the backups of your original settings in a **CorvexData** folder beside the exe, with a separate folder for each PC. Corvex keeps nothing of its own in the PC's user folders.

To undo tweaks on a PC later, plug the same stick in and run Corvex from it, so don't delete CorvexData while tweaks are still on. The portable version updates itself too, by replacing Corvex.exe in place.

Start with Windows and scheduled weekly maintenance are only in the installed version, because both need Corvex to stay in one place. You can still run maintenance by hand from Settings.

## Safety

![Safety Center](screenshots/safety.png)

- Every change is backed up first and can be undone from **Backup & Restore**.
- Corvex keeps Windows **System Restore** turned on so you always have a way back.
- Tweaks are labelled **Safe**, **Moderate** or **Advanced**, and anything beyond Safe asks first.
- Corvex runs locally. It sends no telemetry and only goes online for speed tests and server pings you start, and for update checks. Settings sync uses a folder you pick, never a Corvex server.

**Use Corvex at your own risk.** Read the full [Disclaimer & Risk Notice](DISCLAIMER.md) before installing.

## Community

Join the [Corvex Discord server](https://discord.gg/aX9kfpdDUn) for help, release notes, bug reports and suggestions. Pick the Update Pings role there to hear about every new version.

## Created by Julian Ronchetti

[Twitch](https://www.twitch.tv/boingoo) · [Discord](https://discord.com/users/301086842227523585) · [X](https://x.com/boingootv) · [Instagram](https://www.instagram.com/boingootv)

<sub>Corvex is an independent project and is not affiliated with Microsoft, NVIDIA, Discord, Valve, Epic Games, Electronic Arts, Ubisoft, GOG, Blizzard, Riot Games, Rockstar Games, Mojang or any other company named here. All trademarks belong to their owners.</sub>
