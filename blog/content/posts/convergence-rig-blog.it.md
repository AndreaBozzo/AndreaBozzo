---
title: "La replica corrisponde ancora? Disturbare di proposito una pipeline CDC da Postgres a Iceberg"
date: 2026-11-20T16:30:00+01:00
draft: false
tags: ["PostgreSQL", "Apache Iceberg", "CDC", "Data Engineering", "AI Agents"]
categories: ["Data Engineering", "Open Source"]
description: "Un banco di prova locale che disturba una pipeline CDC da PostgreSQL 19 a Iceberg e poi controlla ogni riga: REPACK ha retto, un'interruzione del catalogo ha fermato la pipeline e il ripristino del catalogo ha lasciato 209 righe sbagliate con zero errori."
summary: "Ho costruito un banco di prova che rompe di proposito una pipeline da Postgres a Iceberg e poi confronta ogni riga. Il database ha retto. Il catalogo no, una volta in silenzio."
author: "Andrea Bozzo"
showToc: true
TocOpen: false
hidemeta: false
comments: false
disableHLJS: false
disableShare: false
hideSummary: false
searchHidden: false
ShowReadingTime: true
ShowBreadCrumbs: true
ShowPostNavLinks: true
ShowWordCount: true
cover:
    image: "images/convergence-rig-cover.webp"
    alt: "La tabella orders_demo nel Catalog Explorer di Databricks, con righe di esempio con id, stati, importi e payload JSON"
    caption: "1.000 righe, controllate una per una."
    relative: false
    hidden: false
---

Di solito una pipeline CDC si giudica dal fatto che sia in esecuzione. La domanda che interessa a me è più stretta e più difficile: dopo che qualcosa è andato storto, la copia contiene esattamente le stesse righe della sorgente? Stesse chiavi, stessi valori, stessi NULL, stessi decimali fino all'ultima cifra.

Così ho costruito un piccolo banco di prova per porre questa domanda di continuo. Si chiama convergence-rig, gira su una sola macchina con Docker ed è pubblico: [github.com/AndreaBozzo/convergence-rig](https://github.com/AndreaBozzo/convergence-rig).

## La configurazione

- **Sorgente:** PostgreSQL 19.0, uscito questa settimana.
- **Writer CDC:** [pg2iceberg](https://github.com/polynya-dev/pg2iceberg) 0.12.0, uno strumento Rust che trasmette la replica logica in Apache Iceberg.
- **Catalogo:** [Lakekeeper](https://github.com/lakekeeper/lakekeeper) come catalogo REST Iceberg, su storage compatibile S3.
- **Lettori:** DuckDB, e Apache Spark come secondo parere.

Un harness Python genera un carico di scrittura costante (insert, update, delete, valori TOAST grandi, decimali e timestamp scomodi), applica un disturbo e poi confronta i due lati.

Il confronto è il cuore del progetto. Legge entrambe le tabelle in ordine di chiave primaria e controlla ogni colonna di ogni riga. I decimali sono confrontati esattamente, i timestamp come microsecondi UTC, il testo byte per byte e il JSON per struttura. Chiavi mancanti, in più e duplicate vengono segnalate prima di accoppiare qualsiasi riga. Ogni controllo ha un test che gli passa un difetto voluto e si aspetta che fallisca, perché un controllo che non è mai fallito non prova niente.

Ogni esecuzione finisce con un verdetto (`converged`, `mismatch at deadline`, `reader error` e pochi altri), con le prove grezze salvate nel commit accanto.

## Primo disturbo: REPACK in PostgreSQL 19

PostgreSQL 19 aggiunge `REPACK (CONCURRENTLY)`, che riscrive una tabella gonfia mentre le scritture continuano. Cattura le modifiche concorrenti con un proprio slot di decodifica logica e prende un lock esclusivo solo per lo scambio finale. È proprio il tipo di operazione che rende nervosa una pipeline CDC: la tabella viene ricostruita fisicamente sotto di lei.

Su 250.000 righe (25.000 con valori TOAST), con 10 scritture al secondo:

- 7 esecuzioni su 7 sono convergite esattamente: 3 coppie bilanciate con e senza REPACK, più un controllo.
- Durante la riscrittura di circa 4,4 s la latenza mediana di scrittura è salita di circa 12 ms e nessun writer è stato bloccato.
- Lo slot CDC è rimasto indietro di circa 400 MB di WAL e ha recuperato in pochi secondi.
- Il `REPACK` semplice, usato come controllo, ha bloccato i writer per circa 4,2 s. Dettagli nel [report M3](https://github.com/AndreaBozzo/convergence-rig/blob/main/reports/M3.md).

Con la compattazione di pg2iceberg attiva, in modo che un commit di compattazione cadesse dentro ogni REPACK, 6 esecuzioni su 6 sono comunque convergite ([C1](https://github.com/AndreaBozzo/convergence-rig/blob/main/reports/C1.md)).

Quindi, per questo carico, la nuova funzione e la pipeline vanno d'accordo. I risultati più interessanti sono arrivati disturbando il catalogo invece del database.

## Quando il catalogo sparisce per 60 secondi

Ho fermato il catalogo Iceberg per un minuto sotto carico.

pg2iceberg 0.12.0, nella modalità predefinita a processo singolo, esce al primo commit di catalogo fallito e non riparte da solo. Il suo slot di replica diventa inattivo e il WAL continua ad accumularsi sulla sorgente finché qualcuno non lo riavvia. Dopo il riavvio riprende in modo pulito dal suo slot e dal suo log di staging, e i dati corrispondono esattamente, con due file Parquet orfani lasciati per ogni interruzione.

Lo stesso strumento in modalità split (un processo che trasmette, uno che materializza) riprova durante la stessa interruzione senza uscire. I dati sono al sicuro in entrambi i casi; la differenza è se qualcuno deve essere chiamato. L'ho segnalato upstream con una riproduzione autonoma: [pg2iceberg#154](https://github.com/polynya-dev/pg2iceberg/issues/154).

## Quando il catalogo viene ripristinato da un backup

Questo è il risultato che non mi aspettavo.

I cataloghi Iceberg tengono il loro stato in un database, e i database vengono ripristinati dai backup. Durante l'esecuzione ho fatto un `pg_dump` del database del catalogo, ho continuato a scrivere e poi ho ripristinato il dump. Il catalogo è tornato indietro di tre snapshot. Il cursore di pg2iceberg in PostgreSQL no.

pg2iceberg ha continuato a girare, ha registrato zero errori e zero warning e ha fatto il commit del batch successivo sopra lo snapshot più vecchio. Le modifiche intermedie sono andate perse per sempre. Alla fine dell'esecuzione:

- 39 righe presenti in PostgreSQL mancavano in Iceberg.
- 48 righe cancellate in PostgreSQL erano di nuovo in Iceberg.
- 122 righe avevano valori vecchi, 6 di queste un misto di colonne attuali e di un valore grande più vecchio.

Sono 209 righe sbagliate su circa 25.000, in una pipeline che si dichiarava sana.

Le modifiche in staging erano ancora su disco, e `pg2iceberg verify` ha trovato esattamente le stesse 209 differenze del mio controllo. La procedura documentata di re-snapshot ha ripristinato una corrispondenza esatta in circa 21 secondi. Quindi gli strumenti per accorgersene e riparare esistono; niente li fa partire. Ho ridotto il caso a una riproduzione di 35 righe che gira in circa un minuto, l'ho confermata sul branch main attuale e l'ho segnalata come [pg2iceberg#156](https://github.com/polynya-dev/pg2iceberg/issues/156). La prova completa è nel [report K2](https://github.com/AndreaBozzo/convergence-rig/blob/main/reports/K2.md).

## Risultati minori

- **Due lettori concordano.** DuckDB e Spark hanno restituito lo stesso snapshot, lo stesso schema e le stesse righe su una tabella con equality delete.
- **L'autorizzazione regge a livello di oggetto.** Con Lakekeeper più OpenFGA e Keycloak, un lettore senza accesso riceve un 404 sulla tabella, un 403 sui suoi file e un commit rifiutato. A quel livello non ci sono filtri di riga né maschere di colonna.
- **Apache Polaris passa gli stessi controlli di Lakekeeper.** Senza autorizzazione Lakekeeper è molto più leggero (35 MiB contro 333 MiB a riposo). Con l'autorizzazione, l'RBAC integrato di Polaris è più leggero di Lakekeeper con Keycloak e OpenFGA (368 MiB contro 886 MiB).
- **PostgreSQL 19 con `wal_level=replica` funziona per il CDC.** PostgreSQL alza il livello effettivo a `logical` quando lo slot viene creato. Solo il controllo `init` di pg2iceberg legge ancora la vecchia impostazione e segnala un errore che non è tale.
- **La pulizia dei file orfani** dopo un'interruzione funziona con la procedura standard di Spark, se limitata alla cartella `data/` della tabella.

## E Databricks

Ho puntato la pipeline anche su Databricks Unity Catalog, attraverso il suo endpoint REST Iceberg, su un workspace Free Edition. L'endpoint risponde: configurazione, creazione di tabelle e credenziali fornite funzionano. Due cose fermano la pipeline. Unity Catalog rifiuta le tabelle che dichiarano identifier field, che pg2iceberg dichiara sempre, quindi la tabella CDC non può essere creata. E le credenziali di storage fornite incontrano un deny S3 esplicito, quindi nessun motore esterno potrebbe leggere o scrivere i file di dati.

Cosa funziona: una tabella scritta da Databricks SQL corrispondeva alla sorgente PostgreSQL riga per riga, 1.000 su 1.000. Il video qui sotto la mostra nella UI di Databricks.

{{< video src="videos/convergence-rig-databricks.mp4" poster="images/convergence-rig-poster.webp" caption="La tabella D1 in Databricks: catalogo, colonne, righe di esempio, commit e il controllo SQL. Proprietario e dettagli di storage sono sfocati." >}}

Un workspace e una edizione; il deny S3 potrebbe essere specifico della Free Edition. Dettagli nel [report D1](https://github.com/AndreaBozzo/convergence-rig/blob/main/reports/D1.md).

## Come è stato costruito

Ho scritto pochissimo di questo codice. La maggior parte l'hanno scritta agenti di coding mentre dormivo.

Sono partito da una domanda e da un piano. Claude mi ha aiutato a trasformare la domanda in un piano scritto con milestone, criteri di superamento e i controlli che ogni milestone doveva dimostrare. Le istruzioni per gli agenti nel repository fissavano le regole: tutto resta in locale, ogni milestone finisce con un report e un commit, e quando qualcosa blocca l'agente scrive un `BLOCKED.md` e si ferma invece di tirare a indovinare.

Poi Gemini, attraverso la CLI Antigravity di Google, ha eseguito le milestone senza interfaccia, una sessione ciascuna. Le prime quattro, da una cartella vuota al risultato su REPACK, hanno richiesto circa tre ore e mezza in una serata. Le milestone su Spark, autorizzazione e interruzione del catalogo sono seguite più tardi quella notte, in meno di un'ora. La riproduzione dell'interruzione del catalogo e le esecuzioni con compattazione sono andate avanti durante la notte, e la mattina i report erano pronti. Alcune milestone successive le ha finite Claude, quando le sessioni Gemini hanno esaurito la quota o si sono fermate su una richiesta di permesso.

La mia parte era la revisione, ed è lì che è andato il tempo. Ogni report è stato confrontato con le sue prove grezze, non preso in parola. Qualche esempio di cosa significava:

- Il controllo doveva prendere difetti voluti. Ogni singola mutazione del codice di confronto è stata presa dai test (7 su 7), con i byte originali ripristinati e verificati con l'hash dopo.
- Le riproduzioni per upstream sono state rieseguite a mano prima che qualcosa uscisse dalla macchina.
- Un report ometteva un deadlock che era stato necessario sbloccare durante un'esecuzione di prova. È per omissioni di questo tipo che si leggono le prove e non solo il riassunto.

Niente è andato upstream senza che lo leggessi e approvassi il testo: entrambe le issue su pg2iceberg sono state aperte solo dopo. Il nome e il logo li ha fatti Codex.

La divisione ha funzionato bene per questo tipo di progetto: una domanda chiara, controlli che possono dire di no e prove su disco per ogni affermazione. Gli agenti hanno fatto la parte lunga e paziente. Il giudizio su cosa significa un risultato, e se è vero, è rimasto a una persona.

## Limiti

Tutto è girato su un solo host Windows con Docker Desktop, una connessione di scrittura e 10 scritture al secondo. I dati di latenza vanno letti come osservazioni su quell'host. Il banco di prova controlla lo stato finale, non ogni versione intermedia. Carichi di scrittura più alti potrebbero sorprendere un writer nel breve lock finale di REPACK; queste esecuzioni non l'hanno mai fatto.

## Cosa ne ricavo

Il lato database si è comportato meglio di quanto mi aspettassi: una tabella riscritta sotto carico, la compattazione in contemporanea, e ogni volta una corrispondenza esatta. Entrambi i problemi reali stavano nel catalogo, il componente più facile da trattare come semplice tubatura. Un'interruzione ferma la pipeline in modo rumoroso, e va bene. Un ripristino la lascia proseguire in silenzio con dati sbagliati, ed è il caso che un confronto esatto programmato o un `verify` servono a prendere.

Il banco di prova è fatto per accogliere altri scenari. Se gestisci un percorso CDC verso Iceberg e hai un disturbo che vorresti vedere testato, [apri una issue](https://github.com/AndreaBozzo/convergence-rig/issues).
