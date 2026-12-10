---
tipo: esercizio
argomento: "Microservizi"
difficolta: alta
fonte: "07-Service-Oriented and Microservice Architectures-final.pdf#page=83"
---

# Progettare un microservizio PICUS

> 📄 Fonte: [[07-Service-Oriented and Microservice Architectures-final.pdf#page=83]]–[[07-Service-Oriented and Microservice Architectures-final.pdf#page=84]]. A p. 22 lo stesso sistema illustra la [[comunicazione-sincrona-e-asincrona|consegna asincrona di un report]].

## Consegna

1. **Responsabilità.** Scegli una capacità coesa gestita dal monolite. Delimita ciò che include ed esclude.
2. **Motivazione.** Indica l'attributo di qualità da migliorare e formula uno scenario misurabile.
3. **Proprietà dei dati.** Identifica i dati del servizio, come vi accede il monolite e come rimuovere le dipendenze dalle tabelle condivise.
4. **Contratto pubblico.** Definisci le operazioni API o i messaggi principali con ingressi, uscite ed errori.
5. **Interazioni.** Rappresenta un caso d'uso completo con un diagramma di sequenza. Indica chiamate sincrone e messaggi asincroni.
6. **Consistenza e guasti.** Spiega confini transazionali, stati intermedi e recupero. Dove rilevanti, tratta timeout, tentativi e duplicati.
7. **Estrazione e deployment.** Descrivi come spostare funzionalità e dati e come rilasciare il servizio in modo indipendente.
8. **Valutazione.** Confronta l'estrazione con il mantenimento della capacità come modulo. Proponi un esperimento che misuri il beneficio atteso.

Per motivare le scelte, usa i criteri di [[microservices]] e gli [[scenari-di-qualita]]. Se l'interazione comprende più transazioni, valuta le condizioni illustrate in [[saga]].

_Aggiornato: 2026-12-10 — Lezione 10, pp. 83–84_
