# 📘 Welcome to the WBC Wiki!

## 🧾 Descrizione

* **Tipologia di gioco di ruolo sviluppato:** Gioco di ruolo (RPG) a turni
  ambientato nel mondo della boxe, con progressione lineare attraverso una
  sequenza di avversari e un boss finale, e gestione persistente dei
  salvataggi.
* **Ambientazione e idea principale:** Il giocatore crea il proprio
  pugile scegliendo un nome e uno **Stile di combattimento** unico tra
  quattro disponibili (Brawler, In-Fighter, Defense Lab, Out-Boxer),
  ciascuno con statistiche di partenza e crescita diverse. L'idea centrale
  è scalare la WBC (World Boxing Championship) affrontando in sequenza
  avversari generati casualmente con difficoltà crescente, fino allo
  scontro contro un campione (boss) finale, gestendo la battaglia turno
  per turno.

## 📑 Indice della Wiki

* 🎮 [Funzionalità del Gioco](https://github.com/TheB0am/Progetto-GDR/wiki/Funzionalita)
* 🏗️ [Architettura e Package](https://github.com/TheB0am/Progetto-GDR/wiki/Architettura)
* 🔌 [Interfacce e Astrazioni](https://github.com/TheB0am/Progetto-GDR/wiki/Interfacce-Astrazioni)
* 🧩 [Principi SOLID applicati](https://github.com/TheB0am/Progetto-GDR/wiki/Principi-SOLID)
* 💾 [Persistenza dei Dati (JSON & Gson)](https://github.com/TheB0am/Progetto-GDR/wiki/Persistenza-Dati)
* 🖥️ [Interfaccia Grafica (JavaFX)](https://github.com/TheB0am/Progetto-GDR/wiki/Interfaccia-Grafica)
* 🔄 [Estendibilità del Sistema e Miglioramenti Futuri](https://github.com/TheB0am/Progetto-GDR/wiki/Estendibilita)
* 🤖 [Uso dell'Intelligenza Artificiale](https://github.com/TheB0am/Progetto-GDR/wiki/Uso-AI)
* 📚 [Strumenti e Metodologie](https://github.com/TheB0am/Progetto-GDR/wiki/Strumenti-Metodologie)

## 🚀 Avvio rapido

Per testare il gioco localmente, esegui i seguenti comandi nel tuo terminale:

```
git clone https://github.com/TheB0am/Progetto-GDR.git
cd Progetto-GDR
./gradlew build
./gradlew run
```


## 📌 Informazioni sul progetto

* **Linguaggio:** Java 25
* **Build tool:** Gradle
* **Persistenza:** JSON (libreria Gson) — salvataggi multipli su file locali, nella cartella `Saves`
* **GUI:** JavaFX, costruita direttamente in codice Java (senza FXML/Scene Builder)
* **IDE consigliato:** IntelliJ IDEA
* **Package principale:** `org.it.unicam.cs.mpgc.rpg125943`