# MPV-Modern
A feature-rich and customizable media player based on MPV that aims to give more features and UI for MPV player.

SUBTITLE DOWNLOADER
Description, Functions, Behavior, Usage Instructions & Installation Guide

1. Description — How Subtitle Downloader Looks
Subtitle Downloader is a standalone, utility-style desktop popup window built with PyQt6 and launched from the MPV media player via a Lua script (main.lua) and a Python application (main.py). Designed around a classic, functional desktop utility aesthetic, it avoids visual clutter and animations in favor of fast search, clear tabular data, and direct playback integration.
Overall Window Layout
•	Window Title & Shape: A rectangular desktop popup window titled “Subtitle Downloader” sized cleanly for multi-column inspection.
•	Vertical Structure: Organized into four stacked regions from top to bottom: a compact search bar, a live filter bar paired with a primary results table, a symmetrical 2×2 action button grid, and a bottom utility bar.
•	Visual Tone: Minimalistic, data-focused, and responsive, prioritizing quick access to subtitle files without interrupting media playback.
Search Area & Language Controls
•	Title Field: An input box labeled “Title:” where the user types or refines a movie or episode name (or presses Enter to search immediately).
•	Languages… Button: Opens a multi-select language dialog with a search filter, Select All, Clear All, and Save Language Preferences so users can choose one or more target languages.
•	Search by title Button: Submits the search query for the currently selected languages and populates the results table.
Filter Bar & Results Table
•	Live Results Filter: A filter input above the table that narrows displayed rows dynamically by matching text in the File or Title columns.
•	Table Columns: A scrollable six-column table featuring Language (with row checkboxes for batch actions), Provider, File, Format, Parts, and Title.
•	Row Representation: Each row corresponds to a candidate subtitle entry—displaying language name, source provider, release/subtitle filename, file format (such as .srt, .ass, or .sub), part count (typically 1), and a formatted title.
Action Buttons (2×2 Grid) & Bottom Utility Bar
•	Temporary subtitles: load checked ones: Downloads checked, visible subtitles to temporary files and loads them into the active MPV session.
•	Permanent: save checked ones: Downloads checked, visible subtitles directly into the same folder as the currently playing video file and loads them into MPV.
•	Open subtitle’s webpage: Opens the selected subtitle row’s source webpage in the default web browser.
•	Resend request: Re-runs the search request for the current title.
•	Bottom Utility Controls: Includes the Log: ON / Log: OFF toggle button, a Clear Log button, an Auto-Update Subliminal on Launch checkbox, and a Close button to exit the popup.
Quick Reference: Interface Controls
Control / Area	Section	Primary Role
Title: & Search by title	Top Search Bar	Enter movie/episode title and trigger provider search.
Languages…	Top Search Bar	Pick multiple subtitle languages; saved in config.json.
Filter box	Above Table	Filter fetched rows live by filename or formatted title.
Results Table (6 columns)	Center Table	Inspect, check, and sort subtitles across all columns.
Temporary subtitles: load checked ones	Action Grid (Row 0, Col 0)	Download checked rows to temp files and load into MPV.
Permanent: save checked ones	Action Grid (Row 0, Col 1)	Save checked rows into the video's folder and load into MPV.
Open subtitle’s webpage	Action Grid (Row 1, Col 0)	Launch the selected subtitle's webpage in a browser.
Resend request	Action Grid (Row 1, Col 1)	Repeat the search query for the current title.
Log: ON/OFF & Clear Log	Bottom Bar	Toggle script-folder file logging or clear sub_downloader.log.
Auto-Update & Close	Bottom Bar	Toggle automatic Subliminal updates; close window & clean temp files.

2. Functions & Behavior — How Subtitle Downloader Works
Subtitle Downloader coordinates an MPV Lua launcher (main.lua) with a PyQt6 desktop application (main.py) using Subliminal, GuessIt, and Babelfish to search, filter, load, and save subtitle files seamlessly.
Launch Sequence & MPV On-Screen Confirmation
•	Shortcut Trigger via input.conf: The user invokes the open-subtitle-downloader script binding from input.conf (default shortcut: Ctrl+z).
•	Immediate Top-Left OSD Message: main.lua triggers mp.osd_message("Launching Subtitle Downloader", 2) immediately before spawning the Python process, providing clear visual confirmation in MPV’s top-left corner.
•	Context & IPC Handshake: main.lua reads the active filename without extension (filename/no-ext), resolves the local video file’s directory from path (falling back to working-directory when needed), ensures an IPC server pipe/socket is active, detects python or py, and launches main.py asynchronously with --title, --ipc, and --video-dir.
Search, Automatic Title Detection & Relevance Filtering
•	Automatic Title Pre-Fill: When launched from MPV with an active media title, the Title: box is populated with dots and underscores converted to spaces and immediately runs a search.
•	Multi-Provider Search & Target Parsing: GuessIt parses the query into Movie and/or Episode targets, and Subliminal queries configured providers (such as opensubtitles, podnapisi, tvsubtitles, shooter, legendastv, addic7ed, and subscenter) for the languages selected in config.json.
•	Relevance & Deduplication: Duplicate entries are removed, results are filtered to match selected languages, TV season/episode numbers, and title relevance, and results are ordered by language priority while formatting readable titles (including parts, SxxExx, and year).
Interactive Column Sorting
Clicking any column header in the results table sorts entries in ascending or descending order across repeated clicks:
•	Language: Sorts rows alphabetically by language name (A → Z or Z → A) alongside the row check state.
•	Provider: Groups subtitles by provider source so users can compare or favor specific providers.
•	File: Sorts by release/subtitle filename to match video source tags (such as BluRay, WEBRip, or encode details).
•	Format: Sorts by subtitle extension (.srt, .ass, .sub).
•	Parts: Sorts by part count so single-part or multi-part subtitles are easy to spot.
•	Title: Sorts by the formatted title/episode/year label to prevent title or edition mismatches.
Temporary vs. Permanent Subtitle Actions
•	Temporary subtitles: load checked ones: Downloads each checked, visible subtitle to a temporary file in the system temp directory, sends a sub-add command to MPV over IPC so playback uses it immediately, and deletes those temporary files when the window closes or exits.
•	Permanent: save checked ones: Saves each checked, visible subtitle directly into the same folder as the currently playing video file (--video-dir), loads it into MPV via IPC, and reports the saved count and target folder.
•	Open subtitle’s webpage & Resend request: Opens the selected subtitle’s webpage in a browser or re-sends the search query for the current title.
Logging Behavior, Auto-Updates & Window Closing
•	Strict Log Placement & Toggle: When Log: ON is active, sub_downloader.log is written exclusively in the script’s own directory—never inside video folders. When Log: OFF is active, file logging is disabled and sub_downloader.log is removed/not generated.
•	Pre-Flight Dependency Checks: On startup, main.py verifies PyQt6 and Subliminal (respecting Auto-Update Subliminal on Launch or prompting the user) and applies compatibility handling for Subliminal video objects.
•	Closing Behavior: Clicking Close (or closing the window) cleans up temporary subtitle files and exits the popup without stopping video playback.
Key Behavior Guarantee — Permanent Save Folder & Logging Hygiene
“Permanent: save checked ones” saves subtitle files directly into the active video file’s folder rather than a separate default subtitle folder. Likewise, diagnostic logs (when Log: ON) stay strictly in the script’s own folder and never appear inside movie or TV series folders.

3. Use Instructions
•	Step 1 — Play Media in MPV: Open your movie or episode in MPV.
•	Step 2 — Launch Subtitle Downloader: Press Ctrl+Z (or your configured keybinding in input.conf bound to open-subtitle-downloader).
•	Step 3 — Confirm Launch & Review Title: Verify that “Launching Subtitle Downloader” appears in the top-left of MPV, then wait for the popup window to open with the detected title pre-filled and searched.
•	Step 4 — Adjust Languages or Query (Optional): Click Languages… to pick target languages, or edit Title: and click Search by title (or Resend request to retry).
•	Step 5 — Filter & Sort Results: Type in the filter box to narrow rows by filename or title, and click column headers to sort ascending or descending.
•	Step 6 — Load Temporarily or Save Permanently: Check the boxes next to desired rows and click “Temporary subtitles: load checked ones” to test/load temporarily, or “Permanent: save checked ones” to save directly into the video’s folder and load into MPV.
•	Step 7 — Manage Logs & Close: Use Log: ON/OFF or Clear Log as needed, or click Close when finished.
4. Installation
•	1. Install Prerequisites: Install MPV and Python 3, ensuring python or py is accessible from the command line.
•	2. Choose Your MPV Configuration Folder & Install Script Files: Both main.lua and main.py must always be kept together in the same folder. Because MPV only auto-loads .lua files placed directly inside its scripts/ directory—or inside a subfolder containing a main.lua entry point—you have two supported folder structures inside your active MPV configuration directory:
•	Option A — Dedicated Subfolder (Recommended): Create a subfolder named sub_downloader inside MPV’s scripts directory (e.g., <mpv-config>/scripts/sub_downloader/) and place both main.lua and main.py inside it. MPV automatically loads scripts/<folder>/main.lua, while keeping config.json and sub_downloader.log neatly isolated from other scripts.
•	Option B — Root Scripts Folder: Place both main.lua and main.py directly inside <mpv-config>/scripts/. (Note: If placed directly in scripts/, rename main.lua if another script already uses that filename, and keep main.py right alongside it.)

Locate your active <mpv-config> directory according to your operating system and installation type:
• Platform / Setup Type	Recommended Target Directory	Notes

• Windows (Portable / portable_config)	<MPV_Install_Folder>\portable_config\scripts\sub_downloader\	Used when mpv.exe runs alongside a portable_config folder (takes priority over AppData).

• Windows (Standard / AppData)	%APPDATA%\mpv\scripts\sub_downloader\	Typically C:\Users\<User>\AppData\Roaming\mpv\scripts\sub_downloader\.

• Windows (mpv.net)	%APPDATA%\mpv.net\scripts\sub_downloader\	Default scripts path for mpv.net installations on Windows.

• macOS (Default User Config)	~/.config/mpv/scripts/sub_downloader/	Expands to /Users/<User>/.config/mpv/scripts/sub_downloader/ (create if missing).

• Linux (Default User Config)	~/.config/mpv/scripts/sub_downloader/	Expands to /home/<user>/.config/mpv/scripts/sub_downloader/ (or $XDG_CONFIG_HOME/mpv/...).
		

3. Configure Shortcut in input.conf: Open (or create) input.conf inside the same <mpv-config> root directory (for example, portable_config\input.conf, %APPDATA%\mpv\input.conf, or ~/.config/mpv/input.conf) and add your shortcut binding: **Ctrl+z script-binding open-subtitle-downloader**

4. First-Run Dependency & Config Setup: Start playback in MPV and press Ctrl+Z. On first run, main.py verifies PyQt6, subliminal, guessit, and babelfish (prompting or auto-updating as configured) and creates config.json inside the same folder as main.lua and main.py.


## **mpv Input Editor —  Manual**

Program Overview, Default Controls Editing, Persistence Rules, Usage & Setup

### 1. Description
The mpv Input Editor is a PyQt6 desktop keybinding manager for mpv media player. It displays both your existing input.conf entries and mpv's built-in default controls in a table, letting you edit descriptions, commands, parameters, and shortcuts—or delete default bindings—with non-destructive persistence.


### 2. Core Functions & Capabilities
Feature	Description

• Built-In Defaults Editing & Deletion	Edit any default control's Name/Description, Command, Dynamic Parameters, or Input Shortcut, or delete default rows so they stay removed/ignored without blank lines in input.conf.

• Interactive Learn Input	Double-click any shortcut cell to capture key combinations (Ctrl/Alt/Shift/Meta), mouse buttons, and scroll wheel actions in mpv syntax.

• Persistent Unbinding	Clearing a shortcut saves 'None' in input.conf so the binding remains unbound across restarts until rebound.

• Dual-Column Search	Filter independently by Name/Description or by Input Shortcut, or combine both filters at once.

• Conflict & Missing Detection	Marks duplicate shortcuts with an orange right-edge indicator and empty/'None' shortcuts with a red indicator.

• Sort Duplicates Filter	Toggle to group duplicate shortcuts and duplicate command+parameter entries while hiding unique rows.

• General & Profile Modes	Edit mpv's input.conf in General Mode or switch between isolated custom .conf files in Custom Input Profiles mode.

• Clipboard Paste Import	Paste one or multiple raw input.conf lines from the clipboard with automatic parsing and saving.

• Context-Aware Parameters	Uses a numeric spinbox for 'seek' seconds and a text input for other command arguments.

• Recursion-Safe Auto-Save & PID Sync	Saves changes automatically without recursion loops while preserving #menu: tags, and closes automatically when launched from mpv via --mpv-pid.


### 3. System Behavior & Persistence Rules

•	Automatic File Discovery: Searches for input.conf in order: (1) two directories above the script folder, (2) the script folder itself, (3) ~/.config/mpv/input.conf, and (4) %APPDATA%/mpv/input.conf, creating the file on first save if needed.

•	Editing Built-In Defaults: In General Mode, built-in mpv defaults appear alongside your input.conf bindings. Changing a default control's description, command, parameters, or shortcut promotes that binding into input.conf so your changes persist across launches.

•	Deleting Controls & Avoiding Blank Lines: Deleting a row removes its line from the saved file without leaving empty lines. When you delete a built-in default key in General Mode, the editor writes '<KEY> ignore # [Deleted Default]' so mpv keeps the key disabled on relaunch and hides the marker row from the editor.

•	Unbound Command Behavior ('None'): Confirming after clicking 'Clear' in Learn Input writes 'None' as the shortcut token so mpv does not trigger that command on launch; reopening the editor shows 'None' entries as blank shortcut cells.

•	Menu Metadata Protection (#menu:): Existing #menu: directives on lines are preserved when updating descriptions or bindings.

•	Reloading in mpv: Auto-save writes immediately to disk, but an already-open mpv window only loads input.conf on startup—relaunch mpv (or open a new instance) to test updated or deleted bindings.


### 4. Installation & Setup Instructions

4.1 Prerequisites

• mpv Media Player: Windows, macOS, or Linux build using portable_config or a standard mpv configuration directory.

• Python 3.8+: Installed and available on your system PATH.

• PyQt6 Library: Installed automatically on first launch if confirmed, or via 'pip install PyQt6'.

4.2 Folder Placement

• Platform / Setup Type	mpv Configuration & Scripts Path	Target input.conf Location

• Windows (Portable)	<MPV Folder>\portable_config\scripts\input editor\	<MPV Folder>\portable_config\input.conf

• Windows (Default / User)	%APPDATA%\mpv\scripts\input editor\	%APPDATA%\mpv\input.conf

• macOS (Default / User)	~/.config/mpv/scripts/input editor/	~/.config/mpv/input.conf

• Linux (Default / XDG)	~/.config/mpv/scripts/input editor/	~/.config/mpv/input.conf

• Linux (Flatpak)	~/.var/app/io.mpv.Mpv/config/mpv/scripts/input editor/	~/.var/app/io.mpv.Mpv/config/mpv/input.conf

4.3 Binding a Shortcut to Open the Editor Inside mpv
•	Script Message: Add 'Ctrl+i script-message open-input-editor' (or another key) to input.conf.

•	Script Binding: Add 'F10 script-binding input_editor/open' to input.conf (matching your folder name with underscores for spaces).

•	Direct / Diagnostic Launch: Run main.py with Python or run launch_editor.bat on Windows for troubleshooting.


### 5. Step-by-Step Usage Instructions

1. Editing Built-In Default Controls: Select any default row and edit its Name/Description (Column 0), Command (Column 2), Dynamic Parameters (Column 3), or Input Shortcut (Column 1). Changes auto-save and persist across editor and mpv restarts.

2. Binding or Clearing a Shortcut: Double-click Column 1 to open Learn Input, press a key/mouse/wheel input and click 'Confirm', or click 'Clear' then 'Confirm' to set it to 'None'.

3. Viewing Command Docs: Click '?' in Column 4 to view built-in command documentation.

4. Searching & Filtering: Use 'Name/Description Search' and 'Input Shortcut Search' to narrow down rows; clear both boxes to view all entries.

5. Finding & Resolving Duplicates: Click 'Sort Duplicates' to isolate conflicting shortcuts or actions, then click 'Show All Items' to restore the full list.

6. Adding, Pasting, or Deleting Rows: Use '+ Add Shortcut' to add a row, '📋 Paste New Shortcut' to paste lines from the clipboard, or select rows and click '- Delete Selected' (or press Delete) to remove them without blank lines.

7. Using Custom Profiles & Settings: Switch Mode to 'Custom Input Profiles' and click 'New Profile' for separate .conf files, or click 'Settings ⚙' to toggle logging and Learn Input.

## Pictures/images:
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


