# FAQ

**"Gioca" (Play) opens the wrong program (a launcher, a config tool…).**
Click the game → *Eseguibile* (Executable) section → pick the right one → **Usa questo** (Use this). It's remembered across scans.

**A game doesn't show up.**
Check that its folder is inside one of the `fonti` (Settings). If it's inside a subfolder grouping several games, add that subfolder to `contenitori` in `config.json`. Then **↻ Aggiorna** (Refresh).

**A folder containing many games is treated as a single game.**
It's a container: add it to `contenitori` in `config.json`.

**Two different games are flagged as duplicates (or the other way round).**
Comparison uses the clean name: very similar titles can get mixed up. Before setting anything aside, check the paths in the Duplicates section and untick the copies you want to keep.

**I set something aside by mistake.**
*Riordina → ↶ Annulla ultima operazione* (Tidy up → Undo last operation). Or open `X:\_DaEliminare` and move the folder back by hand.

**I permanently deleted something by mistake.**
Permanent deletion bypasses the Recycle Bin and can't be undone from the app. `eliminati.json` lists what was deleted. That's why the app always offers *Metti da parte* (Set aside) first.

**Why can't I move/delete Steam games from the app?**
Steam keeps track of where games are: if you move them by hand it can't find them. Use Steam to move them; the 🗑 button opens Steam's uninstall.

**Cover art is missing.**
Covers for non-Steam games are fetched slowly in the background: with many games it takes tens of minutes. If a name doesn't exactly match a Steam store game, the card keeps its initials.

**Scanning is slow.**
The first scan reads every folder (slower on USB HDDs). Later scans reuse cached data and are almost instant.

**How do I quit the app?**
Close the window, or **⏻** at the top right.

**How do I turn off start with Windows?**
Settings → untick *"Apri il PassionOrganizer all'avvio di Windows"*.
