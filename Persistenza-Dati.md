# 💾 Persistenza dei Dati (JSON & Gson)

## La scelta: JSON invece di un database

Inizialmente si era considerato Hibernate con un database H2 locale, ma
per le esigenze del progetto — salvare lo stato di una partita, senza
relazioni complesse tra entità né query — si è scelto un approccio più
semplice: file JSON scritti/letti con la libreria **Gson**. Zero
configurazione, nessun server né schema da mantenere, file leggibili anche
a occhio con un editor di testo.

## Le classi del package `persistence`

### `PlayerData` / `EnemyData`

Sono le forme "piatte" e serializzabili di `Player` e di `Enemy`/`Boss`:
solo campi semplici (stringhe, numeri, booleani), un costruttore vuoto
richiesto da Gson, e due metodi speculari:

* `fromEntity(...)` / `fromPlayer(...)` — cattura lo stato esatto di
  un'entità di dominio nella forma salvabile
* `toEnemy()` / `toPlayer()` — ricostruisce l'entità di dominio a partire
  dai dati salvati

`EnemyData` ha in più un campo `bossType`, che ricorda se l'entità
originale era un `Boss` (per preservarne il tipo esatto al caricamento —
vedi la pagina sui principi SOLID, sezione Liskov).

Queste classi vivono nel package `persistence`, separato da `model`: i
costruttori di `Player`, `Enemy` e `Boss` sono `protected` (solo per uso
interno al dominio), quindi `PlayerData`/`EnemyData` ricostruiscono le
entità tramite factory method pubblici dedicati (`Player.restore(...)`,
`Enemy.restore(...)`, `Boss.restore(...)`), pensati apposta per la
ricostruzione da stato completo e distinti dai factory usati per creare un
personaggio nuovo (`Player.of(...)`).

### `GameSaveData`

Rappresenta l'intero stato di una partita salvata:

* il personaggio (`PlayerData`)
* lo stato esatto di **tutti** i nemici della sessione (`List<EnemyData>`)
  — non solo quali sono stati sconfitti, ma le statistiche esatte
  (stamina compresa) di quello eventualmente affrontato solo a metà
* l'indice di progresso nella lista nemici
* se si stava affrontando il boss, e in tal caso le sue statistiche esatte

### `SaveManager`

Il punto di accesso unico alla persistenza:

* `save(...)` — scrive un `GameSaveData` come file JSON
* `load(saveName)` — legge e deserializza un salvataggio dal nome
* `listSaves()` — elenca i nomi di tutti i salvataggi presenti
* `delete(saveName)` — elimina un salvataggio
* `hasAnySave()` — usato per abilitare/disabilitare "Carica Partita" nel menu

## Salvataggi multipli

Ogni salvataggio ha un nome scelto dal giocatore (richiesto con una
finestra di dialogo al momento del salvataggio), che diventa il nome del
file JSON nella cartella `Saves/` (ripulito dai caratteri non validi per
un nome di file). Questo permette di avere più partite in corso
contemporaneamente, ciascuna caricabile e cancellabile indipendentemente
dalla schermata "Carica Partita".

## Un limite noto

La lista di nemici della campagna (`Opponents.defaultEnemies()`) genera
statistiche **casuali** ad ogni chiamata. Salvare la partita conserva le
statistiche esatte dei nemici *già incontrati* (compreso quello in corso),
ma se si aggiungessero nuovi nemici alla lista standard dopo un
salvataggio, quelli non ancora incontrati seguirebbero la nuova
generazione — un compromesso accettato per la semplicità del sistema
attuale.