---
title: "Un metodo, nove lettori: l'Arrow C stream in Python"
date: 2026-12-22T15:07:00+01:00
draft: false
tags: ["Apache Arrow", "Python", "DuckDB", "Polars", "Interoperability", "Open Source"]
categories: ["Data Engineering", "Open Source"]
description: "Una piccola classe Python che nove librerie sanno leggere senza adattatori, perché pandas e Polars stanno convergendo sulla stessa interfaccia, e lo stream monouso che restituisce zero righe senza dare errore."
summary: "Leggi due volte lo stesso stream Arrow e ottieni 6 righe, poi 0, senza nessun errore. Che cos'è l'Arrow C stream, perché pandas e Polars lo stanno scegliendo e la trappola da conoscere prima di usarlo."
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
    image: "images/arrow-stream-cover.webp"
    alt: "Una caraffa di vetro vuota inclinata sopra due bicchieri su un tavolo: il primo è pieno fino all'orlo, il secondo è vuoto, con un'ultima goccia che cade"
    caption: "Il primo bicchiere si è preso tutto."
    relative: false
    hidden: false
---

Ecco uno stream di sei righe, letto due volte:

```python
import polars as pl
import pyarrow as pa

table = pa.table({"id": [0, 1, 2, 3, 4, 5], "temp": [20.0, None, 21.0, None, 22.0, None]})
reader = table.to_reader()

print(pl.DataFrame(reader).height)
print(pl.DataFrame(reader).height)
```

```text
6
0
```

Nessun errore, nessun avviso. Il secondo DataFrame ha le colonne giuste e i tipi giusti, ed è vuoto.

Polars è in buona compagnia. Ho passato due volte lo stesso tipo di reader a nove librerie Python, e otto hanno restituito sei righe e poi zero. DuckDB è stata l'unica a rifiutare la seconda lettura.

[Apache Arrow](https://arrow.apache.org/) è un modo standard di disporre una tabella in memoria, così che strumenti diversi possano condividerla senza convertirla. Uno stream Arrow consegna quella tabella un pezzo alla volta. Le nove librerie hanno in comune che possono riceverne uno attraverso lo stesso metodo, `__arrow_c_stream__`.

Ho passato buona parte dell'anno dal lato di chi riceve, in [dataprof](https://github.com/AndreaBozzo/dataprof), il profiler di dati che mantengo. Questo è il primo di alcuni articoli su quello che ci ho trovato. Racconta che cos'è il metodo, quanto poco serve per implementarlo e perché quella seconda lettura torna vuota.

## Perché adesso

Per qualche anno Python ha avuto due risposte alla domanda "come accetto il DataFrame di chiunque?". Una era il DataFrame Interchange Protocol, il metodo `__dataframe__`. L'altra era Arrow.

La questione si sta chiudendo quest'anno:

- **pandas 3.0**, uscito a gennaio, ha [deprecato l'interchange protocol](https://pandas.pydata.org/docs/whatsnew/v3.0.0.html) e supporta l'interfaccia Arrow sia in ingresso sia in uscita.
- **Polars 2.0**, uscito a ottobre, [lo ha rimosso](https://docs.pola.rs/releases/upgrade/2/). `pl.from_dataframe()` ora accetta solo oggetti che supportano l'interfaccia Arrow.

Se mantieni una libreria che riceve tabelle dagli utenti, questo è il metodo da supportare.

## Che cosa restituisce il metodo

Sotto c'è una struct C con quattro callback: dammi lo schema, dammi il prossimo batch, dammi l'ultimo errore, rilascia. È la [Arrow C stream interface](https://arrow.apache.org/docs/format/CStreamInterface.html). È abbastanza piccola da poterla copiare nel sorgente di un progetto, quindi nessuna delle due parti deve dipendere da una libreria Arrow.

La [PyCapsule interface](https://arrow.apache.org/docs/format/CDataInterface/PyCapsuleInterface.html) aggiunge la parte Python. Un oggetto che contiene una tabella implementa `__arrow_c_stream__`, che restituisce quella struct dentro una capsula. Se nessuno legge la capsula, il suo distruttore libera i dati. Chi riceve chiama il metodo e chiede batch finché non ce ne sono più.

La specifica dice chiaramente qual è l'obiettivo: una libreria che vuole dati Arrow dovrebbe chiamare il metodo invece di scrivere codice apposta per ogni singolo produttore.

![Due diagrammi del progetto Apache Arrow. A sinistra: otto sistemi uniti da un groviglio di linee con l'etichetta "Copy and Convert". A destra: gli stessi otto sistemi, ognuno unito da una sola linea ad "Arrow Memory" al centro](/AndreaBozzo/blog/images/arrow-stream-copy-vs-shared.webp "Il prima e il dopo secondo Arrow. Due diagrammi dalla panoramica di Apache Arrow (Apache-2.0), affiancati.")

## Una classe che nove librerie sanno leggere

Questo è un produttore completo. Finge di leggere un sensore, due righe alla volta:

```python
class Sensor:
    schema = pa.schema([("id", pa.int64()), ("temp", pa.float64())])

    def batches(self):
        for i in range(3):
            print("producing batch", i)
            yield pa.record_batch({"id": [i * 2, i * 2 + 1], "temp": [20.0 + i, None]}, schema=self.schema)

    def __arrow_c_stream__(self, requested_schema=None):
        reader = pa.RecordBatchReader.from_batches(self.schema, self.batches())
        return reader.__arrow_c_stream__(requested_schema)
```

Uso pyarrow per costruire lo stream perché è la strada più corta. Il protocollo non lo richiede.

Nessuna di queste librerie ha mai sentito parlare di `Sensor`, e tutte sanno leggerlo:

```python
import dataprof as dp
import duckdb
import pandas as pd

sensor = Sensor()

pa.table(sensor)
pl.DataFrame(sensor)
pd.DataFrame.from_arrow(sensor)
duckdb.sql("select avg(temp) from sensor").show()
dp.profile(sensor)
```

![Nove bottiglie di forme diverse su una mensola, tutte con lo stesso collo a vite color corallo, e sopra un unico tappo dello stesso tipo](/AndreaBozzo/blog/images/arrow-stream-bottles.webp "Nove forme, una sola filettatura.")

Lo leggono anche DataFusion, nanoarrow, arro3 e Narwhals. Poi ho provato otto tipi di sorgente: questa classe, una tabella pyarrow, un reader pyarrow, i DataFrame di pandas e Polars, una relazione DuckDB, un DataFrame DataFusion e una tabella arro3. Con nove lettori fanno 72 combinazioni, e tutte e 72 hanno restituito il numero giusto di righe. Senza un'interfaccia comune, ognuna di quelle è un adattatore che qualcuno deve scrivere.

## Lo stream scorre, se chi legge lo lascia scorrere

Il `print` dentro `Sensor` mostra quanto chiede ogni lettore. DuckDB con un limite prende un batch e si ferma:

```python
duckdb.sql("select * from sensor limit 1").fetchall()
```

```text
producing batch 0
```

Lo stesso fa `dp.profile(sensor, max_rows=2)`, e lo stesso fa Polars con `pl.scan_arrow_c_stream(sensor).head(1).collect()`, una funzione più recente che Polars segna ancora come instabile. `pl.DataFrame(sensor)` e `pa.table(sensor)` li prendono tutti e tre, perché il loro compito è contenere la tabella intera.

Su dimensioni reali da questo dipende quanta memoria serve. Quando ho [profilato i risultati di query PostgreSQL](https://github.com/AndreaBozzo/dataprof-adbc-matrix/blob/main/results/memory.md) attraverso il loro stream Arrow, il picco di memoria è rimasto intorno ai 60 MiB da 1 a 16 milioni di righe. Caricare prima gli stessi risultati in una tabella ha richiesto 84 MiB con 1 milione di righe e 481 MiB con 16 milioni.

![Grafico a linee del picco di memoria quando si profila il risultato di una query PostgreSQL. Leggere lo stream resta vicino ai 60 MiB a 1, 4 e 16 milioni di righe. Caricare prima una tabella sale da 84 a 156 a 481 MiB](/AndreaBozzo/blog/images/arrow-stream-memory-it.webp "Stessa query, stesso profilo. Cambia solo il passaggio di consegne.")

## La seconda lettura

Torniamo alle sei righe e allo zero.

`Sensor` si può leggere quante volte vuoi, perché ogni chiamata a `__arrow_c_stream__` fa partire uno stream nuovo. Una tabella si comporta allo stesso modo. Un `RecordBatchReader` di pyarrow ha un solo stream al suo interno. Il primo che legge lo porta fino in fondo, e quando un secondo lo chiede, il reader consegna uno stream già finito.

Uno stream finito è uno stream legittimo. Ha uno schema e nessun altro batch, che è anche esattamente l'aspetto di una tabella vuota, quindi chi legge non ha modo di distinguerli.

Altri reader scelgono di protestare. Lo stesso test con un reader arro3 o uno stream nanoarrow dà errore alla seconda lettura:

```text
arro3:      OSError: Cannot read from closed stream
nanoarrow:  RuntimeError: array stream is released
```

DuckDB protegge i suoi utenti anche dal reader di pyarrow: "This RecordBatchReader has already been consumed and cannot be scanned again."

In un notebook una tabella vuota si nota. In una pipeline può passare inosservata. La mia libreria è una delle otto:

```python
reader = table.to_reader()
dp.profile(reader)            # qualcuno guarda prima i dati
report = dp.profile(reader)   # poi parte il controllo

print(report.check(max_null_count={"temp": 0}).verdict)
print(report.check(min_rows=1).verdict)
```

```text
pass
fail
```

Metà dei valori di `temp` sono null, e la regola che non ne ammette nessuno passa, perché una lettura vuota non ha null. Se ne accorge solo il conteggio delle righe.

Tre abitudini evitano il problema:

1. **Tratta un reader come un generatore.** Dallo a un solo consumatore. Se i dati servono a due, crea due reader, oppure carica una tabella quando ci sta in memoria.
2. **Quando scrivi un produttore, fai partire uno stream nuovo a ogni chiamata**, se la sorgente lo permette. Se non lo permette, solleva un errore alla seconda.
3. **Controlla il numero di righe** ovunque un risultato vuoto sarebbe sbagliato.

## Avere il metodo è l'inizio

Il metodo non è ancora ovunque, e dove esiste può avere ancora dei buchi. Due casi che ho incontrato:

**Hugging Face `datasets`** conserva i dati in formato Arrow e non ha il metodo, quindi tutti e nove i lettori rifiutano un `Dataset`. Una versione breve costruita sulla sua API esistente li ha fatti funzionare tutti e nove, su un dataset piccolo e senza colonne annidate. L'ho [proposta al progetto](https://github.com/huggingface/datasets/issues/9388).

**PySpark 4.3** ha il metodo, ma fallisce su qualsiasi DataFrame con una colonna timestamp, perché lo schema viene costruito senza fuso orario. L'ho [segnalato](https://issues.apache.org/jira/browse/SPARK-62550) con una correzione di una riga, e la segnalazione è ancora aperta.

PyIceberg ha [integrato il supporto](https://github.com/apache/iceberg-python/pull/3447) per le scansioni delle sue tabelle a novembre, dopo l'ultima release. Il progetto Arrow sta anche [rivedendo una tabella](https://github.com/apache/arrow/pull/55413) delle librerie Python che supportano l'interfaccia: sarà un riferimento migliore di qualsiasi elenco possa tenere io qui.

## Provalo sui tuoi oggetti

Se mantieni qualcosa che contiene una tabella, il risultato di una query o un elenco di file, guarda quanto è già vicino a produrre batch Arrow. Il metodo potrebbe essere a dieci righe di distanza. Poi passa il tuo oggetto a DuckDB e a Polars, due volte, e guarda che cosa dice la seconda lettura.

Il prossimo articolo parla della parte meno comoda: stream che vanno in deadlock, stream che caricano tutto prima del primo batch, e disposizioni di memoria che sono Arrow valido e fanno comunque inciampare chi legge.

*Provato il 22 dicembre 2026 con pyarrow 27.0.0, Polars 2.2.0, DuckDB 2.0.1, pandas 3.1.2, DataFusion 56.0.0, nanoarrow 0.10.0, arro3-core 0.9.1, Narwhals 2.31.0 (backend Polars), dataprof 0.16.0 e datasets 5.2.0. I dati di memoria su PostgreSQL vengono da una prova precedente con dataprof 0.14.0. I due diagrammi del prima e dopo vengono dalla [panoramica di Apache Arrow](https://arrow.apache.org/overview/), Apache-2.0.*
