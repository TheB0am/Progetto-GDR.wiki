# 🖥️ Interfaccia Grafica (JavaFX)

## Costruita in codice, non con Scene Builder

L'interfaccia è scritta interamente in Java (layout con `VBox`/`HBox`,
componenti standard di `javafx.scene.control`), senza file FXML né Scene
Builder. Questo tiene tutta la logica di costruzione della UI vicino al
comportamento che gestisce, in classi Java normali.

## `App` — il navigatore

`App` (che estende `Application`) ha l'unico compito di costruire le tre
schermate una volta sola all'avvio e di cambiare quale viene mostrata,
tramite `stage.getScene().setRoot(...)` — senza aprire nuove finestre né
ricreare la `Scene`. Collega le azioni di una schermata (es. "premuto
Nuova Partita") alla schermata successiva da mostrare, in un unico metodo
(`wireNavigation()`) che è il solo posto dove si decide "chi fa cosa".

## `MenuScreen`

La schermata iniziale: tre bottoni (Nuova Partita, Carica Partita, Esci).
Non contiene logica: espone solo dei metodi tipo `setOnNewGame(Runnable)`
che chi la usa collega al comportamento reale.

## `SaveListScreen`

Mostra l'elenco dei salvataggi esistenti in una `ListView` a selezione
multipla:

* **Carica** si abilita solo con esattamente una riga selezionata
* **Elimina** si abilita con una o più righe selezionate, e chiede
  conferma con un `Alert` prima di procedere (l'eliminazione non è
  annullabile)

## `GameScreen`

La schermata più ricca, responsabile di:

* creazione del personaggio (nome + `ComboBox<Styles>`)
* avvio e gestione della battaglia a turni tramite `Turns`
* due pannelli di statistiche in tempo reale (personaggio e avversario
  attuale), aggiornati dopo ogni turno
* log testuale della battaglia (`TextArea`), popolato dagli eventi
  ricevuti come `BattleEngine.BattleListener`
* salvataggio (con `TextInputDialog` per il nome) e caricamento della
  partita

Riceve `BattleEngine` e `SaveManager` dal costruttore invece di crearseli
da sola (vedi la pagina sui principi SOLID, sezione Dependency Inversion).

## Flusso tipico

```
MenuScreen ──"Nuova Partita"──▶ GameScreen (creazione personaggio)
MenuScreen ──"Carica Partita"──▶ SaveListScreen ──"Carica"──▶ GameScreen (partita ripresa)
GameScreen ──"Torna al menu"──▶ MenuScreen
```

Il bottone "Torna al menu" in `GameScreen` è attivo anche a battaglia in
corso, non solo a fine partita.