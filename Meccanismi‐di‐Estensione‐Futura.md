# Meccanismi di Estensione Futura (SOLID)

Il punto di forza dell'architettura è la stretta aderenza al **Dependency Inversion Principle (DIP)**.

La logica di dominio (motore RPG, collisioni, calcolo del Karma) è completamente cieca rispetto a JavaFX. I controller non istanziano mai finestre grafiche in modo diretto, ma invocano metodi definiti in interfacce pure come `BattleCallbacks` e `GameNavigationCallbacks`. Inoltre, la stocastica è astratta tramite l'interfaccia `RandomSource`, permettendo l'iniezione di seed fissi durante i test di unità.

Questo approccio garantisce un'estendibilità estrema: per effettuare un *porting* del gioco su una piattaforma mobile o sul Web, basterebbe creare nuove classi View che implementano queste interfacce grafiche. Il codice all'interno dei package `model` e `controller` rimarrebbe invariato al 100%.