# GridWar — Wiki del progetto

## Presentazione

**GridWar** è un'applicazione Java/JavaFX sviluppata come progetto d'esame per il corso di **Modellazione e Gestione della Conoscenza**.

Il progetto implementa un **rpg strategico a turni in stile Fire Emblem**.
Il giocatore guida un party di unità, ciascuna con una propria classe, un proprio equipaggiamento e una propria progressione, attraverso scontri su mappe a griglia. Ogni battaglia si svolge a turni alternati tra giocatore e nemico in ciascun turno è possibile muovere le proprie unità per farle agire attaccando un nemico, curando un alleato, usando un oggetto oppure semplicemente attendendo.
Il combattimento è formato da un sistema di triangolo delle armi, bonus difensivi legati al terreno e contrattacchi, mentre le unità che sopravvivono ai combattimenti guadagnano esperienza e salgono di livello, diventando progressivamente più forti.

Il dominio del gioco è stato modellato distinguendo chiaramente le entità di stato, la logica delle regole e la presentazione, con l'obiettivo di ottenere un sistema in cui ogni responsabilità sia isolata, comprensibile singolarmente e facilmente estendibile.


## Indice delle pagine

- **[Funzionalità implementate](Funzionalita-Implementate)** — l'elenco completo di ciò che il gioco offre nella release attuale.
- **[Architettura e responsabilità delle classi](Architettura-e-Responsabilita)** — organizzazione dei package e ruolo di ciascuna classe principale.
- **[Organizzazione dei dati e persistenza](Persistenza-Dati)** — come viene modellato e salvato lo stato di una partita.
- **[Meccanismi di estendibilità](Estendibilita)** — come il progetto è stato pensato per accogliere nuove funzionalità senza modificare il codice esistente.
- **[Dichiarazione dettagliata di uso di strumenti di AI](Dichiarazione-Uso-AI)** — come e per cosa è stato utilizzato Claude durante lo sviluppo, con esempi concreti.

## Stato del progetto
La prima release di GridWar implementa: mappa a griglia con terreni differenti, selezione ed evidenziazione delle celle, movimento, combattimento a turni con triangolo delle armi, cura, distruzione di muri, progressione tramite esperienza e livelli, intelligenza artificiale per il turno nemico, condizioni di vittoria/sconfitta e salvataggio/caricamento della partita su file JSON.