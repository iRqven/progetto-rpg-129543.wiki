# Classi e Interfacce Principali

Le classi sono organizzate per package secondo il pattern MVC, con l'aggiunta dei package `persistence` e `util` per isolare rispettivamente l'I/O e le funzioni di supporto condivise.

### Package api
Contratti condivisi tra Model e Controller, indipendenti da JavaFX.

| Classe / Interfaccia | Responsabilità |
| :--- | :--- |
| `Challenge` | Contratto comune di una sfida: risoluzione, tipo, stato di completamento. |
| `ChallengeType` | Enum (`COMBAT`, `SKILL_CHECK`, `NARRATIVE`) per il dispatch polimorfico. |
| `ChallengeResult` | DTO che trasporta l'esito logico di una sfida dal Model al Controller. |
| `BattleAction` | Enum delle azioni disponibili in combattimento (virtù, cura, difesa, fuga). |

### Package model
Stato di gioco puro, senza alcuna dipendenza da JavaFX.

| Classe / Record | Responsabilità |
| :--- | :--- |
| `Player` | Stato e progressione del giocatore (HP, Karma, livello, XP, inventario, posizione, piano). |
| `Enemy` | Stato del nemico in combattimento (HP e frasi relative ai tre stati emotivi). |
| `Room` | Stanza esplorabile: gestione interazioni, punti di spawn e configurazione. |
| `RoomConfig` | Record con i dati accessori di una stanza (asset porta, sfondo, frammento, memorie). |
| `RoomFactory` | Costruzione procedurale delle sette stanze con le rispettive sfide e testi. |
| `SpawnPositionGenerator` | Calcolo delle coordinate stocastiche sicure per NPC e frammenti. |
| `GameState` | Tracciamento della stanza corrente e avanzamento progressivo tra i piani. |
| `CombatChallenge` | Implementazione di `Challenge` per gli scontri contro i boss. |
| `NarrativeChallenge` | Implementazione di `Challenge` per i dialoghi narrativi e gli indizi. |
| `SkillCheckChallenge` | Implementazione di `Challenge` per le prove basate su tiro di dado. |

### Package controller
Logica di dominio (fisica, regole, navigazione), disaccoppiata dalla UI.

| Classe / Interfaccia | Responsabilità |
| :--- | :--- |
| `GameController` | Fisica del giocatore, movimento e rilevamento delle collisioni. |
| `BattleController` | Orchestrazione del flusso di combattimento (turni, vittoria, sconfitta). |
| `BattleEngine` | Regole di combattimento matematiche: calcolo danni, cure e Volontà. |
| `AnomalieEngine` | Logica stocastica degli eventi imprevisti durante la battaglia. |
| `AnomalyType` | Enum delle tipologie di anomalia attivabili. |
| `AnomalyOutcome` | Record con l'esito dell'applicazione di una scelta su un'anomalia. |
| `BattleTurnOutcome` | Record con l'esito di un turno di combattimento standard. |
| `GameRouter` | Coordina la navigazione tra le schermate; implementa i contratti di callback. |
| `OverlayManager` | Responsabilità singola: gestione centrata dei layout in sovraimpressione. |
| `GameLoopController` | Metronomo a frequenza fissa (~83 FPS) per aggiornare fisica e render. |
| `InputController` | Normalizzazione e cattura degli input da tastiera. |
| `BattleCallbacks` | Interfaccia che disaccoppia `BattleController` dalla View. |
| `GameNavigationCallbacks` | Interfaccia che disaccoppia `GameController` dalla View. |

### Package persistence
| Classe | Responsabilità |
| :--- | :--- |
| `PersistenceManager` | Serializzazione dello stato del giocatore in JSON tramite Jackson. |

### Package util
| Classe / Interfaccia | Responsabilità |
| :--- | :--- |
| `RandomSource` | Astrazione della generazione casuale per consentire test deterministici. |
| `DefaultRandomSource` | Implementazione concreta basata su `java.util.Random`. |
| `GeometryUtils` | Funzioni matematiche riutilizzabili (calcolo distanza euclidea). |
| `GameplayConstants` | Costanti di bilanciamento centralizzate (soglie Karma, XP, raggi). |
| `AssetManager` | Cache centralizzata delle immagini e gestione del ritaglio sprite sheet. |

### Package view
Rendering grafico in JavaFX, privo di logica di dominio.

| Classe | Responsabilità |
| :--- | :--- |
| `GameView` | Visualizzazione dell'area di gioco, sprite animate e sfondi. |
| `HudView` | Barra metallica superiore (Karma, livello, HP) e Zainetto Spirituale. |
| `BattleView` | Layout dell'interfaccia di scontro a turni e relativi sottomenu. |
| `UIManager` | Factory di layout per menu e dialoghi standardizzati. |
| `UIStyles` | Costanti di stile CSS condivise tra i menu e la battaglia. |
| `CharacterSelectionView` | Schermata iniziale per la scelta del genere/sprite. |
| `EntityManager` | Generazione dei nodi grafici JavaFX associati alle entità della stanza. |
| `MemoryArchiveView` | Layout di visualizzazione dello Zainetto Spirituale. |
| `MessageView` | Popup generico riutilizzabile per avvisi e testi narrativi. |
| `PauseMenuView` | Menu di pausa (salvataggio ed uscita pulita). |
| `StartMenuView` | Schermata del titolo iniziale. |

### Root Package
| Classe | Responsabilità |
| :--- | :--- |
| `PurgatorioApp` | Bootstrap dell'applicazione JavaFX e wiring delle dipendenze. |
| `Launcher` | Entry point statico alternativo per aggirare i vincoli modulari JavaFX. |