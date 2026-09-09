# Dichiarazione Utilizzo Intelligenza Artificiale

Gli strumenti di intelligenza artificiale (Claude e Gemini) sono stati impiegati esclusivamente per finalità di code-review, debugging e refactoring architetturale, preservando l'autorialità logica e narrativa del progetto originale. 

L'AI ha supportato i seguenti passaggi tecnici:
*   Identificazione e risoluzione dell'anti-pattern "God Object" (frammentazione del Router originale in micro-controller specializzati come `OverlayManager` e `InputController`).
*   Sostituzione del *type-checking* (catene di `instanceof`) con un design basato sul polimorfismo, DTO e `enum` (`ChallengeType`).
*   Astrazione della casualità (implementazione dell'interfaccia `RandomSource` per garantire la testabilità del Model).
*   Isolamento della UI tramite l'implementazione del pattern a Callback per disaccoppiare View e Controller.