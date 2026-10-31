# Installation and startup

## Requirements

- **Windows 10 or 11**
- **Python 3.10+** ([python.org](https://www.python.org/downloads/) — tick *"Add Python to PATH"* during setup)
- **Microsoft Edge WebView2** — already present on up-to-date Windows; used for the app window

## Installation

1. Download the project: green **Code → Download ZIP** button on GitHub, and extract it to a folder (e.g. `C:\Programs\Gestore giochi`).
   Or, with git: `git clone https://github.com/Xytr4s/gestore-giochi.git`
2. Open PowerShell in that folder and install the dependencies:
   ```
   pip install -r requirements.txt
   ```
3. Start the app by double-clicking **`Gestore giochi.bat`**, or:
   ```
   pythonw app.py
   ```

On first launch the app creates `config.json` and runs the **first scan** of your drives (with a couple of thousand folders it takes a few minutes). The library fills up progressively while scanning.

> ⚠️ First of all, open **Impostazioni** *(Settings)* and make sure the game folders are yours (see [[Configuration|Configuration]]).

## Launch modes

| Command | Effect |
|---|---|
| `pythonw app.py` | Its own window, like a regular program (closing it quits the app) |
| `python app.py --browser` | Opens the interface in your browser at `http://127.0.0.1:5577` |
| `pythonw app.py --avvio` | Like the first, but refreshes the library after 20 seconds (used at Windows startup) |

The app only runs **on your PC** (`127.0.0.1`): it can't be reached from other computers. The only outside connection is used to download cover art from the Steam store.

## Desktop shortcut

Right-click the desktop → *New → Shortcut* →
- Location: `C:\Path\to\pythonw.exe "C:\Path\Gestore giochi\app.py"`
- *Start in*: the project folder.

## Start with Windows

In **Impostazioni** *(Settings)* tick *"Apri il Gestore Giochi all'avvio di Windows"* *(Open Gestore Giochi when Windows starts)*. Untick it to disable.
