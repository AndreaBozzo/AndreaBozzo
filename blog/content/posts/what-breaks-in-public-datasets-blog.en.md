---
title: "Join the Night Watch: What Breaks in Public Data Feeds"
date: 2026-12-08T16:30:00+01:00
draft: false
tags: ["Data Quality", "Data Engineering", "Rust", "Python", "DuckDB", "Open Source"]
categories: ["Data Engineering", "Open Source"]
description: "Real failures replayed from public datasets and 161 Kaggle version pairs checked with dataprof and confirmed with DuckDB: what broke, the small rules that caught it, where freshness rules cry wolf, and where dataprof still falls short."
summary: "A feed published the same file eleven times under \"Automatic Update\". Real failures from public datasets, the small rules that caught them, and the gaps that are still open."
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
    alt: "A night watchman with a lantern on a harbour quay, lighting one old, cobwebbed crate in a long row of identical crates"
    caption: "Every crate had a fresh tag."
    relative: false
    hidden: false
---

Between 25 November and 5 December, a Spanish electricity price dataset on Kaggle published eleven new versions. Each one carried the note "Automatic Update" and a date. All eleven had the same SHA-256. The newest row was dated 21 February 2023, more than 1,374 days earlier.

Nothing in the version history said so. That is the usual shape of a broken automated feed: the publishing script runs, writes its note and uploads whatever it has.

![A stack of eleven identical folded newspapers on a doormat at night, under an amber porch light](/AndreaBozzo/blog/images/night-watch-newspapers.webp "Delivered daily. Printed once.")

I spent the last few weeks looking for failures like this one. I replayed real incidents from public datasets and checked 161 consecutive version pairs on Kaggle with [dataprof](https://github.com/AndreaBozzo/dataprof). Then I confirmed every failed check independently with DuckDB. This post covers what broke, which rules caught it, where a naive freshness rule raised false alarms, and where dataprof itself fell short.

## Seven incidents, five simple rules

| Incident | What the published file did | Rule that caught it | DuckDB check |
| --- | --- | --- | --- |
| [OpenElections TX #279](https://github.com/openelections/openelections-data-tx/issues/279) | 46,101 rows with duplicate keys; the clean replacement had 20,145 | `unique_columns` on county, precinct, office, district, party, candidate | 4,056 repeated keys, 0 in the replacement |
| [OpenElections IN repair](https://github.com/openelections/openelections-data-in/commit/d7d16c58afe41908952cd85ad0658c722e419191) | 45 non-numeric vote tokens and a count of `-154` | `column_types={"votes": "integer"}`, `min_value={"votes": 0}` | 45 tokens and min `-154`; the repair has min `0` |
| [Protezione Civile #1201](https://github.com/pcm-dpc/COVID-19/issues/1201) | One Bolzano row ten times too large from an extra zero (`5,431,200` instead of `543,120`) | `max_value={"casi_testati": 1_000_000}` | Fails on `5,431,200`, passes on `543,120` |
| [Protezione Civile #1239](https://github.com/pcm-dpc/COVID-19/issues/1239) | On 10 February 2023 the file still ended on 2 February | `max_date_age={"data": 2}` | Age 8 days, against 1 day on the next update |
| [FluSight #4184](https://github.com/cdcepi/FluSight-forecast-hub/issues/4184) | A weekly vintage fell from 11,236 to 10,751 rows (`-4.32%`) | `max_row_count_drop=2` | `EXCEPT ALL` found 538 missing records in 14 locations |
| [OWID CO2](https://github.com/owid/co2-data/commit/0a0e3ae582861d2b98e6b4bdfda9191d40c3c5b2) | World 2019 `co2` about a million times too large under the same unit | `max_value={"co2": 100000}`, `forbid_value_changes=["co2"]` | The files before and after both hold `36,441.388` |
| [DataHub COVID-19 #79](https://github.com/datasets/covid-19/issues/79) | The 11 May file still ended on 9 May | `max_date_age={"Date": 1}` | Age 2 days, against 1 day on the repair |

None of these needed anomaly detection. Each one came down to a schema contract, a value range, a unique key, a row-count floor or a date check.

## Freshness rules cry wolf

`max_date_age` looks simple until it meets real schedules. A weekly price file usually reflects data published a few days earlier, and a quarterly series refreshed monthly always looks more than 30 days old. Set the limit from the cron schedule and every healthy update fails. Widen it until the noise stops and you miss a feed that slipped back to an older extract.

I replayed 321 consecutive refreshes of seven bot-maintained public datasets, with one policy per dataset taken from its own metadata. `max_date_age` raised 188 of the policy's 190 false alarms. One daily price series failed 173 of its 197 refreshes, all of them normal.

That replay led to `forbid_date_regression` in dataprof 0.15.1. It compares a column's newest date with the one in the last accepted baseline. The date may stay the same or move forward; the rule fails only when it moves back. Paired with a `max_date_age` sized to the source's usual lag plus its refresh cadence, it caught all seven freshness incidents in that replay with 3 false alarms instead of 188. The rule was also tuned on that replay, so treat those numbers as a best case.

## "Automatic Update", 161 times

To see what routine refreshes look like, I ran dataprof 0.15.0 over 14 frequently updated Kaggle datasets: 17 file series and 161 version pairs published between October and December 2026. The code and results are in [dataprof-kaggle](https://github.com/AndreaBozzo/dataprof-kaggle).

- **42 pairs failed**, all in four datasets. DuckDB confirmed all 82 failed checks and refuted none.
- **No version note described a change.** None of the 161 mentions one, and the 42 failing pairs say only "Update", "Automatic Update" or a portal build label.
- **`sdelquin/pvpc-es`** is the feed from the opening: the same file eleven times.
- **`nationaldigitalau/act-air-quality`** gained whole-row duplicates in 4 of 9 pairs.
- **`adamtbradley/massachusetts-unemployment-claims-data`** republished the same 123,202 rows for two weeks (versions 53 to 55), then caught up with 702 rows at once. Six later updates ran a steady 16 days behind against a 14-day limit. That says more about the limit than about the feed.
- **`nationaldigitalau/qld-bushfire-incidents-current`** is a live incident list of 14 to 45 rows. Normal additions and removals moved its row counts and null shares in all 20 CSV and Parquet pairs.

![Line chart of the Massachusetts claims feed: the newest row was 9 days old at version 53, 16 and 23 days old at versions 54 and 55, which repeat the previous file, then 16 days old at every version from 56 to 61, above the 14-day limit](/AndreaBozzo/blog/images/night-watch-lag-chart.webp "Two stale weeks, then a lag that never moved.")

One dataset passed every check and still had a problem. In `davidmarkawad/boston-crime-incident-reports`, `OFFENSE_CODE_GROUP` and `UCR_PART` have been empty on every row dated 2019 or later. `Lat` and `Long` are empty on almost every row dated after 28 October 2026, 00:45. Each daily version adds only 0.01 to 0.04 percent of the rows, so a column's null share rises by at most 0.04 percentage points per version. That stays under a 1-point limit on null growth, while the newest rows arrive without coordinates. A limit on the null count, `max_null_count_increase=0`, does fail those pairs.

## Where dataprof fell short

I also ran dataprof 0.15.0 over 16 files from public publishers. There were no crashes. The 1.78 GB, 16.3-million-row [UK Department for Transport](https://www.gov.uk/government/statistical-data-sets/road-safety-open-data) vehicles CSV took 113 seconds and peaked at 117 MiB of memory. Four kinds of real file were still read wrong:

1. **Records under a key.** A JSON file shaped `{"records": [...]}`, or a GeoJSON `FeatureCollection`, profiles as one row. In the Kaggle study that made 19 passes check nothing ([#1513](https://github.com/AndreaBozzo/dataprof/issues/1513)).
2. **Local number formats.** Spanish INE population figures with dot thousands separators (`27.977`) were read as decimals, a thousand times too small. Destatis columns with decimal commas were typed as text ([#433](https://github.com/AndreaBozzo/dataprof/issues/433)).
3. **Title lines above the header.** An unedited Destatis export of 104 rows and 4 columns was read as 105 rows and 1 column ([#1510](https://github.com/AndreaBozzo/dataprof/issues/1510)).
4. **Fixed null words and encoding.** An Italian dataset includes a real municipality named "None", which dataprof counted as missing ([#846](https://github.com/AndreaBozzo/dataprof/issues/846)). Windows-1252 and Latin-1 files need an explicit encoding option that does not exist yet ([#1364](https://github.com/AndreaBozzo/dataprof/issues/1364)).

## Try it

dataprof is a Rust library with a prebuilt Python package for CPython 3.11 to 3.15 on Linux, macOS and Windows. It has no required Python dependencies.

```bash
pip install dataprof

python -m dataprof.check orders.csv \
  --baseline accepted.json --allow-missing-baseline --promote accepted.json \
  --min-rows 1 --max-row-drop 5 --forbid-removed-columns \
  --forbid-date-regression order_date
```

On the first run there is no `accepted.json`, so only the absolute rules decide (here `--min-rows`). Each pass saves the profile as the new baseline, and each later run is compared with it. The exit code is `0` for pass, `1` for fail, `2` when the evidence cannot decide and `3` for a usage or input error. In GitHub Actions, [`AndreaBozzo/dataprof-action@v2`](https://github.com/AndreaBozzo/dataprof-action) runs the same check.

These feeds update while nobody is looking. If you have one worth watching, or a file that dataprof reads badly, join the night watch and [open an issue](https://github.com/AndreaBozzo/dataprof/issues). Real broken files are the fastest way to close these gaps.
