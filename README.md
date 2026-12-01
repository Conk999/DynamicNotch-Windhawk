# Dynamic Notch for Windows 11 (Windhawk Mod)

A native Windows 11 **Dynamic Notch / Dynamic Island** tool mod for [Windhawk](https://windhawk.net/) with an optical **Liquid Glass** theme (`Windows.UI.Composition` `HostBackdropBrush` + `ColorMatrixEffect` saturation boost + diagonal refractive rims), DWM VSync-locked dual-axis spring physics, and 5 interactive tabs.

![Media Tab](https://i.imgur.com/yYu4UhR.png)

## Features

- **True Rounded Liquid Glass & Acrylic**: Hardware-accelerated desktop Gaussian blur + color vibrance clipped directly to both a floating **Capsule** pill and a top-attached curved **Notch** silhouette (`CompositionGeometricClip`), with 4 themes: **Liquid Glass**, **Acrylic Smoke**, **Acrylic Obsidian**, and **Acrylic Frost**.
- **VSync Spring Motion**: Locked 1:1 to your monitor refresh rate (`DwmFlush`) with smooth hover-to-switch tabs (clicking also works) and low idle CPU.
- **Media (SMTC)**: Event-driven now-playing title, artist, album art, clickable seekable timeline bar, compact equalizer, and custom Direct2D vector Prev / Play-Pause / Next controls.
- **Audio (Input & Output + Mute / Deafen)**: Event-driven CoreAudio control to switch default Speaker & Microphone directly from the notch, drag live volume sliders (or scroll the mouse wheel on the compact pill), and toggle **Mute Mic** & Discord-style **Deafen** (automatically restored on unload).
- **File Shelf & Clipboard History**: Bidirectional OLE drag-in and drag-out **File Shelf** (drag files onto the notch to pin, drag them right back out into Explorer/Chrome/Discord/Desktop, or click to copy for `Ctrl+V`) plus privacy-aware text clipboard history (automatically skips password-manager entries marked private, and can be toggled off in Settings).
- **Calendar & Schedule (ICS / Google Calendar)**: Side-by-side monthly calendar and daily agenda with recurring event (`RRULE` + `EXDATE`) support, one-click **Paste ICS** (with `×` clear button), and allowlisted **Join** buttons for Google Meet, Zoom, and Microsoft Teams links.
- **System Monitor**: Live CPU, RAM, Battery/Power (including Windows Energy Saver indicator), and Network download/upload rates plus quick **Capsule / Notch**, **Theme**, and **Blur** toggles.

## Screenshots

| Media | Audio |
| :---: | :---: |
| ![Media Tab](https://i.imgur.com/yYu4UhR.png) | ![Audio Tab](https://i.imgur.com/FrwW9pS.png) |

| File Shelf & Clipboard | Calendar & ICS |
| :---: | :---: |
| ![Shelf Tab](https://i.imgur.com/hGCaFEr.png) | ![Calendar Tab](https://i.imgur.com/1wNEDL7.png) |

| System Monitor |
| :---: |
| ![System Tab](https://i.imgur.com/ncwjvD9.png) |

## Manual Installation (Windhawk)

1. Install [Windhawk](https://windhawk.net/) on Windows 11.
2. Open Windhawk and click **Create a new mod** (bottom-right).
3. Replace all editor code with the contents of [`dynamic-notch.wh.cpp`](dynamic-notch.wh.cpp).
4. Click **Compile mod** (`Ctrl+B`) and then **Exit editing mode**.
5. Open the mod's **Settings** tab to customize shape (`Capsule` / `Notch`), theme (`Liquid Glass` / `Smoke` / `Obsidian` / `Frost`), blur strength, tint opacity, hover behavior, and ICS calendar URLs.

> **Note for blur on laptops:** Windows 11 automatically disables DWM desktop blur when **Energy Saver** is enabled or when **Settings -> Personalization -> Colors -> Transparency effects** is turned off.

## Adding Google Calendar (ICS)

1. Open Google Calendar -> **Settings** -> select your calendar -> **Integrate calendar**.
2. Copy the **Secret address in iCal format** (`https://calendar.google.com/calendar/ical/.../basic.ics`).
3. Click **Paste ICS** inside the Calendar tab (or paste it into **ICS Calendar URLs** in Windhawk Settings).

## License

MIT License — see [LICENSE](LICENSE) for details.
