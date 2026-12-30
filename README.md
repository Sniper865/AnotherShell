<div align="center">

<img src="imagenes/logo.png" width="112" alt="AnotherShell logo">

# AnotherShell

**A light, fully customizable shell for Windows 11.**

**English** · [Español](README.es.md)

[**Download**](../../releases/latest) · [Changes](CHANGELOG.md) · [Report a problem](../../issues/new/choose) · [License](LICENSE.txt)

<img src="imagenes/en/personalizar.png" width="860" alt="AnotherShell customization window">

</div>

AnotherShell gives you its own taskbar, dynamic island, Start menu, desktop and settings. It can take the place of Windows Explorer when you sign in, or run on top of it. It is written in Rust, with no web engine inside.

## What it does

- **Taskbar and dock**: put every piece where you want it, on every screen. App badges, download progress and window previews.
- **Island**: music, volume, notices and timers.
- **Start and search**: your apps, settings, quick sums, and files on every drive.
- **Windows**: snapping with layouts and suggestions, a new Alt + Tab, Win + Tab and virtual desktops.
- **Sound**: a mixer with the volume of each app, and which output or input each one uses. Works with Voicemeeter.
- **Games**: a library with your games, and a profile for each one: sound mix, vibrance, taskbar and on-screen stats. Everything goes back when the game closes.
- **Clipboard and screenshots**: history with text and images, kept in memory only.
- **Notifications**: a history that is never written to disk.
- **Its own settings**: display, Wi-Fi, Bluetooth, night light, default apps, startup apps, updates and more.
- **Your style**: complete styles, colors, fonts, icons, pointers, widgets and animations. Turn off anything you don't use. Save all your settings to one file and restore them on another PC.

Some of these features work only when AnotherShell replaces Explorer; with Explorer running, Windows keeps handling them.

## Performance

CPU and memory as the Processes tab of Task Manager counts them:

| What it is doing | CPU | Memory |
|:---|---:|---:|
| **Idle** | **Under 0.1 %** | **14 MB** |
| Settings window open, untouched | 0.2 % | 23 MB |
| Applying a complete style every second | 2 % | 27 MB |
| Dragging a slider nonstop | 3 % | 31 MB |

Ten seconds after closing Settings: under 0.1 % and 21 MB.

**How it was measured:** version 1.4.0 on a Ryzen 7 9800X3D (16 threads) with two 1080p displays and Windows 11 25H2, using the same formulas as Task Manager. Near-default settings, no pinned apps, no other apps on that desktop. Averages of several 10 to 30 second runs, rounded.

It is a reference, not a promise. A slower processor will show higher percentages, and open apps, music, more displays, widgets or background animations add to them. Counting memory shared with other programs, the total is 49 MB idle and up to 67 MB while changing settings.

## Screenshots

**Taskbar styles**

<img src="imagenes/en/barras.png" alt="Five taskbar styles">

**Island, clipboard, calendar and timer**

<img src="imagenes/en/paneles.png" alt="Island, clipboard, calendar and timer panels">

**Volume mixer and game profile**

<img src="imagenes/en/sonido.png" alt="Volume mixer and the profile of a game">

**Desktop widgets**

<img src="imagenes/en/widgets.png" alt="Clocks, music and performance widgets">

| Colors and fonts | Island |
|:---:|:---:|
| <img src="imagenes/en/colores.png" alt="Colors and fonts"> | <img src="imagenes/en/isla.png" alt="Island"> |
| **Settings** | **Installer** |
| <img src="imagenes/en/configuracion.png" alt="Settings"> | <img src="imagenes/en/instalar.png" alt="Installer"> |

## Install

1. Download `AnotherShell-Setup.exe` from [Releases](../../releases/latest).
2. Open it normally, **not** as administrator.
3. Choose whether to use it instead of Explorer, and pick a style.

The installer is not digitally signed yet, so Windows SmartScreen may show a warning. Each release lists its SHA-256 so you can check your download:

```powershell
Get-FileHash .\AnotherShell-Setup.exe
```

**To update**, open Customize: your version is at the bottom left. When there is a newer one it turns green and says **Update available**; click it and it is downloaded from here, checked and installed. You can also open the new installer yourself. Your settings are kept.

**Requirements:** Windows 11, 64-bit. So far it has only been tested on version 25H2.

## Going back to Explorer

- **Uninstall** it from Windows' installed apps, or from AnotherShell's own settings.
- If it fails to start twice in a row, Explorer comes back by itself.
- If you can't reach the settings: press Ctrl + Alt + Del, sign out, and hold **Shift** while you sign in.

Without Explorer your apps still open, including the Microsoft Store and Calculator; the first one takes a couple of seconds. AnotherShell's own settings open instead of Windows Settings.

## Privacy

No account, no ads and no telemetry. It goes online only for features that need it: lyrics (sends the song title and artist to lrclib.net), weather (sends the city you choose to open-meteo.com), the speed test (Cloudflare) and the new version notice (asks GitHub for the latest version at startup and once a day; you can turn it off, and it only downloads it if you ask). Your settings stay on your PC, in `%USERPROFILE%\.anothershell`.

## License

AnotherShell is free to use, but it is **not open source**. All rights reserved. You may not modify, resell or redistribute it. See the [license](LICENSE.txt).

Third-party components keep their own licenses, listed in [THIRD-PARTY.txt](THIRD-PARTY.txt).

Windows is a trademark of Microsoft Corporation. AnotherShell is not affiliated with Microsoft.
