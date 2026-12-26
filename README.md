# Cove for Mac

Cove is a customisable taskbar and window switcher. Hover over an app to preview its windows, search by title, or use **⌘Tab** to switch directly to a document. Choose a layout, add widgets and set fullscreen behaviour for individual apps.

**[Download Cove 1.23](https://github.com/LegendBonz/Cove/releases/download/v1.23/Cove-1.23.dmg)** · [SHA-256 checksum](https://github.com/LegendBonz/Cove/releases/download/v1.23/SHA256SUMS.txt) · [Release notes](https://github.com/LegendBonz/Cove/releases/tag/v1.23)

Requires **macOS 14 Sonoma or later** on Apple silicon or Intel. Native Liquid Glass requires macOS 26 or later.

> **Signing status**  
> The disk image, app and Dock helper are ad hoc signed. This build has no Apple Developer ID signature or Apple notarisation. Gatekeeper rejected it in local checks and may block opening it after download. See [Apple’s guidance on opening apps safely](https://support.apple.com/en-us/102445).

## Install and use

1. Download the DMG and checksum into the same folder. To verify the download, run `shasum -a 256 -c SHA256SUMS.txt` in that folder.
2. Quit any running copy of Cove. Open the DMG, drag Cove to Applications and eject the disk image.
3. Open Cove from Applications. Right-click a taskbar divider or use the menu bar icon to open Settings.

Accessibility enables window controls and keyboard switching. Screen Recording supplies still previews. Cove captures no audio. To keep Apple’s app switcher, turn off **Behaviour → Window previews with ⌘Tab**.

Weather uses [Open-Meteo](https://open-meteo.com/). The offline city list adapts [GeoNames](https://www.geonames.org/) data under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The app includes the data credits.
