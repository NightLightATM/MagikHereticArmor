# Magik Heretic Armor (Marvel Rivals)

A black armor re-theme for Magik in Marvel Rivals, with recolored flames and accessories. This is the current working build, packaged for Season 9.5.

This is a texture and material mod (no mesh changes). The recolored textures are shipped single mip so the color holds at every graphics setting, including Low and at distance.

## Credits

Original mod: "Magik Eldritch Armor - Black with Recolored Flames" by **Meta_X** on Nexus Mods (mod 541): https://www.nexusmods.com/marvelrivals/mods/541

This repository is an updated build that keeps Meta_X's look working on the current game version. All credit for the original design goes to Meta_X. See CREDITS.md for the original permission terms.

## What is in this repo

- `mod/` - the loose, ready to install mod files (the IoStore trio).
- `MagikHereticArmor_S95full.zip` - the same three files in a single zip, if you prefer one download.

The mod is an IoStore trio that shares one filename stem:

- `MagikHereticArmor_S95full_9999999_P.pak` - small stub (mount metadata)
- `MagikHereticArmor_S95full_9999999_P.ucas` - the asset data
- `MagikHereticArmor_S95full_9999999_P.utoc` - the table of contents

All three files must be installed together. The `_9999999_P` suffix gives the mod top mount priority.

## Requirements

Marvel Rivals on PC (the game only loads IoStore trio mods; single file legacy paks are skipped).

You also need the signature bypass patch installed once (see the next section). Without it the game will not load any custom mod.

## One time setup: enable mod loading (required)

Before any mod will load, install the UTOC Signature Bypass Patch on Nexus Mods (mod 2940): https://www.nexusmods.com/marvelrivals/mods/2940

This patch disables signature checking so the game can load custom pak/utoc/ucas files without a .sig file. You only need to do this once.

1. Download the patch zip from mod 2940.
2. On Steam, right click Marvel Rivals and choose "Browse local files".
3. Go into `MarvelGame\Marvel\Binaries\Win64\` so the path looks like:

   `(game install folder)\MarvelRivals\MarvelGame\Marvel\Binaries\Win64\`

   On Epic Games the base folder is named differently, for example `...\Epic Games\MarvelRivals<random>\MarvelGame\Marvel\Binaries\Win64\`.
4. Using 7-Zip or WinRAR, extract the contents of the patch zip into that folder, alongside the game exe.

Notes on the patch:

- Only IoStore format mods work. Any mod made before the April 2025 patch will not load and can crash the game on startup. Delete old, un-updated mods.
- Windows Defender may falsely flag the ASI loader as a virus. It is a known false positive.
- On Steam Deck or Linux, add this to the game's launch options: `WINEDLLOVERRIDES="dsound=n" %command%`
- If the game crashes on startup or behaves oddly, delete the game and verify integrity of game files on Steam to clear leftover old files (such as Season 1 paks).

## How to install this mod (recommended: repak-gui)

After the one time setup above, the easiest way to install the mod is repak-gui on Nexus Mods (mod 1717): https://www.nexusmods.com/marvelrivals/mods/1717

1. Download and open repak-gui.
2. Point it at your Marvel Rivals install and drag in the zip (or the three files from `mod/`).
3. Let it install the trio into your `~mods` folder.

Do not enable "Kawaii porter" in repak-gui. That path is for mesh mods only, and this is a texture and material mod.

## How to install this mod (manual)

Do the one time setup above first, then:

1. Close Marvel Rivals fully. The files lock while the game is running.
2. Copy all three files (`.pak`, `.ucas`, `.utoc`) into your game's mods folder:

   `...\MarvelRivals\MarvelGame\Marvel\Content\Paks\~mods`

3. If the `~mods` folder does not exist, create it exactly with that name.
4. Launch the game. The skin applies to both the human and Darkchild forms.

## Notes

- Mount order in `~mods` is alphabetical and later wins, so another Magik mod whose name sorts after this one can override it. If the skin does not show, check for a conflicting mod.
- After a season update the game re-cooks its files, which can turn a skin grey or checkerboard. If that happens, a rebuilt version for the new season is needed. This build targets Season 9.5.
- Some tools rename an installed pak to `.bak_repak`. If the mod vanishes, rename it back.

## Uninstall

Close the game, delete the three `MagikHereticArmor_S95full_9999999_P` files from `~mods`, and relaunch.
