# Configuration

Settings live in **`config.json`** in the app folder, created on first launch. Game folders can also be edited from **Impostazioni** *(Settings)* inside the app; for everything else use Notepad (then **↻ Aggiorna** *(Refresh)*).

## Example

```json
{
  "fonti": ["H:\\Games", "F:\\Games", "Y:\\Games", "F:\\Amazon Games\\Library"],
  "contenitori": ["H:\\Games\\__ins", "H:\\Games\\INS"],
  "recenti": ["H:\\Games\\__ins"],
  "steam": true,
  "exe_scelti": {}
}
```

> In JSON, backslashes must be doubled: `H:\\Games`.

## Keys

| Key | Meaning |
|---|---|
| `fonti` *(sources)* | Main game folders: **each subfolder is a game**, each `.rar/.zip/.7z/.iso/.exe/.msi` file is an installer/archive. |
| `contenitori` *(containers)* | Subfolders of a source that **are not a game** but contain several (e.g. an `__ins` folder holding new games). `_Installer` subfolders are recognized automatically. |
| `recenti` *(recent)* | Containers whose games show up in **Recenti** *(Recent)*. If names start with a number (`0042_Name`), that number sets the order. |
| `steam` | `true` to read Steam libraries from `libraryfolders.vdf`. |
| `configurato` | `false` on a fresh install: shows the setup wizard |
| `voti_da_prefisso` | `true` to read ratings from folder prefixes (`x0001 Name` = good, `L0001 Name` = bad) |
| `exe_scelti` *(chosen executables)* | Executable picked by hand for a game (filled in by the app when you click *"Usa questo"* (Use this) in the details). |
| `lingua` *(language)* | Interface language: `it` or `en` (set from Settings). |

## Steam

Steam libraries are found automatically, on any drive: don't add them to `fonti`. For each game the app reads name, folder, size and ID from the `appmanifest_*.acf` file and launches it with `steam://rungameid/…`.

## Generated files

| File | Contents |
|---|---|
| `dati.json` | Game catalog (with cached sizes, for fast rescans) |
| `copertine.json` | Game → Steam ID mapping for cover art |
| `registro.json` | Undoable operations |
| `eliminati.json` | History of permanent deletions |
| `app.log` | Server log |
| `media.json` | Series, movies and anime |
| `voti.json` | Game ratings |
| `telefono.json` | Phone sync: script URL, secret code, last result |
| `config.json` → `bot_trading` | Folder of the optional trading bot (see [[Trading bot|Trading-bot]]) |
| `tempo.json` | Play and watch sessions, PC use, sleep times entered by hand, sleep goal, stop-time reminder settings and history |

They are all local and personal, and excluded from the repository.
