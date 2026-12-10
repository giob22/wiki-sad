---
tipo: entità
categoria: stile
famiglia: "service-oriented"
---

# Microservices (microservizi)

## Contesto e soluzione

> 📄 Fonte: [[07-Service-Oriented and Microservice Architectures-final.pdf#page=6]], [[07-Service-Oriented and Microservice Architectures-final.pdf#page=15]], [[07-Service-Oriented and Microservice Architectures-final.pdf#page=48]]–[[07-Service-Oriented and Microservice Architectures-final.pdf#page=59]]

Un'architettura a microservizi scompone un'applicazione in servizi **rilasciabili indipendentemente**. Ogni servizio realizza capacità di business coese ed espone contratti API o di messaggistica. La dimensione dipende dal dominio e dalle responsabilità dei team. La [[servizi-e-soa|SOA]] enfatizza l'integrazione di capacità tramite contratti. Nei microservizi assumono particolare importanza il confine di business, il rilascio indipendente e il controllo decentralizzato dei dati. Entrambi possono usare orchestrazione, coreografia e protocolli diversi.

![[lez10-soa-p59-ftgo-microservizi.png]]
*I client di FTGO entrano attraverso un gateway. Orders, Restaurant, Kitchen e Delivery espongono API e possiedono i dati di propria competenza. Gli scambi fra servizi attraversano confini di rilascio e di guasto.*

Un **monolite modulare** raggruppa le capacità in moduli con interfacce esplicite, ciascuno eventualmente proprietario delle proprie tabelle. L'unico deployment permette di cambiare insieme moduli e schema e semplifica l'esecuzione locale. Dipendenze crescenti, build lunghe e un unico processo di rilascio possono rallentare i team. Sia il monolite sia i servizi possono usare **Ports and Adapters**. Gli adattatori in ingresso invocano i casi d'uso attraverso le porte. Il nucleo dichiara i contratti di cui ha bisogno in uscita, che gli adattatori implementano con tecnologie reali o sostituti per i test.

## Confini e proprietà dei dati

> 📄 Fonte: [[07-Service-Oriented and Microservice Architectures-final.pdf#page=62]]–[[07-Service-Oriented and Microservice Architectures-final.pdf#page=69]]

- **Confini:** un team è responsabile di una capacità riconoscibile. Funzioni che cambiano insieme, comunicano spesso o condividono invarianti stringenti sono candidate a stare nello stesso servizio.
- **Dati:** il servizio decide schema, accesso e aggiornamenti. Può usare un database dedicato per maggiore isolamento o uno schema privato con permessi in un database condiviso. In questo secondo caso si gestisce meno infrastruttura e alcuni guasti possono coinvolgere più servizi.
- **Modelli:** Orders ha bisogno degli articoli e dei prezzi, Delivery degli indirizzi e delle istruzioni. Il dominio comune può essere rappresentato in modi diversi.
- **Interazioni:** per visualizzare ordini, pagamenti e consegne si compongono risposte o modelli di lettura. Per aggiornamenti soggetti a una regola comune si coordinano transazioni locali, per esempio con una [[saga]].
- **Librerie condivise:** riducono la duplicazione per esigenze come logging e autenticazione. Ogni servizio deve poter adottare le nuove versioni autonomamente. Condividere modelli di dominio può obbligare all'evoluzione congiunta.
- **Rilascio:** una pipeline può pubblicare il solo servizio modificato se API e messaggi restano compatibili. Una modifica trasversale richiede accordi sui contratti e sull'ordine degli aggiornamenti.

## Attributi di qualità e scelta

> 📄 Fonte: [[01-IntroductionOnSoftwareArchitecture.pdf#page=3]], [[07-Service-Oriented and Microservice Architectures-final.pdf#page=60]]–[[07-Service-Oriented and Microservice Architectures-final.pdf#page=61]], [[07-Service-Oriented and Microservice Architectures-final.pdf#page=69]]–[[07-Service-Oriented and Microservice Architectures-final.pdf#page=71]]

| Aspetto | Beneficio possibile | Costo o condizione |
|---|---|---|
| Modificabilità e rilascio | Sviluppo, test e rilasci autonomi | Contratti compatibili, test automatici e responsabilità operative |
| Scalabilità | Si replica la capacità sotto carico | Database contesi e dipendenze sincrone lente possono limitare il beneficio |
| Disponibilità | Confini di guasto più circoscritti | Chiamate remote, intermediari condivisi e catene sincrone possono propagare i guasti |
| Consistenza | Controllo dello schema da parte del proprietario | Letture e aggiornamenti tra servizi richiedono coordinamento esplicito |
| Gestione operativa | Pipeline e diagnostica per servizio | Monitoraggio, tracing distribuito e recupero per operazioni trasversali |

Per valutare l'estrazione di Orders, FTGO confronta la replica del monolite modulare con la replica indipendente di Orders. Il confronto considera tempi di risposta, richieste al secondo, contesa, esigenze di rilascio e sforzo operativo. Un picco localizzato è lo stimolo. Il confine proposto deve consentire al servizio di controllare i dati e contenere i costi delle interazioni residue.

## Connessioni

- [[strutture-componenti-e-connettori]] e [[architetture-multi-tier]] per le viste e le unità di deployment.
- [[contratti-e-api-di-servizio]], [[intermediari-di-servizio]] e [[orchestrazione-e-coreografia]] per le interazioni.
- [[progetto-di-corso]] per il ruolo dei bounded context e dei microservizi ([[00_IntroduzioneAlCorso_SAD.pdf#page=24]], [[00_IntroduzioneAlCorso_SAD.pdf#page=25]]).
- [[progettare-un-microservizio-picus]] e [[service-oriented-and-microservice-architectures]] per esercizio e riepilogo.

_Aggiornato: 2026-12-10 — integrazione delle slide definitive della Lezione 10_
