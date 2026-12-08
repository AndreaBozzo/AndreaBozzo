---
title: "Il turno di notte: cosa si rompe nei feed di dati pubblici"
date: 2026-12-08T16:30:00+01:00
draft: false
tags: ["Data Quality", "Data Engineering", "Rust", "Python", "DuckDB", "Open Source"]
categories: ["Data Engineering", "Open Source"]
description: "Guasti reali rigiocati da dataset pubblici e 161 coppie di versioni Kaggle controllate con dataprof e confermate con DuckDB: cosa si è rotto, le regole semplici che lo hanno preso, dove i controlli di freschezza danno falsi allarmi e dove dataprof è ancora indietro."
summary: "Un feed ha pubblicato lo stesso file undici volte con la nota \"Automatic Update\". Guasti reali da dataset pubblici, le regole semplici che li hanno presi e i limiti ancora aperti."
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
    image: "images/night-watch-cover.webp"
    alt: "Un guardiano notturno con una lanterna su una banchina del porto illumina una cassa vecchia e piena di ragnatele in una lunga fila di casse identiche"
    caption: "Ogni cassa aveva un'etichetta nuova."
    relative: false
    hidden: false
---

Tra il 25 novembre e il 5 dicembre un dataset Kaggle sui prezzi dell'elettricità in Spagna ha pubblicato undici nuove versioni. Ognuna aveva la nota "Automatic Update" con una data. Tutte e undici avevano lo stesso SHA-256. La riga più recente era del 21 febbraio 2023, più di 1.374 giorni prima.

Nella cronologia delle versioni non c'era traccia del problema. È la forma tipica di un feed automatico rotto: lo script di pubblicazione parte, scrive la sua nota e carica quello che ha.

![Una pila di undici giornali piegati e identici su uno zerbino di notte, sotto la luce ambrata di una lampada](/AndreaBozzo/blog/images/night-watch-newspapers.webp "Consegnato ogni giorno. Stampato una volta.")

Nelle ultime settimane ho cercato guasti di questo tipo. Ho rigiocato incidenti reali da dataset pubblici e controllato con [dataprof](https://github.com/AndreaBozzo/dataprof) 161 coppie di versioni consecutive su Kaggle. Poi ho confermato ogni controllo fallito, in modo indipendente, con DuckDB. Questo articolo racconta cosa si è rotto, quali regole lo hanno preso, dove un controllo di freschezza ingenuo ha dato falsi allarmi e dove dataprof stesso non è bastato.

## Sette incidenti, cinque regole semplici

| Incidente | Cosa ha fatto il file pubblicato | Regola che lo ha preso | Verifica DuckDB |
| --- | --- | --- | --- |
| [OpenElections TX #279](https://github.com/openelections/openelections-data-tx/issues/279) | 46.101 righe con chiavi duplicate; il file corretto ne aveva 20.145 | `unique_columns` su county, precinct, office, district, party, candidate | 4.056 chiavi ripetute, 0 nel file corretto |
| [OpenElections IN, correzione](https://github.com/openelections/openelections-data-in/commit/d7d16c58afe41908952cd85ad0658c722e419191) | 45 voti non numerici e un conteggio di `-154` | `column_types={"votes": "integer"}`, `min_value={"votes": 0}` | 45 valori e minimo `-154`; la correzione ha minimo `0` |
| [Protezione Civile #1201](https://github.com/pcm-dpc/COVID-19/issues/1201) | Una riga di Bolzano dieci volte troppo grande per uno zero in più (`5.431.200` invece di `543.120`) | `max_value={"casi_testati": 1_000_000}` | Fallisce su `5.431.200`, passa su `543.120` |
| [Protezione Civile #1239](https://github.com/pcm-dpc/COVID-19/issues/1239) | Il 10 febbraio 2023 il file finiva ancora al 2 febbraio | `max_date_age={"data": 2}` | Età 8 giorni, contro 1 giorno all'aggiornamento successivo |
| [FluSight #4184](https://github.com/cdcepi/FluSight-forecast-hub/issues/4184) | Un'edizione settimanale è scesa da 11.236 a 10.751 righe (`-4,32%`) | `max_row_count_drop=2` | `EXCEPT ALL` ha trovato 538 record mancanti in 14 località |
| [OWID CO2](https://github.com/owid/co2-data/commit/0a0e3ae582861d2b98e6b4bdfda9191d40c3c5b2) | La `co2` mondiale del 2019 circa un milione di volte troppo grande, con la stessa unità | `max_value={"co2": 100000}`, `forbid_value_changes=["co2"]` | I file prima e dopo riportano entrambi `36.441,388` |
| [DataHub COVID-19 #79](https://github.com/datasets/covid-19/issues/79) | Il file dell'11 maggio finiva ancora al 9 maggio | `max_date_age={"Date": 1}` | Età 2 giorni, contro 1 giorno dopo la correzione |

Nessuno di questi richiedeva anomaly detection. Ognuno si riduceva a un contratto di schema, un intervallo di valori, una chiave unica, un numero minimo di righe o un controllo sulle date.

## I controlli di freschezza danno falsi allarmi

`max_date_age` sembra semplice finché non incontra calendari reali. Un file settimanale di prezzi di solito riporta dati pubblicati qualche giorno prima, e una serie trimestrale aggiornata ogni mese sembra sempre più vecchia di 30 giorni. Se il limite viene dal cron, ogni aggiornamento sano fallisce. Se lo si allarga finché il rumore sparisce, non ci si accorge di un feed tornato a un estratto più vecchio.

Ho rigiocato 321 aggiornamenti consecutivi di sette dataset pubblici mantenuti da bot, con una policy per dataset ricavata dai suoi metadati. `max_date_age` ha dato 188 dei 190 falsi allarmi della policy. Una serie giornaliera di prezzi è fallita in 173 dei suoi 197 aggiornamenti, tutti normali.

Da quel replay è nato `forbid_date_regression` in dataprof 0.15.1. Confronta la data più recente di una colonna con quella dell'ultima baseline accettata. La data può restare uguale o andare avanti; la regola fallisce solo se torna indietro. Insieme a un `max_date_age` pari al ritardo abituale della fonte più la sua cadenza, ha preso tutti e sette gli incidenti di freschezza di quel replay con 3 falsi allarmi invece di 188. La regola è stata anche tarata su quel replay, quindi questi numeri vanno letti come il caso migliore.

## "Automatic Update", 161 volte

Per vedere come sono gli aggiornamenti di routine ho eseguito dataprof 0.15.0 su 14 dataset Kaggle aggiornati spesso: 17 serie di file e 161 coppie di versioni pubblicate tra ottobre e dicembre 2026. Codice e risultati sono in [dataprof-kaggle](https://github.com/AndreaBozzo/dataprof-kaggle).

- **42 coppie fallite**, tutte in quattro dataset. DuckDB ha confermato tutti gli 82 controlli falliti e non ne ha smentito nessuno.
- **Nessuna nota di versione descriveva un cambiamento.** Nessuna delle 161 ne parla, e le 42 coppie fallite dicono solo "Update", "Automatic Update" o un'etichetta del portale.
- **`sdelquin/pvpc-es`** è il feed dell'inizio: lo stesso file undici volte.
- **`nationaldigitalau/act-air-quality`** ha accumulato righe intere duplicate in 4 coppie su 9.
- **`adamtbradley/massachusetts-unemployment-claims-data`** ha ripubblicato le stesse 123.202 righe per due settimane (versioni da 53 a 55), poi ha recuperato 702 righe in una volta. Sei aggiornamenti successivi erano costantemente 16 giorni indietro, contro un limite di 14. Questo dice più sul limite che sul feed.
- **`nationaldigitalau/qld-bushfire-incidents-current`** è un elenco di incidenti in corso, da 14 a 45 righe. Aggiunte e rimozioni normali hanno mosso conteggi di righe e quote di null in tutte le 20 coppie CSV e Parquet.

![Grafico a linee del feed dei sussidi del Massachusetts: la riga più recente aveva 9 giorni alla versione 53, 16 e 23 giorni alle versioni 54 e 55, che ripetono il file precedente, poi 16 giorni a ogni versione dalla 56 alla 61, sopra il limite di 14 giorni](/AndreaBozzo/blog/images/night-watch-lag-chart-it.webp "Due settimane ferme, poi un ritardo che non si è più mosso.")

Un dataset ha passato ogni controllo e aveva comunque un problema. In `davidmarkawad/boston-crime-incident-reports`, `OFFENSE_CODE_GROUP` e `UCR_PART` sono vuote su ogni riga dal 2019 in poi. `Lat` e `Long` sono vuote su quasi ogni riga successiva al 28 ottobre 2026, ore 00:45. Ogni versione giornaliera aggiunge solo dallo 0,01 allo 0,04 per cento delle righe, quindi la quota di null di una colonna sale al massimo di 0,04 punti percentuali per versione. Resta sotto un limite di 1 punto sulla crescita dei null, mentre le righe nuove arrivano senza coordinate. Un limite sul numero di null, `max_null_count_increase=0`, invece fallisce su quelle coppie.

## Dove dataprof non è bastato

Ho eseguito dataprof 0.15.0 anche su 16 file di enti pubblici. Nessun crash. Il CSV dei veicoli del [Department for Transport britannico](https://www.gov.uk/government/statistical-data-sets/road-safety-open-data), 1,78 GB e 16,3 milioni di righe, ha richiesto 113 secondi con un picco di 117 MiB di memoria. Quattro tipi di file reali sono stati comunque letti male:

1. **Record sotto una chiave.** Un JSON nella forma `{"records": [...]}`, o una `FeatureCollection` GeoJSON, viene profilato come una riga sola. Nello studio Kaggle, per questo 19 esiti positivi non controllavano nulla ([#1513](https://github.com/AndreaBozzo/dataprof/issues/1513)).
2. **Formati numerici locali.** Le popolazioni dell'INE spagnolo con il punto come separatore delle migliaia (`27.977`) sono state lette come decimali, mille volte troppo piccole. Colonne Destatis con la virgola decimale sono state tipizzate come testo ([#433](https://github.com/AndreaBozzo/dataprof/issues/433)).
3. **Righe di titolo sopra l'intestazione.** Un export Destatis non modificato, 104 righe e 4 colonne, è stato letto come 105 righe e 1 colonna ([#1510](https://github.com/AndreaBozzo/dataprof/issues/1510)).
4. **Parole null fisse e codifica.** Un dataset italiano contiene un comune vero chiamato "None", che dataprof ha contato come mancante ([#846](https://github.com/AndreaBozzo/dataprof/issues/846)). I file Windows-1252 e Latin-1 richiedono un'opzione di codifica che non esiste ancora ([#1364](https://github.com/AndreaBozzo/dataprof/issues/1364)).

## Provalo

dataprof è una libreria Rust con un pacchetto Python precompilato per CPython da 3.11 a 3.15 su Linux, macOS e Windows. Non ha dipendenze Python obbligatorie.

```bash
pip install dataprof

python -m dataprof.check orders.csv \
  --baseline accepted.json --allow-missing-baseline --promote accepted.json \
  --min-rows 1 --max-row-drop 5 --forbid-removed-columns \
  --forbid-date-regression order_date
```

Alla prima esecuzione `accepted.json` non esiste, quindi decidono solo le regole assolute (qui `--min-rows`). Ogni esito positivo salva il profilo come nuova baseline, e ogni esecuzione successiva viene confrontata con quella. Il codice di uscita è `0` se passa, `1` se fallisce, `2` quando le prove non bastano per decidere e `3` per un errore di uso o di input. In GitHub Actions, [`AndreaBozzo/dataprof-action@v2`](https://github.com/AndreaBozzo/dataprof-action) esegue lo stesso controllo.

Questi feed si aggiornano mentre nessuno guarda. Se ne hai uno che vale la pena sorvegliare, o un file che dataprof legge male, unisciti al turno di notte e [apri una issue](https://github.com/AndreaBozzo/dataprof/issues). I file reali rotti sono il modo più veloce per chiudere questi limiti.
