# Installazione e avvio

## Requisiti

- **Windows 10 o 11**
- **Python 3.10+** ([python.org](https://www.python.org/downloads/), spunta *"Add Python to PATH"* durante l'installazione)
- **Microsoft Edge WebView2** — già presente su Windows aggiornati; serve per la finestra dell'app

## Installazione

1. Scarica il progetto: pulsante verde **Code → Download ZIP** su GitHub, ed estrailo in una cartella (es. `C:\Programmi\Gestore giochi`).
   Oppure, con git: `git clone https://github.com/Xytr4s/gestore-giochi.git`
2. Apri PowerShell nella cartella e installa le dipendenze:
   ```
   pip install -r requirements.txt
   ```
3. Avvia l'app con un doppio clic su **`Gestore giochi.bat`**, oppure:
   ```
   pythonw app.py
   ```

Al primo avvio l'app crea `config.json` e fa la **prima scansione** dei dischi (con un paio di migliaia di cartelle richiede qualche minuto). La libreria si riempie man mano mentre scansiona.

> ⚠️ Prima di tutto, vai in **Impostazioni** e controlla che le cartelle dei giochi siano le tue (vedi [[Configurazione|Configurazione]]).

## Modi di avvio

| Comando | Effetto |
|---|---|
| `pythonw app.py` | Finestra propria, come un normale programma (chiudendola si chiude l'app) |
| `python app.py --browser` | Apre l'interfaccia nel browser su `http://127.0.0.1:5577` |
| `pythonw app.py --avvio` | Come il primo, ma dopo 20 secondi aggiorna la libreria (usato all'avvio di Windows) |

L'app funziona **solo sul tuo PC** (`127.0.0.1`): non è raggiungibile da altri computer. L'unica connessione esterna serve a scaricare le copertine dal negozio Steam.

## Collegamento sul desktop

Tasto destro sul desktop → *Nuovo → Collegamento* →
- Percorso: `C:\Percorso\di\pythonw.exe "C:\Percorso\Gestore giochi\app.py"`
- *Inizia in*: la cartella del progetto.

## Avvio automatico con Windows

In **Impostazioni** spunta *"Apri il Gestore Giochi all'avvio di Windows"*. Togli la spunta per disattivarlo.
