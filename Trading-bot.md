# Trading bot (optional)

If you also run a **Python trading bot** on your PC, PassionOrganizer can show it in its own sidebar section,
📈 **Bot di trading** *(Trading bot)*. The bot stays a separate program, and its automatic runs are still started by the
Windows Task Scheduler. PassionOrganizer reads the bot's status and reports, and can launch a few commands that **never send orders**.

## Requirements

The bot folder must contain:

| File | Used for |
|---|---|
| `bot.py` | Required: the folder is accepted only if it's there. Commands are run as `python bot.py prova` / `stato`. |
| `config.json` | Mode (`esecuzione.modalita`: `simula`, `demo`, `reale`) and strategy |
| `stato_bot.json`, `andamento.csv` | Last run, blocked flag, capital day by day |
| `simulazione.json` | Open positions of the simulation |
| `scopritore_portafoglio.json` | Value of the "Scopritore" *(Discoverer)* simulated portfolio, if present |
| `report/confronto.html`, `report/scopritore.html`, `report/report.html` | The reports shown in the section |
| `bot.log`, `scopritore.log` | Errors of the last run |

Missing files are simply skipped.

## Setup

**Impostazioni** *(Settings)* → **📈 Bot di trading** → paste the bot folder (the one containing `bot.py`) → **Salva** *(Save)*.
The section appears in the sidebar. Clear the field to hide it again. The path is saved only in your local `config.json`.

## What the section shows

- **Modalità** *(Mode)*: 🧪 simulation, 🎮 IG demo account, or ⚠ live account; plus the strategy.
- **Capital** of the bot with its change since the start and the number of open positions; **Discoverer portfolio** value.
- **Giri automatici** *(Automatic runs)*: every Task Scheduler task that launches this folder's `bot.py`, with last run,
  result (✓ succeeded / ⚠ failed) and next run.
- A red box when the last run wrote an error to `bot.log` or `scopritore.log`, or when the bot is **blocked**
  (loss limit reached or `STOP.txt` present).
- **Buttons**, each showing its output right below. None of them sends orders:

  | Button | Command |
  |---|---|
  | 🔄 **Aggiorna il riepilogo** *(Refresh the summary)* | regenerates `report/confronto.html` |
  | 👀 **Ordini di oggi (senza inviarli)** *(Today's orders, without sending)* | `bot.py prova` |
  | 📋 **Stato e ultimi ordini** *(Status and last orders)* | `bot.py stato` |
  | 📂 **Apri la cartella** *(Open folder)* | opens the bot folder |

- **Reports inside the window**, in three tabs: 📈 **Mercati del bot** *(Bot markets)*, 🦄 **Scopritore** *(Discoverer)* and
  🧪 **Backtest**, each with its last update time.

## How the positions are doing

The bot's reports include a section called **Come stanno andando i titoli** *(How the positions are doing)*. It is meant for
someone who is not an expert:

- a one-sentence summary, e.g. *"16 open positions: 3 in profit, 2 at a loss, 11 flat"*, with the overall result;
- cards with the total in profit, the total at a loss, the **best** and the **worst** position;
- rows in green (▲ in profit), red (▼ at a loss) or neutral (= flat), each with a bar showing how far the price has moved;
- how much room is left before the **automatic sale** (stop), with ⚠ when less than a third of the starting distance is left;
- **filters**: in profit, at a loss, open or closed positions, and a search box;
- **sorting**: highest % gain, highest % loss, gain or loss in money, closest to the automatic sale, newest, name.
  Clicking the column headers sorts too.

How each position is judged:
- **in profit** means the price is up at least 0.5% and the result after costs is positive;
- **at a loss** means the price is down at least 0.5% and the result is negative;
- **flat** covers everything else: an almost unchanged price, or a price that is up but not yet enough to cover the costs.

> PassionOrganizer only reads the bot's files and runs the commands listed above. It never changes the bot's
> configuration and never places orders.
