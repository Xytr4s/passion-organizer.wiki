# How recognition works

## Scanning

1. **Quick listing**: for each folder in `fonti` (and in the `contenitori`) it lists subfolders and archives.
2. **Analysis**: for each item it computes the size, looks for executables (up to 3 levels deep) and large archives.
3. **Cache**: if a folder hasn't changed since last time, size and executables are reused. That's why after the first scan **↻ Aggiorna** *(Refresh)* is almost instant. *Ricalcola tutto da zero* *(Recalculate from scratch)* in Settings ignores the cache.
4. **Steam**: games from Steam libraries are added.

Folders with denied permissions are skipped without stopping the scan (the game gets a warning).

## Clean name

From the folder name the app removes, in order:
- the leading order number `0012_` (kept as the "order");
- extensions (`.rar`, `.zip`…) and bracketed tags (`[Repack]`, `(GOG)`);
- release-group prefixes and suffixes (`-GROUP`);
- words like *Update*, *Fix*, *Hotfix* and whatever follows;
- *Early Access* (turned into a tag);
- the **version** (`v1.2.3`, `Build 12345`, `Patch 2`, even glued on: `Minion3.0.5`), stored separately;
- dots and underscores used as spaces.

To compare games with each other, an even simpler **key** is used: lowercase, letters and digits only, without *The/Edition/GOTY/Deluxe…*, Roman numerals converted.

## Item type

| Type | When |
|---|---|
| **installato** *(installed)* | A plausible game executable exists |
| **installer** | `setup.exe`/`install` plus large archives, few files |
| **archivio** *(archive)* | `.rar/.zip/.7z/.iso/.bin` file |
| **vuoto** *(empty)* | Less than 1 MB |
| **senza exe** *(no exe)* | None of the above |

## Main executable

Among the `.exe` files found, service executables are discarded (*unins, setup, redist, crash handler, updater, anti-cheat launchers, editors…*). The rest get a score: name similarity with the game, size, depth (closer to the root is better), typical folders (`Win64`, `bin`). If the choice is wrong, you can pick the right one in the game details: it's remembered.

## Duplicates: which copy to keep

Among copies of the same game (same key), the one kept is, in order of importance:
1. type **installed**;
2. **Steam**;
3. in the **recent** folders;
4. on the **fastest drive** (NVMe > SSD > HDD > USB HDD);
5. highest **version**;
6. most recently **modified**.

Additionally, if the kept copy is installed, the archive/installer with the highest version (or most recent) is kept as a **backup**. If only game + backup remain, it's not reported as a duplicate.

## Drive speed

At startup the app asks Windows for the type and bus of each drive (`Get-PhysicalDisk`): NVMe SSD, SATA SSD, internal HDD, USB HDD. This feeds the Space section, the choice of which copy to keep, and the warning when you move a game to a slower drive.

## Cover art

Steam games use the official image. For the others, in the background, the app searches the name on the Steam store (one request every ~2 seconds) and uses the cover only if the name matches exactly. Games without a cover show their initials.
