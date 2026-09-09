# Dichiarazione Utilizzo Intelligenza Artificiale

## Refactoring architetturale e code-review (Claude, Gemini)

Gli strumenti di intelligenza artificiale (Claude e Gemini) sono stati impiegati per finalità di code-review, debugging e refactoring architetturale, preservando l'autorialità logica e narrativa del progetto originale. Lo scopo era imparare ad applicare correttamente i principi SOLID e le pratiche di Clean Code viste a lezione su un progetto reale già funzionante, non delegare le scelte di design.

L'AI ha supportato i seguenti passaggi tecnici:

* Identificazione e risoluzione dell'anti-pattern "God Object" (frammentazione del Router originale in micro-controller specializzati come `OverlayManager` e `InputController`).
* Sostituzione del type-checking (catene di `instanceof`) con un design basato sul polimorfismo, DTO e `enum` (`ChallengeType`).
* Astrazione della casualità (implementazione dell'interfaccia `RandomSource` per garantire la testabilità del Model).
* Isolamento della UI tramite l'implementazione del pattern a Callback per disaccoppiare View e Controller.
* Individuazione di bug concreti durante la revisione.
* Scrittura guidata dei test unitari JUnit 5 (`PlayerTest`, `EnemyTest`, `RoomTest`, `BattleEngineTest`), resi deterministici grazie all'iniezione di `RandomSource`.

## Generazione degli asset grafici (Gemini)

Gli asset grafici del gioco — sprite del personaggio, sfondi delle sette stanze e frammenti di lore — sono stati generati tramite Gemini, a partire da prompt basati sul worldbuilding narrativo definito per il progetto. Lo scopo era ottenere una coerenza visiva stilisticamente omogenea con la narrazione, in assenza di competenze di illustrazione digitale. La scrittura dei prompt, la selezione delle immagini e l'integrazione nel progetto sono competenze acquisite durante il progetto.