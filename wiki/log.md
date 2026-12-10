# Log — Software Architecture Design

Formato entry: `## [YYYY-MM-DD] <operazione> | <dettaglio>`
Filtra ultimi 10: `grep "^## " wiki/log.md | tail -10`

---

## [2026-09-26] setup | Wiki sad inizializzato (struttura, config Obsidian da wiki-asi, 3 PDF copiati in raw/)

## [2026-09-26] ingest | Presentazione del corso (00_IntroduzioneAlCorso_SAD.pdf) | pagine coperte: 1-37
- fonte: [[presentazione-corso]]
- progetto: [[progetto-di-corso]] (metodi didattici, iterazioni, calendario, valutazione)
- overview: programma del corso in 7 blocchi con stato di copertura
- figure: 2 in raw/assets/lez00-intro-pN-*.png

## [2026-09-26] ingest | Software Architecture — An Introduction, parti 1 e 2 (01-IntroductionOnSoftwareArchitecture.pdf, 01-IntroductionOnSoftwareArchitecture-2 parte.pdf) | pagine coperte: 1-50, 1-45
- due PDF uniti in una lezione (Lezione 1) per nome e numerazione continua delle slide — da confermare
- fonti: [[introduzione-architettura-software]], [[attributi-di-qualita-e-importanza-architettura]] (con tabella pagina ↔ slide della parte 2)
- concetti creati (12): architettura-software, strutture-e-viste, strutture-di-modulo, strutture-componenti-e-connettori, strutture-di-allocazione, attributi-di-qualita, scenari-di-qualita, valutazione-attributi-di-qualita, tattiche-architetturali, pattern-architetturali, importanza-architettura-software, buone-pratiche-architetturali
- entità create (9): exam-booking-system, layered, client-server, microservices, uml, attribute-driven-design, autosar, enactest, software-architecture-in-practice
- esercizi creati (3): scenari-di-qualita-concreti, analisi-impatto-modifiche, applicazione-tattiche
- glossario: 54 termini inglese ↔ italiano
- figure: 34 in raw/assets (lez01-intro-pN-*, lez01b-qa-pN-*), tutte incorporate con didascalia; 7 diagrammi Mermaid ricostruiti (🧩)
- elaborazioni espanse: confronto definizioni 2003/2021, λ = 5000/60 ≈ 83.3 req/s contro DB a 30 tps (ρ ≈ 2.8, coda ≈ 3200 richieste, ≈ 107 s per smaltirla), analisi d'impatto passo per passo, requisiti di p.5 riscritti come scenari
- ❓ aperti: verso dell'interfaccia TestExecutor nel diagramma ENACTEST
- refusi segnalati: «Nowasdays» (p.34), «allocatedto» (p.44), «instanciates» (p.49), «Asyncronous» (parte 2 p.24)
- revisione di copertura totale: tutte le 132 pagine citate, tutte le 36 figure usate, nessun link rotto

## [2026-09-26] lint | link orfani e raggiungibilità da lezioni.md
- orfani trovati: CLAUDE.md, index, log → ora linkati da index e overview; 0 orfani, 0 link irrisolti su tutto il vault (PDF e immagini inclusi)
- CLAUDE.md: lezioni.md reso obbligatorio come hub (percorso di lettura con tutte le pagine della lezione); LINT controlla orfani (nessuno ammesso) e pagine non raggiungibili da lezioni.md
- verificato: tutte le pagine di concetti/, entità/, esercizi/, fonti/, progetto/ sono raggiungibili da lezioni.md

## [2026-09-26] riorganizzazione | lezioni.md
- un solo link per pagina in tutto il file; percorso aggregato in ordine di prima comparsa nelle slide, con tutte le pagine PDF coperte
- tolto l'elenco pagina-per-pagina con link ripetuti (la corrispondenza slide → pagina resta nelle pagine fonti/)
- Lezione 1: aggiunto ordine di lettura consigliato (senza link), con il motivo di ogni spostamento
- CLAUDE.md aggiornato con il nuovo formato e il controllo dei link ripetuti nel LINT

## [2026-09-27] setup | check-list avanzamento-studio.md
- creata dal programma ufficiale (00_IntroduzioneAlCorso_SAD.pdf pp. 15–17): 32 argomenti in 7 blocchi (A–G), caselle da fare / studiato / consolidato
- «da fare» spuntato per gli argomenti trattati in Lez. 0–1: A1, A2, B1, B2, B4, C1; B3 (classificazione a tre classi) e gli stili (solo cenni) lasciati da fare
- il file del programma indicato dall'utente non è stato trovato nel vault: usato il programma delle slide
- CLAUDE.md: regola della check-list, passo 14 dell'ingest, controllo nel LINT

## [2026-09-30] ingest | Quality Attributes of an Architecture — Availability (02-Availability.pdf) | pagine coperte: 1-23
- fonte: [[quality-attributes-availability]]
- concetti creati (2): availability, tattiche-availability; entità creata: circuit-breaker
- esercizi: calcolo-disponibilita (nuovo); casi aggiunti: scenari-di-qualita-concreti (caso 4), applicazione-tattiche (caso 5)
- aggiornate: attributi-di-qualita, tattiche-architetturali, exam-booking-system, progetto-di-corso (tabella dei gruppi di p.23, da confermare)
- derivazioni: formula MTBF/MTTR, tabella dei «nove» ricostruita (anno di 365 giorni), significato di RTO/RPO
- refusi/contraddizioni: 99,9 %/anno = 8 h 45 min 36 s (non 8 h 0 min 46 s); schema della server farm riusato accanto allo scenario dell'Exam Booking System (pp. 9, 20); «Tacticts» (p.13)
- figure: 13 in raw/assets/lez02-av-pN-*.png

## [2026-09-30] ingest | Quality Attributes of an Architecture — Modifiability (03-Modifiability.pdf) | pagine coperte: 1-33
- fonte: [[quality-attributes-modifiability]] (con tabella pagina ↔ slide: da p.22 slide = p.+1)
- concetti creati (3): modifiability, tattiche-modifiability, pattern-modifiability; entità create: plug-in, publish-subscribe; aggiornate: client-server (ora pattern, con benefici e trade-off), layered (layer pattern, layer bridging)
- esercizi: casi aggiunti a scenari-di-qualita-concreti (caso 5) e applicazione-tattiche (caso 6)
- annotazioni a mano riportate: p.10 (varianti di modificabilità, esempio SAP), p.17 (MVC e modificabilità dell'interfaccia)
- refusi: «Couple-Time Parameterization», «Ristrict Dependencies» (p.18)
- figure: 14 in raw/assets/lez03-mo-pN-*.png
- glossario: +27 termini (81 totali)
- lezioni.md: Lezioni 2 e 3 con percorso di lettura (un link per pagina) e ordine consigliato
- avanzamento-studio.md: riallineata al programma ufficiale raw/Programma Syllabus.md (nessuna spunta dell'utente da conservare); «da fare» spuntato per A1–A3, B1, B4, B7, B8, B12, C1, C2, E2, E3, E7, F0, F1, F3; plug-in tra gli argomenti aggiunti
- revisione di copertura totale: tutte le 56 pagine citate, tutte le 27 figure usate, 0 orfani, 0 link irrisolti, 0 duplicati in lezioni.md

## [2026-10-01] ingest | Reuse-based approaches for designing a Software Architecture — DSSA, Architectural Patterns and Styles (3-Architectural Patterns-complete.pdf) | pagine coperte: 1-37
- fonte: [[approcci-riuso-progettazione-architettura]] (tabella pagina ↔ slide: mancano le slide 21, 29, 37, 39)
- concetti creati (4): progettazione-basata-sul-riuso, dssa, linee-di-prodotto-software, architetture-multi-tier; entità creata: state-logic-display
- aggiornate: pattern-architetturali (definizione della Lez. 4, esempi), attribute-driven-design, autosar (come DSSA), client-server (2-tier), layered (tier vs layer), microservices (riga «N services»)
- tabelle trascritte: attributi di qualità di 1-tier, 2-tier e 3-tier (pp. 29, 32, 34); esempi di linee di prodotto (p. 20, ultima riga tagliata nella slide)
- nessun esercizio nelle slide
- figure: 20 in raw/assets/lez04-ap-pN-*.png; ADD (p. 7) riusa la figura della Lez. 1
- glossario: +15 termini (96 totali)
- lezioni.md: Lezione 4 con percorso (un link per pagina) e ordine consigliato (multi-tier prima di State-Logic-Display)
- avanzamento-studio.md: «da fare» spuntato per D1 (State-Logic-Display) e Y3 (DSSA); aggiunto X2 (linee di prodotto); nessuna spunta dell'utente toccata
- aperti: gli stili architetturali annunciati nell'outline non sono nel PDF; MVC e Sense-Compute-Control solo elencati
- revisione di copertura totale: tutte le 37 pagine citate, tutte le 20 figure usate, 0 orfani, 0 link irrisolti, 0 duplicati in lezioni.md

## [2026-10-06] ingest | Architectural Patterns, versione completa — parte nuova: middleware, MVC, Spring MVC, Sense–Compute–Control (3-Architectural Patterns-complete.pdf) | pagine coperte: 35-36, 39-96
- confronto automatico con 3-Architectural Patterns-complete.pdf: pp. 1–34 identiche, pp. 37–38 identiche (titoli tradotti), p. 36 = vecchia p. 35 + una nota nuova; ingerite solo le pagine nuove come Lezione 5
- fonte: [[architectural-patterns-mvc-scc]] (tabella «cosa è nuovo» e conversione pagina ↔ slide)
- entità create (3): mvc, spring-mvc, sense-compute-control; esercizi creati (2): implementare-mvc, applicare-sense-compute-control
- aggiornate: architetture-multi-tier (middleware nel three-tier), pattern-architetturali (confronto dei tre pattern, conclusioni), exam-booking-system, progetto-di-corso
- figure: 32 in raw/assets/lez05-ap-pN-*.png
- animazioni e grafici (🧩) in output/diagrammi/ con genera_animazioni_lez05.py: anim-mvc-classico.svg, anim-spring-mvc-richiesta.svg, anim-sense-compute-control.svg (SVG animati SMIL), grafico-lunar-lander-controllo.svg (simulazione del ciclo di controllo, verificata con la soluzione analitica della caduta libera)
- diagrammi Mermaid: relazioni MVC, sequenza MVC classico, tre vs quattro stadi, POST/redirect/GET dell'app spese
- glossario: +20 termini (116 totali)
- lezioni.md: Lezione 5 con percorso (un link per pagina) e ordine consigliato (teoria MVC e Spring prima degli esercizi)
- avanzamento-studio.md: «da fare» spuntato per D2 (Sense–Compute–Control) e D3 (MVC); aggiunto X3 (Spring); nessuna spunta dell'utente toccata
- CLAUDE.md: regola per i PDF aggiornati con lo stesso argomento
- revisione di copertura totale: tutte le 60 pagine nuove citate, tutte le 32 figure usate, 0 orfani, 0 link irrisolti, 0 duplicati in lezioni.md

## [2026-10-06] setup | repository git e regola di commit/push
- repository privato https://github.com/giob22/wiki-sad (primo commit b686f1e)
- CLAUDE.md: ogni modifica alla wiki si chiude con commit e push

## [2026-10-07] fix | sense-compute-control: contraddizione delle slide sulla fase che decide
- p. 84: Compute interpreta, Control decide e invia; p. 87 (e figure pp. 85, 88, tabella p. 93): Compute interpreta e decide, Control invia
- aggiunta nota ⚠️ Contraddizione con le citazioni testuali e la chiave di lettura (p. 84 ≈ ruoli della variante a quattro stadi)

## [2026-10-10] ingest | Agile Project Management (04_Agile_01_bis.pdf) | pagine coperte: 1-60
- Lezione 6 (il nome del file inizia con «04» ma è la sesta lezione ingerita)
- fonte: [[agile-project-management]]
- concetti creati (4): sviluppo-agile, cerimonie-e-artefatti-agile, user-stories, criteri-di-accettazione-e-bdd
- esercizi creati (2): valutare-user-stories-invest, da-criteri-di-accettazione-a-bdd (scenari in Gherkin)
- aggiornato: progetto-di-corso (metodo Agile nel progetto)
- figure: 25 in raw/assets/lez06-ag-pN-*.png
- grafici (🧩) con genera_grafici_lez06.py: anim-ciclo-iterazione-agile.svg (SVG animato), grafico-burndown-sprint.svg (burndown con cambio di ambito, letto passo per passo)
- segnalati: user story sbagliata a p. 54 (login invece di ricerca); agenda con DoD, Iteration Demo e Information Radiator non coperti dal PDF; stima delle storie rimandata alla prossima lezione
- glossario: +24 termini (140 totali)
- lezioni.md: Lezione 6 (ordine consigliato = quello delle slide)
- avanzamento-studio.md: «da fare» spuntato per I1, J1, J4; aggiunto X4 (criteri di accettazione e BDD); nessuna spunta dell'utente toccata
- revisione di copertura totale: tutte le 60 pagine citate, tutte le 25 figure usate, 0 orfani, 0 link irrisolti, 0 duplicati in lezioni.md

## [2026-10-18] progetto | guida al progetto PICUS dai documenti in wiki/progetto/riferimenti
- creata: `guida-progetto-picus` — un'unica pagina con tutto il contenuto di 00-Presentazione Progetto Picus.pdf (pp. 1–29), 01-PICUS_richieste_informali_del_committente (1).pdf (pp. 1–7, appendici A e B) e AGENTS.md (§1–10), con tabella di copertura pagina → sezione
- figura: raw/assets/prog-picus-p12-piano-iterazioni.png (piano delle iterazioni, p. 12)
- 🧩 aggiunti: diagramma dei flussi tra attori, gantt delle iterazioni, catena di tracciabilità, proposta di rotazione dei ruoli Scrum in un team di 8 e checklist della preparatoria
- aggiornati: progetto-di-corso (rimando), index, lezioni.md (Lezione 0, voce 5)

## [2026-10-18] progetto | A2 Stakeholder e contesto (issue S1-01)
- creata: `a2-stakeholder-e-contesto` — stakeholder SH-01…08, tabella stakeholder/utenti/sistemi esterni, confini, 14 flussi IF-xx, Context Diagram CTX-01 (Mermaid), ipotesi IP-01…05, domande Q-01/05/08/09/10/11, verifica dei 7 criteri dell'issue
- fonte della bozza: Documentazione_SAD_2026.pdf del team (v0.2); differenze elencate nella pagina
- aggiornati: guida-progetto-picus (attività 1), index, lezioni.md (Lezione 0, voce 6)
- esportato: output/A2-stakeholder-e-contesto.docx (5 pagine, modificabile) con il diagramma CTX-01 in PNG; script genera_docx_a2.py e genera_context_diagram_a2.py in output/

## [2026-10-18] progetto | burndown dello sprint sul GitHub Project
- creata: `burndown-github-project` — come calcolare e mostrare il burndown pesato con le taglie; adattamenti al project Progetto-SAD (Iteration, Status, Workflows, durata 21 giorni di S1)
- script in output/burndown/: burndown.py (solo libreria standard, `--demo` senza API), burndown.yml (workflow schedulato, pubblica sul branch burndown-data), esempio-burndown-demo.svg
- non testato su un project reale: verificati solo calcolo e grafico con dati finti
- aggiornati: lezioni.md (Lezione 0, voce 7), index, guida-progetto-picus
- burndown.py: aggiunta la modalità --inspect (campi e valori trovati nel project) e la sezione «Provarlo in locale con dati reali» in burndown-github-project
- burndown: gestione di più sprint (durate 21 e 14 giorni dal piano, controllo in --inspect, un file per sprint, input iteration_title nel workflow, esecuzione alle 23:50 UTC)
- burndown: quattro varianti grafiche su dati simulati (output/burndown/genera_varianti_grafico.py, varianti/) in attesa di scelta
- burndown: scelto il design B (dashboard) con l'area colorata della A; integrato in burndown.py (riquadri, previsione, area rosa/azzurra, stato «Concluso»); provati i casi limite (concluso, in anticipo, completato, scope iniziale zero, primo giorno)
- burndown: workflow completato (setup-python, concurrency, burndown-latest.svg con nome fisso per il README) e istruzioni per l'attivazione nel repository (token, secret, variabile, PR, blocco README con delimitatori); YAML validato, non testato su GitHub
- burndown: campo delle stime = Estimate (Number) con ripiego su Size; --inspect segnala i task senza stima; segnalata la durata di S1 (20 giorni mostrati contro 21 del piano)
- burndown.py: --inspect elenca ogni task dell'iterazione con punti, provenienza della stima (Estimate, Size o default), stato e data di aggiunta al project, e il totale dei punti
- burndown: il project reale è dell'organizzazione Pinguini-alla-Fragola (il project 2 di CapHello era una copia); workflow con PROJECT_OWNER e OWNER_TYPE configurabili (default organizzazione); diagnosi fatta con --inspect (stati e stime letti da un project diverso)
- burndown.py: i task aggiunti al project nel primo giorno dello sprint contano come scope iniziale (prima comparivano come salita da 0 a inizio sprint); testato con 10 task aggiunti la sera del primo giorno

## [2026-10-19] progetto | animazione della mascotte del team
- creata: `mascotte-pinguino` — animazione dalla tavola di 25 frame (ritaglio, allineamento a terra, intermedi con flusso ottico su un solo frame, ritmo e pose tenute), versione fedele ai 25 disegni, 5 gesti extra (salto di gioia, martellata ripetuta, dondolio, respiro, annuisce)
- file in output/pinguino/: WebP animati (2×) e GIF (1,5×) delle due animazioni principali, WebP dei gesti, anteprima dei frame allineati, tavola sorgente, script genera_animazione_pinguino.py (~20 MB)
- verificato: numero di fotogrammi e durate dei file riaperti, fogli di anteprima di tutti i fotogrammi; non guardata in riproduzione
- limiti: nessuna posa nuova disegnata (i gesti extra sono movimenti delle pose esistenti)
- aggiornati: lezioni.md (Lezione 0, voce 8), index
- mascotte: versione estesa (pinguino-lavoro-estesa.webp/.gif) di 11,3 s, 341 fotogrammi fino a 50 fps, storia con quattro colpi, cenno, salto e dondolio, ombra uniforme; compressione WebP qualità 52/alpha 70 scelta confrontando i contorni a 2×; script con --solo-estesa
- mascotte: sostituita la versione estesa con pinguino-costruzione (.webp/.gif, 11,3 s, 341 fotogrammi, 50 fps): la casetta di legno (disegnata a codice) cresce a ogni colpo di martello e la fragola resta ferma; causa trovata misurando i frame (la fragola si spostava fino a 29 px con l'allineamento sui piedi), soluzione = allineamento sulla fragola per i frame 5-20 e livello del pinguino separato dalla fragola nei frame 6-19; verificato sui file finali: scarto della fragola 0-1 px da 2,0 a 7,8 s
- script: nuove opzioni --costruzione e --anteprima, variabile PINGUINO_SC; eliminati i file della versione estesa

## [2026-10-20] progetto | domande da porre al direttore del Banco
- creata: `domande-al-committente` — 18 domande in due livelli di priorità (10 alte, 8 medie), ciascuna con perché serve, ipotesi provvisoria e fonte; Q-01…Q-08 allineate al Word, Q-09…Q-11 da A2, Q-12…Q-19 nuove; documenti da chiedere e traccia per condurre l'incontro
- aggiornati: guida-progetto-picus (attività 8), index, lezioni.md (Lezione 0, voce 9)

## [2026-10-21] progetto | aggiornamento di A2 dopo il confronto con lo stakeholder
- nuova fonte: BA.pdf copiato in wiki/progetto/riferimenti/ e riassunto in `incontro-stakeholder-ba` (400–450 OPT, 200 comuni, 230.000 utenti, flusso OPT → Banco → OPT, niente broadcast, richieste in ordine di arrivo, un'email per OPT, operatori delle OPT non utenti, CSV per le credenziali)
- A2 riscritta in versione snella (una sola tabella, Definition of Done di S1-01, riferimenti a Scrum): `a2-stakeholder-e-contesto` e output/A2-stakeholder-e-contesto.docx (4 pagine, diagramma del gruppo in pagina orizzontale)
- il Documentazione_SAD_2026.pdf della repo risulta identico alla bozza precedente (A2 non ancora aggiornato nel Word)
- domande-al-committente: aggiunta la sezione «cosa ha già risposto lo stakeholder» (Q-01 risolta, Q-09 quasi, Q-08 in gran parte) e le nuove Q-20 e Q-21
- eliminati i file della versione precedente del Context Diagram (diagramma e script) perché sostituiti dal diagramma del gruppo

## [2026-10-22] ingest | Agile Project Management (Part 2) (04_Agile_02.pdf) | pagine coperte: 1-70
- fonte: [[agile-scrum-framework]] (con tabella di copertura pagina per pagina); il file `04_Agile_02.pdf` caricato prima era troncato (senza indice finale, font perduti, mancavano le pagine dopo la 55) e non è stato ingerito: l'utente ha caricato la versione completa
- concetti nuovi: [[gestione-progetto-plan-driven-vs-agile]], [[scrum]], [[ciclo-di-vita-scrum]], [[product-backlog-e-sprint-backlog]], [[sprint-e-sprint-planning]], [[stima-story-points-velocity-capacity]], [[daily-scrum-review-retrospective]]; entità [[planning-poker]]; esercizi [[pianificare-uno-sprint]], [[condurre-una-retrospettiva]]
- calcoli ricostruiti: velocity media dei quattro sprint (29,5 ≈ 30 SP), riduzione della capacity (7 su 70 giorni-persona = 10 %), carico di 27 SP; esempi espansi: backlog e-commerce, refinement di «Login», criteri «Ready», sprint backlog in ore, Sprint Goal, Fibonacci, Planning Poker, scrum board, Sprint Review, tabella della retrospettiva
- 16 figure estratte in raw/assets (lez07-ag2-pN-*.png)
- non ricostruito (❓): durata dello sprint incoerente tra pp. 19, 25, 69; cella «192 ore ideali» (p. 35); «spike» non definito; contenuto del workshop (solo il titolo a p. 70); due voci del backlog assenti in p. 33
- risolte le domande aperte della Lezione 6: stima delle storie, DoD, demo, information radiator ([[user-stories]], [[agile-project-management]]); rinvii aggiunti in [[sviluppo-agile]] e [[cerimonie-e-artefatti-agile]]
- aggiornati: lezioni.md (Lezione 7), avanzamento-studio (link di J4), glossario (+29 termini), index, overview

## [2026-10-24] progetto | epic dalla trascrizione della lezione sul progetto
- fonte: trascrizione automatica «primaParteLezione» copiata in wiki/progetto/riferimenti/ (`trascrizione-lezione-progetto-1`), con i cinque blocchi T1–T5 e i loro orari
- creata: `epic-da-lezione-progetto` — 7 epic candidate (EP-01…EP-07: accesso e ruoli, catalogo e offerta delle OPT, richiesta di misura, ricerca dell'erogatore e assegnazione, appuntamenti, comunicazioni, monitoraggio trimestrale), diagramma dei casi d'uso costruito in aula, 34 semi di storie, cosa è fissato/da validare/aperto, quattro contraddizioni con le fonti già nel wiki, nove dubbi DL-1…DL-9 collegati alle domande Q-xx
- non ricostruito (❓): ordine di ricerca dell'erogatore, chi riceve la richiesta di appuntamento, registrazione e scheda degli operatori esterni, dati quantitativi delle OPT; la lavagna del diagramma non è nella trascrizione (ricostruito in Mermaid)
- aggiornati: lezioni.md (Lezione 0, voce 11), index, guida-progetto-picus (attività 4)

## [2026-10-24] progetto | epic riconciliate con il diagramma dei casi d'uso della docente
- nuova fonte: PICUS-casi-d-uso.pdf (diagramma della docente, 24/10/2026) copiato in wiki/progetto/riferimenti/; figura `prog-picus-casi-d-uso-p1.png` in raw/assets
- confronto in `epic-da-lezione-progetto` § 2: i dieci casi d'uso trovano tutti posto nelle sette epic; quattro attori (OPT, Banco, Operatore Interno al Banco, Operatore Esterno), gli operatori delle OPT non compaiono
- fusione: EP-05 ridefinita «Risposta degli erogatori e appuntamenti» (include «Accettare Richiesta Ricevuta», spostato da EP-03); EP-07 con operatori interni ed esterni; esclusione dei dati quantitativi e del profilo OPT confermata; DL-1…DL-9 con stato (DL-2 e DL-3 risolti, DL-1 in parte, DL-4/5/6/8 aperti); sette lacune del diagramma elencate
- creata: `epic-per-github` — le sette epic nei sei campi del template `epic.yml` del repository Progetto-SAD (letto da origin/main: Objective, Stakeholders and value, Scope, Out of scope, Epic completion criteria, Dependencies risks and constraints), in inglese, con marcatori [Agreed]/[Proposal]/[Open]
- aggiornati: lezioni.md (Lezione 0, voce 12), index
- le issue non sono state create su GitHub


## [2026-10-24] progetto | epic tradotte in italiano
- `epic-per-github`: i testi dei campi del template (Objective, Stakeholders and value, Scope, Out of scope, Epic completion criteria, Dependencies risks and constraints) e i titoli delle sette issue sono ora in italiano; etichette del modulo invariate; marcatori [Concordato]/[Proposta]/[Aperto]; la versione inglese resta nella cronologia di Git

## [2026-11-24] ingest | Architectural Styles (05_Architectural_Styles_Complete.pdf) | pagine coperte: 1–157
- Lezione 8 aggiunta a `corso-completo.md` (stili, con 43 figure in `raw/assets/lez08-stili-*`) e a `corso.toml`.
- Nuove pagine: [[architectural-styles]], [[stili-architetturali]], [[disaccoppiamento-dei-componenti]], [[cloud-computing]], [[main-program-e-subroutine]], [[object-oriented]], [[batch-sequential]], [[pipe-and-filter]], [[repository]], [[blackboard]], [[rule-based]], [[interpreter]], [[mobile-code]], [[implicit-invocation]], [[event-based]], [[peer-to-peer]], [[lunar-lander-in-ogni-stile]]; completate [[layered]], [[client-server]], [[publish-subscribe]].
- Aggiornati: lezioni, avanzamento-studio (E1, E4–E6, E8 «da fare» spuntati; X5–X7 aggiunti), glossario, overview, index.
- Dubbio segnalato nella fonte: data della prima release di Gnutella (slide p. 124).

## [2026-11-24] ingest | Designing a Software Architecture (06-ADD-Designing a Software Architecture.pdf) | pagine coperte: 1-41
- Pagine: [[designing-a-software-architecture]], [[requisiti-architetturalmente-significativi]]; [[attribute-driven-design]] espansa con i sette passi, esempi e figure.

## [2026-11-24] ingest | Service-Oriented and Microservice Architectures, parte 1 (07— Service-Oriented and Microservice Architectures-1 part.pdf) | pagine coperte: 1-47
- Pagine: [[service-oriented-and-microservice-architectures]], [[servizi-e-soa]], [[contratti-e-api-di-servizio]], [[comunicazione-sincrona-e-asincrona]], [[intermediari-di-servizio]], [[orchestrazione-e-coreografia]]; [[microservices]] aggiornata (rapporto con la SOA).
- Avanzamento: E10, E12, G1 spuntati («da fare»); X8 (ASR) e X9 (DoD, demo, information radiator) aggiunti.


## [2026-11-25] revisione | Lezione 8 | controllo semantico dell'italiano: riscritte le frasi ambigue (definizione di stile, benefici, layered, pipe and filter, P2P, Skype) senza cambiare il significato

## [2026-11-25] revisione | Lezione 8 | didascalia della mappa degli stili (p. 3): chiarita la differenza tra i due assi (dominio e scope)

## [2026-11-25] revisione | Lezione 8 | chiarita la definizione di «vocabolario di elementi di progetto» (p. 4)

## [2026-11-25] revisione | Lezione 8 | riscritta per intero nel testo di studio: elenchi verticali, termini spiegati, esempi brevi 🧩, didascalie autosufficienti; aggiunta la figura del Lunar Lander P2P (p. 156); regola registrata in CLAUDE.md

## [2026-11-25] revisione | Lezione 8 | spiegato «valgono in un certo contesto di sviluppo» nella definizione di stile

## [2026-11-26] revisione | Lezione 10 (SOA e microservizi, parte 1) | riscritta nel testo di studio con il formato della Lezione 8: elenchi verticali, termini spiegati, tabelle di confronto, esempi brevi 🧩, didascalie passo per passo; aggiunto il conteggio dei 6 vincoli REST (p. 28)

## [2026-11-26] revisione | Lezione 9 (ASR e metodo ADD) | riscritta nel testo di studio con il formato della Lezione 8; aggiunti il contenuto di p. 9 (perché serve un metodo) e la figura di panoramica di ADD a p. 10, prima mancanti

## [2026-12-10] ingest | Service-Oriented and Microservice Architectures | pagine coperte: 1–84

- Sostituito il PDF parziale (47 pagine) con [[07-Service-Oriented and Microservice Architectures-final.pdf]] e riallineati i riferimenti attivi.
- Aggiornati interoperabilità, timeout, report asincrono PICUS, interazioni stateless, REST e OpenAPI. Aggiunti monolite modulare, architettura esagonale, microservizi, proprietà dei dati, transazioni, 2PC, compensazioni, saga, osservabilità e test.
- Aggiornati [[service-oriented-and-microservice-architectures]], [[microservices]], [[saga]], [[progettare-un-microservizio-picus]], la Lezione 10 nel [[corso-completo]], gli indici e la configurazione del sito.
