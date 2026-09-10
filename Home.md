# Purgatorio RPG - Documentazione Tecnica

Progetto d'esame per il corso di Informatica per la Comunicazione Digitale (Università degli Studi di Camerino), sviluppato da Nicoletta Ciaffoni.

## Funzionalità Implementate

Il gioco si sviluppa come un'avventura narrativa ed esplorativa arricchita da meccaniche RPG classiche, strutturata sui seguenti pilastri:

* **Progressione su 7 Piani:** l'esplorazione procedurale si articola su sette livelli sequenziali, che rappresentano l'ascesa purificatrice (o la discesa) dell'entità spettrale.
* **Movement System:** movimento fluido da tastiera (W, A, S, D / Frecce), vincolato entro i limiti esplorabili di ogni stanza.
* **Generazione procedurale:** calcolo stocastico delle posizioni di spawn di boss e frammenti, con controlli anti-sovrapposizione tra le due entità.
* **Sistema di Karma e Scelte Morali:** le decisioni del giocatore (es. affrontare i rimorsi o fuggire sacrificando punti Karma) influenzano direttamente l'esito finale della partita.
* **Combattimento Emotivo:** sistema a turni in cui il giocatore deve sfruttare specifiche "Virtù" (Pazienza, Coraggio, Perdono) per contrastare l'aura emotiva del nemico (Rabbia, Paura, Colpa).
* **Anomalie:** eventi casuali generati durante le battaglie (es. "Patto con l'Ignoto") che costringono a scelte istantanee di rischio/ricompensa.
* **Zainetto Spirituale:** inventario per la raccolta dei frammenti di lore. Il ritrovo di una memoria già nota innesca una *Risonanza Spirituale* che cura il giocatore invece di aggiungere un duplicato.
* **Persistenza JSON:** salvataggio e caricamento automatico delle statistiche del giocatore, incluso il piano raggiunto, per riprendere la partita esattamente dove interrotta.
* **Dannazione Ciclica (New Game+):** se il giocatore raggiunge l'ultimo piano con un Karma insufficiente, il gioco si riavvia in un loop. Il personaggio conserva livello, statistiche e ricordi sbloccati, ma i nemici scalano di difficoltà a ogni ciclo.

## Indice della Wiki

* [[Responsabilità Individuate](https://github.com/iRqven/progetto-rpg-129543/wiki/Responsabilita%E2%80%90Individuate)](https://github.com/iRqven/progetto-rpg-129543/wiki/Responsabilita%E2%80%90Individuate) — l'architettura MVC del progetto.
* [[Classi e Interfacce Principali](https://github.com/iRqven/progetto-rpg-129543/wiki/Classi%E2%80%90e%E2%80%90Interfacce%E2%80%90Principali)](https://github.com/iRqven/progetto-rpg-129543/wiki/Classi%E2%80%90e%E2%80%90Interfacce%E2%80%90Principali) — ogni classe con la relativa responsabilità.
* [[Persistenza dei Dati](https://github.com/iRqven/progetto-rpg-129543/wiki/Persistenza%E2%80%90dei%E2%80%90Dati)](https://github.com/iRqven/progetto-rpg-129543/wiki/Persistenza%E2%80%90dei%E2%80%90Dati) — organizzazione dei dati e meccanismo di salvataggio.
* [[Meccanismi di Estensione Futura](https://github.com/iRqven/progetto-rpg-129543/wiki/Meccanismi%E2%80%90di%E2%80%90Estensione%E2%80%90Futura)](https://github.com/iRqven/progetto-rpg-129543/wiki/Meccanismi%E2%80%90di%E2%80%90Estensione%E2%80%90Futura) — come il progetto è predisposto per nuove piattaforme.
* [[Utilizzo Intelligenza Artificiale](https://github.com/iRqven/progetto-rpg-129543/wiki/Utilizzo%E2%80%90Intelligenza%E2%80%90Artificiale)](https://github.com/iRqven/progetto-rpg-129543/wiki/Utilizzo%E2%80%90Intelligenza%E2%80%90Artificiale) — dichiarazione dettagliata d'uso dell'AI.