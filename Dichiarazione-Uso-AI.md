# Dichiarazione dettagliata di uso di strumenti di AI

Durante lo sviluppo di GridWar è stato utilizzato **Claude (Anthropic)** come supporto alla programmazione. Questa pagina descrive nel dettaglio in quali fasi e con quali modalità ne è stato fatto utilizzo.

## Scopo dell'utilizzo

L'AI non è stata utilizzata per progettare il gioco da zero o per generare l'intero codice in autonomia. È stata impiegata principalmente come:
1. **Revisore di codice**, per individuare bug logici, incompatibilità tra classi dopo un refactoring.
2. **Supporto al debug**, per interpretare stack trace ed errori a runtime;
3. **Supporto nella stesura del foglio di stile CSS** dell'interfaccia grafica.

Ogni modifica proposta è stata letta, compresa e discussa prima di essere integrata nel progetto, e successivamente testata eseguendo l'applicazione.

## Esempi concreti di bug individuati e corretti

### Bug di identità degli oggetti dopo la serializzazione JSON
`BattleMap` manteneva un invariante secondo cui ogni `Unit` nel registro interno (`activeUnits`) doveva coincidere, come riferimento, con l'occupante della cella corrispondente. Serializzando lo stato con Gson, questo invariante si sarebbe rotto: la libreria non preserva l'identità tra riferimenti condivisi nello stesso grafo di oggetti, e avrebbe creato due istanze indipendenti della stessa unità dopo un caricamento. Risolto rendendo il registro `transient` e ricostruendolo dalla griglia subito dopo il caricamento. Lo stesso tipo di problema, identificato per analogia, riguardava il riferimento separato all'arma equipaggiata in `Unit`: è stato eliminato spostando lo stato "equipaggiata" direttamente in `Weapon` come singola fonte di verità.

### Ricorsione infinita nella serializzazione polimorfica
L'adapter Gson scritto per gestire la serializzazione polimorfica di `Item` (necessaria perché la classe è abstract) richiamava il `JsonSerializationContext` principale anche per serializzare i campi specifici della sottoclasse concreta. Poiché l'adapter era registrato su tutta la gerarchia di `Item`, questo causava una chiamata ricorsiva all'adapter stesso, terminando in uno `StackOverflowError` al primo tentativo di salvataggio con un'unità equipaggiata. Risolto introducendo un'istanza Gson "grezza" separata, priva dell'adapter, usata esclusivamente per (de)serializzare i dati specifici della sottoclasse.

### Priorità errata tra azione e movimento nella gestione del click
Nel controller della schermata di battaglia, una cella poteva risultare contemporaneamente "raggiungibile" e "nel raggio d'azione" (i due insiemi si sovrappongono geometricamente). La logica di gestione del click controllava prima la possibilità di agire: se la cella era vuota (nessun nemico, alleato o muro da colpire), il click veniva interpretato come un'azione fallita e annullato, impedendo all'unità di muoversi anche se la cella di destinazione era perfettamente raggiungibile. Il problema è stato individuato analizzando un log di debug con le coordinate cliccate e gli insiemi di celle raggiungibili/attaccabili, e corretto verificando la presenza di un bersaglio effettivo nella cella prima di dare priorità all'azione sul movimento.


## Modalità di lavoro

In tutti i casi, il flusso seguito è stato:
1. condivisione del codice scritto autonomamente.
2. revisione e segnalazione di problemi specifici, con spiegazione della causa.
3. discussione delle alternative di correzione.
4. applicazione della correzione.
5. verifica manuale eseguendo l'applicazione.

Il codice prodotto con il supporto dell'AI non è stato copiato senza comprensione, ogni classe modificata è stata letta e compresa prima di essere utilizzata.