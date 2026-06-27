# Funzionalità implementate

## Mappa e terreno
- Mappa di battaglia a griglia bidimensionale (`BattleMap`), con celle (`Cell`) che possiedono un tipo di terreno (`TerrainType`): pianura, foresta, montagna, muro permanente, muro distruttibile.
- Ogni terreno ha un costo di movimento e un bonus difensivo proprio, usati rispettivamente dal calcolo del movimento e dal calcolo del danno in combattimento.
- I muri distruttibili hanno punti vita propri e possono essere abbattuti in combattimento, trasformandosi permanentemente in pianura.
- Tre mappe giocabili (`MapLevel`), ciascuna con un tema di terreno e una disposizione di unità differente: una mappa aperta orientata ai principianti, una mappa con un muro fortificato da abbattere per dividere due zone, e una mappa con un mix sparso di foresta/montagna popolata da un numero elevato di nemici.

## Unità e classi
- Sei classi di unità (`UnitClass`): Warrior, Mage, Archer, Knight, Thief, Healer, ciascuna con un proprio profilo di crescita statistica al level up.
- Sistema di statistiche (`Stats`) con HP, attacco, difesa, resistenza, velocità, movimento.
- Inventario limitato (3 oggetti) per unità, con equipaggiamento di un'arma alla volta.
- Progressione tramite esperienza con level up e bonus statistici delegati alla classe dell'unità.
- Permadeath: un'unità sconfitta non può più essere curata e viene rimossa dalla mappa a fine turno.

## Combattimento
- Triangolo delle armi con vantaggio/svantaggio percentuale sul danno, gestito direttamente dall'enum `WeaponType`.
- Calcolo del danno basato su attacco dell'attaccante, moltiplicatore del triangolo, difesa/resistenza del difensore (in base al tipo d'arma) e bonus difensivo del terreno occupato dal difensore.
- Contrattacco del difensore se ancora in vita e in gittata.
- Attacco a un muro distruttibile per abbatterlo, con danno calcolato dalle statistiche dell'attaccante.
- Cura di un'unità alleata tramite bastone (Healer) o tramite pozioni curative consumabili dall'inventario.
- Esperienza guadagnata in base all'esito dello scambio.

## Movimento e turni
- Calcolo delle celle raggiungibili tramite un algoritmo di tipo Dijkstra, che tiene conto dei costi di terreno variabili; le unità nemiche occupano celle e bloccano quindi il passaggio su di esse, mentre le unità alleate bloccano solo la sosta, non il passaggio.
- Calcolo del raggio d'attacco/cura in base alla gittata dell'arma equipaggiata.
- Ogni unità può muoversi una volta e compiere un'azione (attacco, cura, uso di un oggetto o "Wait") una volta per turno.
- Avanzamento di fase (turno giocatore → turno nemico) con verifica delle condizioni di vittoria/sconfitta a fine turno.

## Intelligenza artificiale
- Le unità nemiche, durante il proprio turno, individuano l'unità del giocatore più vicina, si avvicinano se non sono già in gittata, e attaccano se possibile.

## Interfaccia grafica
- Realizzata in JavaFX secondo il pattern FXML + Controller, con un foglio di stile CSS dedicato per la presentazione visiva.
- Schermate: menu principale, selezione del livello, gestione dei salvataggi (caricamento ed eliminazione), schermata di battaglia, schermata di fine partita.
- Evidenziazione delle celle raggiungibili e attaccabili tramite sprite del terreno dedicati.

## Persistenza
Salvataggio e caricamento della partita in formato JSON, con possibilità di nominare, elencare ed eliminare salvataggi multipli. Dettagli nella pagina [Persistenza dei dati](Persistenza-Dati).