# 🔄 Estendibilità del Sistema e Miglioramenti Futuri

## Cosa è già facile estendere

Grazie alle scelte architetturali descritte nelle pagine precedenti, oggi
è semplice:

* **Aggiungere uno stile di combattimento** — basta una nuova costante in
  `Styles`, nessun'altra classe va toccata
* **Aggiungere un boss** — basta aggiungerlo all'array in
  `Opponents.randomBoss()`, un solo punto per entrambe le modalità di gioco
* **Aggiungere nemici alla campagna standard** — basta una riga in
  `Opponents.defaultEnemies()`
* **Cambiare come viene salvata la partita** (es. tornare a un database)
  senza toccare `model`, `engine` o `ui`, perché tutto passa da
  `SaveManager`
* **Aggiungere una nuova interfaccia** (es. web) riusando `model` ed
  `engine` così come sono

## Cosa richiederebbe un intervento più ampio

### Azioni di combattimento oltre "Attacca"

Oggi il turno del giocatore è cablato su una sola azione:
`BattleEngine.playerTurn` chiama sempre `player.attack(enemy)`. Aggiungere
bottoni come **Difendi** o **Schiva** richiederebbe di introdurre
un'astrazione per l'azione scelta, ad esempio:

```java
public interface PlayerAction {
    AttackResult execute(Player actor, Entity target);
}
```

con implementazioni concrete (`AttackAction`, `DefendAction`,
`DodgeAction`), e un `BattleEngine.playerTurn` che riceve l'azione invece
di assumerla. La UI avrebbe un bottone per azione, ciascuno che chiama
`session.playTurn(new DefendAction())` invece che sempre l'attacco.
Aggiungere una quinta azione in futuro diventerebbe, a quel punto, solo
una nuova classe.

### Sistema di inventario

Seguirebbe la stessa infrastruttura: una classe `Item` con un effetto (es.
cura X stamina), una `Inventory` posseduta dal `Player`, e "usa oggetto"
implementato come un'altra `PlayerAction` (`UseItemAction(Item item)`).

### Nemici deterministici anche dopo il salvataggio

Come già segnalato nella pagina sulla persistenza, `Opponents` genera
statistiche casuali ad ogni chiamata. Per una coerenza completa tra
sessioni, si potrebbe introdurre un seed fisso per la generazione, così
che la stessa campagna produca sempre gli stessi nemici.

### Ulteriore separazione in package

Il modulo `ui` potrebbe a sua volta essere scomposto (es. un package
dedicato ai componenti riutilizzabili), se la UI crescesse ulteriormente
in complessità — ma per le dimensioni attuali del progetto non è
necessario.