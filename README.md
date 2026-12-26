<p align="center">
  <img src="https://github.com/user-attachments/assets/88ec3fb8-9560-475c-a23f-d2c633e59225" alt="Cove app icon" width="96">
</p>

<h1 align="center">Cove for Mac</h1>

<p align="center">A free, customisable taskbar and window switcher for macOS.</p>

<p align="center">
  <a href="https://github.com/LegendBonz/Cove/releases/download/v1.25/Cove-1.25.dmg"><strong>Download Cove 1.25</strong></a> &nbsp;·&nbsp;
  <a href="https://github.com/LegendBonz/Cove/releases/download/v1.25/SHA256SUMS.txt">SHA-256 checksum</a> &nbsp;·&nbsp;
  <a href="https://github.com/LegendBonz/Cove/releases/tag/v1.25">Release notes</a>
</p>

<p align="center">macOS 14+ · Apple silicon and Intel · <a href="#install-and-use">Installation and signing notice</a></p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/0864787f-7e24-4e6a-9371-98eac4916422" alt="Cove’s rounded Carbon taskbar with monochrome app icons, a clock, date and Bin" width="100%">
</p>

<p align="center">
  <a href="#appearance">Appearance</a> · <a href="#layout-and-apps">Layout and apps</a> · <a href="#window-previews">Previews</a> · <a href="#switch-between-windows">Switcher</a> · <a href="#widgets">Widgets</a> · <a href="#behaviour">Behaviour</a> · <a href="#permissions-and-privacy">Privacy</a>
</p>

Hover over an app to pick a window or search by title across apps. Press **⌘Tab** for a compact strip or **⌥Tab** for the larger grid. Keep a few favourites on the bar and add the widgets you use every day.

## Appearance

Right-click a divider and choose **Appearance**. Pick **Carbon**, **Lagoon**, **Frost**, **Ember** or **Orchid**, then watch the preview and your taskbar change as you adjust the controls.

<p align="center">
  <img src="https://github.com/user-attachments/assets/1384e046-6bc7-4f2f-b52b-dae205ab668f" width="100%" alt="Cove Appearance settings with Lagoon selected, a live preview, five presets and controls for corners, opacity, colours, icons, background, blur, outline and shadow">
</p>

**Each preset remembers its own settings.** Give Carbon full-colour icons and square corners, switch to a rounded Lagoon bar, then return to Carbon and your original choices will still be there.

| Control | What you can change |
| --- | --- |
| Shape | Move from square ends to fully rounded corners. Switch the fine outline and shadow on or off independently. |
| Colour | Set the background and accent colours separately. Adjust opacity from clear to opaque. |
| Icons | Keep the original app artwork, use monochrome icons or tint them to match the bar. |
| Material | Choose Solid, Frosted or Liquid Glass. Soft blur lets more colour through. Deep blur quietens a busy wallpaper. Native Liquid Glass requires macOS 26 or later. |

<p align="center">
  <img src="https://github.com/user-attachments/assets/e98941d9-293e-4ab5-972a-ece568f91362" width="100%" alt="Three customised examples from top to bottom. Frost with original icons, Ember with monochrome icons and Orchid with tinted icons">
</p>

<p align="center"><em>Frost with original icons · Ember in monochrome · Orchid with tinted icons</em></p>

**Reset** in Appearance restores all five presets. Custom icons assigned to individual apps stay in place.

## Layout and apps

<p align="center">
  <img src="https://github.com/user-attachments/assets/f36c030d-1c0d-4ffc-b9ea-09b6e1a5998b" width="49%" alt="Size and Position settings with screen, edge, alignment and spacing controls">
  <img src="https://github.com/user-attachments/assets/1f014618-dbb6-4220-9388-decc84219486" width="49%" alt="Applications settings with pinned apps, visibility, running indicators, window counts and separators">
</p>

- **Choose a display.** Show Cove on the main screen, one specific display or all displays. If a selected display disconnects, Cove falls back to the main one.
- **Place the bar.** Pick the bottom, left or right edge. Adjust alignment, edge margin (0–120 pt) and offset (up to 400 pt either way). Set icon size (32–84 pt), padding (8–36%) and spacing (0–24 pt). Extra apps appear under **More** when space runs out.
- **Arrange your apps.** Drag apps from Finder, choose **Add Apps**, or reorder pins by dragging. Hide individual apps, choose custom icons and decide whether to show other running apps, indicators, window counts, separators, the launcher and the Bin.
- **Use the right-click menus.** App icons have app actions. Dividers open Cove options. Right-click the Bin for **Open Bin** or **Empty Bin…**. Before you confirm, Cove shows how many items are in the Bin and their total file size. A folder counts as one item. If Finder can’t report a size, Cove says so. If the totals change, Cove asks again. An empty Bin still shows **0 items · 0 bytes** and you can click **Empty Bin** safely.

<details>
<summary><strong>Explore the app launcher and per-app CPU and RAM</strong></summary>

Open the launcher from the grid icon or Settings. Type an app name, use the arrow keys and press **Return** to launch it. Right-click a result to pin or unpin it.

<p align="center">
  <img src="https://github.com/user-attachments/assets/02012011-2e2b-4d64-b484-ff001eb2f46d" width="630" alt="Cove launcher with search, an app grid and keyboard hints">
</p>

With **Behaviour → Show app usage with Control** enabled, hold **⌃ Control** over a running app to see its CPU and memory use. Cove samples the main process and accessible helpers while the panel is open. This works independently of the Activity Monitor widget.

<p align="center">
  <img src="https://github.com/user-attachments/assets/4d47a424-0a79-4cbc-8afc-bc2f962c629a" width="268" alt="Finder usage panel showing CPU and RAM for the main process">
</p>

</details>

## Window previews

Hover over an icon to see that app’s windows. The examples use sample documents. Click a thumbnail to bring that window forward or restore it if it’s minimised. When the app exposes the controls, use **−** to minimise a window or **×** to close that specific window in the background. An app may still need your attention to save changes.

<p align="center">
  <img src="https://github.com/user-attachments/assets/128bbbb0-64bf-42e1-b039-e94fdb024053" width="100%" alt="Safari window previews for Project outline, Design brief and a minimised Meeting notes window">
</p>

<details>
<summary><strong>Adjust thumbnail size, hover delay and remembered previews</strong></summary>

<p align="center">
  <img src="https://github.com/user-attachments/assets/4bbfcc42-9c12-4759-b88a-e29be954dd70" width="100%" alt="Window Previews settings with Instant hover, 280 pt previews, window controls and system access checks">
</p>

- **Instant** opens the panel as soon as the pointer reaches the icon. Add up to 1.2 seconds of delay and choose a width from 160 to 400 pt. The default is 280 pt. **Behaviour → Show names on hover** shows app names immediately.
- **Remember last preview** is optional. Cove can keep one still for each of up to 16 windows in memory when you hover or switch windows. A small clock marks an older image. Turn the option off to clear it.
- Some minimised or off-Space windows have no current image available. Cove can show a remembered still or a window title. After the last window closes, a remembered card can reopen the running app. It cannot restore a closed document.

</details>

## Switch between windows

**⌘ Command + Tab** shows up to **six previews** in a single strip. On smaller screens, Cove fits as many as it can. Keep pressing Tab to scroll through the rest of your windows, then release Command to switch.

<p align="center">
  <img src="cove-command-tab.png" width="100%" alt="Cove’s compact Command-Tab strip showing six previews, with Reading list selected">
</p>

**⌥ Option + Tab** opens the larger grid. Each card shows the app name and window title with a thumbnail when available. The grid fits up to two rows. Release Option to switch.

<p align="center">
  <img src="cove-option-tab.png" width="100%" alt="Cove’s Option-Tab grid showing eight sample windows in two rows, including a minimised note">
</p>

In either view, press **Shift + Tab** to go back or **Esc** to cancel. **←** and **→** move one window at a time. **↑** and **↓** move by row in the grid and by one window in the strip.

### Find a window by name

Press **/** in either switcher, release Command or Option, then type an app name or part of a window title. For example, searching for *project* finds both a Finder window and a minimised note. Choose a match with **↑** or **↓** and press **Return**. You can also open **Search Windows…** from the menu bar or a divider.

<p align="center">
  <img src="https://github.com/user-attachments/assets/87c21f17-26a8-4c2c-b312-f9914b3eac91" width="530" alt="Searching for project returns Project outline in Finder and the minimised Project notes window in Notes">
</p>

Both shortcuts start enabled in Cove 1.25. Upgrading keeps your existing shortcut switches. To keep Apple’s app switcher, turn off **Behaviour → Window previews with ⌘Tab**. To disable the larger grid, turn off **Behaviour → Switch windows with ⌥Tab**.

## Widgets

![Cove taskbar on a Mac desktop](cove-dock.png)

**Weather** and **Clock** start enabled. Choose any combination of 11 widgets in **Settings → Widgets**, use the arrows to change their order and click a widget on the bar to open its panel. The examples below use sample data.

<details>
<summary><strong>See all 11 widget switches and ordering controls</strong></summary>

<p align="center">
  <img src="https://github.com/user-attachments/assets/e099bc0a-8f2d-464d-86fa-f5ec98dcf5bb" width="100%" alt="Widgets settings with individual switches, ordering arrows and Configure buttons for Weather and Clock">
</p>

</details>

### Weather, clock and focus timer

<p align="center">
  <img src="https://github.com/user-attachments/assets/e89ca339-8f27-4128-894e-bc7d5b553188" width="100%" alt="Three-day forecast for Paris, a monthly calendar with two clocks and a 25-minute focus timer">
</p>

- **Weather** shows conditions and the day’s high and low on the bar. Click for the city and three-day forecast. Detect your location automatically or choose a city, switch between °C and °F and refresh every 15, 30 or 60 minutes.
- **Clock** supports a chosen time zone, 12- or 24-hour time, optional seconds, date formats and a preferred first day of the week. Click to browse the month and compare two time zones.
- **Focus timer** offers 5, 15, 25 and 45 minutes. Start a session, pause it or reset it.

<details>
<summary><strong>See Weather and Clock configuration</strong></summary>

<p align="center">
  <img src="https://github.com/user-attachments/assets/9e3d8d9f-c02b-4729-b483-e4bf2b133a85" width="49%" alt="Weather configuration with a manual city, automatic location, units and refresh interval">
  <img src="https://github.com/user-attachments/assets/4b92bc0b-0c35-4c55-8371-743880984e85" width="49%" alt="Clock configuration with time zone, time format, seconds, date and week start">
</p>

</details>

### Calendar, reminders and shortcuts

<p align="center">
  <img src="https://github.com/user-attachments/assets/ba5c43f3-f0f4-4034-8dc0-d74fa88c9be9" width="100%" alt="Calendar and Reminders panels with example items for the next seven days, alongside app shortcuts">
</p>

**Calendar** and **Reminders** show upcoming events and tasks for the next seven days. Titles stay hidden on the bar unless you enable them. **Shortcuts** keeps your favourite apps and folders together in a small popover.

### Activity, battery and network

<p align="center">
  <img src="https://github.com/user-attachments/assets/21e9c2fe-0414-4e9e-8d66-3b8cbd171574" width="100%" alt="Activity Monitor CPU graph and memory usage, battery charge and Wi-Fi network status">
</p>

**Activity Monitor** shows a CPU graph and memory use. **Battery** shows charge and power source. **Network** reports the active connection and whether it is metered. A Wi-Fi connection alone does not guarantee internet access.

### Now Playing and sound

<p align="center">
  <img src="https://github.com/user-attachments/assets/527df5d0-6fc3-4b96-bb76-07920770dbe6" width="632" alt="Now Playing with playback controls and no track selected alongside output volume and mute controls">
</p>

Connect **Now Playing** to Music or Spotify to see the track and artist, pause playback or skip tracks. **Sound** adjusts volume and mute when the current audio device supports them.

## Behaviour

<p align="center">
  <img src="cove-behaviour.png" width="49%" alt="Behaviour settings for startup, keyboard shortcuts, the macOS Dock, Mission Control and per-app full-screen rules">
  <img src="https://github.com/user-attachments/assets/f3b34e49-b1de-4e81-962e-ca73bb13112a" width="49%" alt="Custom reveal and hide delays, edge sensitivity, Unfold and macOS Slide animations, icon speed and magnification">
</p>

### Full screen and motion

Keep Cove visible on the desktop and reveal it at the screen edge in full screen. Use **Also hide on the desktop** if you prefer the same behaviour everywhere.

- **Full-screen rules → Add App** lets you choose **Always show** or **Edge reveal** per app. For example, keep Cove visible in Safari and hide it while Music is full screen.
- **Match macOS timing** uses Dock-style hover timing. Switch it off to set reveal delay (0–800 ms), hide delay (0–2 seconds) and animation speed. Adjust the edge sensitivity from 1 to 32 pt.
- **Edge animation** offers **Unfold**, **macOS Slide**, **Glide** and **Instant**. Set icon magnification and animations separately. If you use Reduce Motion, you can opt into motion for the bar while keeping icon motion reduced.

### The macOS Dock and Mission Control

Cove can sit alongside the Apple Dock. **Hide macOS Dock while Cove runs** is off by default. It temporarily changes Dock auto-hide and delay settings and briefly restarts the Dock. Quit Cove or choose **Restore macOS Dock** from the menu bar to restore the previous settings. The delay workaround depends on macOS and pauses while Docky runs. **Size & Position → Leave room for Docky** adds space at the bottom.

In **Mission Control**, choose **Cove** to keep an already visible bar in place or **macOS Dock** to move Cove out of view. macOS controls whether its own Dock appears in either mode.

### Startup and keyboard access

Turn on **Behaviour → Run on startup** to launch Cove when you log in. In Settings, **⌘1** through **⌘6** jump between pages. Choose **Navigate Taskbar** from the menu bar, move with the arrows or **Tab**, open with **Return** or **Space**, and leave with **Esc**.

## Install and use

Requires **macOS 14 Sonoma or later** on Apple silicon or Intel. Native Liquid Glass requires macOS 26 or later.

> **Signing status**  
> The disk image, app and Dock helper are ad hoc signed. This build has no Apple Developer ID signature or Apple notarisation. Gatekeeper rejected it in local checks and may block opening it after download. See [Apple’s guidance on opening apps safely](https://support.apple.com/en-us/102445).

1. Download the DMG and checksum into the same folder. To verify the download, run `shasum -a 256 -c SHA256SUMS.txt` in that folder.
2. Quit any running copy of Cove. Open the DMG, drag Cove to Applications and eject the disk image.
3. Open Cove from Applications. Right-click a taskbar divider or use the menu bar icon to open Settings.

## Permissions and privacy

| Access | What it enables |
| --- | --- |
| Accessibility | Select, restore, minimise and close individual windows. Cove also uses it for the ⌘Tab override. Without access, macOS keeps handling ⌘Tab. |
| Screen & System Audio Recording | macOS uses this permission for still images of individual windows. Cove captures no microphone or system audio. Thumbnails stay in memory. |
| Location Services | Automatic weather. Cove uses coordinates rounded to 0.01° for city lookup and the Open-Meteo forecast. You can choose a city manually instead. A manual search sends the query and the selected city’s coordinates to Open-Meteo. |
| Calendars and Reminders | Read upcoming items when you connect each widget. |
| Automation | Control Music or Spotify. Choosing Empty Bin asks Finder for item sizes to calculate the count and total. Finder only deletes items after confirmation. |

If previews are missing, open **Window Previews → System access** and choose **Check again**. If macOS asks for a restart after you change access, quit and reopen Cove.

Weather uses [Open-Meteo](https://open-meteo.com/). The offline city list adapts [GeoNames](https://www.geonames.org/) data under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The app includes the data credits.

[Back to the top](#cove-for-mac) · [Download Cove 1.25](https://github.com/LegendBonz/Cove/releases/download/v1.25/Cove-1.25.dmg) · [Release notes](https://github.com/LegendBonz/Cove/releases/tag/v1.25)
