# Configurazione

Le impostazioni stanno in **`config.json`**, nella cartella dell'app, creato al primo avvio. Le cartelle dei giochi si possono modificare anche da **Impostazioni** nell'app; il resto si modifica con il Blocco note (poi **↻ Aggiorna**).

## Esempio

```json
{
  "fonti": ["H:\\Games", "F:\\Games", "Y:\\Games", "F:\\Amazon Games\\Library"],
  "contenitori": ["H:\\Games\\__ins", "H:\\Games\\INS"],
  "recenti": ["H:\\Games\\__ins"],
  "steam": true,
  "exe_scelti": {}
}
```

> Nel JSON le barre rovesciate vanno raddoppiate: `H:\\Games`.

## Le voci

| Voce | Significato |
|---|---|
| `fonti` | Cartelle principali dei giochi: **ogni sottocartella è un gioco**, ogni file `.rar/.zip/.7z/.iso/.exe/.msi` è un installer/archivio. |
| `contenitori` | Sottocartelle di una fonte che **non sono un gioco** ma ne contengono altri (es. una cartella `__ins` con i giochi nuovi). Le sottocartelle `_Installer` sono riconosciute in automatico. |
| `recenti` | Contenitori i cui giochi compaiono in **Recenti**. Se i nomi iniziano con un numero (`0042_Nome`), quel numero dà l'ordine. |
| `steam` | `true` per leggere le librerie Steam da `libraryfolders.vdf`. |
| `exe_scelti` | Eseguibile scelto a mano per un gioco (lo compila l'app quando usi *"Usa questo"* nel dettaglio). |

## Steam

Le librerie Steam vengono trovate da sole, su qualsiasi disco: non vanno messe in `fonti`. Per ogni gioco l'app legge nome, cartella, dimensione e ID dal file `appmanifest_*.acf` e lo avvia con `steam://rungameid/…`.

## File generati

| File | Contenuto |
|---|---|
| `dati.json` | Catalogo dei giochi (con le dimensioni in cache, per scansioni veloci) |
| `copertine.json` | Abbinamento gioco → ID Steam per le copertine |
| `registro.json` | Operazioni annullabili |
| `eliminati.json` | Storico delle eliminazioni definitive |
| `app.log` | Log del server |

Sono tutti locali e personali: sono esclusi dal repository.
