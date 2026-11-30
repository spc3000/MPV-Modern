# MPV-Modern
A feature-rich and customizable media player based on MPV that aims to give more features and UI for MPV player. Downloads are in the Releases section: https://github.com/spc3000/MPV-Modern/releases/tag/v1.0.0

Installation short version:
The Input Editor, Subtitle Downloader, and Watch History and Bookmarks require Python to work. You can download either this version of python or the latest version: https://www.python.org/ftp/python/3.1.2/python-3.1.2.amd64.msi

Then simply extract all files (Modern UI, Input Editor, Subtitle Downloader, and Watch History and Bookmarks) within either portable_config, if you are on Windows then %APPDATA%\mpv\, if you are are on Mac or Linux then `~/.config/mpv.

In mpv.conf add (Its called IPC Server) :

input-ipc-server=\\.\pipe\mpvsocket


in input.conf add:

Ctrl+i script-message open-input-editor #Open Input Editor

Ctrl+z script-binding open-subtitle-downloader # Open Subtitles Downloader

h script-binding watch_history/toggle-watch-history # Open Watch History

b script-binding watch_history/add-bookmark # Bookmark Current Video Position

# mpv Modern UI and Companion Tools

A customizable on-screen control interface for **mpv** and **mpv.net**, accompanied by three standalone utilities that extend the player with subtitle search and downloading, watch history and bookmarks, and graphical input-binding management.

**mpv Modern UI is the main interface layer.** It replaces mpv's standard on-screen controller with a customizable control bar, timeline, menus, and playlist sidebar. The companion utilities are separate programs: install only the ones you need, and configure their integrations independently.

| Component | Purpose | Main technologies |
| :--- | :--- | :--- |
| [mpv Modern UI](#1-mpv-modern-ui) | Replace the standard on-screen controller with customizable playback controls, timeline, menus, and playlist management. | Lua, mpv / mpv.net |
| [Subtitle Downloader](#2-subtitle-downloader) | Search for subtitles, filter and sort results, then load them temporarily or save them beside the playing video. | Lua, Python 3.1.x, PyQt6, Subliminal, GuessIt, Babelfish |
| [Watch History and Bookmarks](#3-watch-history-and-bookmarks) | Track playback history, manage bookmarks and chapters, and resume playback from a graphical library. | Lua, Python 3.1.x, Tkinter |
| [Input Editor](#4-input-editor) | View and manage mpv input bindings, including built-in defaults, shortcuts, and custom input profiles. | Python 3.1.x, PyQt6 |

> **Important:** The Modern UI does not bundle or automatically install the companion utilities. Its integration menu actions are available only when the corresponding scripts or external components are installed and configured separately.

---

## Table of Contents

- [1. mpv Modern UI](#1-mpv-modern-ui)
  - [Overview](#mpv-modern-ui-overview)
  - [Interface at a Glance](#interface-at-a-glance)
  - [Features](#mpv-modern-ui-features)
    - [Playback Controls and Timeline](#playback-controls-and-timeline)
    - [Playlist Sidebar](#playlist-sidebar)
    - [Menus and Playback Settings](#menus-and-playback-settings)
    - [Appearance and Layout Customization](#appearance-and-layout-customization)
    - [Visibility Behavior and Fullscreen Title Bar](#visibility-behavior-and-fullscreen-title-bar)
    - [Mouse Interaction](#mouse-interaction)
    - [Network Buffering Indicator](#network-buffering-indicator)
    - [Thumbnail Previews](#thumbnail-previews)
  - [Installation](#mpv-modern-ui-installation)
    - [Locate the Active Configuration Folder](#locate-the-active-configuration-folder)
    - [Install `modernui.lua`](#install-modernuilua)
    - [Install the Icon Font](#install-the-icon-font)
    - [Disable the Built-in mpv OSC](#disable-the-built-in-mpv-osc)
    - [Optional Components and Integrations](#optional-components-and-integrations)
    - [Restart and Verify](#restart-and-verify)
  - [First Use](#mpv-modern-ui-first-use)
  - [Troubleshooting](#mpv-modern-ui-troubleshooting)
  - [Settings Storage and Compatibility](#settings-storage-and-compatibility)
  - [Quick Installation Checklist](#quick-installation-checklist)
- [2. Subtitle Downloader](#2-subtitle-downloader)
  - [Overview](#subtitle-downloader-overview)
  - [Interface and Controls](#subtitle-downloader-interface-and-controls)
  - [How It Works](#subtitle-downloader-how-it-works)
  - [Usage](#subtitle-downloader-usage)
  - [Installation](#subtitle-downloader-installation)
    - [Prerequisites](#subtitle-downloader-prerequisites)
    - [Install the Script Files](#subtitle-downloader-install-the-script-files)
    - [Configuration Directory Locations](#subtitle-downloader-configuration-directory-locations)
    - [Configure the Shortcut](#subtitle-downloader-configure-the-shortcut)
    - [First Run](#subtitle-downloader-first-run)
- [3. Watch History and Bookmarks](#3-watch-history-and-bookmarks)
  - [Overview and Runtime Behavior](#watch-history-and-bookmarks-overview-and-runtime-behavior)
  - [Controls and Feature Reference](#watch-history-and-bookmarks-controls-and-feature-reference)
  - [Installation](#watch-history-and-bookmarks-installation)
    - [Prerequisites](#watch-history-and-bookmarks-prerequisites)
    - [Install the Script Files](#watch-history-and-bookmarks-install-the-script-files)
    - [Configure the Shortcuts](#watch-history-and-bookmarks-configure-the-shortcuts)
    - [Verify the Installation](#watch-history-and-bookmarks-verify-the-installation)
  - [Usage](#watch-history-and-bookmarks-usage)
    - [Inside mpv](#watch-history-and-bookmarks-inside-mpv)
    - [Inside the GUI](#watch-history-and-bookmarks-inside-the-gui)
- [4. Input Editor](#4-input-editor)
  - [Overview](#input-editor-overview)
  - [Core Features](#input-editor-core-features)
  - [System Behavior and Persistence](#input-editor-system-behavior-and-persistence)
  - [Installation](#input-editor-installation)
    - [Prerequisites](#input-editor-prerequisites)
    - [Folder Placement](#input-editor-folder-placement)
    - [Configure a Shortcut](#input-editor-configure-a-shortcut)
  - [Usage](#input-editor-usage)
- [5. Shared Configuration Notes](#5-shared-configuration-notes)
- [6. Pictures/images](#6-Pictures/Images)

---

# 1. mpv Modern UI

## mpv Modern UI Overview

**mpv Modern UI** is a customizable on-screen control interface for **mpv** and **mpv.net**. It replaces mpv's standard on-screen controller (OSC) with an integrated interface for everyday playback, timeline navigation, playlist management, and commonly used player settings.

The interface is implemented by the Lua script `modernui.lua` and drawn by mpv over the video. It does not replace mpv's playback engine. Its control bar, menus, and playlist panel can be adjusted to suit different preferences.

## Interface at a Glance

| Interface area | Purpose |
| :--- | :--- |
| **Main control bar** | Playback buttons, volume, timeline, and shortcuts to common player functions. |
| **Timeline** | Playback position, chapter markers, A–B loop range, and elapsed / remaining time display. |
| **Menus** | Grouped controls for tracks, subtitles, playback, appearance, video, audio, and file operations. |
| **Playlist sidebar** | Searchable and sortable view of the current playlist, with selection and reordering tools. |
| **Fullscreen title bar** | Separate top-edge interface area for title-bar actions when enabled. |

## mpv Modern UI Features

### Playback Controls and Timeline

Depending on the active layout preset, the main control bar can include:

- Previous, Play / Pause, and Next.
- Volume adjustment and playback-speed selection.
- Audio-track and subtitle selection, including external-track loading.
- HDR control, aspect-ratio options, screenshot, and fullscreen.
- A–B loop controls for repeating a selected section.
- Access to playback statistics, video filters, and audio equalizer options.
- Download-related actions when the corresponding integration is installed.

The timeline shows playback progress and chapter positions. When an A–B loop is set, its selected range is represented on the timeline. The time display can switch between elapsed time and remaining time.

### Playlist Sidebar

The playlist sidebar provides tools for managing the current playback queue without leaving the video window:

- Search playlist entries.
- Sort by manual order, playlist position, or A–Z.
- Select one or multiple entries, select all, and remove entries.
- Add files or load a playlist.
- Reorder entries by dragging them.
- Use shuffle and repeat controls.
- Adjust the sidebar dimensions and choose docked or floating presentation.
- Change playlist text size independently from the rest of the interface.

The sidebar can display item information and a playlist summary. When duration metadata is available, the summary can show the total playlist duration. `ffprobe` can optionally help pre-read metadata.

### Menus and Playback Settings

Menus group related functions so the main control bar does not need to display every available action. Menu categories include:

- Subtitle and audio track management, external-track loading, and subtitle styling.
- Playback speed and aspect ratio.
- Video filters and image-processing options available in the script / player environment.
- Audio equalizer presets and audio-processing options.
- File and playlist operations.
- Appearance and interface settings.
- Optional integrations such as watch history, bookmarks, downloads, or external utilities.

### Appearance and Layout Customization

The interface provides built-in layout presets and additional appearance controls:

| Setting | Available choices or behavior |
| :--- | :--- |
| **Layout presets** | Minimal, Modern, Compact, Extended, and Custom. |
| **Control-bar presentation** | Docked or undocked. |
| **Control-bar background** | Dark gradient or transparent. |
| **UI animations** | Enable or disable animations. |
| **Popup transparency** | Adjust popup transparency. |
| **Icon and text sizing** | Adjust icon size and text size independently. |
| **Playlist text sizing** | Adjust playlist text size separately from the main interface. |
| **Additional visual options** | Fonts, accent color, and fade behavior are controlled through script options. |

Most everyday appearance adjustments should be made through the UI settings menu.

### Visibility Behavior and Fullscreen Title Bar

The bottom control bar supports two visibility modes:

- **Trigger Zone Only:** The bottom controls appear when the pointer enters the configured trigger area along the bottom edge of the video.
- **Anywhere on Screen:** Pointer movement anywhere over the video window can reveal the bottom controls.

The fullscreen title bar has a separate top-edge trigger area. It is intended to appear when the pointer reaches the top edge, without requiring the bottom control bar to appear. Its availability also depends on the title-bar setting and the player window mode.

### Mouse Interaction

- Double-clicking the video background can toggle fullscreen.
- The mouse wheel can adjust volume.
- Right-clicking the video background can open the player's native context menu.
- Interactive controls handle their own clicks and drag operations.

### Network Buffering Indicator

When network-backed media is loading or buffering, the interface displays a rotating indicator near the center of the video. This indicator is separate from the playback controls and makes network waiting visible without adding a large panel.

### Thumbnail Previews

Timeline thumbnail previews are provided through the optional companion script `thumbfast.lua`. The main interface works without `thumbfast.lua`; only the thumbnail-preview feature is unavailable when the companion script is absent.

## mpv Modern UI Installation

The steps below describe a typical portable setup. Use the configuration directory that the running mpv or mpv.net installation actually reads. Its name and location can vary between installations.

### Locate the Active Configuration Folder

For a typical portable installation, locate the configuration directory beside the player executable. A common structure is:

```text
mpv-or-mpv.net/
└── portable_config/
    ├── mpv.conf
    ├── scripts/
    └── fonts/
```

If your portable setup uses a different directory name or structure, use the active configuration folder instead. In the instructions below, `<mpv-config>` means that active configuration directory.

### Install `modernui.lua`

1. Open `<mpv-config>`.
2. Open its `scripts` folder. Create the folder if it does not already exist.
3. Copy `modernui.lua` directly into the `scripts` folder.

The resulting path should be:

```text
<mpv-config>/scripts/modernui.lua
```

### Install the Icon Font

For the intended icon appearance, install the **Material Icons Outlined** font used by the interface. Place the font file in the configuration folder's `fonts` directory:

```text
<mpv-config>/fonts/MaterialIconsOutlined-Regular.otf
```

Create the `fonts` folder if necessary. If the same font family is already installed and available to the player, a separate portable copy may not be necessary. If icons appear as missing glyphs or incorrect symbols, verify that the font is installed and available to mpv.

### Disable the Built-in mpv OSC

Open `mpv.conf` in the active configuration folder and add:

```ini
osc=no
```

This prevents mpv's standard on-screen controller from overlapping the custom interface. If `osc=no` is already present, do not add a duplicate entry.

### Optional Components and Integrations

Install only the companion components for features you intend to use. These components are separate from `modernui.lua`; the Modern UI does not automatically install or bundle them.

| Optional component | What it enables | If it is not installed |
| :--- | :--- | :--- |
| **`thumbfast.lua`** | Timeline thumbnail previews. | The UI works, but thumbnail previews are unavailable. |
| **`ffprobe`** | Pre-reading playlist metadata and durations. | Some playlist metadata may be unavailable. |
| **Subtitle Downloader script** | Subtitle download action. | The corresponding menu action is unavailable. See [Subtitle Downloader](#2-subtitle-downloader). |
| **Input Editor script** | Input Editor integration. | The corresponding menu action is unavailable. See [Input Editor](#4-input-editor). |
| **Watch History script** | Watch history and bookmark features. | The corresponding integration actions are unavailable. See [Watch History and Bookmarks](#3-watch-history-and-bookmarks). |
| **Download Stream script** | Video / audio download actions. | The corresponding integration actions are unavailable. |
| **Stats script** | Additional statistics integration. | The corresponding integration action is unavailable. |

The three companion utilities documented later in this README have their own installation and configuration instructions. Installing the Modern UI does not install those utilities automatically.

### Restart and Verify

1. Save `mpv.conf` and confirm that `modernui.lua` is in the correct `scripts` folder.
2. Close all running instances of mpv or mpv.net.
3. Start the player again and open a video.
4. Move the pointer over the video to reveal the controls, or use the configured trigger zones.

**Installation check:** If the standard OSC disappears and the Modern UI control bar appears, the main script has loaded. If the interface does not appear, see [Troubleshooting](#mpv-modern-ui-troubleshooting).

## mpv Modern UI First Use

### Choose a Layout Preset

Open the interface settings and select a preset that matches the amount of information and number of controls you prefer:

- **Minimal** or **Compact** for a less prominent interface.
- **Modern** or **Extended** for a fuller set of controls.
- **Custom** when you want to adjust the layout yourself.

### Set the Control Visibility Mode

Choose **Trigger Zone Only** if you want the bottom controls to appear only when the pointer reaches the bottom trigger area. Choose **Anywhere on Screen** if you prefer pointer movement anywhere over the video to reveal them. The fullscreen title bar uses its own top-edge trigger.

### Open the Playlist

Use the playlist control to open the sidebar. Search or sort the list, select entries, and drag items to change their order. Use the playlist controls for shuffle, repeat, adding files, or loading a playlist.

### Customize Readability

Adjust icon and text scaling independently. If the playlist needs different sizing from the main controls, use its separate text-size setting.

## mpv Modern UI Troubleshooting

| Symptom | What to check |
| :--- | :--- |
| **The custom UI does not appear.** | Confirm `modernui.lua` is inside the active `<mpv-config>/scripts/` folder. Confirm that the player build supports Lua scripts, then restart the player. |
| **The standard OSC overlaps the custom UI.** | Check that `osc=no` is present in the active `mpv.conf`. |
| **Icons look wrong or are missing.** | Check that `MaterialIconsOutlined-Regular.otf` is installed and that the configured icon font family is available to the player. |
| **Timeline thumbnails do not appear.** | Confirm that `thumbfast.lua` is installed and loaded. Thumbnail previews are optional. |
| **Playlist duration or metadata is incomplete.** | Some media entries may not expose duration metadata. Check whether `ffprobe` is available if you use metadata pre-reading. |
| **An integration menu action does nothing.** | Install and configure the corresponding companion script or external program. The UI does not bundle these integrations. |
| **Settings do not persist.** | Confirm that the player can write to `<mpv-config>/script-opts/` and that you are checking the configuration directory used by the running player. |

## Settings Storage and Compatibility

The UI saves user preferences in:

```text
<mpv-config>/script-opts/modernui-state.json
```

This is a small settings and state file used to preserve interface preferences; it is not a cache of rendered video frames.

The interface draws controls over the video but does not replace mpv's playback engine. Optional thumbnail and external-program integrations operate separately. Exact behavior can vary with the mpv / mpv.net build, font availability, and the companion scripts installed in the configuration.

## Quick Installation Checklist

- [ ] Located the active configuration folder used by the running player.
- [ ] Copied `modernui.lua` into `<mpv-config>/scripts/`.
- [ ] Installed `MaterialIconsOutlined-Regular.otf` in `<mpv-config>/fonts/` or made the font available to the player.
- [ ] Added `osc=no` to the active `mpv.conf`.
- [ ] Installed only the optional integrations I want to use.
- [ ] Restarted mpv or mpv.net and confirmed that the custom interface appears.

---

# 2. Subtitle Downloader

## Subtitle Downloader Overview

**Subtitle Downloader** is a standalone desktop popup built with **PyQt6** and launched from mpv through a Lua script (`main.lua`) and a Python application (`main.py`). It uses a compact, data-focused interface for searching, filtering, sorting, and downloading subtitles without interrupting media playback.

The window is organized into four main areas:

1. A compact title-search area.
2. A live results filter and the subtitle results table.
3. A symmetrical 2×2 grid of action buttons.
4. A bottom utility bar for logging, updates, and closing the window.

The interface prioritizes fast access to subtitle files and clear tabular information rather than animations or decorative elements.

## Subtitle Downloader Interface and Controls

### Search Area and Language Controls

- **`Title:`** Enter or edit a movie or episode title. Press `Enter` to search immediately.
- **`Languages…`** Opens a multi-select language dialog with a search filter, **Select All**, **Clear All**, and **Save Language Preferences**. Selected languages are saved in `config.json`.
- **`Search by title`** Searches for the entered title using the selected languages and populates the results table.

### Filter Bar and Results Table

The live filter appears above the results table and narrows the displayed entries by matching text in the **File** or **Title** columns.

The scrollable results table has six columns:

| Column | Information |
| :--- | :--- |
| **Language** | Subtitle language, with a row checkbox for batch actions. |
| **Provider** | Source provider for the subtitle. |
| **File** | Release or subtitle filename. |
| **Format** | Subtitle file extension, such as `.srt`, `.ass`, or `.sub`. |
| **Parts** | Number of subtitle parts, typically `1`. |
| **Title** | Formatted movie or episode title. |

Each row represents one candidate subtitle entry.

### Action Buttons and Bottom Utility Bar

| Control | Function |
| :--- | :--- |
| **`Temporary subtitles: load checked ones`** | Downloads checked, visible subtitles to temporary files and loads them into the active mpv session. |
| **`Permanent: save checked ones`** | Saves checked, visible subtitles directly into the folder containing the currently playing video, then loads them into mpv. |
| **`Open subtitle’s webpage`** | Opens the selected subtitle row’s source webpage in the default browser. |
| **`Resend request`** | Repeats the search request for the current title. |
| **`Log: ON` / `Log: OFF`** | Enables or disables file logging in the script folder. |
| **`Clear Log`** | Clears `sub_downloader.log`. |
| **`Auto-Update Subliminal on Launch`** | Enables or disables automatic Subliminal updates on launch. |
| **`Close`** | Closes the popup and cleans up temporary subtitle files. |

### Quick Reference

| Control / Area | Location | Primary role |
| :--- | :--- | :--- |
| `Title:` and `Search by title` | Top search bar | Enter a movie or episode title and start a provider search. |
| `Languages…` | Top search bar | Select multiple subtitle languages; preferences are saved in `config.json`. |
| Filter box | Above the table | Filter results by filename or formatted title. |
| Results table | Center | Inspect, check, and sort subtitle entries across six columns. |
| Temporary load | Action grid, top-left | Download checked rows to temporary files and load them into mpv. |
| Permanent save | Action grid, top-right | Save checked rows in the video's folder and load them into mpv. |
| Open webpage | Action grid, bottom-left | Open the selected subtitle's webpage. |
| Resend request | Action grid, bottom-right | Repeat the current search. |
| Log toggle and Clear Log | Bottom bar | Manage `sub_downloader.log`. |
| Auto-Update and Close | Bottom bar | Manage Subliminal updates and close the popup. |

## Subtitle Downloader How It Works

Subtitle Downloader coordinates the mpv Lua launcher (`main.lua`) with the PyQt6 application (`main.py`). It uses **Subliminal**, **GuessIt**, and **Babelfish** to identify media, search subtitle providers, and present relevant results.

### Launch Sequence and mpv On-Screen Confirmation

1. The configured shortcut in `input.conf` invokes the `open-subtitle-downloader` script binding. The default shortcut is `Ctrl+Z`.
2. Immediately before starting the Python process, `main.lua` displays **“Launching Subtitle Downloader”** in mpv's top-left on-screen display (OSD) for two seconds.
3. The Lua script reads the active media filename without its extension (`filename/no-ext`).
4. It resolves the video directory from `path`, falling back to `working-directory` when necessary.
5. It ensures that an IPC server pipe or socket is active, detects `python` or `py`, and launches `main.py` asynchronously with `--title`, `--ipc`, and `--video-dir` arguments.

### Automatic Title Detection and Search

- **Automatic title pre-fill:** When launched while media is active, the `Title:` field is populated from the media title. Dots and underscores are converted to spaces, and a search starts automatically.
- **Target parsing:** GuessIt parses the query into movie and/or episode targets.
- **Provider search:** Subliminal queries configured providers for the selected languages. Providers listed in the guide include `opensubtitles`, `podnapisi`, `tvsubtitles`, `shooter`, `legendastv`, `addic7ed`, and `subscenter`.
- **Relevance filtering:** Results are filtered by selected languages, TV season and episode numbers, and title relevance.
- **Deduplication and ordering:** Duplicate entries are removed, and results are ordered by language priority. Display titles can include parts, `SxxExx` episode identifiers, and release years.

### Interactive Column Sorting

Click a column header to sort in ascending or descending order. Repeated clicks toggle the sort direction.

| Column | Sorting behavior |
| :--- | :--- |
| **Language** | Alphabetical language order (`A → Z` or `Z → A`), while keeping each row's checkbox state with its entry. |
| **Provider** | Groups subtitles by provider source. |
| **File** | Sorts by release or subtitle filename, which helps compare source tags such as `BluRay` and `WEBRip`. |
| **Format** | Sorts by subtitle extension, such as `.srt`, `.ass`, or `.sub`. |
| **Parts** | Sorts by the number of subtitle parts. |
| **Title** | Sorts by the formatted title, episode, or year label. |

### Temporary and Permanent Subtitle Actions

**Temporary subtitles**

- Each checked, visible subtitle is downloaded to a temporary file in the system temporary directory.
- A `sub-add` command is sent to mpv over IPC so the subtitle is loaded immediately.
- Temporary subtitle files are deleted when the window closes or exits.

**Permanent subtitles**

- Each checked, visible subtitle is saved directly into the directory of the currently playing video, using the `--video-dir` value.
- The subtitle is loaded into mpv over IPC.
- The application reports the number of saved subtitles and the target folder.

The **Open subtitle’s webpage** action opens the selected subtitle's webpage in a browser. **Resend request** runs the current title search again.

### Logging, Updates, and Closing Behavior

- **Log ON:** `sub_downloader.log` is written exclusively in the script's own directory, not in video or TV-series folders.
- **Log OFF:** File logging is disabled, and `sub_downloader.log` is removed or not generated.
- **Dependency checks:** On startup, `main.py` verifies PyQt6 and Subliminal. It respects the **Auto-Update Subliminal on Launch** setting or prompts the user, and applies compatibility handling for Subliminal video objects.
- **Closing:** Clicking **Close** or closing the window cleans up temporary subtitle files and exits the popup without stopping video playback.

> **Important — Save location and log placement:** The permanent-save action places subtitle files in the active video's folder. Diagnostic logs, when enabled, remain in the script's folder and are not placed in movie or TV-series folders.

## Subtitle Downloader Usage

1. **Play media:** Open a movie or episode in mpv.
2. **Launch the downloader:** Press `Ctrl+Z`, or use the key configured in `input.conf` for `open-subtitle-downloader`.
3. **Confirm launch:** Check for the **“Launching Subtitle Downloader”** OSD message in the top-left of mpv. The popup should open with the detected title pre-filled and searched.
4. **Adjust the search (optional):** Click **Languages…** to choose languages, or edit the `Title:` field and click **Search by title**. Use **Resend request** to repeat the current search.
5. **Filter and sort:** Type in the filter box to narrow results by filename or title. Click column headers to sort.
6. **Choose subtitles:** Check the rows you want to use.
7. **Load or save:** Click **Temporary subtitles: load checked ones** to load temporary files, or **Permanent: save checked ones** to save the subtitles in the video's folder and load them into mpv.
8. **Manage logs and close:** Use **Log: ON/OFF** or **Clear Log** as needed, then click **Close**.

## Subtitle Downloader Installation

### Subtitle Downloader Prerequisites

- **mpv:** Installed and configured.
- **Python 3:** Installed, with either `python` or `py` available from the command line.
- **Python packages:** On first run, the application checks for `PyQt6`, `subliminal`, `guessit`, and `babelfish` and handles their installation or update according to its prompts and settings.

### Subtitle Downloader Install the Script Files

Both `main.lua` and `main.py` must be kept together in the same directory.

There are two supported folder layouts inside the active mpv configuration directory:

**Option A — Dedicated subfolder (recommended)**

Create `sub_downloader` inside the `scripts` directory and place both files there:

```text
<mpv-config>/
├── input.conf
└── scripts/
    └── sub_downloader/
        ├── main.lua
        └── main.py
```

This layout allows mpv to load `scripts/sub_downloader/main.lua` and keeps `config.json` and `sub_downloader.log` isolated in the program's folder.

**Option B — Root scripts folder**

Place `main.lua` and `main.py` directly inside `<mpv-config>/scripts/`. If another script already uses the filename `main.lua`, rename this script's Lua file and keep `main.py` alongside it.

### Subtitle Downloader Configuration Directory Locations

The following are the recommended target directories for the dedicated-subfolder layout:

| Platform / setup | Target directory | Notes |
| :--- | :--- | :--- |
| **Windows — Portable** | `<MPV_Install_Folder>\portable_config\scripts\sub_downloader\` | Used when `mpv.exe` runs alongside a `portable_config` folder. This takes priority over AppData. |
| **Windows — Standard / AppData** | `%APPDATA%\mpv\scripts\sub_downloader\` | Typically expands to `C:\Users\<User>\AppData\Roaming\mpv\scripts\sub_downloader\`. |
| **Windows — mpv.net** | `%APPDATA%\mpv.net\scripts\sub_downloader\` | Default scripts path for mpv.net on Windows. |
| **macOS — Default user config** | `~/.config/mpv/scripts/sub_downloader/` | Typically under `/Users/<User>/.config/mpv/scripts/sub_downloader/`. Create the directory if it does not exist. |
| **Linux — Default user config** | `~/.config/mpv/scripts/sub_downloader/` | Typically under `/home/<user>/.config/mpv/scripts/sub_downloader/`, or under `$XDG_CONFIG_HOME/mpv/`. |

### Subtitle Downloader Configure the Shortcut

Open or create `input.conf` in the root of the active mpv configuration directory. Add the default shortcut binding:

```conf
Ctrl+z script-binding open-subtitle-downloader
```

You can replace `Ctrl+z` with another shortcut, provided the binding name remains `open-subtitle-downloader`.

### Subtitle Downloader First Run

1. Start mpv and play media.
2. Press `Ctrl+Z` (or your configured shortcut).
3. On first launch, `main.py` checks `PyQt6`, `subliminal`, `guessit`, and `babelfish`, prompting or updating as configured.
4. The application creates `config.json` in the same directory as `main.lua` and `main.py`.

---

# 3. Watch History and Bookmarks

## Watch History and Bookmarks Overview and Runtime Behavior

**MPV Watch History & Bookmarks** is a companion extension and graphical library manager for **mpv** and **mpv.net**. It combines a lightweight background Lua script with a native Python **Tkinter** interface to provide a visual watch history and bookmark browser.

### Automatic History Tracking

When a local video or an HTTP/HTTPS web stream is loaded or closed in mpv, the background Lua script records the media title, full path or URL, and playback timestamp in `history.json`.

- Missing local files are automatically removed from the history list when the GUI starts.
- The maximum history length is controlled by `config.json`.

### Playback Through the Active mpv Instance

When the GUI is opened from inside mpv, the player passes its active PID-based IPC pipe or socket path to `gui.py`. Selecting a history item, user bookmark, or chapter loads the media in the existing mpv window and seeks to the saved timestamp.

### Timeline Integration

Saved bookmarks and detected or enforced chapters are synchronized with mpv's `chapter-list` property. Their visual markers can therefore appear directly on mpv's on-screen progress bar.

### Independent Bookmark Persistence

Bookmarks and chapter groups are stored in `bookmarks.json`. They remain preserved even if the underlying media file is moved, renamed, or temporarily unavailable on an external drive.

## Watch History and Bookmarks Controls and Feature Reference

### Global Top Bar Controls

| Control | States / behavior | Function |
| :--- | :--- | :--- |
| **Log ON / Log OFF** | Green = ON; Red = OFF | Enables or disables debug logging to `watch_history_debug.log`. Turning logging OFF automatically deletes an existing log file. |
| **Show Markers** | Checked / Unchecked | Toggles whether saved bookmarks are displayed as chapter markers on mpv's timeline progress bar. |
| **Cross-Source ON / OFF** | Green = ON; Red = OFF | When enabled, allows playback and chapter matching across differently named releases of the same show or episode. For example, it can match `S01E01` with `Season 1 Episode 1` in a directory tree. |

### History Tab Functions

| Feature / button | Action and behavior |
| :--- | :--- |
| **Search Bar** | Filters history entries in real time across cleaned titles, raw titles, and full file paths. |
| **Sortable Columns** | Click **Media Title**, **Timestamp**, **Clean Filename**, or **Full File Path** to toggle ascending or descending sort order. |
| **Reset Sort** | Restores the table to its default chronological playback order. |
| **Delete Selected** | Removes all highlighted rows from `history.json`. Supports `Ctrl+Click` and `Shift+Click` multi-selection. |
| **Delete All History** | Prompts for confirmation, then clears all entries in `history.json`. |

### Bookmarks Tab Functions

| Feature / button | Action and behavior |
| :--- | :--- |
| **Hierarchical Treeview** | Groups entries by media file. Click the expand arrow (`#0`) to view individual user bookmarks and embedded chapter lists beneath each title. |
| **Auto-Detect: Enabled / Disabled** | Enables or disables automatic detection of embedded video chapters. The setting is stored as `auto_detect_chapters` in `config.json`. |
| **Detect Video Chapters** | Scans the currently playing video in mpv for embedded chapters and saves them as an expandable chapter group in `bookmarks.json`. |
| **Force Cross-Source Chapters** | Applies the chapters or timestamp from the selected bookmark entry to the currently playing video. The program asks before overwriting existing chapters and saves the mapping. |
| **Inline Rename** | Double-click the **Bookmark / Chapter Name** column on a bookmark or chapter row to rename it. |
| **Delete Selected / Delete All** | Deletes selected parent media groups, individual child bookmarks or chapters, or the entire bookmarks database. |

## Watch History and Bookmarks Installation

### Watch History and Bookmarks Prerequisites

- **mpv or mpv.net:** Installed on Windows, Linux, or macOS.
- **Python 3:** Installed and available in the system `PATH`.
- **Tkinter:** The GUI framework used by the program. It is included with standard Python installations and does not require a separate package installation in the setup described by the guide.

### Watch History and Bookmarks Install the Script Files

1. Locate the active mpv configuration directory:
   - **Portable installation:** Open `mpv/portable_config/`.
   - **Standard Windows installation:** Open `%APPDATA%\mpv\`.
   - **Linux or macOS:** Open `~/.config/mpv/`.
2. Inside the configuration directory, create a `scripts/` folder if it does not already exist.
3. Create a folder named `watch_history` inside `scripts/`.
4. Place `main.lua` and `gui.py` inside `watch_history/`.

The resulting structure should look like this:

```text
mpv_config_folder/
├── input.conf
└── scripts/
    └── watch_history/
        ├── main.lua
        └── gui.py
```

### Watch History and Bookmarks Configure the Shortcuts

Open or create `input.conf` in the root of the mpv configuration directory and add:

```conf
h script-binding watch_history/toggle-watch-history
b script-binding watch_history/add-bookmark
```

### Watch History and Bookmarks Verify the Installation

1. Launch mpv and play a video.
2. Press `h`.
3. The mpv OSD should display **“Opening History...”**, and the **MPV Watch History & Bookmarks** window should appear.

## Watch History and Bookmarks Usage

### Watch History and Bookmarks Inside mpv

| Shortcut | Command | Result |
| :--- | :--- | :--- |
| `h` | `toggle-watch-history` | Displays **“Opening History...”** on the mpv OSD and opens the Watch History & Bookmarks GUI connected to the active player. |
| `b` | `add-bookmark` | Saves the current playback timestamp to `bookmarks.json`, displays **“Bookmarked Current Timestamp: MM:SS”** on the OSD, and updates the timeline markers. |

### Watch History and Bookmarks Inside the GUI

- **Resume playback or jump to a bookmark:** Double-click any row, or select it and press `Enter`, in either the History or Bookmarks tab. The media loads into the active mpv window and seeks to the saved timestamp.
- **Edit a bookmark or chapter name:** In the Bookmarks tab, double-click the text in the **Bookmark / Chapter Name** column, enter a new title, and click **Save**.
- **Transfer chapters across different video files:** Select a saved chapter group or bookmark entry, open the target episode in mpv, and click **Force Cross-Source Chapters** to apply those timestamps to the active video.
- **GUI keyboard shortcuts:** Press `Enter` to play the selected item, `Delete` to remove selected rows, and `Escape` to close the GUI window.

---

# 4. Input Editor

## Input Editor Overview

The **mpv Input Editor** is a PyQt6 desktop keybinding manager for mpv. It displays existing `input.conf` entries alongside mpv's built-in default controls in a table. You can edit descriptions, commands, parameters, and shortcuts, or delete default bindings, while preserving changes across launches.

## Input Editor Core Features

| Feature | Description |
| :--- | :--- |
| **Built-in defaults editing and deletion** | Edit a default control's name or description, command, dynamic parameters, or input shortcut. Default rows can also be deleted so they remain removed or ignored without adding blank lines to `input.conf`. |
| **Interactive Learn Input** | Double-click a shortcut cell to capture key combinations (`Ctrl`, `Alt`, `Shift`, and `Meta`), mouse buttons, and scroll-wheel actions in mpv syntax. |
| **Persistent unbinding** | Clearing a shortcut and confirming saves `None` in `input.conf`, keeping the command unbound across restarts. |
| **Dual-column search** | Filter independently by Name / Description or Input Shortcut, or combine both filters. |
| **Conflict and missing detection** | Duplicate shortcuts are marked with an orange right-edge indicator. Empty or `None` shortcuts are marked with a red indicator. |
| **Sort Duplicates filter** | Groups duplicate shortcuts and duplicate command-plus-parameter entries while hiding unique rows. |
| **General and Custom Input Profiles modes** | Edit the main `input.conf` in General Mode or use isolated custom `.conf` files in Custom Input Profiles mode. |
| **Clipboard paste import** | Paste one or more raw `input.conf` lines from the clipboard; the editor parses and saves them automatically. |
| **Context-aware parameters** | Uses a numeric spin box for `seek` seconds and a text input for other command arguments. |
| **Recursion-safe auto-save and PID sync** | Automatically saves changes without recursion loops, preserves `#menu:` tags, and closes automatically when launched from mpv with `--mpv-pid`. |

## Input Editor System Behavior and Persistence

### Automatic File Discovery

The editor searches for `input.conf` in the following order:

1. Two directories above the script folder.
2. The script folder itself.
3. `~/.config/mpv/input.conf`.
4. `%APPDATA%/mpv/input.conf`.

The file is created on the first save if it does not already exist.

### Editing Built-in Defaults

In **General Mode**, built-in mpv defaults appear alongside the bindings already present in `input.conf`. When you change a default control's description, command, parameters, or shortcut, the editor promotes that binding into `input.conf` so the change persists across launches.

### Deleting Controls and Avoiding Blank Lines

- Deleting a row removes its line from the saved file without leaving empty lines.
- When a built-in default key is deleted in General Mode, the editor writes a line in this form:

  ```conf
  <KEY> ignore # [Deleted Default]
  ```

- This keeps the key disabled when mpv is relaunched. The editor hides the marker row from its displayed list.

### Unbound Command Behavior (`None`)

After clicking **Clear** in Learn Input, click **Confirm** to save `None` as the shortcut token. This prevents mpv from triggering that command on launch. When the editor is reopened, entries with `None` are displayed as blank shortcut cells.

### Menu Metadata Protection (`#menu:`)

Existing `#menu:` directives on lines are preserved when descriptions or bindings are updated.

### Reloading Changes in mpv

The editor writes changes to disk immediately, but an already-open mpv window only loads `input.conf` at startup. To test updated or deleted bindings, relaunch mpv or open a new instance.

## Input Editor Installation

### Input Editor Prerequisites

- **mpv:** A Windows, macOS, or Linux build using `portable_config` or a standard mpv configuration directory.
- **Python 3.1.x+:** Installed and available through the system `PATH`.
- **PyQt6:** The editor can offer to install the library on first launch, or it can be installed manually:

  ```bash
  pip install PyQt6
  ```

### Input Editor Folder Placement

Create the `input editor` folder inside the `scripts/` directory of the active mpv configuration folder.

| Platform / setup | Script directory | `input.conf` location |
| :--- | :--- | :--- |
| **Windows — Portable** | `<MPV Folder>\portable_config\scripts\input editor\` | `<MPV Folder>\portable_config\input.conf` |
| **Windows — Default / User** | `%APPDATA%\mpv\scripts\input editor\` | `%APPDATA%\mpv\input.conf` |
| **macOS — Default / User** | `~/.config/mpv/scripts/input editor/` | `~/.config/mpv/input.conf` |
| **Linux — Default / XDG** | `~/.config/mpv/scripts/input editor/` | `~/.config/mpv/input.conf` |
| **Linux — Flatpak** | `~/.var/app/io.mpv.Mpv/config/mpv/scripts/input editor/` | `~/.var/app/io.mpv.Mpv/config/mpv/input.conf` |

### Input Editor Configure a Shortcut

Open or create `input.conf` in the configuration root. The manual lists these launch bindings:

```conf
Ctrl+i script-message open-input-editor
F10 script-binding input_editor/open
```

You can use the shortcut or script-binding arrangement configured for your installation. For the script-binding form, the folder name `input editor` is represented with underscores as `input_editor`.

For direct or diagnostic launch, run `main.py` with Python. On Windows, you can also run `launch_editor.bat`.

## Input Editor Usage

1. **Edit a built-in control:** Select a row and edit its Name / Description (Column 0), Input Shortcut (Column 1), Command (Column 2), or Dynamic Parameters (Column 3). Changes are saved automatically.
2. **Bind or clear a shortcut:** Double-click Column 1 to open **Learn Input**. Press a key, mouse button, or scroll-wheel action and click **Confirm**. To unbind the command, click **Clear**, then **Confirm**; the shortcut is saved as `None`.
3. **View command documentation:** Click the `?` button in Column 4 to open the built-in command documentation.
4. **Search and filter:** Use **Name / Description Search** and **Input Shortcut Search** independently or together. Clear both fields to show all entries.
5. **Find and resolve duplicates:** Click **Sort Duplicates** to isolate conflicting shortcuts or actions. Click **Show All Items** to restore the full list.
6. **Add, paste, or delete rows:** Use **+ Add Shortcut** to add a row, **Paste New Shortcut** to import clipboard lines, or select rows and click **- Delete Selected**. You can also press `Delete` to remove selected rows.
7. **Use custom profiles and settings:** Switch to **Custom Input Profiles** mode and click **New Profile** to create separate `.conf` files. Click **Settings** to configure logging and Learn Input.

---

# 5. Shared Configuration Notes

- **Use the active mpv configuration directory:** Install `modernui.lua`, companion scripts, fonts, and configuration files in the configuration directory actually used by the mpv or mpv.net instance you launch. Portable and standard installations may use different roots.
- **Keep each program's files in its documented location:** The Modern UI uses `scripts/modernui.lua`; Watch History uses `scripts/watch_history/main.lua` and `gui.py`; Subtitle Downloader keeps `main.lua` and `main.py` together in its documented script folder; and Input Editor uses its `input editor` script folder.
- **Keep optional integrations separate:** The Modern UI does not bundle or automatically install Subtitle Downloader, Input Editor, Watch History, `thumbfast.lua`, `ffprobe`, Download Stream, or Stats components. Install and configure each separately when needed.
- **Disable the standard OSC for the Modern UI:** Add `osc=no` to the active `mpv.conf` so the built-in controller does not overlap the custom interface.
- **Combine the key bindings in one `input.conf`:** The shortcut examples for the companion utilities are entries to add to the same active configuration file. Do not replace the entire file if it already contains other bindings. The Modern UI installation described here does not require an `input.conf` shortcut.
- **Check for shortcut conflicts:** If you change the default shortcuts, choose keys that are not already assigned to another command in your mpv configuration.
- **Restart mpv when required:** Input Editor changes to `input.conf` are saved immediately, but the running mpv instance must be restarted to load updated bindings. Restart the player after installing or changing Lua scripts, fonts, or `mpv.conf` settings as described in the relevant section.




## 6. Pictures/images
How the media player looks+playlist
<img width="2213" height="1245" alt="mpvnet_IedDMrcZg5" src="https://github.com/user-attachments/assets/8e4d7e0f-9af3-4af8-9d56-f2eabe3ba74b" />

Settings menu
<img width="1658" height="1112" alt="mpvnet_lpVlvTsIvo" src="https://github.com/user-attachments/assets/561f8085-4ebf-46b5-84f6-255b316c34ed" />

Subtitle menu
<img width="1016" height="503" alt="mpvnet_DEDGs8E1x0" src="https://github.com/user-attachments/assets/b7b288a8-ed89-4394-9025-5f8be2e02fac" />

Audio menu
<img width="1066" height="801" alt="mpvnet_OQCZZ1YNKO" src="https://github.com/user-attachments/assets/4e5b67aa-b700-45b0-80b9-529e324772bd" />

=========================================================================

Python based addon programs:

Input editor

<img width="2364" height="1300" alt="python_RGISW3IQaz" src="https://github.com/user-attachments/assets/2ad3d121-fc64-4782-bba0-0a4536c74079" />


History and bookmarks manager

<img width="2304" height="1264" alt="python_U3dGZvlkkY" src="https://github.com/user-attachments/assets/225301bc-f8db-4a56-8b11-1d5b431972d7" />


Subtitle downloader and language selection

<img width="2269" height="1106" alt="mpvnet_VhIrnVaMjy" src="https://github.com/user-attachments/assets/1ac5d012-897d-4efa-83ae-715ff15e77be" />


