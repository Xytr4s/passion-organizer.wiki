# Series, movies and anime

The sidebar has three watch-tracking sections: 📺 **Serie TV** *(TV Series)*, 🎬 **Film** *(Movies)* and ⛩️ **Anime**.
The number on each sidebar button is how many titles you are currently watching.

## Adding titles

**+ Aggiungi** *(+ Add)* opens a search:

| Section | Source | Notes |
|---|---|---|
| TV Series | [TVmaze](https://www.tvmaze.com/) | Seasons and episode counts are filled in automatically. Original or English titles work best. |
| Anime | [AniList](https://anilist.co/) | Each anime season is a separate entry on AniList. Alternative titles (romaji, English, synonyms) are saved as aliases. |
| Movies | IMDb search suggestions | Unofficial endpoint, no key; localized titles work too. |

No API keys are needed. If a title can't be found, use **Inserisci a mano** *(Add manually)*: title, number of seasons, episodes per season.

## Statuses

Each **season** has its own status; the title's overall status is derived from them.

| Status | Series / anime | Movies |
|---|---|---|
| **In corso** *(Watching)* | episodes in progress | — |
| **Da vedere** *(Plan to watch)* | not started | not watched yet |
| **In pausa** *(On hold)* | paused | — |
| **Completata** *(Completed)* | all episodes watched | **Visto** *(Watched)* |
| **Droppata** *(Dropped)* | dropped **at episode N** | **Droppato** *(Dropped)* |

Automatic rules:
- reaching the last episode marks the season **completed**;
- the first watched episode sets the start date, completing or dropping sets the end date;
- dropping a season makes the whole series *dropped* (unless another season is in progress).

## Cards and details

- Cards show the poster, status (colored frame: blue watching, green completed, red dropped, yellow on hold),
  progress such as `S2 · ep 5/10`, and **+1 ep** (movies: **✔ Visto**).
- **Dettagli** *(Details)*: per season — watched/total episodes, status, rating, dates, **+1 / −1**, ✔ complete, ✕ drop (asks at which episode).
  Plus overall rating, notes and **Altri titoli** *(Other titles)*: aliases the [[Firefox extension|Firefox-extension]] uses to recognize the title
  (e.g. the localized name used by a site).
- Filters by status, search, sort by last update / title / rating / year.

## 📥 To confirm

Episodes detected by the extension for titles that aren't in your list appear in **Da confermare** *(To confirm)* at the top of the section:
**link** them to an existing title (the name is saved as an alias, so next time it's recognized automatically), **search and add** them, or discard them.

Data is stored locally in `media.json` and can be synced to your phone: see [[Phone sync|Phone-sync]].
