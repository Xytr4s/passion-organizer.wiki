# Installation and startup

## Requirements

- **Windows 10 or 11**
- **Python 3.10+** ([python.org](https://www.python.org/downloads/) — tick *"Add Python to PATH"* during setup)
- **Microsoft Edge WebView2** — already present on up-to-date Windows; used for the app window

## Installation

1. Download the project: green **Code → Download ZIP** button on GitHub, and extract it to a folder (e.g. `C:\Programs\Gestore giochi`).
   Or, with git: `git clone https://github.com/Xytr4s/passion-organizer.git`
2. Open PowerShell in that folder and install the dependencies:
   ```
   pip install -r requirements.txt
   ```
3. Start the app by double-clicking **`Gestore giochi.bat`**, or:
   ```
   pythonw app.py
   ```

On first launch a **setup wizard** appears:
- choose the language (Italiano / English, preselected from your system);
- **game folders found automatically** on all drives (folders named Games, Giochi, GOG Games, Epic Games…), already ticked — add others with **Browse…**;
- Steam libraries are detected automatically;
- or choose **"I don't have games, only series/movies/anime"**.

Then the **first scan** of your drives starts (with a couple of thousand folders it takes a few minutes); the library fills up progressively.
You can change folders later in **Impostazioni** *(Settings)* (see [[Configuration|Configuration]]).

## Launch modes

| Command | Effect |
|---|---|
| `pythonw app.py` | Its own window, like a regular program. Closing the window keeps the app running in the background (to count play and watch time); **⏻** quits completely |
| `python app.py --browser` | Opens the interface in your browser at `http://127.0.0.1:5577` |
| `pythonw app.py --avvio` | Background only, no window; refreshes the library after 20 seconds (used at Windows startup). Launch PassionOrganizer again to open the window |

The app only runs **on your PC** (`127.0.0.1`): it can't be reached from other computers. The only outside connection is used to download cover art from the Steam store.

## Desktop shortcut

Right-click the desktop → *New → Shortcut* →
- Location: `C:\Path\to\pythonw.exe "C:\Path\Gestore giochi\app.py"`
- *Start in*: the project folder.

## Start with Windows

In **Impostazioni** *(Settings)* tick *"Apri il PassionOrganizer all'avvio di Windows"* *(Open PassionOrganizer when Windows starts)*. Untick it to disable.
