<div align="center">

<img src="imagenes/logo.png" width="112" alt="AnotherShell logo">

# AnotherShell

**A light, fully customizable shell for Windows 11.**

**English** · [Español](README.es.md)

[**Download**](../../releases/latest) · [Changes](CHANGELOG.md) · [Report a problem](../../issues/new/choose) · [License](LICENSE.txt)

<img src="imagenes/personalizar.png" width="860" alt="AnotherShell customization window">

</div>

AnotherShell gives you its own taskbar, dynamic island, Start menu, desktop and settings. It can take the place of Windows Explorer when you sign in, or run on top of it. It is written in Rust, with no web engine inside.

> [!NOTE]
> The interface is in **Spanish only** for now.

## What it does

- **Taskbar and dock**: put every piece where you want it, on every screen. App badges, download progress and window previews.
- **Island**: music, volume, notices and timers.
- **Start and search**: your apps, files, settings and quick sums.
- **Windows**: snapping with suggestions, a new Alt + Tab, Win + Tab and virtual desktops.
- **Sound**: volume for each app, and which output or input each one uses. Works with Voicemeeter.
- **Clipboard and screenshots**: history with text and images, kept in memory only.
- **Notifications**: a history that is never written to disk.
- **Its own settings**: display, Wi-Fi, night light, default apps, startup apps, updates and more.
- **Your style**: complete styles, colors, fonts, icons, pointers, widgets and animations. Turn off anything you don't use.

Some of these features work only when AnotherShell replaces Explorer; with Explorer running, Windows keeps handling them.

## Screenshots

**Taskbar styles**

<img src="imagenes/barras.png" alt="Five taskbar styles">

**Island, clipboard, calendar and timer**

<img src="imagenes/paneles.png" alt="Island, clipboard, calendar and timer panels">

**Desktop widgets**

<img src="imagenes/widgets.png" alt="Clocks, music and performance widgets">

| Colors and fonts | Island |
|:---:|:---:|
| <img src="imagenes/colores.png" alt="Colors and fonts"> | <img src="imagenes/isla.png" alt="Island"> |
| **Settings** | **Installer** |
| <img src="imagenes/configuracion.png" alt="Settings"> | <img src="imagenes/instalar.png" alt="Installer"> |

## Install

1. Download `AnotherShell-Setup.exe` from [Releases](../../releases/latest).
2. Open it normally, **not** as administrator.
3. Choose whether to use it instead of Explorer, and pick a style.

The installer is not digitally signed yet, so Windows SmartScreen may show a warning. Each release lists its SHA-256 so you can check your download:

```powershell
Get-FileHash .\AnotherShell-Setup.exe
```

To update, open the new installer. Your settings are kept.

**Requirements:** Windows 11, 64-bit. So far it has only been tested on version 25H2.

## Going back to Explorer

- **Uninstall** it from Windows' installed apps, or from AnotherShell's own settings.
- If it fails to start twice in a row, Explorer comes back by itself.
- If you can't reach the settings: press Ctrl + Alt + Del, sign out, and hold **Shift** while you sign in.

Without Explorer, the Windows Settings app, the Store and some Store apps don't open.

## Privacy

No account, no ads and no telemetry. It goes online only for features that need it: lyrics (sends the song title and artist to lrclib.net), weather (sends the city you choose to open-meteo.com) and the speed test (Cloudflare). Your settings stay on your PC, in `%USERPROFILE%\.anothershell`.

## License

AnotherShell is free to use, but it is **not open source**. All rights reserved. You may not modify, resell or redistribute it. See the [license](LICENSE.txt).

Third-party components keep their own licenses, listed in [THIRD-PARTY.txt](THIRD-PARTY.txt).

Windows is a trademark of Microsoft Corporation. AnotherShell is not affiliated with Microsoft.
