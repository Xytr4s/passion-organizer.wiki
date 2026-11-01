# Colored frames

Frames tell you two things at once: the **color** links installed games with installers/archives of the same game (what's installed, what has a backup),
the **shape** is your **rating**.

## Shape: your rating

| Rating | Frame |
|---|---|
| 👍 **Bello** *(Good)* | thick wavy |
| 👌 **Sufficiente** *(Okay)* | thin wavy |
| 👎 **Brutto** *(Bad)* | **red** sawtooth (bad games are always red, whatever their installer status) |
| none | straight |

Rate a game from its details (buttons at the top), or press **⭐ Vota i giochi senza voto** *(Rate unrated games)* in Library / Recent:
one game at a time, recent ones first, keys **1** good · **2** okay · **3** bad · **→** skip · **←** back · **Esc** close.
Filter by rating in Library / Recent / Installers.
The rating applies to all copies of the game and survives moves and renames (stored in `voti.json`).
**Initial ratings** come from folder prefixes in the recent folder: `x0235 Name` = good, `L0236 Name` = bad
(space or `_` after the number). *Clean names* keeps these prefixes exactly.

## Color: installers

## In the Installer section

| Frame | Meaning | Label |
|---|---|---|
| 🟩 Green | The game is **installed** (in a folder or on Steam) | *✔ installato su H:* (installed on H:) |
| 🟨 Yellow | **Maybe**: an installed game has a similar name | *? simile a Kingdom Two Crowns* (similar to…) |
| 🟦 Blue | The game does **not** appear to be installed | *non installato* (not installed) |

## In the Library and Recent sections

| Frame | Meaning | Label |
|---|---|---|
| 🟩 Green | An **installer/archive** of the game exists (you have a backup) | *📦 installer su Y:* (installer on Y:) |
| 🟨 Yellow | There's an installer with a similar name | *? installer simile: …* (similar installer) |
| 🟦 Blue | **No installer**: if you delete it, you have no copy to reinstall from | *nessun installer* (no installer) |

Hovering over the label shows the **path** of the matching item.

## How matching works

- **Green**: the two names, once "normalized", are identical. Normalization strips versions, release-group tags, words like *Edition/GOTY/Update/Fix*, punctuation, and converts Roman numerals (`II` = `2`). Example: `Brotato-GROUP.rar` and `Brotato` → same game.
- **Yellow**: one name starts like the other (at least 6 characters). Typical of **DLCs and expansions** (`Kingdom Two Crowns Norse Lands` → `Kingdom Two Crowns`), but a coincidence can happen (`Journey` → `Journey To Incrementalia`): **double-check**.

## Practical uses

- 🟩 installer = game already installed → candidate to keep only as a backup, or to delete if you need space.
- 🟦 installer = games you own but never installed.
- 🟦 game in the Library = think twice before deleting it.

> If you delete the green installers, the matching games in the Library turn blue.
