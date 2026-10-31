# Domande frequenti

**"Gioca" apre il programma sbagliato (un launcher, un configuratore…).**
Clic sul gioco → sezione *Eseguibile* → scegli quello giusto → **Usa questo**. Viene ricordato anche dopo le scansioni.

**Un gioco non compare.**
Controlla che la sua cartella sia dentro una delle `fonti` (Impostazioni). Se è dentro una sottocartella che raggruppa più giochi, aggiungi quella sottocartella ai `contenitori` in `config.json`. Poi **↻ Aggiorna**.

**Una cartella che contiene tanti giochi viene vista come un gioco solo.**
È un contenitore: aggiungila a `contenitori` in `config.json`.

**Due giochi diversi risultano doppioni (o viceversa).**
Il confronto usa il nome pulito: titoli molto simili possono confondersi. Prima di mettere da parte, controlla i percorsi nella sezione Doppioni e togli la spunta alle copie che vuoi tenere.

**Ho messo da parte qualcosa per errore.**
*Riordina → ↶ Annulla ultima operazione*. Oppure apri `X:\_DaEliminare` e sposta a mano la cartella dov'era.

**Ho eliminato definitivamente qualcosa per errore.**
L'eliminazione definitiva non passa dal Cestino e non si può annullare dall'app. In `eliminati.json` trovi l'elenco di cosa è stato eliminato. Per questo l'app propone sempre prima *Metti da parte*.

**Perché non posso spostare/eliminare i giochi Steam dall'app?**
Steam tiene traccia di dove sono i giochi: se li sposti a mano non li trova più. Usa Steam per spostarli; il pulsante 🗑 apre la disinstallazione di Steam.

**Le copertine mancano.**
Quelle dei giochi non-Steam vengono cercate in background, lentamente: con molti giochi servono decine di minuti. Se un nome non corrisponde esattamente a un gioco del negozio Steam, la copertina resta con le iniziali.

**La scansione è lenta.**
La prima scansione legge tutte le cartelle (sugli HDD USB è più lenta). Le successive riusano i dati in cache e sono quasi istantanee.

**Come chiudo l'app?**
Chiudi la finestra, oppure **⏻** in alto a destra.

**Come disattivo l'avvio automatico?**
Impostazioni → togli la spunta a *"Apri il Gestore Giochi all'avvio di Windows"*.
