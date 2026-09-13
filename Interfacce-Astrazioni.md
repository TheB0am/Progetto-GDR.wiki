# 🔌 Interfacce e Astrazioni

## `BattleEngine.BattleListener`

```java
public interface BattleListener {
    void onAttack(AttackResult result);
    void onBattleEnd(Entity winner, Entity loser);
}
```

È l'astrazione che disaccoppia il motore di combattimento (`BattleEngine`)
da come i suoi eventi vengono presentati. `BattleEngine` non sa se chi lo
ascolta stampa su console, scrive in un log grafico o fa qualsiasi altra
cosa — sa solo che riceverà una notifica ad ogni attacco e alla fine di
ogni scontro. Implementata da:

* `Main` (package `engine.auto`) — stampa gli eventi su console
* `GameScreen` (package `ui`) — scrive gli eventi nel log testuale della
  finestra di gioco

## `Esperienza`

```java
public interface Esperienza {
    void gainExp(double quantita);
}
```

Separa "chi può guadagnare esperienza" dal resto della gerarchia di
`Entity`. Solo `Player` la implementa: `Entity.attack()` controlla con
`instanceof Esperienza` se l'attaccante può accumulare exp, invece di
avere un metodo `gainExp` vuoto/inutilizzato su `Enemy` e `Boss`.

## `Entity` (classe astratta)

Non è un'interfaccia in senso stretto, ma svolge lo stesso ruolo di
astrazione: `Player`, `Enemy` e `Boss` condividono tutti la stessa API
(`attack`, `takeDamage`, `heal`, `isAlive`, i getter delle statistiche),
cosicché il motore di combattimento (`BattleEngine`, `Turns`,
`GameSession`) può far scontrare qualsiasi coppia di `Entity` senza sapere
di che sottotipo si tratti.

## Interfacce funzionali (Java standard library)

Diverse parti del codice usano le interfacce funzionali di
`java.util.function` come callback, evitando di dover creare interfacce
proprie apposite:

* `Consumer<Enemy>` / `Consumer<Boss>` — usati nei costruttori di
  `Turns` e nel metodo `GameSession.play(...)` per notificare "è comparso
  un nuovo nemico/boss", senza che `Turns`/`GameSession` debbano conoscere
  la UI o la console che li ha passati
* `Runnable` — usato dalle schermate JavaFX (`MenuScreen`,
  `SaveListScreen`, `GameScreen`) per esporre "hook" come
  `setOnNewGame(Runnable action)`: la schermata non sa cosa succede quando
  l'utente preme un bottone, sa solo che deve eseguire l'azione registrata
* `Consumer<String>` / `Consumer<List<String>>` — usati da `SaveListScreen`
  per notificare "l'utente ha scelto di caricare/eliminare questi
  salvataggi", senza che la schermata conosca `SaveManager`

Questo pattern è lo stesso alla base della separazione tra `App` e le tre
schermate: ognuna espone cosa può succedere tramite callback, e solo `App`
decide cosa fare quando succede.