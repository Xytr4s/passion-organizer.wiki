# Sections guide

The **left sidebar** switches between 🎮 **Giochi** *(Games)*, 📺 **Serie TV**, 🎬 **Film**, ⛩️ **Anime** and ⚙️ **Impostazioni** *(Settings)*. This page covers the **Games** section, whose tabs are at the top; for the others see [[Series, movies and anime|Series-movies-anime]]. The **↻ Aggiorna** *(Refresh — new scan)* button and **⏻** (quit) are in the header; a progress bar appears during scans and operations.

## 📚 Libreria *(Library)*

Every **installed** game, with cover, drive, size, version and tags (*Steam*, *recente* = recent, *demo*, *senza exe* = no executable…).

- **Search** by name and **filter** by drive or type (ready to play, Steam only, with/without installer…).
- **Sort** by name, size, modification date or drive.
- On each card: **▶ Gioca** *(Play)*, **📁** open folder, **🗑** delete (for Steam: uninstall through Steam).
- **Click the card** → details: path, executable choice, rename, move, set aside, delete.

The colored frame tells you whether a backup installer exists: see [[Colored frames|Colored-frames]].

## 🆕 Recenti *(Recent)*

Games from the folders marked as "recent" in the configuration, sorted by the **order number** in their name (`0282_…` before `0001_…`). Handy if you keep a folder of freshly downloaded games numbered in sequence.

## 📦 Installer

Installers (folders with `setup.exe`, repacks…) and archives (`.rar`, `.zip`, `.7z`, `.iso`…), kept separate from installed games.

- Counters at the top: 🟩 game installed · 🟨 maybe · 🟦 not installed.
- **📦 Raggruppa nelle cartelle _Installer** *(Group into _Installer folders)*: moves each installer into an `_Installer` subfolder next to where it is (same drive: instant, undoable).
- **🗑 Elimina in blocco gli installer verdi/gialli** *(Bulk delete green/yellow installers)*: a list with checkboxes to choose which ones to delete or set aside. Installed games are never touched.

## 👯 Doppioni *(Duplicates)*

Games present in multiple copies. For each one the app suggests:
- **✔ da tenere** *(keep)*: the best copy to play;
- **✔ backup**: the most recent archive/installer, as a spare copy;
- the rest pre-selected for **Metti da parte** *(Set aside)* or **Elimina definitivamente** *(Delete permanently)*.

How the best copy is chosen: see [[How it works|How-it-works]].

## 💾 Spazio *(Space)*

- Each drive with type and speed (⚡⚡⚡⚡ NVMe · ⚡⚡⚡ SSD · ⚡⚡ HDD · ⚡ USB HDD), space used by games, other data, free space.
- The **_DaEliminare** *(to be deleted)* folders with the **❌ Svuota** *(Empty)* button.
- The 25 largest games.

## 🧹 Riordina *(Tidy up)*

- **↶ Annulla ultima operazione** *(Undo last operation)* and a history of recent operations.
- **Nomi puliti** *(Clean names)*: suggests readable folder names (`Cult.of.the.Lamb.v1.2.7.186` → `Cult of the Lamb v1.2.7.186`), with or without version. The `0001_` numbering is preserved. Steam, launchers, installers and archives are excluded.

## ⚙️ Impostazioni *(Settings)*

- **Lingua / Language**: switch the interface between Italiano and English.
- **📱 Phone**: guided setup of the phone page, see [[Phone sync|Phone-sync]].
- **📈 Bot di trading** *(Trading bot)*: folder of your trading bot; the section appears only when it is set, see [[Trading bot|Trading-bot]].
- **Start with Windows** checkbox.
- List of **game folders** (one per line) and **Ricalcola tutto da zero** *(Recalculate everything from scratch)*.
