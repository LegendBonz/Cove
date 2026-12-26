<p align="center">
  <img src="https://github.com/user-attachments/assets/88ec3fb8-9560-475c-a23f-d2c633e59225" alt="Cove app icon" width="96">
</p>

<h1 align="center">Cove for Mac</h1>

<p align="center">A free, customisable taskbar and window switcher for macOS.</p>

<p align="center">
  <a href="https://github.com/LegendBonz/Cove/releases/download/v1.23/Cove-1.23.dmg"><strong>Download Cove 1.23</strong></a> &nbsp;·&nbsp;
  <a href="https://github.com/LegendBonz/Cove/releases/download/v1.23/SHA256SUMS.txt">SHA-256 checksum</a> &nbsp;·&nbsp;
  <a href="https://github.com/LegendBonz/Cove/releases/tag/v1.23">Release notes</a>
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/0864787f-7e24-4e6a-9371-98eac4916422" alt="Cove’s rounded Carbon taskbar with monochrome app icons, a clock, date and Bin" width="100%">
</p>

![Cove taskbar on a Mac desktop](cove-dock.png)

Choose a layout, add widgets and set fullscreen behaviour for individual apps.

## Switch between windows

Hover over an app to preview its windows, search by title, or use **⌘Tab** to switch directly to a document.

<p align="center">
  <img src="https://github.com/user-attachments/assets/40992f7d-d6ab-49bb-a70f-4bf99d227f84" alt="Cove’s window switcher with sample Finder, Safari and Notes windows, including a minimised note" width="100%">
</p>

## Install and use

Requires **macOS 14 Sonoma or later** on Apple silicon or Intel. Native Liquid Glass requires macOS 26 or later.

> **Signing status**  
> The disk image, app and Dock helper are ad hoc signed. This build has no Apple Developer ID signature or Apple notarisation. Gatekeeper rejected it in local checks and may block opening it after download. See [Apple’s guidance on opening apps safely](https://support.apple.com/en-us/102445).

1. Download the DMG and checksum into the same folder. To verify the download, run `shasum -a 256 -c SHA256SUMS.txt` in that folder.
2. Quit any running copy of Cove. Open the DMG, drag Cove to Applications and eject the disk image.
3. Open Cove from Applications. Right-click a taskbar divider or use the menu bar icon to open Settings.

Accessibility enables window controls and keyboard switching. Screen Recording supplies still previews. Cove captures no audio. To keep Apple’s app switcher, turn off **Behaviour → Window previews with ⌘Tab**.

Weather uses [Open-Meteo](https://open-meteo.com/). The offline city list adapts [GeoNames](https://www.geonames.org/) data under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The app includes the data credits.
