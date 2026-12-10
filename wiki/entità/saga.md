---
tipo: entità
categoria: pattern
famiglia: "service-oriented"
---

# Saga

## Problema e soluzione

> 📄 Fonte: [[07-Service-Oriented and Microservice Architectures-final.pdf#page=65]]–[[07-Service-Oriented and Microservice Architectures-final.pdf#page=67]], [[07-Service-Oriented and Microservice Architectures-final.pdf#page=77]]–[[07-Service-Oriented and Microservice Architectures-final.pdf#page=82]]

Una **saga** coordina una sequenza di transazioni locali tra servizi. Quando un passo fallisce e il processo non può proseguire, le **compensazioni** controbilanciano gli effetti già confermati. Gli stati intermedi, come un ordine in attesa con un pagamento già autorizzato, sono visibili e richiedono regole di business.

![[lez10-soa-p67-saga-ftgo.png]]
*In FTGO, Orders crea un ordine in attesa, Payments autorizza il pagamento e Restaurants comunica l'esito. Orders accetta definitivamente a condizioni soddisfatte. In caso di rifiuto si rilascia l'autorizzazione e si marca l'ordine come rifiutato.*

Un rifiuto esplicito giustifica il ramo di compensazione. Se scade il tempo di attesa mentre si autorizza il pagamento, FTGO mantiene l'ordine in attesa e cerca l'esito con lo stesso identificativo dell'operazione. Può ritentare in modo idempotente, cioè senza duplicare l'effetto. La compensazione è una nuova azione e può fallire a sua volta. Alcuni effetti, come l'invio di un'email, sono irreversibili.

## Coordinamento e alternative

> 📄 Fonte: [[07-Service-Oriented and Microservice Architectures-final.pdf#page=73]]–[[07-Service-Oriented and Microservice Architectures-final.pdf#page=76]], [[07-Service-Oriented and Microservice Architectures-final.pdf#page=79]]–[[07-Service-Oriented and Microservice Architectures-final.pdf#page=82]]

| Scelta | Meccanismo | Costi e condizioni |
|---|---|---|
| Transazione locale | Il database conferma o annulla insieme gli aggiornamenti | Le modifiche devono rientrare nello stesso perimetro transazionale |
| Two-Phase Commit (2PC) | Il coordinatore raccoglie i voti nella preparazione, registra la decisione e la comunica ai partecipanti | Richiede supporto al protocollo. Le risorse possono restare bloccate in attesa dell'esito |
| Saga orchestrata | Un coordinatore registra l'avanzamento e richiede ogni passo | Decisioni facili da individuare. Il coordinatore deve recuperare dopo i guasti |
| Saga in coreografia | I servizi reagiscono ai messaggi e pubblicano i propri esiti | Avanzamento distribuito. Ricostruire il flusso richiede seguire eventi e stati locali |

Per recuperare serve salvare quali passi sono completati, quali hanno un esito incerto e quali compensazioni restano da fare. Gli identificativi di correlazione collegano log e tracce. I test coprono contratti, adattatori, timeout, duplicati e ritardi. Le metriche misurano il lavoro in attesa e il tempo di recupero.

Vedi [[orchestrazione-e-coreografia]], [[comunicazione-sincrona-e-asincrona]] e [[microservices]].

_Aggiornato: 2026-12-10 — Lezione 10_
