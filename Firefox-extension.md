# Firefox extension

The extension in `estensione-firefox/` marks in PassionOrganizer the episodes and movies you watch in Firefox.
It talks only to the app running on your PC (`http://127.0.0.1:5577`), so PassionOrganizer must be open.

## Install

**Try it (until Firefox restarts):** type `about:debugging` in the address bar → *This Firefox* → **Load Temporary Add-on…** →
select `estensione-firefox/manifest.json`.

**Keep it permanently:** Firefox only installs signed extensions. Signing is free:
1. Zip the folder contents (`manifest.json` at the root of the zip; the app folder already contains `estensione-firefox.zip`,
   and every [release](https://github.com/Xytr4s/passion-organizer/releases) has `PassionOrganizer-firefox-extension.zip`).
   For an update, raise `version` in `manifest.json` and use **Upload New Version** on the same add-on.
2. On [addons.mozilla.org](https://addons.mozilla.org/developers/) → *Submit a New Add-on* → **On your own** (unlisted).
3. Upload the zip; after the automatic review, download the signed `.xpi` and open it in Firefox.

## Setup

Click the 📺 icon in the toolbar:
- **Add the site of this tab** while on one of your sites, choosing **TV Series**, **Anime** or **Movies**.
  The site is stored as a **keyword of its address** (e.g. `examplesite` from `www.examplesite.to`), so it keeps working when
  the site moves to a new domain with the same name. If the name changes too, just add it again.
- **Counts as watched after N minutes** (default 5) — only time with the tab in the foreground counts.
- **Mode**: *mark automatically* or *ask for confirmation* (a small box appears on the page).

## Watch time

From version **1.6.0** the extension also tells the app how long you watch: a signal every 15 seconds, **only while the video
is playing** (also when the player sits inside a frame of the page). If the app is closed, the signals are kept aside and sent
later with the right time. The time appears in the stopwatch and in 📊 **Statistiche** *(Stats)*. See [[Time and sleep|Time-and-sleep]].

## Backup of your sites

- Every change to the sites and settings is **copied into PassionOrganizer** automatically. When the extension starts with no
  sites at all (fresh install, reinstall, new signed version), it takes them back from the app. *(Extension 1.5.0 or later.)*
- **💾 Esporta su file** *(Export to file)* saves sites and settings as a `.json` file; **📂 Importa da file** *(Import from file)*
  opens a page where you pick that file (add to the current sites, or replace them).

## How recognition works

After the watch time, the extension sends the page title and address to the app, which extracts:
- the series name (removing site name and words like *streaming, ITA, SUB ITA, episode…*);
- season and episode from patterns such as `S02E05`, `S2:E5`, `S2.E5`, `2x05`, `Stagione 2 Episodio 5`, `Season 2 Episode 5`,
  `Season 4, Ep. 2`, `St. 4 Ep. 2`, `Ep. 12`, `/ep-12`, a trailing `- S2` (season only);
- from the **address** when it says it explicitly: `?season=1&episode=3`;
- from the **player bar** when the tab title has no episode (e.g. Prime Video shows "S2 E1 …" only on the video):
  move the mouse over the video so the bar is visible, then open the popup. *(Extension 1.4.0 or later.)*
- from the **page data** on sites whose tab title only says "Watch *Show*": series, season and episode are read from
  the data the site keeps in the page. *(Extension 1.5.2 or later.)*

Then:
- title in your list (name or alias) → episode marked (re-watching an older episode changes nothing);
- not in your list → goes to **To confirm** (nothing is added on its own);
- movie sites → the movie is marked as **Watched**.
- a **movie on a site set up for series** is recognized too: address `/movie/`, `/movies/`, `/film/`, a heading "— Movie",
  a page showing a runtime instead of an episode list (Prime Video), or the site's own data. *(Extension 1.5.7 or later.)*

The popup also shows what it recognizes on the current page and has a **Mark now** button.

A small confirmation appears at the bottom right of the page, and the icon shows ✔ (marked) or ? (to confirm).
