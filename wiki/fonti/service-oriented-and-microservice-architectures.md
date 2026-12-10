---
tipo: fonte
titolo: "Service-Oriented and Microservice Architectures"
file_raw: "07-Service-Oriented and Microservice Architectures-final.pdf"
pagine: "1-84"
data_ingest: 2026-12-10
formato: slide-pdf
riferimento_libro: "Richardson — Microservices Patterns (esempio FTGO)"
argomenti: ["SOA", "REST", "SOAP", "OpenAPI", "orchestrazione", "coreografia", "monolite modulare", "architettura esagonale", "microservizi", "proprietà dei dati", "2PC", "saga"]
---

# Service-Oriented and Microservice Architectures (Lezione 10)

**Fonte:** [[07-Service-Oriented and Microservice Architectures-final.pdf]] (84 pagine, prof.ssa Anna Rita Fasolino).

## Sommario

La lezione spiega come progettare servizi, farli interoperare e scegliere confini di deployment coerenti con gli attributi di qualità. FTGO illustra integrazione, decomposizione, proprietà dei dati e recupero dai guasti. PICUS mostra la consegna asincrona di un report e propone un'attività di progettazione.

## Corrispondenza slide e pagine wiki

| Pagine | Argomento | Pagina wiki |
|---|---|---|
| 1–17 | Presentazione, storia, servizio e contratto, SOA, FTGO, sistema legacy e provider di pagamento | [[servizi-e-soa]] |
| 18–19, 23–33 | Comandi, query, eventi, HTTP, REST, SOAP/WSDL, OpenAPI ed evoluzione dei contratti | [[contratti-e-api-di-servizio]] |
| 20–22 | Sincrono e asincrono, timeout, invio asincrono di report in PICUS | [[comunicazione-sincrona-e-asincrona]] |
| 34–42 | Broker, discovery, gateway, ESB e costi di mediazione | [[intermediari-di-servizio]] |
| 43–47 | Orchestrazione, coreografia e rifiuto dell'ordine in FTGO | [[orchestrazione-e-coreografia]] |
| 48–71 | Monolite modulare, Ports and Adapters, scala, confini, dati, librerie, rilascio e valutazione | [[microservices]] |
| 72–82 | ACID, 2PC, guasti parziali, compensazioni, saga, osservabilità e test | [[saga]] |
| 83–84 | Progettare un'estrazione dal monolite di PICUS | [[progettare-un-microservizio-picus]] |

La teoria è raccolta in [[corso-completo#Lezione 10 — Architetture orientate ai servizi e a microservizi]].

## Domande da esame

- Che cos'è un servizio e cosa deve specificare il suo contratto? Come si distingue l'enfasi della SOA da quella dei microservizi?
- Come si gestiscono compatibilità ed evoluzione di un'API? Quali sono i vincoli di REST?
- Quale costo introducono broker, gateway ed ESB? Come differiscono orchestrazione e coreografia?
- Quando estrarre un servizio da un monolite modulare? Quali evidenze giustificano il costo della distribuzione?
- Come si distinguono transazione locale, 2PC e saga? Che cosa cambia tra rifiuto del ristorante e timeout del pagamento?

_Aggiornato: 2026-12-10 — sostituita la versione da 47 pagine con quella definitiva_
