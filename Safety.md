# Safety: preview, undo, deletion

PassionOrganizer works on folders weighing tens of GB: every operation is designed so you can't lose anything by mistake.

## Mandatory preview

Rename, move, "set aside" and delete **always** show a preview first:

- ✅ ready to go
- ⚠️ ready but with a warning (e.g. *slow copy between drives*, *moving from NVMe SSD to USB HDD*, *launcher folder*)
- ❌ blocked, with the reason (e.g. *a folder with that name already exists*, *not enough space*)

Blocked operations are skipped; the others run only after you confirm.

## Undo

Renames, moves and "set aside" are recorded in `registro.json`. From **Riordina → ↶ Annulla ultima operazione** *(Tidy up → Undo last operation)* folders go back where they were, in reverse order.

## "Set aside" instead of deleting

**🗑 Metti da parte** *(Set aside)* moves the game into `X:\_DaEliminare` **on the same drive**: it's instant, copies nothing and can be undone. When you're sure, **Spazio → ❌ Svuota** *(Space → Empty)* actually frees the space.

## Permanent deletion

**❌ Elimina definitivamente** *(Delete permanently)* removes files **without going through the Recycle Bin** (with games this large the Recycle Bin often wouldn't fit them and Windows would delete them anyway).

Safeguards:
- you must **type `ELIMINA`** to enable the button;
- the preview shows how many GB you're deleting;
- every deletion is logged in `eliminati.json` (what, when, how big);
- if a file is in use (game running) the app tells you instead of failing silently.

## What the app never touches

- **Steam games**: never moved, renamed or deleted by the app. Use Steam to move them (*Properties → Installed Files → Move*); the delete button opens Steam's own uninstall.
- **Drive roots** (`H:\`) and **main game folders** (the "sources" and "containers" in the configuration).
- The **`_Installer`** and **`_DaEliminare`** grouping folders (their contents can be deleted, not the folder itself).

## Launchers

For Amazon Games, Riot, Epic and Battle.net folders, the preview warns you that the launcher may no longer find the game after a move.
