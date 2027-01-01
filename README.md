# Universal Unity Engine 3D

**A game launcher for your Unity games, with one-click stereoscopic 3D.**
Version 1.3.1 · Windows 10/11 and Linux · Created by **@MikeNX95**

Universal Unity Engine 3D (UUE3D) finds the Unity games installed on your PC, shows them in a clean library with
covers, backgrounds and logos, and starts them for you. Its **3D Inject** button downloads the **UnityStereo3D**
package into a game's folder, so the game renders in Native stereoscopic 3D

<!-- TODO (MikeNX95): add screenshots taken on your PC. The two below are previews rendered on Linux with
     placeholder art; replace them with real ones before release. -->
<img width="3840" height="2007" alt="image" src="https://github.com/user-attachments/assets/758c5b55-d692-4466-a192-00ff711f23f4" />
<img width="3837" height="2013" alt="image" src="https://github.com/user-attachments/assets/90dc2f43-089a-4176-82fc-7f4102035692" />

- **Download:** [Latest release](REPLACE_WITH_RELEASES_URL)
- **Discord:** [Join the server]([[[REPLACE_WITH_DISCORD_INVITE](https://discord.gg/tuvzHG6Wq)](https://discord.com/channels/515703864616288257/1588625315750477967)](https://discord.gg/tuvzHG6Wq))
- **Support:** [Patreon](https://patreon.com/MikeNX95) · [Ko-fi](https://ko-fi.com/mikenx95)

---

## Contents

1. [Features](#features)
2. [Install](#install)
3. [First start](#first-start)
4. [The library](#the-library)
5. [A game's page](#a-games-page)
6. [3D Inject (stereoscopic 3D)](#3d-inject-stereoscopic-3d)
7. [Artwork](#artwork)
8. [Settings](#settings)
9. [Linux](#linux)
10. [Removing games](#removing-games)
11. [Where your data lives](#where-your-data-lives)
12. [Troubleshooting](#troubleshooting)
13. [Building from source](#building-from-source)
14. [Credits and licence](#credits-and-licence)
15. [Support](#support)

---

## Features

- **Finds your Unity games by itself.** Scans your Steam libraries and the folders you choose (never the whole PC),
  and keeps watching them: new games are added within a minute, uninstalled games are taken out.
- **No duplicates.** The same game found twice (Steam and a folder, a link or junction, a short or long path) is
  one entry.
- **Artwork with no API key.** Covers, backgrounds and logos come from Steam, GOG and the Epic Games Launcher;
  icons come from each game's own `.exe`. An optional SteamGridDB key fills the gaps and lets you pick artwork.
- **One-click 3D.** *3D Inject* installs the UnityStereo3D package next to the game. Press *Play* and the game
  starts in stereoscopic 3D.
- **Per-game Play Settings:** display mode, resolution, graphics API and Steam-style launch options.
- **Save backups** after every session, with restore.
- **Playtime, last played, and a log window** when a game fails to start.
- **Add to Steam** (as a non-Steam game, with its artwork) and **desktop shortcuts**.
- **Unreal 3D-style layout:** sidebar views, six covers per row, list view, a full page for each game, and seven
  themes (default *Unreal Midnight*).
- **Windows and Linux.** On Linux, Windows builds run through Proton, umu-run or Wine.
- **Read-only on your games.** The app never moves, changes or deletes installed games. 3D Inject only adds new
  files and never overwrites a file that was already there.

### What UnityStereo3D does

This is the package that 3D Inject installs:

- **Compatibility:**  D3D11, D3D9 and OpenGL; Coming soon Vulkan
  the game camera by itself, even in stripped builds.
- **Comfort and alignment:** sharp HUD and menu depth, softer cutscenes, per-scene depth and convergence tuning,
  orientation checks and edge masking.
- **Output modes:** side-by-side, top-bottom, line and column interleaved, Leia SR (weaved), and Light field display (Zondision) plus an in-game overlay
  (**Insert** key) with FPS and hotkeys.
- **Diagnostics:** detailed logs and **F4** frame dumps, to help support new games.

<img width="807" height="1629" alt="image" src="https://github.com/user-attachments/assets/d6f54933-7cc8-4267-90d2-7845b9a922e6" />


---

## Install

### Windows (ready-made program)

1. Download `UniversalUnityEngine3D.exe` from the [latest release](REPLACE_WITH_RELEASES_URL).
2. Put it in any folder and double-click it. Nothing else is needed.

The program isn't code-signed, so Windows SmartScreen may warn the first time: choose **More info → Run anyway**.

### Windows (from source)

1. Download and unpack the source.
2. Double-click **`run.bat`**. The first time, it installs Pillow (the only dependency).

Or from a terminal:

```bat
py -3 -m pip install -r requirements.txt
py -3 UnityGameLibrary.py
```

### Linux

See [Linux](#linux) below.

---

## First start

1. **Scan for games** (bottom of the sidebar).
   - Your Steam libraries are always included (`steamapps/common`).
   - Click **Add folder…** for every other place you keep games: GOG, Epic, itch.io, DRM-free copies, another drive.
   - Click **Scan Steam + My Folders**. Found games go straight into your library and their artwork downloads by
     itself (both can be switched off in Settings). If you switch automatic adding off, pick results and press
     **Add selected to library** or **Add all**.
2. *(Optional)* **Settings → Artwork:** paste your own
   [SteamGridDB API key](https://www.steamgriddb.com/profile/preferences/api), then **Save key** and **Test key**.
   You don't need one: without a key, the stores provide the artwork.
3. Click a cover, then **3D Inject** to install the 3D package for that game, and **Play**.

From then on the app checks your Steam libraries and folders at start and once a minute, and adds new Unity games
on its own.

> **Which games are found?** A folder counts as a Unity game when it has `UnityPlayer.dll` (Windows) or
> `UnityPlayer.so` (Linux) next to the game program, and the matching `<Game>_Data` folder. The app searches 3
> levels deep in Steam libraries and 6 levels deep in your own folders.

---

## The library

- **Sidebar views** with counts: **Library**, **Recently played**, **Steam games**, **Other games**, **Not
  installed**, **No artwork** (empty views are hidden). At the bottom: **Scan for games**, **Settings**, **About**.
- **Covers:** six to a row by default. Change it with the *per row* box (Auto or 3 to 10). The two buttons next to
  it switch between **covers** and a **list** (wide picture, name, playtime and a Play button per row).
- **Search** and **sort** at the top: name, last played, recently added, playtime.
- Under each cover: the title, the game's icon, and *Played … ago*, *Not installed*, or its Unity version.
- **Hover a cover** and press its play button to start the game right away, or **click the cover** to open the
  game's page.
- The **⋯** menu at the top right: *Scan for games*, *Fetch missing artwork*, *Refresh Steam data*.
- Status messages appear for a few seconds in a small pill at the top right.

## A game's page

- The game's background art across the top, its logo (or name), and chips: Unity version, Mono/IL2CPP, Steam or
  folder, playtime, last played, and **3D package installed** when it is.
- **Play:** starts the game with its Play Settings.
- **3D Inject:** installs the 3D package for this game (see below).
- **Play Settings:** display mode (Fullscreen, Borderless window, Windowed), resolution (720p to 4K), graphics API
  (DirectX 11, DirectX 12, Vulkan, OpenGL) and **Extra arguments**. They're passed to the game as Unity
  command-line options, and a preview shows the exact arguments. Extra arguments work like Steam's launch options:
  `NAME=value %command% -arg` (for example `gamemoderun %command%` or `MANGOHUD=1 %command%` on Linux).
- **Change art:** pick a different cover, background, logo or icon (needs a SteamGridDB key). Your picks are never
  replaced by automatic refreshes.
- The **⋯** menu: **Open folder**, **Saves…**, **Add to Steam**, **Desktop shortcut**, **Set Steam App ID…**,
  **Refresh artwork**, **Remove from library**.
- Below: an **About** panel (description, Steam store and SteamDB links, where the artwork came from) and a
  **Files** panel.
- **Library** (top left) or **Esc** goes back.

**Saves…** backs up and restores the game's save folder (Unity's `AppData\LocalLow\<company>\<product>`). A backup
is made automatically after you play (Settings), and the newest 10 are kept. Restoring first backs up what's there
now.

**Add to Steam** adds the game to Steam as a non-Steam game with its artwork. **Close Steam first**; the game shows
up the next time Steam starts.

**Desktop shortcut** puts a shortcut on your desktop that starts the game through the app, so playtime and save
backups still work.

---

## 3D Inject (stereoscopic 3D)

1. Open a game's page and click **3D Inject**.
2. The first time, the app downloads the UnityStereo3D package from GitHub and unpacks it **next to the game's
   `.exe`**. A file that is already in the game folder is never overwritten; the status pill says how many files
   were added and how many were left alone.
3. The page now shows the **3D package installed** chip. Press **Play** to play in 3D.

Clicking 3D Inject again for that game downloads nothing; the package stays installed until you remove it.

- The package works with **Windows (Direct3D) builds**. On Linux it works with Windows builds run through
  Proton or Wine (the app enables the package's `version.dll` loader for you), but not with native Linux builds.
- The package is downloaded from:
  `https://github.com/MikeNX95/Universal-Unity-Engine-3D/releases/download/UUE3D/UUE3D.zip`.
  The app only downloads from `https://` GitHub addresses.
- What was added is listed in `.uue3d-inject.json` in the game folder.

**Using your own injector:** in **Settings → 3D Inject** choose an **Injector program**, its **Arguments** (you can
use `{exe}`, `{folder}`, `{name}`, `{data}` and `{pid}`) and a **Delay**, then pick a mode:

- **Start the game, then the injector:** the game starts, and after the delay the injector starts with the game's
  `{pid}`.
- **The injector starts the game:** only the injector is started (give it `{exe}`).

The injector's output goes to `game-logs` in the data folder. The app doesn't test third-party injectors.

---

## Artwork

| What | Where it comes from |
| --- | --- |
| Covers, backgrounds, logos | **Steam** (games with a Steam App ID), **GOG**, **Epic Games Launcher** (Windows) or **Legendary/Heroic** (Linux), all with no key. SteamGridDB fills in what the stores don't have. |
| Icons | SteamGridDB (with a key), otherwise the icon inside the game's `.exe` (or `UnityPlayer.png` for native Linux builds), otherwise the game's initials. |

- Games found in your own folders get their Steam and GOG ids looked up by name on **PCGamingWiki**, then on
  **Steam's store search**. Only exact name matches are used, so a different game is never picked. These ids are
  used for artwork and descriptions only.
- Epic pictures are read from the launcher's own files on your PC; nothing is sent to Epic.
- A picture a store doesn't have, and every name lookup, is remembered for a week so the app doesn't ask again on
  every start.
- **Wrong cover?** Open the game → **Change art**. **Wrong game matched?** ⋯ → **Set Steam App ID…**, then
  **Refresh artwork**.

---

## Settings

**Artwork (stores and SteamGridDB):** your SteamGridDB key (**Show**, **Save key**, **Test key**). The key is
stored only on your PC, in `settings.json`, in plain text. No key is bundled with the app.

**Appearance:** seven themes: **Unreal Midnight** (default), Cosmic Blue, Midnight Black, Neon Purple, Emerald,
Crimson and Light. A theme you picked stays until you pick another.

**Behaviour** (on/off switches):

| Switch | What it does |
| --- | --- |
| Watch for new games | Checks your Steam libraries and folders once a minute and adds new games. |
| Add scan results to the library | Games a scan finds go straight into the library. |
| Take out games that are no longer installed | After a scan, games whose program or folder is gone leave the library (see [Removing games](#removing-games)). |
| Back up saves | A game's saves are backed up after it closes. |
| Fetch artwork by itself | New games get their artwork as soon as they're found. |
| Refresh all artwork at start | With a SteamGridDB key, every game's artwork is checked again at start. Your picks are kept. |

**3D Inject:** your own injector program, arguments, delay and mode (see above).

**Windows games on Linux** (Linux only): how Windows builds start (`auto`, `proton`, `umu`, `wine`) and an optional
Proton folder.

**Library and cache:** Fetch missing artwork, Refresh Steam data, Export library JSON, Open data folder, Clear
artwork cache.

---

## Linux

Needs **Python 3.10+**, **Tkinter** and **Pillow with ImageTk**.

```sh
./run.sh
```

If something is missing, `run.sh` tells you what to install:

| Distribution | Packages |
| --- | --- |
| Debian / Ubuntu / Mint | `sudo apt install python3-tk python3-pil.imagetk` |
| Fedora | `sudo dnf install python3-tkinter python3-pillow-tk` |
| Arch / Manjaro / SteamOS | `sudo pacman -S tk python-pillow` |
| openSUSE | `sudo zypper install python3-tk` |

- **Single-file program:** `./build_linux.sh` builds `dist/UniversalUnityEngine3D` (uses a private `.build-venv`;
  Debian/Ubuntu need `python3-venv`). Build on the oldest distribution you want it to run on.
- **Application menu:** `./install_desktop_entry.sh [program]` adds the app to your menu (default: `run.sh`).
- **Games found:** native, Flatpak and Snap Steam libraries (including a Steam Deck SD card) and your folders.
- **Native Linux Unity builds** (`Game.x86_64`) start directly; the file must be executable. Games that need the
  Steam runtime libraries may not start outside Steam; the failure window shows the game's log.
- **Windows builds** (`Game.exe`) start with, in this order (Settings → Windows games on Linux): **Proton** (the
  version Steam set for that game, else the newest; the game's own Steam prefix is used, so saves are shared with
  Steam), **umu-run**, or **Wine** (a private prefix in the data folder).
- **Saves:** `~/.config/unity3d/<company>/<product>` for native games, and `AppData/LocalLow` inside the
  Proton/Wine prefix. Settings that a game keeps in the Wine registry (`user.reg`) are not backed up.
- **Shortcuts:** *Desktop shortcut* writes a `.desktop` file on your Desktop. *Add to Steam* works with Steam
  closed.

---

## Removing games

- **Remove from library** (game page → ⋯): takes the game out of the library. **Its files are never deleted.** It
  stays out of later scans until you add it again from the scan results on the **Scan for games** page.
- **Uninstalled games** are taken out after a scan, also when the uninstaller left the folder behind. Games on a
  drive that isn't connected stay. Reinstall a game and it comes back with its playtime, artwork and settings (the
  last 100 are remembered). Switch this off in Settings → Behaviour → *Take out games that are no longer installed*.
- **Removing a scan folder** (Scan for games → *Remove selected*) offers to take its games out of the library.
- **Removing the 3D package from a game:** the app doesn't do this for you. Delete the files listed in
  `.uue3d-inject.json` in the game's folder, then that file itself. The game's own files were never changed.

---

## Where your data lives

| System | Data folder |
| --- | --- |
| Windows | `%LOCALAPPDATA%\UnityGameLibrary\` |
| Linux | `~/.local/share/UnityGameLibrary/` (or `$XDG_DATA_HOME/UnityGameLibrary/`) |

- `settings.json`: settings and your SteamGridDB key (plain text, local only)
- `library.json`: your library, playtime and per-game settings
- `artwork/`: downloaded covers, backgrounds, logos and icons
- `store-cache.json`: store answers (kept a week)
- `game-logs/`: each game's log, and the injector's
- `app.log`: the app's own log

**Settings → Open data folder** opens it. To reset the app, close it and delete this folder. Set the environment
variable `UGL_DATA_DIR` to use another folder.

---

## Troubleshooting

**A game isn't found.**
Add its folder on **Scan for games** and scan again. It must be a Unity game (`UnityPlayer.dll` or `UnityPlayer.so`
plus a `<Game>_Data` folder), no more than 6 folders deep. If you removed it by hand earlier, add it again from the
scan results.

**A game disappeared from my library.**
The app takes out games whose program is gone after a scan. Reinstall it and it comes back as it was, or switch off
*Take out games that are no longer installed*.

**Wrong or missing artwork.**
Use **Change art**, or ⋯ → **Set Steam App ID…** and **Refresh artwork**. A SteamGridDB key fills most gaps.
**Clear artwork cache** also makes the app ask the stores again.

**The game won't start or closes at once.**
A window shows the end of the game's log. All logs are in `game-logs` in the data folder. Try **Play Settings**:
another graphics API or display mode.

**3D Inject says the download failed.**
Check your internet connection. The address must be an `https://` GitHub link. If you set your own injector, it
still starts without the package.

**3D Inject says "installed - use Play".**
That's expected: 3D Inject installs the package, and **Play** starts the game in 3D.

**"3D INJECT can't be used" on Linux.**
The package needs a Windows build. Native Linux builds can't use it.

**Add to Steam failed.**
Close Steam completely, then try again. The game appears when Steam starts.

**The colours aren't Unreal Midnight.**
You picked another theme earlier. Choose **Unreal Midnight** in **Settings → Appearance**.

**Still stuck?** Ask on [Discord](REPLACE_WITH_DISCORD_INVITE) or open an
[issue](REPLACE_WITH_REPO_URL/issues), and attach `app.log` and the game's log from `game-logs`. For 3D problems,
include the UnityStereo3D log and an **F4** frame dump from the game.

---

## Building from source

**Windows:** double-click `build_exe.bat`. Result: `dist\UniversalUnityEngine3D.exe` (PyInstaller, one file).

**Linux:** `./build_linux.sh`. Result: `dist/UniversalUnityEngine3D`.

**Tests** (need Pillow; they never go online):

```sh
python tests/test_backend.py
python tests/test_store_art.py
python tests/test_library_comeback.py
# Linux also: tests/test_linux.py, tests/test_inject_install.py
# UI tests need Tk and a display (xvfb-run on Linux): tests/ui_smoke.py OUTDIR, tests/ui_flows.py
```

Set `UGL_OFFLINE=1` to keep the app itself offline.

---

## Credits and licence

**Created by @MikeNX95.**

- Built with [Python](https://www.python.org/), Tkinter and [Pillow](https://python-pillow.org/); the
  ready-made programs are packed with [PyInstaller](https://pyinstaller.org/).
- Artwork and game data from [Steam](https://store.steampowered.com/), [GOG](https://www.gog.com/), the Epic Games
  Launcher, [PCGamingWiki](https://www.pcgamingwiki.com/) and [SteamGridDB](https://www.steamgriddb.com/). Artwork
  belongs to its owners.
- The layout follows the author's own Unreal 3D launcher (ideas only; no code was copied).

Not affiliated with Unity Technologies, Valve, GOG, Epic Games, PCGamingWiki or SteamGridDB.

**Licence:** <!-- TODO (MikeNX95): no licence file is included in this build. Choose a licence, add a LICENSE
file, and name it here. -->

---

## Support

If you enjoy the app, please consider supporting continued development:

- **Patreon:** https://patreon.com/MikeNX95
- **Ko-fi:** https://ko-fi.com/mikenx95

The QR codes for both are on the app's **About** page.
