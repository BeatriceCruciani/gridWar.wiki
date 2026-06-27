# Meccanismi di estendibilità

Questa pagina riassume i punti di estensione previsti e alcuni limiti noti.


## Nuovi contenuti di gioco
Le seguenti estensioni richiedono solo l'aggiunta di una nuova costante a un enum, senza modificare il codice che le usa:

- **Nuovo tipo di terreno**: aggiungere una costante a `TerrainType` con il proprio costo di movimento e bonus difensivo.
- **Nuova classe di unità**: aggiungere una costante a `UnitClass` con i propri bonus di crescita.
- **Nuovo livello/mappa**: aggiungere una costante a `MapLevel` e il relativo metodo di costruzione in `GameStateFactory`.
- **Nuovo tipo di oggetto consumabile**: creare una nuova sottoclasse di `Consumable`, implementando solo `applyEffect(Unit)`. La logica di gestione della durabilità è già fornita dalla classe base.


## Nuovo backend di persistenza
Grazie all'interfaccia `GameRepository`, un backend alternativo (database locale, servizio remoto) richiede solo una nuova classe che implementi l'interfaccia. `SaveService` e il resto dell'applicazione continuerebbero a funzionare senza modifiche, dato che dipendono dall'interfaccia e non da `JsonGameRepository`.


## Triangolo delle armi e nuove relazioni
Il triangolo delle armi è implementato come `switch` esaustivo in `WeaponType.getRelationAgainst`. Aggiungere un nuovo tipo d'arma che partecipa al triangolo richiede di modificare questo metodo (un enum chiuso non è "apribile" come una classe). Questa è una scelta di design deliberata: per un insieme fisso e canonico come il triangolo delle armi, un enum è più leggibile e type-safe di una struttura dati configurabile a runtime, al costo di una minore estendibilità in questo punto specifico.


## Limitazioni note
- Le dimensioni effettive delle mappe generate da `GameStateFactory` sono fissate a 10x10 per tutti i livelli, indipendentemente dai metadati dichiarati in `MapLevel` (che prevedono dimensioni diverse per livello). Allineare le dimensioni effettive ai metadati è un'estensione naturale ma non ancora implementata.
- Il bastone (`WeaponType.STAFF`) abilita un'azione di cura dedicata gestita da `BattleController`, distinta dall'attacco standard; la cura è quindi gestita a livello di interfaccia/controller piuttosto che internamente al motore di combattimento (`CombatService`). Centralizzare anche questa logica in `CombatService` (es. con un `CombatAction` polimorfico per attacco/cura) è una possibile evoluzione futura per ridurre la logica di gioco presente nel controller.