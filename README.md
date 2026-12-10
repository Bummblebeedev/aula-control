<p align="center"><img src="docs/assets/social.png" alt="AULA Control" width="100%"></p>

# AULA Control

Unofficial Windows software for the F99, F99 Pro and F99 Wired. For the AULA F99, F99 Pro and F99 Wired.

**[Download AULA.exe](https://github.com/Bummblebeedev/aula-control/releases/latest/download/AULA.exe)** or read the [website](https://bummblebeedev.github.io/aula-control/).

## What it does

- **Remap any key.** Click or drag across keys, then give them a key, a media control, a shortcut, a combination or a macro.
- **See the effect first.** Every effect plays on the on-screen board while you set brightness, speed and colour.
- **Pick keys in one click.** Quick sets such as WASD, arrows or the number row, then one colour for all of them.
- **Stored on the keyboard.** Lighting, remaps and the sleep timer are written into the F99, so they travel with it.

## Before the first launch

- **.NET 8 Desktop Runtime.** Install the x64 runtime from [Microsoft](https://dotnet.microsoft.com/en-us/download/dotnet/8.0) if it is missing. WebView2 already ships with Windows 11.
- **Wired mode and the AULA driver.** Connect the USB cable, switch the keyboard to wired mode and quit the stock driver from its tray icon.
- **SmartScreen.** The exe is not code-signed. Choose More info, then Run anyway. Check the file against this SHA-256:

```
3f54ec21c8b94b8731aaf30c4f29f832f9a66fd86939de5669a293d94714cb45  AULA.exe
```

## Questions

**Is this made by AULA?**
No. It is an independent project, not affiliated with or endorsed by AULA. The protocol was worked out from the stock driver so the keyboard can be used with other software.

**Has it been tested on an F99?**
Not yet. It follows the stock driver's protocol but has not run against a real keyboard. Use it at your own risk; Settings, Restore factory settings resets the keyboard.

**Does 2.4 GHz or Bluetooth work?**
No. Settings change over the USB cable only. They stay on the keyboard when you switch back to wireless.

**The keyboard is not detected**
Use the cable, quit the stock driver, then open Connection report on the connect screen and paste it into a GitHub issue.

## Screens

<img src="docs/assets/aula-keys.png" alt="Remap any key" width="100%">

<img src="docs/assets/aula-lighting.png" alt="See the effect first" width="100%">

<img src="docs/assets/aula-select.png" alt="Pick keys in one click" width="100%">

<img src="docs/assets/aula-perf.png" alt="Stored on the keyboard" width="100%">

---

Unofficial software. Not affiliated with, endorsed by or supported by AULA. AULA and product names belong to their respective owners. Provided as is, without warranty. This repository holds release builds only.
