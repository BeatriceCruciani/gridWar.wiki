# Organizzazione dei dati e persistenza

## Formato e backend
La persistenza è realizzata su file JSON tramite la libreria Gson, dietro l'interfaccia `GameRepository` (package `repository`). L'unica implementazione attuale, `JsonGameRepository`, salva ogni sessione di gioco come file `.json` separato in una cartella dedicata (`~/.gridwar/saves/`), usando il nome scelto dal giocatore come nome del file.

L'uso di un'interfaccia per la persistenza, invece di una dipendenza diretta a Gson/JSON nel resto dell'applicazione, è una scelta di estendibilità. In futuro con un backend alternativo (es. database locale, servizio remoto per una versione multi-dispositivo) richiederebbe solo una nuova implementazione di `GameRepository`, senza toccare `service` o `ui.javafx`.

## Contenuto di un salvataggio
Lo stato persistito (`GameState`) include:
- il numero di turno e la fase corrente della partita;
- la mappa di battaglia, con il tipo di terreno e gli eventuali HP residui dei muri distruttibili per ogni cella;
- tutte le unità presenti sulla griglia, con statistiche correnti, livello, esperienza, posizione, inventario e arma equipaggiata;
- il nome del salvataggio.

## Problemi affrontati nella serializzazione
Durante lo sviluppo sono emersi due problemi specifici della serializzazione con Gson, descritti in dettaglio nella [Dichiarazione di uso di AI](Dichiarazione-Uso-AI):

1. **Serializzazione polimorfica.** `Item` è una classe abstract con sottoclassi concrete (`Weapon`, `HealingPotion`). Gson, di base, non sa ricostruire il tipo concreto corretto a partire da un riferimento dichiarato come `Item`. È stato introdotto `ItemTypeAdapter`, che salva il nome della classe concreta insieme ai dati specifici e lo usa per ricostruire l'oggetto corretto al caricamento.

2. **Duplicazione di identità tra riferimenti condivisi.** `BattleMap` manteneva un invariante per cui ogni `Unit` presente nel registro interno (`activeUnits`) doveva essere lo stesso oggetto referenziato dalla `Cell` che occupa. Gson, serializzando entrambi i riferimenti indipendentemente, avrebbe creato due istanze distinte della stessa unità dopo un round-trip JSON, rompendo questo invariante. Il campo `activeUnits` è stato marcato `transient` e viene ricostruito a partire dalla griglia subito dopo il caricamento.


## Operazioni supportate
- **Salvataggio (`save`)**: persiste lo stato corrente con il nome scelto dal giocatore.
- **Caricamento (`load`)**: restituisce un `Optional<GameState>`, vuoto se il salvataggio non esiste.
- **Elenco (`listSaves`)**: restituisce i nomi di tutti i salvataggi disponibili, usato dalla schermata di gestione dei salvataggi.
- **Eliminazione (`delete`)**: rimuove definitivamente un salvataggio, con conferma richiesta all'utente nell'interfaccia grafica.

Eventuali errori di I/O o di formato vengono incapsulati in `RepositoryException` (eccezione unchecked), per non costringere il resto dell'applicazione a gestire dettagli specifici del backend di persistenza.