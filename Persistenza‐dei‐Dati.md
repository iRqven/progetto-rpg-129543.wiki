# Persistenza dei Dati

## Organizzazione dei dati

Il progetto distingue due categorie di stato, con esigenze di persistenza diverse:

* **Stato del giocatore (`Player`)**: dati che rappresentano la progressione personale — statistiche di combattimento, Karma, livello, esperienza, ricordi raccolti, posizione, genere dello sprite, piano corrente e numero di run. È l'unico oggetto che ha senso mantenere tra un avvio e l'altro dell'applicazione.
* **Stato del mondo (`Room`, `Challenge`)**: le sette stanze e le rispettive sfide vengono ricostruite proceduralmente a ogni avvio tramite `RoomFactory.createRooms()`, sempre con le sfide non completate. Questa scelta è intenzionale, non una limitazione: il gioco consente solo un avanzamento in avanti tra i piani (`GameState.nextRoom()` non ha un equivalente "indietro"), quindi il giocatore non ha mai bisogno di rivisitare una stanza già superata. L'unico dato che serve recuperare per riprendere la run nel punto esatto è l'indice del piano corrente, che infatti viaggia dentro `Player` (campo `pianoCorrente`) invece che nello stato delle singole stanze.

Questa separazione tiene il formato di salvataggio piccolo e semplice, evitando di dover serializzare l'intero albero di sfide/enemy/testi narrativi a ogni partita.

## Meccanismo di salvataggio

Il salvataggio avviene tramite la libreria **Jackson**, che serializza `Player` in formato JSON su un file locale (`savegame.json`), creato nella directory di lavoro dell'applicazione.

Dettagli implementativi (in `PersistenceManager`):

* La visibilità di Jackson è impostata su `PropertyAccessor.FIELD` con `Visibility.ANY`, quindi la serializzazione legge/scrive direttamente i campi dell'oggetto senza richiedere getter e setter dedicati per ognuno.
* Il caricamento restituisce un `Optional<Player>`: se il file non esiste (primo avvio) o la lettura fallisce, si ottiene `Optional.empty()` e `PurgatorioApp` crea un `Player` nuovo, senza propagare eccezioni all'avvio.
* Il salvataggio avviene automaticamente ai momenti chiave della partita: al passaggio di piano, all'uscita dal gioco (tramite il ciclo di vita `Application.stop()`), e a ogni New Game+.