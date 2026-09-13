# 🎮 Funzionalità del Gioco

## Creazione del personaggio

All'avvio di una nuova partita, il giocatore sceglie:

* **Nome** del proprio pugile
* **Stile di combattimento**, tra quattro disponibili:
  * **Brawler** — molta stamina, statistiche bilanciate.
  * **In-Fighter** — alto attacco, cresce rapidamente in potenza offensiva.
  * **Defense Lab** — alta difesa, pensato per resistere a lungo.
  * **Out-Boxer** — alta velocità, punta su schivata.

Ogni stile parte con statistiche base diverse e sale di livello con
incrementi diversi (stamina, attacco, difesa, velocità) — le differenze
sono definite interamente nell'enum `Styles`.

## Progressione della partita

Il giocatore affronta in sequenza:

1. Una lista di **nemici normali**, generati con statistiche casuali
   scalate sul livello (stamina, attacco, difesa, velocità, exp).
2. Un **boss finale**, scelto a caso tra quattro boss fissi con statistiche
   preimpostate a mano.

Dopo ogni nemico normale sconfitto il personaggio recupera completamente la
stamina; 

## Sistema di combattimento

* **Schivata**: la probabilità di schivare un colpo dipende dalla propria
  velocità rispetto a quella dell'avversario, con un minimo garantito del
  5% e un tetto massimo del 75%.
* **Danno**: calcolato con una formula di riduzione percentuale basata
  sulla difesa del bersaglio (non sottrazione diretta), con un minimo di 1
  danno sempre garantito anche contro difese molto alte.
* **Esperienza e livelli**: solo il giocatore guadagna esperienza
  sconfiggendo un avversario; la soglia di exp necessaria per il livello
  successivo cresce del 20% ad ogni salita.


## Salvataggio e caricamento

* Si possono creare **più salvataggi**, ciascuno con un nome scelto dal
  giocatore al momento del salvataggio.
* Ogni salvataggio conserva lo **stato esatto** della partita: il
  personaggio, tutte le statistiche esatte dei nemici incontrati (comprese
  quelle di un nemico affrontato solo a metà), e — se applicabile — il boss
  con cui si era in scontro.
* Dal menu si può **caricare** un salvataggio esistente per riprendere
  esattamente da dove si era interrotta la partita, oppure **eliminare**
  uno o più salvataggi selezionandoli dalla lista.

## Menu di navigazione

* **Nuova Partita** — crea un personaggio e inizia da zero.
* **Carica Partita** — mostra l'elenco dei salvataggi disponibili.
* **Esci** — chiude l'applicazione.
* **Torna al menu**, disponibile anche a battaglia in corso, per tornare al
  menu principale senza dover concludere lo scontro.