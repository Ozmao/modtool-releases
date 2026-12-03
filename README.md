<p align="center"><img src="icon.png" width="96" alt="ModTool icon"></p>

# ModTool

A small, fast mod manager and save editor for Windows. No accounts, no ads, no background services.

## Download

**[⬇ Latest release](https://github.com/Ozmao/modtool-releases/releases/latest)**

Download `ModTool.exe`.

- A single file with nothing to install. It needs 64-bit Windows 10 or 11.
- The exe isn't code-signed yet, so Windows SmartScreen may warn the first time. Click **More info → Run anyway**.
- Mods and settings are kept in `%LocalAppData%\ModTool`. The mod library can be moved in Settings.
- ModTool doesn't update itself yet. To update, download the new `ModTool.exe` and replace the old one.

## Using it

1. Pick the game at the top. Steam games are found automatically; otherwise click **Browse…**.
2. Drag mod archives (`.zip`, `.7z`, `.rar`, folders or single `.pak`/`.dll` files) onto the window.
3. Tick mods on and off. Changes go into the game straight away.
   - Mods **lower in the list win** when two mods change the same file (move them with ▲/▼ or Ctrl+↑/↓).
   - Space toggles the selected mods, Delete uninstalls them.
4. **Profiles** keep different mod setups per game (for example "Vanilla+" and "Full overhaul").
5. **Take all mods out** removes every mod file and puts the original game files back. Do this before Steam's "Verify integrity of game files". **Re-apply** puts them back.

## What it does

- **Keeps the game clean:** mods live in ModTool's library and are hard-linked or copied into the game. A game file a mod replaces is backed up and put back when the mod is turned off. ModTool only ever deletes files it placed itself.
- **Sets up what mods need:** the first time you pick a game, it offers to download and set up the frameworks its mods need (REFramework, Reloaded-II and the Essentials mods) from their official GitHub releases. You never have to deal with Reloaded-II yourself.
- **Finds mods already in the game:** mods you put in by hand or with another mod manager can join the list.
- **Start from Steam or with Play:** Reloaded-II mods work either way.
- **Saves:** finds the game's save folder, makes zipped backups with an optional note, and restores them.
- **Save editor:** shows a save as named values when the format allows it, with a **Common values** tab for money, levels, HP, stats and items. It reads RPG Maker (2000/2003, XP, VX, VX Ace, MV, MZ), Unreal Engine `.sav`, .NET BinaryFormatter, JSON, XML and INI saves. For binary saves without names, **Find a value** narrows down where a number like your money is stored. Every save is backed up before it's written.

## Games that work out of the box

| Game | Where mods go |
| --- | --- |
| Monster Hunter: World | `nativePC`, Stracker's Loader in the game folder |
| Monster Hunter Wilds / Rise | `reframework`, `natives`, REFramework in the game folder |
| Persona 5 Royal, 4 Golden, 3 Portable | Reloaded-II mods, ticked on for you |
| Persona 3 Reload | Reloaded-II mods, or `.pak/.utoc/.ucas` into `~mods` |
| FF VII Remake / Rebirth | `.pak/.utoc/.ucas` into `~mods` |
| FF XVI | Reloaded-II mods |
| FF IX | Memoria mods, switched on in `Memoria.ini` for you |
| FF VII (2013), VIII Remastered, X/X-2, XII TZA, XV | The game folder |

Any other game can be added in **Settings → Add a game…**. Only a name is needed; you can also say where its mods go, its Steam app id and its save folder.

Stracker's Loader (MH World) is only on Nexus, so ModTool gives you a **Get it** button and you drop the zip in afterwards.

## Feedback

Found a bug or have an idea? [Open an issue](https://github.com/Ozmao/modtool-releases/issues).
