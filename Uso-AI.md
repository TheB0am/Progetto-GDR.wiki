# 🤖 Uso dell'Intelligenza Artificiale

Durante la realizzazione del progetto è stato utilizzato **Claude
(Anthropic)** come assistente di programmazione. Il suo contributo si è
concentrato principalmente su:

## Discussione di scelte progettuali

* Separazione tra logica di dominio, motore di combattimento e interfaccia
  grafica
* Passaggio da un unico package a una struttura suddivisa per
  responsabilità (`model`, `engine`, `engine.auto`, `engine.turns`,
  `persistence`, `ui`)
* Confronto tra alternative concrete (es. Hibernate/H2 contro JSON/Gson
  per la persistenza), con analisi dei compromessi prima di decidere

## Individuazione e correzione di errori

* Errori di compilazione (mismatch di package, metodi con nome diverso da
  quello atteso, accesso a costruttori `protected` da package non
  autorizzati)
* Bug di comportamento (es. la generazione casuale indipendente di
  `stamina` e `maxStamina` che faceva apparire i nemici già danneggiati
  alla nascita)

## Revisione del codice

* Segnalazione di duplicazioni (es. la logica di scelta del boss ripetuta
  in due classi) e violazioni dei principi SOLID, con relative correzioni
  proposte e implementate su richiesta
* Suggerimenti di bilanciamento del gameplay, con analisi numerica delle
  formule di danno e riduzione

## Documentazione

* Commenti esplicativi nel codice e JavaDoc sui metodi principali
* Il `README.md` del progetto e questa stessa wiki

## Cosa è stato fatto dall'autore

La scrittura, l'integrazione, il testing e le decisioni finali su ogni
modifica proposta sono stati svolti dall'autore del progetto. L'assistente
ha suggerito e implementato codice su richiesta esplicita, ma ogni
correzione è stata rivista, testata e — quando necessario — corretta
ulteriormente dall'autore prima di essere accettata nel progetto.