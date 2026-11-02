# Time and sleep

PassionOrganizer records how much time you spend **playing games** and **watching series, movies and anime**, day by day,
and uses how you use your PC to estimate your **sleep**. Two sidebar sections show the data: 📊 **Statistiche** *(Stats)*
and 😴 **Sonno** *(Sleep)*. Everything stays on your PC, in `tempo.json`, saved every minute.

## What gets counted

| | How | When it counts |
|---|---|---|
| 🎮 **Games** | Every 15 seconds the app checks which program is in the foreground. If it lives in the folder of a game in the catalog (Steam included), the time goes to that game. | Only while the game is **in the foreground**. Switch to the desktop or the browser and it stops. |
| 📺 🎬 ⛩️ **Series, movies, anime** | The [[Firefox extension|Firefox-extension]] (1.6.0 or later) sends a signal every 15 seconds and the title is matched to your list. | Only while the video is **playing** (paused or ended doesn't count), also when the player is inside a frame of the page. |
| 💻 **PC use** | Keyboard, mouse, games and videos. | Used only for the sleep estimate. |

If the app is closed while you watch something, the extension keeps the signals aside and sends them later with the right time.

**The app must be running to count.** Closing the window **keeps it running in the background**. At Windows startup it starts
in the background with no window; launch PassionOrganizer to open the window. **⏻** quits completely, and the time stops counting.

## ⏱ Stopwatch

- Under each sidebar section there is **today's time** for that category, with a green ● while it is running.
- In the header there is the title in progress with its stopwatch, and **Oggi** *(Today)*, the total for today. Click it to open the stats.

## 📊 Statistiche *(Stats)*

At the top you can pick the period (7 days, 30, 90, 1 year, all) and the categories. The tiles show the total, daily average,
record day and trend (how much your daily time grows or shrinks each week).

| Chart | What it shows |
|---|---|
| **Settimana per settimana** *(Week by week)* | Each bar is a whole week: 168 hours, Monday to Sunday. It holds games, series, movies and anime with their colors, then the rest of your waking time, sleep and, for the current week, the hours still to come. The numbers on the right are the total and the share of your **waking time**. The tiles above split **this week** by category. A table lists every week with hours per category, % of waking time, % of the week and sleep. Nights without sleep data count at your sleep goal. |
| **Giorno per giorno** *(Day by day)* | Stacked bars per category, a line for the 7-day average, and a table with the exact numbers |
| **Ore della giornata** *(Hours of the day)* | Average minutes per day in each hour: where your time sits within the 24 hours |
| **Settimana × ore** *(Week × hours)* | Weekday × hour map; lighter means more time |
| **Fine serata per giorno della settimana** *(End of the evening by weekday)* | Each dot is an evening. An evening lasts until 5 am, so playing at 1:30 on Thursday counts for Wednesday evening. If one weekday stands out, the chart says so, e.g. *"On Wed you stop at 02:08 on average, 2h 07m later than other days"*. |
| **Titoli con più tempo** *(Titles with the most time)* | Your top titles in the period |

Hover over any bar, dot or cell for the details.

## 😴 Sonno *(Sleep)*

**How it is measured.** For each night, the sleep estimate is the longest break in PC use between the evening and the morning.
It is a **maximum**: if you stay awake on your phone after turning off the PC, you sleep less than that. Under
**Notte per notte** *(Night by night)* you can enter the real times (bed → wake) for any night. They replace the estimate, and
**Usa la stima** *(Use estimate)* switches back to it.

- **Obiettivo** *(Goal)*: hours per night, 7.5 by default, editable at the top.
- **Tiles**: average of the last 7 nights, **Debito di sonno** *(Sleep debt)* over the last 7 nights, nights below the goal, average times.
- **Da dove partire** *(Where to start)*: your usual wake-up time, the time to be in bed by, the time to **stop games and videos**
  (one hour earlier), and five practical tips.
- **Ore di sonno per notte** *(Hours of sleep per night)*, **Orari** *(Times)*: a bar from bed to wake-up, with a dot where you stopped playing.
- **Sonno per sera della settimana** *(Sleep by evening of the week)*: shows which evening is followed by your shortest night.
- **Cosa c'entra la sera** *(What the evening has to do with it)*: average sleep after evenings with gaming past 23:30 compared with
  the other evenings, and after evenings with at least 30 minutes of screens in the 2 hours before bed.

## ⏰ Stop-time reminder

If a game is in the foreground or a video is playing near your stop time, a small notice appears at the **top right**, with a sound.
It stays above the game or the video and doesn't take the keyboard or mouse away from it.

- **15 minutes before**: a heads-up, *"Tra 15 minuti si chiude"* *(Closing in 15 minutes)*.
- **At stop time**, and then **every 20 minutes** while you keep going, until 5 am.
- Buttons: **Ok, chiudo** *(OK, closing)*, and **Ancora 15 min** *(15 more min)*, which snoozes the reminder for 15 minutes.
  The notice closes by itself after 40 seconds.
- **Stop time**, set in the Sleep page:
  - **Automatica** *(Automatic)*: your average wake-up over the last 2 weeks, minus your sleep goal, minus one hour, rounded to 5 minutes;
  - 23:00 until at least 3 nights are recorded;
  - **Fissa** *(Fixed)*: a time you choose.
  The **Attivo** *(On)* checkbox turns the reminder off, and **Prova l'avviso** *(Test the notice)* shows it right away.
- **Com'è andata** *(How it went)*: for each evening you see when the notice came, when you actually stopped, how many minutes
  later, and how many times you snoozed. A summary on top reads like *"you stopped within 15 minutes on 3 evenings out of 9"*.

> Games in **exclusive fullscreen** draw over every other window, so the notice can't be seen there; you still hear the sound.
> With borderless / windowed fullscreen, the default in most recent games, it shows normally.
