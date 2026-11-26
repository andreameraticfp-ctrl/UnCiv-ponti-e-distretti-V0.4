# Ponti e Distretti per Unciv - v0.4 TEST

Sviluppata sulla base della v0.3 effettivamente provata dall'utente.

## Nuovo in questa revisione

- Distretto portuale: +2 Oro e +3 Cibo per ogni espansione portuale (prima +5 Oro). Commerciale invariato: +5 Oro.
- Nuova skin del porto: banchine, deposito, gru, pesca e attracco, distinta dal mercato del distretto commerciale.
- Grafica delle caselle ponte ridisegnata: fondo acqua turchese più vicino al tileset, strada rialzata in pietra che arriva **ai bordi esatti dell'esagono**, per dare continuità visiva.
- **Nove varianti grafiche selezionabili manualmente** durante la costruzione: tre rettilinee (E-O, NE-SO, NO-SE) e sei curve (NE-E, E-SE, SE-SO, SO-O, O-NO, NO-NE). Le nuove costruzioni trasformano la casella nei rispettivi terreni ibridi. Il ponte originale è mantenuto con gli stessi identificativi della v0.3.
- Chiatta da ponte, grafica del distretto scientifico e degli altri sei distretti invariati rispetto alla versione approvata.
- Raggi territoriali e lavorabili 12; rimane il +3 Cibo sperimentale alle città connesse alla capitale, non a qualunque coppia di città.
- Le definizioni Road/Railroad sono state estese alle nuove varianti di terreno, ma **l'engine potrebbe non riconoscerle come collegamenti stradali**.

## LIMITI TECNICI DA NON CONFONDERE CON FUNZIONI OPERATIVE

1. La **selezione automatica** dello sprite secondo i vicini NON è supportata dal normale `ruleVariants` di Unciv: quel comando sceglie immagini secondo il contenuto della stessa casella, non secondo strada/terra/ponte presenti nelle sei caselle adiacenti. Perciò le 9 varianti si scelgono manualmente nel menu di costruzione della chiatta.
2. Il bug **fondazione di città sul ponte** non ha ancora una correzione dimostrata. La mod permette ancora la fondazione su alcune caselle ibride. Non fondare una città su queste caselle. Un blocco sicuro potrebbe richiedere modifiche al motore del gioco; non abbiamo alterato indiscriminatamente le regole dei coloni, che devono poter attraversare i ponti.
3. Non è confermato che il costruttore possa costruire Road/Railroad sul ponte, o che i ponti siano considerati parte della rete logistica. La possibilità di percorrere il ponte non equivale al collegamento stradale.
4. Le nuove varianti possono essere collaudate solo su ponti costruiti *dopo* l'aggiornamento; quelli precedenti mantengono la loro forma e il loro identificativo.
5. I distretti continuano a essere miglioramenti sulla casella, non altri centri cittadini. Niente evento automatico all'aumento di 10 abitanti o obbligo di adiacenza.

## Installazione via GitKraken + GitHub

1. Conserva la partita v0.3, preferibilmente esportando un salvataggio di prova.
2. Estrai lo ZIP e copia **il contenuto** della cartella `Ponti-e-Distretti-Ibrido-TEST` direttamente nella cartella principale del repository di GitKraken, sovrascrivendo i file già presenti, senza cancellare `.git`.
3. GitKraken: Stage All, commit `Ponti e Distretti v0.4`, Push.
4. Unciv sul telefono: scarica/aggiorna la mod dallo stesso URL GitHub, riavvia e seleziona la mod in una nuova partita.
5. Nella nuova partita, prova chiatta, 3 linee diritte, 6 curve, transito terra/nave, aggiornamento bonus porto e verifica di errori con `Trova errori di mod`.

## Nota di utilizzo

Per ogni ponte, scegli la variante la cui coppia di direzioni coincide con le due caselle collegate. Direzioni usate: E=est, O=ovest, NE=nord-est, NO=nord-ovest, SE=sud-est, SO=sud-ovest.

La modifica contiene file json validi e immagini impacchettate in un atlas, ma **non è stata eseguita una simulazione di gioco sul motore Unciv**. La compatibilità delle 8 nuove varianti è da testare.

Riferimenti tecnici: https://yairm210.github.io/Unciv/Modders/Creating-a-custom-tileset/ e https://github.com/hackedpassword/Z2/blob/main/HybridTileTech.md
