# Firefox extension

The extension in `estensione-firefox/` marks in PassionOrganizer the episodes and movies you watch in Firefox.
It talks only to the app running on your PC (`http://127.0.0.1:5577`), so PassionOrganizer must be open.

## Install

**Try it (until Firefox restarts):** type `about:debugging` in the address bar → *This Firefox* → **Load Temporary Add-on…** →
select `estensione-firefox/manifest.json`.

**Keep it permanently:** Firefox only installs signed extensions. Signing is free:
1. Zip the folder contents (`manifest.json` at the root of the zip; the app folder already contains `estensione-firefox.zip`).
2. On [addons.mozilla.org](https://addons.mozilla.org/developers/) → *Submit a New Add-on* → **On your own** (unlisted).
3. Upload the zip; after the automatic review, download the signed `.xpi` and open it in Firefox.

## Setup

Click the 📺 icon in the toolbar:
- **Add the site of this tab** while on one of your sites, choosing **TV Series**, **Anime** or **Movies**.
  The site is stored as a **keyword of its address** (e.g. `examplesite` from `www.examplesite.to`), so it keeps working when
  the site moves to a new domain with the same name. If the name changes too, just add it again.
- **Counts as watched after N minutes** (default 5) — only time with the tab in the foreground counts.
- **Mode**: *mark automatically* or *ask for confirmation* (a small box appears on the page).

## How recognition works

After the watch time, the extension sends the page title and address to the app, which extracts:
- the series name (removing site name and words like *streaming, ITA, SUB ITA, episode…*);
- season and episode from patterns such as `S02E05`, `2x05`, `Stagione 2 Episodio 5`, `Season 2 Episode 5`, `Ep. 12`, `/ep-12`.

Then:
- title in your list (name or alias) → episode marked (re-watching an older episode changes nothing);
- not in your list → goes to **To confirm** (nothing is added on its own);
- movie sites → the movie is marked as **Watched**.

The popup also shows what it recognizes on the current page and has a **Mark now** button.

A small confirmation appears at the bottom right of the page, and the icon shows ✔ (marked) or ? (to confirm).
