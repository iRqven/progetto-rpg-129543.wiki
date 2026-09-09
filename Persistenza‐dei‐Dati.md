# Persistenza dei Dati

Il salvataggio avviene tramite la libreria **Jackson**, che serializza i dati in formato JSON su un file locale (`savegame.json`). 

L'architettura utilizza la classe `Player` come unico aggregato serializzato: salvando l'entità Player, si conservano non solo le statistiche di combattimento e i frammenti di memoria (inventario), ma anche il campo vitale `pianoCorrente`. Questo permette al motore di gioco di ripristinare esattamente la stanza interrotta, garantendo una ripresa della run coerente ad ogni riavvio dell'applicazione.