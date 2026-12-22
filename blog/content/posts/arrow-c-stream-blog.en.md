---
title: "One Method, Nine Readers: The Arrow C Stream in Python"
date: 2026-12-22T15:07:00+01:00
draft: false
tags: ["Apache Arrow", "Python", "DuckDB", "Polars", "Interoperability", "Open Source"]
categories: ["Data Engineering", "Open Source"]
description: "A small Python class that nine data libraries can read without an adapter, why pandas and Polars are moving to the same interface, and the one-shot stream that returns zero rows without an error."
summary: "Read the same Arrow stream twice and you get 6 rows, then 0, with no error. What the Arrow C stream is, why pandas and Polars are settling on it, and the trap to know before you use it."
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
    alt: "An empty glass jug tilted over two glasses on a table: the first glass is full to the brim, the second is empty, with one last drop falling"
    caption: "The first glass got everything."
    relative: false
    hidden: false
---

Here is a stream of six rows, read twice:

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

There is no error and no warning. The second DataFrame has the right columns and the right types, and it is empty.

Polars is in good company. I passed the same kind of reader twice to nine Python libraries, and eight of them returned six rows and then zero. DuckDB was the only one that refused the second read.

[Apache Arrow](https://arrow.apache.org/) is a standard way to lay out a table in memory, so that different tools can share it without converting it. An Arrow stream hands that table over a piece at a time. What the nine libraries have in common is that they can all take one through the same method, `__arrow_c_stream__`.

I have spent a good part of this year on the receiving end of it, in [dataprof](https://github.com/AndreaBozzo/dataprof), the data profiler I maintain. This is the first of a few posts about what I found there. It covers what the method is, how little it takes to implement, and why that second read comes back empty.

## Why now

For a few years Python had two answers to the question "how do I accept anybody's DataFrame?". One was the DataFrame Interchange Protocol, the `__dataframe__` method. The other was Arrow.

That is being settled this year:

- **pandas 3.0**, released in January, [deprecated the interchange protocol](https://pandas.pydata.org/docs/whatsnew/v3.0.0.html) and supports the Arrow interface for both import and export.
- **Polars 2.0**, released in October, [removed it](https://docs.pola.rs/releases/upgrade/2/). `pl.from_dataframe()` now accepts only objects that support the Arrow interface.

If you maintain a library that takes tables from users, this is the method to support.

## What the method returns

Underneath is a C struct with four callbacks: get the schema, get the next batch, get the last error, release. That is the [Arrow C stream interface](https://arrow.apache.org/docs/format/CStreamInterface.html). It is small enough to copy into a project's own source, so neither side has to depend on an Arrow library.

The [PyCapsule interface](https://arrow.apache.org/docs/format/CDataInterface/PyCapsuleInterface.html) adds the Python part. An object that holds a table implements `__arrow_c_stream__`, which returns that struct wrapped in a capsule. If nobody reads the capsule, its destructor releases the data. The consumer calls the method and pulls batches until there are none left.

The spec states the goal plainly: a library that wants Arrow data should call the method "instead of hardcoding support for specific Arrow producers".

![Two diagrams from the Apache Arrow project. Left: eight systems joined by a tangle of lines labelled "Copy and Convert". Right: the same eight systems, each joined by one line to "Arrow Memory" in the centre](/AndreaBozzo/blog/images/arrow-stream-copy-vs-shared.webp "Arrow's own before and after. Two diagrams from the Apache Arrow overview (Apache-2.0), placed side by side.")

## A class nine libraries can read

This is a complete producer. It pretends to read a sensor, two rows at a time:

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

I use pyarrow to build the stream because it is the shortest way. The protocol does not require it.

None of these libraries has heard of `Sensor`, and all of them can read it:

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

![Nine bottles of different shapes on a shelf, all with the same coral screw neck, and one matching cap above them](/AndreaBozzo/blog/images/arrow-stream-bottles.webp "Nine shapes, one thread.")

DataFusion, nanoarrow, arro3 and Narwhals read it too. I then tried eight kinds of source: this class, a pyarrow table, a pyarrow reader, pandas and Polars DataFrames, a DuckDB relation, a DataFusion DataFrame and an arro3 table. With nine readers that makes 72 combinations, and all 72 returned the right number of rows. Without a shared interface, each of those is an adapter somebody has to write.

## It streams, if the reader does

The `print` in `Sensor` shows how much each reader asks for. DuckDB with a limit pulls one batch and stops:

```python
duckdb.sql("select * from sensor limit 1").fetchall()
```

```text
producing batch 0
```

So does `dp.profile(sensor, max_rows=2)`, and so does Polars with `pl.scan_arrow_c_stream(sensor).head(1).collect()`, a newer function that Polars still marks as unstable. `pl.DataFrame(sensor)` and `pa.table(sensor)` pull all three, because their job is to hold the whole table.

On real sizes this decides how much memory you need. When I [profiled PostgreSQL query results](https://github.com/AndreaBozzo/dataprof-adbc-matrix/blob/main/results/memory.md) through their Arrow stream, peak memory stayed around 60 MiB from 1 to 16 million rows. Loading the same results into a table first took 84 MiB at 1 million rows and 481 MiB at 16 million.

![Line chart of peak memory when profiling a PostgreSQL query result. Reading the stream stays near 60 MiB at 1, 4 and 16 million rows. Loading a table first rises from 84 to 156 to 481 MiB](/AndreaBozzo/blog/images/arrow-stream-memory.webp "Same query, same profile. Only the hand-over differs.")

## The second read

Back to the six rows and the zero.

`Sensor` can be read as often as you like, because every call to `__arrow_c_stream__` starts a new stream. A table behaves the same way. A pyarrow `RecordBatchReader` has only one stream inside. The first consumer takes it to the end, and when a second one asks, the reader hands over a stream that is already finished.

A finished stream is a legal stream. It has a schema and no more batches, which is also exactly what an empty table looks like, so the consumer has no way to tell them apart.

Other readers choose to complain. The same test with an arro3 reader or a nanoarrow stream raises on the second read:

```text
arro3:      OSError: Cannot read from closed stream
nanoarrow:  RuntimeError: array stream is released
```

DuckDB protects its users even from the pyarrow reader: "This RecordBatchReader has already been consumed and cannot be scanned again."

In a notebook you would notice an empty table. In a pipeline you may not. My own library is one of the eight:

```python
reader = table.to_reader()
dp.profile(reader)            # someone looks at the data first
report = dp.profile(reader)   # then the check runs

print(report.check(max_null_count={"temp": 0}).verdict)
print(report.check(min_rows=1).verdict)
```

```text
pass
fail
```

Half of the `temp` values are null, and the rule that allows none passes, because an empty read has no nulls. Only the row count notices.

Three habits avoid it:

1. **Treat a reader like a generator.** Give it to one consumer. If two need the data, create two readers, or load a table when it fits in memory.
2. **When you write a producer, start a new stream on every call** if the source allows it. If it does not, raise on the second call.
3. **Check the row count** wherever an empty result would be wrong.

## Having the method is the start

The method is not everywhere yet, and where it exists it can still have holes. Two cases I ran into:

**Hugging Face `datasets`** stores its data as Arrow and does not have the method, so all nine readers refuse a `Dataset`. A short version on top of its existing API made all nine work on a small, flat dataset. I have [proposed it there](https://github.com/huggingface/datasets/issues/9388).

**PySpark 4.3** has the method, but it fails on any DataFrame with a timestamp column, because the schema is built without a time zone. I [reported it](https://issues.apache.org/jira/browse/SPARK-62550) with a one-line fix, and it is still open.

PyIceberg [merged support](https://github.com/apache/iceberg-python/pull/3447) for its table scans in November, after its latest release. The Arrow project is also [reviewing a table](https://github.com/apache/arrow/pull/55413) of which Python libraries support the interface, which will be a better reference than any list I could keep here.

## Try it on your own objects

If you maintain something that holds a table, a query result or a list of files, look at how close it already is to producing Arrow batches. The method may be ten lines away. Then hand your object to DuckDB and Polars, twice, and see what the second read says.

The next post is about the less comfortable part: streams that deadlock, streams that load everything before the first batch, and memory layouts that are valid Arrow and still trip the reader.

*Tested on 22 December 2026 with pyarrow 27.0.0, Polars 2.2.0, DuckDB 2.0.1, pandas 3.1.2, DataFusion 56.0.0, nanoarrow 0.10.0, arro3-core 0.9.1, Narwhals 2.31.0 (Polars backend), dataprof 0.16.0 and datasets 5.2.0. The PostgreSQL memory figures are from an earlier run with dataprof 0.14.0. The two before-and-after diagrams come from the [Apache Arrow overview](https://arrow.apache.org/overview/), Apache-2.0.*
