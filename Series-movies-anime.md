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

## 📅 Anime seasons (MyAnimeList)

In the Anime section, **📅 Stagione** *(Season)* opens the current [MyAnimeList](https://myanimelist.net/anime/season) season,
**sorted by MAL score**:

- each card: MAL score, members, episodes, genres, synopsis (hover) and **legal streaming platforms** (Crunchyroll, Netflix…);
- **▶ Guardo** *(Watch)* adds it as *Watching*, **📌 Pianifico** *(Plan)* as *Plan to watch*, **✕** hides it (↺ restores);
- titles already in your list are recognized (by MyAnimeList id) and show their status;
- ◀ ▶ and a menu to jump to any season; filters by section (TV new / continuing, ONA, OVA, movies, specials);
- **🏆 Archivio** *(Archive)*: every downloaded season together, each anime once with its release season, filter by year.

The app downloads seasons **in the background, one every 15 seconds**: first 2020 → now, then backwards to 1917.
Past seasons are refreshed monthly; the **4 upcoming seasons** daily (sorted by popularity, since they have no scores yet).
When MyAnimeList hasn't published a future season it shows the current one instead — the app detects this and shows "not published yet".
A **NEW** badge appears on the button when a new season starts.

## ⬇ Import your anime list

**⬇ Importa lista** *(Import list)* in the Anime section, from three services:

| Service | What to enter | Note |
|---|---|---|
| **MyAnimeList** | your username | the list must be public |
| **AniList** | your username | the profile must be public |
| **AnimeUnity** | your profile link | see below |

Statuses, watched episodes, ratings, favorites and dates are imported. Titles already in your list are recognized
(also across services, through the MyAnimeList id): **no duplicates**. Run it again anytime to update — the most recent change wins.

### AnimeUnity details

It reads the list of a **public** AnimeUnity profile (`https://www.animeunity…/user/NAME/animelist`):
statuses (*Watching / Completed / Dropped / Plan To Watch*), watched episodes, ratings, favorites (❤), dates, MyAnimeList id.
- dubbed (ITA) entries stay separate from subbed ones; duplicate rows on the site are merged keeping the most recent;
- airing series keep their planned total (or "?"), not just the episodes released so far;
- running it again updates the list: for each anime the most recent change wins (on the site or in the app).

## 📥 To confirm

Episodes detected by the extension for titles that aren't in your list appear in **Da confermare** *(To confirm)* at the top of the section:
**link** them to an existing title (the name is saved as an alias, so next time it's recognized automatically), **search and add** them, or discard them.

Data is stored locally in `media.json` and can be synced to your phone: see [[Phone sync|Phone-sync]].
