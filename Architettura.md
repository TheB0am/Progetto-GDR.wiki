# 🏗️ Architettura e Package

Il progetto non segue un framework MVC in senso stretto, ma applica lo
stesso principio di fondo — **separare cosa il gioco *è* da come viene
*giocato* e da come viene *mostrato*** — organizzando il codice in sei
package, ciascuno con una responsabilità precisa.

```
org.it.unicam.cs.mpgc.rpg125943.model
org.it.unicam.cs.mpgc.rpg125943.engine
org.it.unicam.cs.mpgc.rpg125943.engine.auto
org.it.unicam.cs.mpgc.rpg125943.engine.turns
org.it.unicam.cs.mpgc.rpg125943.persistence
org.it.unicam.cs.mpgc.rpg125943.ui
```

## `model` — il dominio del gioco

Contiene tutto ciò che il gioco *è*, indipendentemente da come ci si gioca
o da come viene salvato:

* `Entity` — classe astratta base, con stamina, attacco, difesa, velocità,
  livello, exp e la logica di combattimento condivisa (`attack`,
  `dodgeChance`, `takeDamage`)
* `Player` — il personaggio del giocatore, unico a implementare
  `Esperienza`
* `Enemy` / `Boss` — gli avversari
* `Styles` — i quattro stili di combattimento, con le proprie statistiche
  di base e di crescita
* `Opponents` — il "contenuto della campagna": la lista dei nemici e la
  scelta casuale del boss, usata sia dalla modalità automatica che da
  quella a turni
* `AttackResult`, `Esperienza` — rispettivamente il risultato immutabile di
  un attacco e l'interfaccia per guadagnare esperienza

Nessuna classe in `model` conosce JavaFX, il salvataggio su file o la
console: può essere testata in totale isolamento.

## `engine` — il motore di combattimento condiviso

* `BattleEngine` — gestisce lo scambio di colpi tra due `Entity`, sia in
  automatico (`runBattle`) sia turno per turno (`playerTurn`). Espone
  l'interfaccia `BattleListener` per notificare gli eventi a chi lo usa.

## `engine.auto` — la modalità automatica (console)

* `GameSession` — fa combattere il player contro tutta la lista di nemici
  e il boss finale, senza interazione turno per turno
* `Main` — punto di ingresso della versione console: legge nome e stile da
  tastiera, avvia `GameSession`, stampa gli eventi

## `engine.turns` — la modalità a turni (UI)

* `Turns` — l'equivalente di `GameSession` ma a scambi singoli: ogni
  chiamata ad `attack()` esegue un solo turno. Tiene lo stato tra un click
  e l'altro (nemico corrente, progresso, esito) ed è l'unica classe che la
  UI usa per gestire una battaglia.

`engine.auto` ed `engine.turns` non dipendono l'una dall'altra: entrambe
si appoggiano a `Opponents` (in `model`) per sapere chi sono gli
avversari, invece che l'una conoscere i dettagli dell'altra.

## `persistence` — salvataggio e caricamento

* `PlayerData`, `EnemyData` — le forme "piatte" di `Player` e
  `Enemy`/`Boss`, pensate per essere serializzate in JSON
* `GameSaveData` — l'intero stato di una partita salvata (personaggio +
  nemici + progresso + eventuale boss)
* `SaveManager` — legge/scrive i file JSON nella cartella `Saves`, gestisce
  l'elenco e l'eliminazione dei salvataggi

## `ui` — l'interfaccia grafica JavaFX

* `App` — punto di ingresso dell'applicazione: costruisce le tre schermate
  e gestisce solo la navigazione tra loro, senza contenere logica di gioco
* `MenuScreen`, `SaveListScreen`, `GameScreen` — le tre schermate, ognuna
  responsabile solo della propria UI e del proprio comportamento

## Perché questa separazione

Package diversi per responsabilità diverse permette, ad esempio, di
cambiare completamente l'interfaccia (o aggiungerne una nuova, es. web)
senza toccare `model` o `engine`; di cambiare il formato di salvataggio
(da JSON a un database) toccando solo `persistence`; di riusare lo stesso
motore di combattimento sia in console che a turni. Per l'analisi completa
di come questa struttura rispetta i principi SOLID, vedi la pagina
dedicata.