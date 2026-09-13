# 🧩 Principi SOLID applicati

## Single Responsibility Principle

**Prima**: la classe `App` costruiva tutte e tre le schermate della UI,
teneva ogni bottone/label/campo, e conteneva anche la logica di gioco
(creare il player, gestire i turni, salvare/caricare) — una "God class"
con troppe ragioni per cambiare.

**Ora**: `App` ha l'unica responsabilità di costruire le tre schermate e
gestire la navigazione tra loro. `MenuScreen`, `SaveListScreen` e
`GameScreen` sono classi separate, ognuna responsabile solo della propria
UI e del proprio comportamento.

## Open/Closed Principle

**Prima**: aggiungere un nuovo stile di combattimento richiedeva
modificare uno `switch` in `Player.levelUp()` e un altro in `App` (dove il
personaggio veniva creato) — codice esistente da toccare per ogni
estensione.

**Ora**: `Styles` è un enum che porta con sé sia le statistiche di
partenza sia gli incrementi di livello. Aggiungere un nuovo stile
significa aggiungere una nuova costante in `Styles`; `Player` e la UI non
vanno più toccati.

Lo stesso principio è applicato alla scelta del boss e alla lista nemici:
prima la logica di scelta del boss era duplicata in due classi diverse
(violando anche il DRY), ora vive in un solo posto (`Opponents`) usato da
entrambe le modalità di gioco.

## Liskov Substitution Principle

**Prima**: un `Boss` salvato e poi ricaricato da un file tornava sempre un
`Enemy` generico — un'entità ricaricata non si comportava più (a livello
di tipo) come l'originale, rompendo la sostituibilità.

**Ora**: `EnemyData` ricorda esplicitamente se l'entità salvata era un
`Boss` e lo ricostruisce come tale (`Boss.restore(...)`), cosicché
un'entità ricaricata da salvataggio è realmente intercambiabile con quella
originale, anche per controlli come `instanceof Boss`.

## Interface Segregation Principle

Le interfacce del progetto sono già piccole e coese fin dall'inizio:
`BattleListener` ha due soli metodi strettamente correlati
(`onAttack`/`onBattleEnd`), `Esperienza` ne ha uno solo (`gainExp`).
Nessuna classe è costretta a implementare metodi che non usa.

## Dependency Inversion Principle

`BattleEngine` comunica con l'esterno solo tramite l'astrazione
`BattleListener`, non conosce direttamente `Main` o `GameScreen`.

`GameScreen` va oltre: riceve `BattleEngine` e `SaveManager` dall'esterno
tramite il costruttore (dependency injection), invece di crearseli da solo
con `new` al proprio interno. Questo significa che `GameScreen` dipende
solo dalle astrazioni che le vengono passate, senza decidere lei come
vengono costruite le proprie dipendenze — è `App` a occuparsene, in un
unico punto centrale.