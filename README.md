<p align="center"><img src="docs/assets/social.png" alt="AULA Control" width="100%"></p>

# AULA Control

**Unofficial Windows software for the AULA F99, F99 Pro and F99 Wired.** Remap keys, paint per-key RGB and record macros. One small exe with no installer.

**[Download AULA.exe](https://github.com/Bummblebeedev/aula-control/releases/latest/download/AULA.exe)** · [Website](https://bummblebeedev.github.io/aula-control/) · [All releases](https://github.com/Bummblebeedev/aula-control/releases)

> Status: **Preview**. Not yet tested on a real F99. It follows the stock driver's protocol.

## Features

- **Remap any key**: Assign keys, media controls, app shortcuts, key combinations or macros. Drag to select several keys at once.
- **Per-key RGB, drag to paint**: Pick a colour and drag across the keyboard. Alt erases. A spectrum fill, presets and recently used colours are one click away.
- **14 effects, previewed**: Every built-in effect (15 on the F99 Pro) plays on an on-screen keyboard as you tune brightness, speed and colour.
- **Macro recorder**: Record key sequences with their timing, adjust the delays, then put them on any key.
- **Profiles**: Keep separate setups for work and games. Switch from the title bar and import or export them as files.
- **Game mode**: Block the Windows key, Alt+Tab and Alt+F4 while you play. It keeps working from the system tray.
- **Saved on the keyboard**: Lighting, remaps and macros are written into the keyboard, so they stay when you plug it into another PC.
- **Sleep timer**: Choose how long the keyboard waits before the backlight turns off, from 1 minute to never.
- **Connection report**: If the keyboard isn't found, one click produces a report of what Windows sees, ready to paste into an issue.

## Install

1. Install the [.NET 8 Desktop Runtime](https://dotnet.microsoft.com/en-us/download/dotnet/8.0) (x64) if you don't have it. WebView2 is already part of Windows 11.
2. Download **AULA.exe** from the [latest release](https://github.com/Bummblebeedev/aula-control/releases/latest). There's no installer.
3. Quit the stock AULA driver, connect the keyboard with the USB cable (wired mode), and run the app.

Windows SmartScreen may warn because the exe isn't code-signed: click **More info**, then **Run anyway**.

SHA-256 of v1.1.0:

```
3f54ec21c8b94b8731aaf30c4f29f832f9a66fd86939de5669a293d94714cb45  AULA.exe
```

## Screenshots

**Lighting**

<img src="docs/assets/aula-lighting.png" alt="Lighting" width="100%">

**Per-key colour**

<img src="docs/assets/aula-paint.png" alt="Per-key colour" width="100%">

**Key remap**

<img src="docs/assets/aula-keys.png" alt="Key remap" width="100%">

## Problems

Open an [issue](https://github.com/Bummblebeedev/aula-control/issues) with your keyboard model and what happened. If the keyboard isn't detected, include the **Connection report** from the app's connect screen.

## Disclaimer

This is an independent project. It is not affiliated with, endorsed by or supported by AULA. AULA and product names belong to their respective owners. The software is provided as is, without warranty. Use it at your own risk.

This repository contains release builds only.
