# Sicurezza: anteprima, annulla, eliminazione

Il Gestore Giochi lavora su cartelle che pesano decine di GB: ogni operazione è pensata per non farti perdere nulla per sbaglio.

## Anteprima obbligatoria

Rinomina, spostamento, "metti da parte" ed eliminazione mostrano **sempre** prima un'anteprima:

- ✅ operazione pronta
- ⚠️ pronta ma con un avviso (es. *copia tra dischi lenta*, *passa da SSD NVMe a HDD USB*, *cartella di un launcher*)
- ❌ bloccata, con il motivo (es. *esiste già una cartella con quel nome*, *spazio insufficiente*)

Le operazioni bloccate vengono saltate, le altre eseguite solo dopo la tua conferma.

## Annulla

Rinomine, spostamenti e "metti da parte" vengono registrati in `registro.json`. Da **Riordina → ↶ Annulla ultima operazione** le cartelle tornano dov'erano, in ordine inverso.

## "Metti da parte" invece di cancellare

**🗑 Metti da parte** sposta il gioco in `X:\_DaEliminare` **sullo stesso disco**: è istantaneo, non copia nulla e si annulla. Quando sei sicuro, da **Spazio → ❌ Svuota** liberi davvero lo spazio.

## Eliminazione definitiva

**❌ Elimina definitivamente** cancella i file **senza passare dal Cestino** (con giochi così grandi il Cestino spesso non basterebbe e Windows li cancellerebbe comunque).

Protezioni:
- devi **scrivere `ELIMINA`** per abilitare il pulsante;
- l'anteprima mostra quanti GB stai eliminando;
- ogni eliminazione è annotata in `eliminati.json` (cosa, quando, quanto pesava);
- se un file è in uso (gioco aperto) l'app te lo dice invece di fermarsi in silenzio.

## Cosa l'app non tocca mai

- **Giochi Steam**: non vengono mai spostati, rinominati o cancellati dall'app. Per spostarli usa Steam (*Proprietà → File installati → Sposta*), per eliminarli il pulsante apre la disinstallazione di Steam.
- **Radici dei dischi** (`H:\`) e **cartelle principali dei giochi** (le "fonti" e i "contenitori" in configurazione).
- Le cartelle di raggruppamento **`_Installer`** e **`_DaEliminare`** (si può eliminare il contenuto, non la cartella intera).

## Launcher

Per cartelle di Amazon Games, Riot, Epic, Battle.net l'anteprima avvisa che dopo uno spostamento il launcher potrebbe non trovare più il gioco.
