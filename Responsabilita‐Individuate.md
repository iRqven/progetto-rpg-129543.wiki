# Responsabilità Individuate (Architettura MVC)

Il progetto aderisce rigorosamente al pattern **Model-View-Controller**, separando nettamente i ruoli:

* **Model:** Contiene lo stato di gioco puro (statistiche, inventario, configurazione delle stanze). Non ha alcuna dipendenza o conoscenza dell'interfaccia grafica.
* **View:** Gestisce esclusivamente il rendering visivo tramite JavaFX, l'impaginazione dei layout e le animazioni. Non prende mai decisioni logiche.
* **Controller:** È il "cervello" dell'applicazione. Riceve gli input, applica la logica di dominio (fisica, calcolo dei danni, navigazione) e aggiorna il Model.
* **Persistence:** Isola le operazioni di I/O, occupandosi esclusivamente di serializzare e deserializzare lo stato su disco.