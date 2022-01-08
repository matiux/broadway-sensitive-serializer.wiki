# Introduzione

L'idea dietro a questo progetto è quella di rendere compliant un sistema CQRS + ES, nello specifico implementato attraverso la libreria [Broadway](https://github.com/broadway/broadway), con il regolamento generale sulla protezione dei dati (GDPR), in particolare con il Diritto all'oblio.

## CQRS
CQRS (Command Query Responsibility Segregation) punta a separare le responsabilità per le query e per i comandi. Si tratta di un pattern che separa le operazioni di lettura e scrittura su un determinato modello. Questo, nella pratica, vede oggetti concreti differenti e separati in modelli di scrittura e modelli di lettura. Questo pattern può quindi portare ad avere differenti tabelle o data store in cui i dati sono separati in base a che si tratti di un comando (scrittura) p di una query (lettura).