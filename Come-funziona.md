# Come funziona il riconoscimento

## Scansione

1. **Elenco veloce**: per ogni cartella in `fonti` (e nei `contenitori`) elenca sottocartelle e archivi.
2. **Analisi**: per ogni elemento calcola dimensione, cerca gli eseguibili (fino a 3 livelli di profondità) e gli archivi grandi.
3. **Cache**: se la cartella non è cambiata dall'ultima volta, riusa dimensione ed eseguibili già calcolati. Per questo dopo la prima scansione **↻ Aggiorna** è quasi istantaneo. *Ricalcola tutto da zero* (Impostazioni) ignora la cache.
4. **Steam**: aggiunge i giochi delle librerie Steam.

Le cartelle con permessi negati vengono saltate senza bloccare la scansione (il gioco riceve un avviso).

## Nome pulito

Dal nome della cartella vengono tolti, nell'ordine:
- il numero d'ordine iniziale `0012_` (conservato come "ordine");
- estensioni (`.rar`, `.zip`…) e tag tra parentesi (`[Repack]`, `(GOG)`);
- prefissi e suffissi dei gruppi di release (`-GRUPPO`);
- parole come *Update*, *Fix*, *Hotfix* e il seguito;
- *Early Access* (diventa un'etichetta);
- la **versione** (`v1.2.3`, `Build 12345`, `Patch 2`, anche attaccata: `Minion3.0.5`), conservata a parte;
- punti e trattini bassi usati come spazi.

Per confrontare i giochi tra loro si usa una **chiave** ancora più semplificata: minuscole, solo lettere e numeri, senza *The/Edition/GOTY/Deluxe…*, numeri romani convertiti.

## Tipo di elemento

| Tipo | Quando |
|---|---|
| **installato** | C'è un eseguibile plausibile del gioco |
| **installer** | Ci sono `setup.exe`/`install` e archivi grandi, pochi file |
| **archivio** | File `.rar/.zip/.7z/.iso/.bin` |
| **vuoto** | Meno di 1 MB |
| **senza exe** | Nessuno dei casi sopra |

## Eseguibile principale

Tra gli `.exe` trovati vengono scartati quelli di servizio (*unins, setup, redist, crash handler, updater, launcher di anticheat, editor…*). Ai rimanenti viene dato un punteggio: somiglianza del nome con il gioco, dimensione, profondità (più vicino alla radice è meglio), cartelle tipiche (`Win64`, `bin`). Se la scelta è sbagliata, nel dettaglio del gioco puoi indicare quello giusto: viene ricordato.

## Doppioni: quale copia tenere

Tra le copie dello stesso gioco (stessa chiave) viene tenuta quella con, in ordine di importanza:
1. tipo **installato**;
2. **Steam**;
3. nei **recenti**;
4. sul **disco più veloce** (NVMe > SSD > HDD > HDD USB);
5. **versione** più alta;
6. **modificata** più di recente.

In più, se la copia da tenere è installata, viene tenuto come **backup** l'archivio/installer con versione più alta (o più recente). Se restano solo gioco + backup, non viene segnalato come doppione.

## Velocità dei dischi

All'avvio l'app chiede a Windows tipo e collegamento di ogni disco (`Get-PhysicalDisk`): SSD NVMe, SSD SATA, HDD interno, HDD USB. Serve per la sezione Spazio, per la scelta della copia da tenere e per avvisarti quando sposti un gioco su un disco più lento.

## Copertine

Per i giochi Steam si usa l'immagine ufficiale. Per gli altri, in background, l'app cerca il nome sul negozio Steam (una richiesta ogni ~2 secondi) e usa la copertina solo se il nome corrisponde esattamente. I giochi senza copertina mostrano le iniziali.
