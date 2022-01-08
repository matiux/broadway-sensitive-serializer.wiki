# Introduzione

L'idea dietro a questo progetto è quella di rendere compliant un sistema CQRS + ES, nello specifico implementato attraverso la libreria [Broadway](https://github.com/broadway/broadway), con il regolamento generale sulla protezione dei dati (GDPR), in particolare con il diritto all'oblio.

## CQRS
CQRS (Command Query Responsibility Segregation) punta a separare le responsabilità per le query e per i comandi. Si tratta di un pattern che separa le operazioni di lettura e scrittura su un determinato modello. Questo, nella pratica, vede oggetti concreti differenti e separati in modelli di scrittura e modelli di lettura. Questo pattern può quindi portare ad avere differenti tabelle o data store in cui i dati sono separati in base a che si tratti di un comando (scrittura) o di una query (lettura). Separazione a parte, verrà comunque persistito l'ultimo stato del modello come avviene nei sistemi CRUD tradizionali.

## ES
ES (Event Sourcing), utilizzato insieme a CQRS, "trasforma" la parte di scrittura dei modelli del CQRS, in un susseguirsi di eventi che vengono persistiti in un Event Store, una specifica tabella o data store che funge da registro cronologico e immutabile degli eventi. L'idea è che i comandi eseguiti su un modello, generano eventi che vengono persistiti nell'event store. In questa tabella ci sono tutti gli eventi occorsi per un determinato modello. L'event store è quindi un sistema di registrazione di tutti gli eventi che, se riapplicati dal primo all'ultimo al modello, lo portano al suo ultimo stato. Diversamente potrebbe essere possibile vedere lo stato di un modello indietro nel tempo. 

## Immutabilità dell'event store