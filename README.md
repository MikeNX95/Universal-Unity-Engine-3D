# Universal-Unity-Engine-3D

## Install
**Windows:** download `UniversalUnityEngine3D.exe` and double-click it. It isn't code-signed, so if SmartScreen warns, choose **More info → Run anyway**.
**From source:** install Python 3.10+, then double-click `run.bat`.
**Linux:** run `./run.sh` (needs Python 3.10+, Tkinter and Pillow; it tells you which packages to install).

## Quick start
1. Sidebar → **Scan for games**. Steam libraries are always included. **Add folder…** for GOG, Epic, itch.io or other drives, then **Scan Steam + My Folders**
2. Click a game's cover to open its page
3. Click **3D Inject** (first time only: downloads the 3D package into the game folder; your existing files are never overwritten)
4. Press **Play** and you're in 3D
5. In game: **Insert** opens the UnityStereo3D overlay (FPS and hotkeys)

**Optional:** Settings → Artwork → paste your own SteamGridDB key (<https://www.steamgriddb.com/profile/preferences/api>) → **Save key** → **Test key**. It fills missing art and is needed for **Change art**.

## Handy buttons
- **Play Settings**: display mode, resolution, graphics API, extra arguments (`%command%` works like Steam)
- **⋯** on a game's page: Open folder, Saves, Add to Steam (close Steam first), Desktop shortcut, Set Steam App ID, Refresh artwork, Remove from library
- **Esc** goes back to the library

=== PART 3 ===
## Troubleshooting
- **Game not found:** add its folder and scan again. It needs `UnityPlayer.dll` and a `<Game>_Data` folder
- **Game vanished:** its program was gone at the last scan. Reinstall it, or switch off *Take out games that are no longer installed* in Settings
- **Wrong art:** **Change art**, or ⋯ → **Set Steam App ID…** → **Refresh artwork**
- **Won't start:** a window shows the game's log. Try another graphics API in **Play Settings**
- **"3D package installed, use Play":** that's normal. 3D Inject installs, **Play** starts the game
- **Linux:** 3D Inject works with Windows builds run through Proton or Wine, not native Linux builds
- **Remove the 3D package:** delete the files listed in `.uue3d-inject.json` in the game folder, then that file
- **Removing a game from the library never deletes its files**

**Asking for help?** Attach `app.log` and the game's log. They're in `%LOCALAPPDATA%\UnityGameLibrary\` (Linux: `~/.local/share/UnityGameLibrary/`), or use Settings → **Open data folder**. For 3D issues, add an **F4** frame dump.

## Support
If you enjoy it, please consider supporting development:
**Patreon:** <https://patreon.com/MikeNX95>
**Ko-fi:** <https://ko-fi.com/mikenx95>

Not affiliated with Unity Technologies, Valve, GOG, Epic Games, PCGamingWiki or SteamGridDB.
