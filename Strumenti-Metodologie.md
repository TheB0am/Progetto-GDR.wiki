# 📚 Strumenti e Metodologie

## Linguaggio e piattaforma

* **Java 25** — versione del linguaggio e target di compilazione
* **Gradle** come build tool

## Librerie

* **Gson** (`com.google.code.gson:gson`) — serializzazione/deserializzazione
  JSON per il sistema di salvataggio
* **JavaFX** (`javafx.controls`, `javafx.fxml`, plugin
  `org.openjfx.javafxplugin`) — interfaccia grafica, costruita in codice
  Java senza FXML/Scene Builder

## Strumenti di sviluppo

* **IntelliJ IDEA** — IDE utilizzato per lo sviluppo
* **Git** — controllo di versionei

## Metodologia di lavoro

Lo sviluppo è proceduto in modo incrementale: prima la logica di dominio e
di combattimento in isolamento (testabile senza interfaccia grafica), poi
la sua integrazione con una UI a console, poi la migrazione verso JavaFX,
poi l'aggiunta di persistenza, salvataggi multipli e infine la
riorganizzazione in package secondo responsabilità — con revisioni
successive dedicate specificamente a correttezza (bug fix), bilanciamento
del gameplay.

## Package principale

```
org.it.unicam.cs.mpgc.rpg125943
```