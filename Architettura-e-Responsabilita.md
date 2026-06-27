# Architettura e responsabilità delle classi
 
Il progetto è organizzato in quattro package principali, secondo un'architettura a livelli che riflette la separazione tra modello, persistenza, logica di gioco e interfaccia grafica:
 
```
it.unicam.cs.mpgc.rpg123743
├── model       — entità di dominio, nessuna dipendenza da UI o persistenza
├── repository  — persistenza dei dati (interfaccia + implementazione JSON)
├── service     — logica di gioco (movimento, combattimento, turni, salvataggio)
├── ui.javafx   — interfaccia grafica (controller, viste, gestione delle scene)
└── util        — classi di utilità trasversali, non legate a un singolo livello
```
 
Questa separazione è pensata per rispettare il principio di Dependency Inversion


## Package `model`
 
- **`Position`** — Value object immutabile per le coordinate sulla griglia, calcola la distanza di Manhattan.
- **`TerrainType`** — Enum di configurazione immutabile dei tipi di terreno (costo movimento, bonus difensivo, HP del muro).
- **`Cell`** — Stato di una singola cella: terreno, occupante, HP del muro distruttibile.
- **`BattleMap`** — Stato della griglia di gioco. Unico punto d'ingresso per posizionare/spostare/rimuovere unità, garantendo la coerenza tra la griglia e il registro interno delle unità attive.
- **`Faction`** — Enum delle due fazioni (giocatore/nemico).
- **`UnitClass`** — Enum di configurazione delle classi e dei bonus di crescita per ciascuna classe di unità.
- **`WeaponType`** — Enum delle sei tipologie d'arma (Spada, Ascia, Lancia, Arco, Magia, Bastone). Incapsula la relazione di vantaggio/svantaggio del triangolo (Spada→Ascia→Lancia→Spada, ±20% di danno). Arco, Magia e Bastone sono sempre neutrali.
- **`Stats`** — Contenitore delle statistiche di un'unità. Applica danno, cura e gli incrementi di livello come operazioni aritmetiche pure, senza conoscere regole di gioco né decidere autonomamente quali bonus assegnare (le stats da incrementare al level up rimane a `UnitClass`).
- **`Item`** (abstract) — Stato comune di un oggetto dell'inventario (nome, descrizione, durabilità) e gestione del consumo degli utilizzi.
- **`Weapon`** — Specializzazione di `Item`: bonus d'attacco, gittata, tipo, stato di equipaggiamento.
- **`Consumable`** (abstract) — Specializzazione di `Item`: definisce il contratto comune per gli oggetti ad effetto delegando l'effetto specifico alle sottoclassi.
- **`HealingPotion`** — Consumabile concreto che cura una quantità fissa di HP.
- **`Unit`** — Aggregato che rappresenta un'unità: identità, fazione, classe, statistiche, posizione, inventario, stato del turno. Unico punto d'ingresso per modificare gli HP (`heal`/`takeDamage`), applicando regole di gioco (permadeath) prima di delegare a `Stats`.
- **`CombatResult`** (record) — Value object immutabile con l'esito di uno scambio di combattimento, usato per il log e l'eventuale UI.
- **`GameState`** — Stato radice di una sessione di gioco: turno, fase corrente, mappa, nome del salvataggio.
- **`MapLevel`** — Enum di configurazione dei livelli giocabili.


## Package `repository`
 
- **`GameRepository`** — Interfaccia che definisce il contratto di persistenza (save/load/list/delete), indipendente dal backend concreto.
- **`JsonGameRepository`** — Implementazione su file JSON dell'interfaccia, una sessione per file.
- **`ItemTypeAdapter`** — Adapter Gson per la serializzazione/deserializzazione polimorfica della gerarchia di `Item`.
- **`RepositoryException`** — Eccezione unchecked che disaccoppia il livello `service` dai dettagli di I/O del backend di persistenza.


## Package `service`
 
- **`MovementService`** — Calcolo delle celle raggiungibili (Dijkstra), del raggio d'attacco/cura ed esecuzione sicura di uno spostamento.
- **`CombatService`** — Risoluzione di uno scambio di combattimento completo (attacco, contrattacco, esperienza).
- **`EnemyService`** — IA del turno nemico: scelta del bersaglio, avvicinamento, attacco.
- **`TurnService`** — Avanzamento di fase, verifica delle condizioni di vittoria/sconfitta, rimozione delle unità sconfitte.
- **`SaveService`** — Facade sul `GameRepository` per le operazioni di salvataggio, verso il resto dell'applicazione.


## Package `ui.javafx`
 
- **`JavaFXApp`** — Punto di ingresso dell'applicazione. Nessuna logica di gioco.
- **`SceneManager`** — Composition Root: istanzia tutti i service di business e gestisce le transizioni tra schermate, iniettando le dipendenze nei controller.
- **`MainMenuController`, `LevelSelectionController`, `SaveSelectionController`, `GameOverController`** — Controller delle rispettive schermate non di battaglia.
- **`BattleController`** — Orchestratore della schermata di battaglia: interpreta i click del giocatore (selezione, movimento, attacco, cura, uso oggetti) e li traduce in chiamate ai service, senza contenere regole di gioco proprie.
- **`BattleUIManager`** — Rendering della UI di battaglia (griglia, pannello unità, log di combattimento). Riceve dati già calcolati e li traduce in nodi grafici, senza alcuna logica di gioco.
- **`MapCellNode`** — Nodo grafico di una singola cella della griglia (terreno, evidenziazione, unità, indicatore del muro).


## Package `util`
 
- **`GameStateFactory`** — Factory statica che costruisce lo stato iniziale di gioco per ciascun livello (`MapLevel`): genera la griglia di terreno, posiziona unità giocatore e nemiche con statistiche, arma equipaggiata e una pozione curativa nell'inventario. Centralizza tutti i dati delle tre mappe (`Ashborne Plains`, `Wall Breach`, `Tangled Highlands`) in un unico punto, separando i dati di configurazione iniziale dalla logica di gioco vera e propria.


## Risorse
Oltre al codice Java, il progetto include una cartella `resources` con gli asset statici usati dall'interfaccia grafica:
 
- **`sprites/terrain/`** — texture dei tipi di terreno, incluse le varianti colorate usate per evidenziare le celle raggiungibili (es. `plain-blue.png`) e attaccabili (es. `plain-red.png`).
- **`sprites/units/`** — sprite delle unità, distinti per classe e fazione (giocatore/nemico).
- **File `.fxml`** (uno per schermata: menu principale, selezione livello, selezione salvataggio, battaglia, fine partita) — definiscono la struttura dei nodi grafici di ciascuna scena, caricati dai rispettivi controller tramite `FXMLLoader`.
- **`style.css`** — foglio di stile condiviso che definisce l'aspetto visivo dei componenti JavaFX in tutte le schermate.

Tenere questi asset separati dal codice Java permette di modificare l'aspetto grafico del gioco (nuovi sprite, layout delle schermate, stile visivo) senza toccare la logica applicativa.
Tutti gli sprite utilizzati in questo progetto sono stati reperiti su [The Spriters Resource](https://www.spriters-resource.com/)

- **SRP**: ogni classe ha una responsabilità singola e dichiarata.
- **OCP**: `UnitClass`, `TerrainType`, `MapLevel` sono enum di configurazione — aggiungere una nuova classe, terreno o livello non richiede modifiche al codice che li usa. La gerarchia `Item → Consumable → HealingPotion` permette di aggiungere nuovi tipi di oggetto per estensione.
- **LSP**: le sottoclassi di `Item` e `Consumable` sono sempre utilizzabili ovunque sia richiesto il tipo base, senza restringere il contratto.
- **ISP**: `GameRepository` espone solo le operazioni di persistenza necessarie al resto dell'applicazione.
- **DIP**: `SaveService` dipende da `GameRepository` (interfaccia), non da `JsonGameRepository`, disaccoppiando la logica applicativa dal backend di persistenza concreto — confermato dal wiring in `SceneManager`, che costruisce `new SaveService(new JsonGameRepository(...))` passando l'implementazione concreta come `GameRepository` generico. `BattleController`, a sua volta, non dipende da `GameRepository` né da `SaveService` direttamente nella sua implementazione interna: riceve `SaveService` (così come `CombatService`, `MovementService`, `TurnService`, `EnemyService`) già istanziato tramite il metodo `init`, senza mai costruire questi service autonomamente. L'inversione del controllo sulla creazione delle dipendenze è quindi centralizzata in `SceneManager`, che agisce da Composition Root.
 