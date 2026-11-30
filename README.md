# MPV-Modern
A feature-rich and customizable media player based on MPV that aims to give more features and UI for MPV player.

=========================================================================

**mpv Input Editor —  Manual**

Program Overview, Default Controls Editing, Persistence Rules, Usage & Setup

1. Program Description
The mpv Input Editor is a PyQt6 desktop keybinding manager for mpv media player. It displays both your existing input.conf entries and mpv's built-in default controls in a table, letting you edit descriptions, commands, parameters, and shortcuts—or delete default bindings—with non-destructive persistence.


2. Core Functions & Capabilities
Feature	Description
Built-In Defaults Editing & Deletion	Edit any default control's Name/Description, Command, Dynamic Parameters, or Input Shortcut, or delete default rows so they stay removed/ignored without blank lines in input.conf.
Interactive Learn Input	Double-click any shortcut cell to capture key combinations (Ctrl/Alt/Shift/Meta), mouse buttons, and scroll wheel actions in mpv syntax.
Persistent Unbinding	Clearing a shortcut saves 'None' in input.conf so the binding remains unbound across restarts until rebound.
Dual-Column Search	Filter independently by Name/Description or by Input Shortcut, or combine both filters at once.
Conflict & Missing Detection	Marks duplicate shortcuts with an orange right-edge indicator and empty/'None' shortcuts with a red indicator.
Sort Duplicates Filter	Toggle to group duplicate shortcuts and duplicate command+parameter entries while hiding unique rows.
General & Profile Modes	Edit mpv's input.conf in General Mode or switch between isolated custom .conf files in Custom Input Profiles mode.
Clipboard Paste Import	Paste one or multiple raw input.conf lines from the clipboard with automatic parsing and saving.
Context-Aware Parameters	Uses a numeric spinbox for 'seek' seconds and a text input for other command arguments.
Recursion-Safe Auto-Save & PID Sync	Saves changes automatically without recursion loops while preserving #menu: tags, and closes automatically when launched from mpv via --mpv-pid.


3. System Behavior & Persistence Rules
•	Automatic File Discovery: Searches for input.conf in order: (1) two directories above the script folder, (2) the script folder itself, (3) ~/.config/mpv/input.conf, and (4) %APPDATA%/mpv/input.conf, creating the file on first save if needed.
•	Editing Built-In Defaults: In General Mode, built-in mpv defaults appear alongside your input.conf bindings. Changing a default control's description, command, parameters, or shortcut promotes that binding into input.conf so your changes persist across launches.
•	Deleting Controls & Avoiding Blank Lines: Deleting a row removes its line from the saved file without leaving empty lines. When you delete a built-in default key in General Mode, the editor writes '<KEY> ignore # [Deleted Default]' so mpv keeps the key disabled on relaunch and hides the marker row from the editor.
•	Unbound Command Behavior ('None'): Confirming after clicking 'Clear' in Learn Input writes 'None' as the shortcut token so mpv does not trigger that command on launch; reopening the editor shows 'None' entries as blank shortcut cells.
•	Menu Metadata Protection (#menu:): Existing #menu: directives on lines are preserved when updating descriptions or bindings.
•	Reloading in mpv: Auto-save writes immediately to disk, but an already-open mpv window only loads input.conf on startup—relaunch mpv (or open a new instance) to test updated or deleted bindings.


4. Installation & Setup Instructions

4.1 Prerequisites
•	mpv Media Player: Windows, macOS, or Linux build using portable_config or a standard mpv configuration directory.
•	Python 3.8+: Installed and available on your system PATH.
•	PyQt6 Library: Installed automatically on first launch if confirmed, or via 'pip install PyQt6'.

4.2 Folder Placement
Platform / Setup Type	mpv Configuration & Scripts Path	Target input.conf Location
Windows (Portable)	<MPV Folder>\portable_config\scripts\input editor\	<MPV Folder>\portable_config\input.conf
Windows (Default / User)	%APPDATA%\mpv\scripts\input editor\	%APPDATA%\mpv\input.conf
macOS (Default / User)	~/.config/mpv/scripts/input editor/	~/.config/mpv/input.conf
Linux (Default / XDG)	~/.config/mpv/scripts/input editor/	~/.config/mpv/input.conf
Linux (Flatpak)	~/.var/app/io.mpv.Mpv/config/mpv/scripts/input editor/	~/.var/app/io.mpv.Mpv/config/mpv/input.conf

4.3 Binding a Shortcut to Open the Editor Inside mpv
•	Script Message: Add 'Ctrl+i script-message open-input-editor' (or another key) to input.conf.
•	Script Binding: Add 'F10 script-binding input_editor/open' to input.conf (matching your folder name with underscores for spaces).
•	Direct / Diagnostic Launch: Run main.py with Python or run launch_editor.bat on Windows for troubleshooting.


5. Step-by-Step Usage Instructions
•	1. Editing Built-In Default Controls: Select any default row and edit its Name/Description (Column 0), Command (Column 2), Dynamic Parameters (Column 3), or Input Shortcut (Column 1). Changes auto-save and persist across editor and mpv restarts.
•	2. Binding or Clearing a Shortcut: Double-click Column 1 to open Learn Input, press a key/mouse/wheel input and click 'Confirm', or click 'Clear' then 'Confirm' to set it to 'None'.
•	3. Viewing Command Docs: Click '?' in Column 4 to view built-in command documentation.
•	4. Searching & Filtering: Use 'Name/Description Search' and 'Input Shortcut Search' to narrow down rows; clear both boxes to view all entries.
•	5. Finding & Resolving Duplicates: Click 'Sort Duplicates' to isolate conflicting shortcuts or actions, then click 'Show All Items' to restore the full list.
•	6. Adding, Pasting, or Deleting Rows: Use '+ Add Shortcut' to add a row, '📋 Paste New Shortcut' to paste lines from the clipboard, or select rows and click '- Delete Selected' (or press Delete) to remove them without blank lines.
•	7. Using Custom Profiles & Settings: Switch Mode to 'Custom Input Profiles' and click 'New Profile' for separate .conf files, or click 'Settings ⚙' to toggle logging and Learn Input.

=========================================================================

Pictures:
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


