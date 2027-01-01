# bduck CLI comparison on 29 December 2026

The [engine revision](https://github.com/ryanmiville/blood/commit/3969bd36892b6b4a9f47d7214001adf44934dfdb) produced identical output to DuckDB for all 11 built-in workloads and all 22 TPC-H queries at three scale factors in each storage mode. The bduck release executable was 2,855,330 bytes. The Homebrew DuckDB CLI was 59,709,960 bytes. These sizes cover the executables alone, and the DuckDB CLI includes substantially more functionality.

**The larger workload favors DuckDB.** At scale factor 0.1, bduck was faster on 0 of 22 queries using its own writable database and 4 of 22 using the shared DuckDB checkpoint. The writable file was 5.54 times the size of the DuckDB file. Opening a bduck database reads the journal, verifies its checksums and inspects the visible Arrow layouts before query execution. The checkpoint reader has a different cost profile and does not support updates.

## Method

The machine ran macOS 27.3.1 on an Apple M6 with 24 GiB of RAM. Blood 0.0.26 built the CLI with `blood build bduckcli.main -o target/bduck`. The reference was DuckDB 2.0.1, revision `8d78114e90`. See the [harness instructions](README.md) for the build and command options.

Each query ran once on both engines to establish the expected output, followed by six timed runs per engine in alternating order. Every invocation used a fresh process. Elapsed time includes startup, database open, execution, formatting and output capture. It excludes data generation and import. These are local end-to-end measurements. They do not isolate engine execution time or constitute official TPC-H results.

The totals below sum the per-query medians in milliseconds. A win means the bduck median was lower. The separate runs imported the generated tables into a writable bduck database through typed CSV and used DuckDB's original database for the reference. In shared runs both engines opened the same closed DuckDB checkpoint. The built-in workloads used in-memory databases and included two Parquet queries.

| Workload | Scale | bduck wins | bduck ms | DuckDB ms | bduck file bytes | DuckDB file bytes |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Separate files | 0.001 | 22/22 | 56.24 | 398.86 | 1,646,363 | 2,371,584 |
| Separate files | 0.01 | 21/22 | 285.61 | 417.82 | 16,322,710 | 4,468,736 |
| Separate files | 0.1 | 0/22 | 2574.11 | 463.35 | 162,743,417 | 29,372,416 |
| Shared checkpoint | 0.001 | 22/22 | 44.96 | 396.06 | 2,371,584 | 2,371,584 |
| Shared checkpoint | 0.01 | 22/22 | 140.22 | 409.15 | 4,468,736 | 4,468,736 |
| Shared checkpoint | 0.1 | 4/22 | 1248.65 | 461.39 | 29,372,416 | 29,372,416 |
| Built-in | — | 11/11 | 43.81 | 198.59 | — | — |

## TPC-H at scale factor 0.1

Each pair of columns reports the query medians in milliseconds. DuckDB timings vary between runs even with the same SQL.

| Query | Separate bduck | Separate DuckDB | Shared bduck | Shared DuckDB |
| ---: | ---: | ---: | ---: | ---: |
| 1 | 153.996 | 20.629 | 100.517 | 20.387 |
| 2 | 80.004 | 20.147 | 10.492 | 20.003 |
| 3 | 104.093 | 20.810 | 45.983 | 20.832 |
| 4 | 110.711 | 19.758 | 53.498 | 19.356 |
| 5 | 157.233 | 21.328 | 93.748 | 21.035 |
| 6 | 114.904 | 18.342 | 55.849 | 18.198 |
| 7 | 109.795 | 21.198 | 52.504 | 20.874 |
| 8 | 100.197 | 20.877 | 39.676 | 21.051 |
| 9 | 186.807 | 24.002 | 123.077 | 23.911 |
| 10 | 111.655 | 22.036 | 52.972 | 22.022 |
| 11 | 79.319 | 19.567 | 8.944 | 19.362 |
| 12 | 113.642 | 19.937 | 62.970 | 20.223 |
| 13 | 130.921 | 28.842 | 75.247 | 28.675 |
| 14 | 101.689 | 19.401 | 41.892 | 19.235 |
| 15 | 102.931 | 19.047 | 43.484 | 19.022 |
| 16 | 84.366 | 21.230 | 12.696 | 21.025 |
| 17 | 115.022 | 20.413 | 51.745 | 20.152 |
| 18 | 120.476 | 21.568 | 57.709 | 21.652 |
| 19 | 114.603 | 20.137 | 57.688 | 20.352 |
| 20 | 115.672 | 21.280 | 57.539 | 21.326 |
| 21 | 185.475 | 22.332 | 140.571 | 22.286 |
| 22 | 80.603 | 20.470 | 9.849 | 20.410 |

## Built-in workloads

| Query | bduck ms | DuckDB ms |
| --- | ---: | ---: |
| range/rows | 1.295 | 16.202 |
| range/empty | 1.270 | 15.520 |
| aggregate/empty | 1.283 | 16.295 |
| aggregate/scalar | 3.249 | 19.906 |
| aggregate/grouped | 4.597 | 21.970 |
| filter/compound | 4.916 | 20.018 |
| join/equality | 4.993 | 19.134 |
| join/duplicates | 1.385 | 15.725 |
| order/top | 4.081 | 16.819 |
| parquet/scan | 7.541 | 18.112 |
| parquet/grouped | 9.204 | 18.892 |

The following additional checks compared output without timing. All 1,000 seeded cases passed with a three-row spill threshold. All 22 TPC-H queries passed at scale factor 0.01 with a 17-row threshold.

```sh
bduck-trust --group differential --seed 20261229 --cases 1000 --spill-rows 3
bduck-trust --group tpch --scale 0.01 --check-only --spill-rows 17
```

The [engine limits](../../pkg/bduck/README.md#execution-limits) apply to every result. These tests cover small datasets. They do not establish full SQL parity, full database compatibility or performance on out-of-memory workloads.

## Follow-up measurements on native tables

The [updated engine](https://github.com/ryanmiville/blood/commit/df10ef47755aa73774f1f9764dd1650c6b9fc00e) reduced time spent opening the writable database, checking for changes before a commit and aggregating stored integers. The comparison below uses two bduck builds on the same machine. The earlier build is the revision measured above. Each entry uses `blood profile --bin` with one warm-up and seven measured invocations. Time includes starting the CLI.

| Workload | Earlier median | Updated median | Earlier peak RSS | Updated peak RSS |
| --- | ---: | ---: | ---: | ---: |
| Open and run `SELECT 1` | 76.01 ms | 68.96 ms | 158.2 MiB | 158.2 MiB |
| Open and commit one small table | 143.70 ms | 86.96 ms | 313.6 MiB | 158.5 MiB |
| Open and group 600,000 integer rows | 37.24 ms | 8.38 ms | 56.3 MiB | 12.5 MiB |

The first two measurements used the 162,743,417-byte native database at scale factor 0.1. Each build started the write test with its own copy. Each invocation ran `CREATE OR REPLACE TABLE probe AS SELECT 1 AS x`. The first open still reads and verifies the complete journal. The commit checks the file against that verified snapshot using a bounded buffer.

For the integer query, create the table once in a new native file and run the second statement separately with each CLI.

```sql
CREATE TABLE numbers AS SELECT i AS id, i%37 AS k FROM range(600000) t(i);
SELECT k, count(*), sum(id) FROM numbers WHERE id >= 1000 GROUP BY k ORDER BY k;
```

Both builds returned identical output. The profiler counted 179 allocations in the updated build, down from 203. Buffer copies increased from seven to nine. The vector planner binds a private copy of the expressions so unsupported plans can fall back to the original query. The updated release executable was 2,871,874 bytes.

### Compact decimals on 30 December 2026 UTC

At TPC-H scale factor 0.1, storing each decimal column in the narrowest signed slots that hold its coefficients reduced the native file from 142,482,689 to 105,661,289 bytes. That saves 25.8%. DuckDB stored the same input in 29,372,416 bytes. All 22 queries matched DuckDB on both bduck versions. Exporting the four decimal columns in `lineitem` to Arrow produced identical 38,437,794-byte files across the two builds.

For a fresh CLI opening the native file and running `SELECT 1`, peak RSS fell from 139.3 to 104.3 MiB. Eight alternating runs per build with `blood profile --against` measured medians of 81.16 and 52.37 ms. The profiler flagged the timing as inconclusive because the host load was high. The comparison used the release build just before this change and its replacement, each with a database written in its own format. Older readers reject compact decimal fields.

### Grouped native scans on 30 December 2026 UTC

For TPC-H query 1 at scale factor 0.1, [batched reads](https://github.com/ryanmiville/blood/commit/84952cbe0) and [decimal literal binding](https://github.com/ryanmiville/blood/commit/70f82c464) reduced peak RSS from 248.0 to 117.1 MiB on the same 105,661,289-byte native database. All 22 results matched the [prior build](https://github.com/ryanmiville/blood/commit/3308464f5) byte for byte.

Each row below is a separate `blood profile --against` comparison with eight alternating runs after warmup. Each process opened its own database and executed query 1. The profiler verified identical output in both comparisons. The first pair used the same native file. DuckDB used its own checkpoint in the second pair. Host load varied between comparisons.

| Pair | First median | Second median | First peak RSS | Second peak RSS |
| --- | ---: | ---: | ---: | ---: |
| Updated Blood and prior Blood | 147.54 ms | 167.23 ms | 117.1 MiB | 248.0 MiB |
| Updated Blood and DuckDB 2.0.1 | 208.12 ms | 26.43 ms | 117.1 MiB | 39.1 MiB |

### Dictionary storage on 30 December 2026 UTC

On the same eight TPC-H tables at scale factor 0.1, [dictionary storage](https://github.com/ryanmiville/blood/commit/da650d435) reduced the native file from 105,661,289 to 81,222,208 bytes (23.1%). Both versions imported the same CSV files in one transaction. A single timed import took 1.00 s with the earlier build and 1.02 s with dictionaries. The new reader also opened the earlier file. The earlier reader rejected the new dictionary columns.

All 22 query outputs matched byte for byte between the two builds. Each row below compares two fresh CLI processes across eight paired runs after warmup with `blood profile --against`. The first query isolates most of the cost of opening and validating the database. These timings compare Blood builds only.

| Statement | Earlier median | Dictionary median | Earlier RSS | Dictionary RSS |
| --- | ---: | ---: | ---: | ---: |
| `SELECT 1` | 52.26 ms | 47.26 ms | 104.7 MiB | 81.4 MiB |
| TPC-H query 1 | 146.13 ms | 139.28 ms | 117.2 MiB | 94.0 MiB |

### Comparing one and four native workers

On the same dictionary-encoded database, [parallel SELECT execution](https://github.com/ryanmiville/blood/commit/dae7c1880) gave the following results for TPC-H query 1. Each comparison used eight paired runs after warmup. `blood profile --against` verified matching output. The Blood commands used `--threads 4` and `--threads 1`. The upstream CLI read the equivalent DuckDB file with its default thread settings. Both comparisons include database open and result printing.

| Pair | Four-worker median | Other median | Four-worker RSS | Other RSS |
| --- | ---: | ---: | ---: | ---: |
| Blood with four workers and Blood with one worker | 102.75 ms | 180.02 ms | 96.9 MiB | 94.2 MiB |
| Blood with four workers and DuckDB 2.0.1 | 112.48 ms | 26.23 ms | 96.9 MiB | 38.9 MiB |

Four workers finished ahead of one worker in all eight pairs. DuckDB finished ahead of the four-worker Blood build in all eight pairs of the second comparison. The CLI binaries occupied 5,028,730 and 59,709,960 bytes respectively, with different feature coverage.

## Streaming Parquet scans on 30 December 2026 UTC

The [streaming revision](https://github.com/ryanmiville/blood/commit/32a11785a5123c23a3e95f258e3086ed6977a7e9) built a 3,468,386-byte CLI. The DuckDB 2.0.1 executable was 59,709,960 bytes. The two executables have different feature coverage. Both used one execution thread for the queries below on a Mac with 24 GiB of physical RAM. File generation ran separately in DuckDB.

### Input larger than physical memory

The uncompressed Parquet file measured 26,403,278,061 bytes. Both CLIs returned the same five values, including a count of 571,153,848. A second bduck invocation also matched. The table records individual `/usr/bin/time -l` measurements in execution order. The filesystem cache was left in place, other builds ran concurrently, and the processes had different startup costs.

| CLI | Wall time | Peak RSS |
| --- | ---: | ---: |
| bduck | 16.21 s | 37.5 MiB |
| DuckDB | 4.27 s | 85.4 MiB |
| bduck | 13.69 s | 37.6 MiB |

Generate with `SET threads=2` and `SET memory_limit='512MB'`. Then run the last statement in each CLI with DuckDB set to one thread and the same memory limit.

```sql
COPY (SELECT i AS a, i*17+3 AS b, -i-1 AS c, i*7+11 AS d
      FROM range(825000000) t(i)) TO 'large.parquet'
      (FORMAT PARQUET, COMPRESSION UNCOMPRESSED, ROW_GROUP_SIZE 131072, PARQUET_VERSION V1);
SELECT count(*), sum(a), sum(b), min(c), max(d)
FROM read_parquet('large.parquet') WHERE a % 13 < 9;
```

### Dictionary-encoded text

The second file measured 38,752,833 bytes on disk. Its repeated strings expand to 26,624,000,000 bytes. The query can read validated byte lengths from the dictionary without copying each string. Both engines returned `6500000`, `26624000000`, `0` and `6499999` with the same output checksum. Each entry uses `blood profile --bin` with one warm-up and five measured invocations.

| CLI | Median | Peak RSS | Allocations |
| --- | ---: | ---: | ---: |
| [Earlier bduck](https://github.com/ryanmiville/blood/commit/bc5ffebcaaa8a5e0e5a190e23eb40b3b092d1a07) | 2,632.19 ms | 38.3 MiB | 32.67 million |
| Streaming revision | 93.75 ms | 17.6 MiB | 168,300 |
| DuckDB | 124.99 ms | 43.1 MiB | Unmeasured |

```sql
COPY (SELECT i AS id, repeat(chr((65+i%13)::INT),4096) AS note
      FROM range(6500000) t(i)) TO 'wide.parquet'
      (FORMAT PARQUET, COMPRESSION SNAPPY, ROW_GROUP_SIZE 2048);
SELECT count(*), sum(strlen(note)), min(id), max(id) FROM read_parquet('wide.parquet');
```

### SQL comparisons

The streaming build passed all 132 TPC-H comparisons across the two file layouts and three scale factors above, the 22 forced-spill checks at scale 0.01, all 11 built-in cases and 1,000 seeded comparisons. The [43 ClickBench queries](https://github.com/ClickHouse/ClickBench/blob/37002d73d6697a3d5afd8eb4c341b93103ba1710/duckdb/queries.sql) ran through temporary views on small synthetic fixtures. On the fixture with distinct group counts, 42 outputs matched exactly. Query 18 selected a different subset of groups with `LIMIT` and no `ORDER BY`. Removing the limit and sorting the 48 groups yielded equal results. A fixture with tied ranks matched 39 of 43 outputs exactly. These checks do not measure full-scale ClickBench performance.

## Public ClickBench data on 30 December 2026 UTC

On the [first public partition](https://datasets.clickhouse.com/hits_compatible/athena_partitioned/hits_0.parquet) with 1,000,000 rows, [bduck with compact grouping](https://github.com/ryanmiville/blood/commit/f33c5e4da76a3a616cad193f178aabbe3a994a32) completed all [43 original queries](https://github.com/ClickHouse/ClickBench/blob/37002d73d6697a3d5afd8eb4c341b93103ba1710/duckdb/queries.sql) under its default settings. The harness reported 32 byte-for-byte matches with DuckDB 2.0.1. Ten queries ordered by a non-unique key, and Q18 applied a limit without ordering. The exact count varies with DuckDB's tie order. We checked complete results for the differing queries using `EXCEPT ALL` in both directions. With explicit secondary sort keys and a defined order for Q18, all 43 outputs matched byte-for-byte. The harness compares formatted values and does not check the column types.

The original partition has unannotated byte arrays and integer event dates and times. Download it as `part0.parquet` and use DuckDB to prepare the same typed input for both engines.

```sql
SET threads=2;
SET memory_limit='1GB';
COPY (SELECT * REPLACE (
          epoch_ms(EventTime * 1000) AS EventTime,
          DATE '1970-01-01' + EventDate::INT AS EventDate)
      FROM read_parquet('part0.parquet', binary_as_string=true))
TO 'typed0.parquet' (FORMAT PARQUET, COMPRESSION SNAPPY, ROW_GROUP_SIZE 16384);
```

Run `target/bduck-trust --bduck "$PWD/target/bduck" --workload queries.sql --parquet typed0.parquet --lazy --check-only`. Query numbers here start at one. For the ordering check, append the remaining grouping keys in ascending order after the original sort keys. Order Q18 by `UserID, SearchPhrase`, append `WatchID` to Q24 and append `SearchPhrase` to Q25. Keep the original limits and offsets.

In Q33 all 1,000,000 groups had a count of one. Before the change, the default execution hit its 512 MiB logical budget with 910 MiB peak RSS. Compact count, sum and average state reduced peak RSS to 405 MiB and allowed completion. These figures are individual local runs. The hash table capacity, active row group and allocator overhead contribute to process memory beyond the logical budget.

### Full public dataset

On [99,997,497 rows](https://datasets.clickhouse.com/hits_compatible/hits.parquet), all 43 queries with explicit tie-breaking produced identical tab-separated output. The [signed-width bduck build](https://github.com/ryanmiville/blood/commit/d27aec472c5b98257ed00a469de66bbb804cc6a1) took 1,048.09 seconds in total. DuckDB 2.0.1 took 83.34 seconds. bduck finished sooner on 9 queries and used less peak resident memory on 41. Q24 took 80.47 seconds to return the wide projection, and grouping on Q34 and Q35 took a combined 283.28 seconds.

These are single runs on the same 24 GiB Mac with other compilation and testing in progress. Each query launched a fresh CLI, DuckDB first and bduck second, without clearing the system file cache. Timings include process startup, view creation, execution and output. The settings differ between engines and the queries use extra ordering keys. Treat the figures as a local performance baseline. They cannot establish a general speed or size advantage or an official ClickBench score.

Download the full file as `full.parquet`. Use this preparation in DuckDB for both engines. The resulting file had 3,052 row groups and occupied 14,276,211,974 bytes.

```sql
SET threads=3;
SET memory_limit='2GB';
COPY (SELECT * REPLACE (
          epoch_ms(EventTime * 1000) AS EventTime,
          DATE '1970-01-01' + EventDate::INT AS EventDate)
      FROM read_parquet('full.parquet'))
TO 'typedfull.parquet' (FORMAT PARQUET, COMPRESSION SNAPPY, ROW_GROUP_SIZE 32768);
```

Use `CREATE TEMP VIEW hits AS SELECT * FROM read_parquet('typedfull.parquet')` in each in-memory session. Append the indicated keys in ascending order to the original sort list. For Q18, add the entire `ORDER BY` clause. Leave limits and offsets unchanged. Run DuckDB with three threads, a 3 GB memory limit and a private temporary directory. Use bduck's default execution settings except on Q13–19, Q23, Q29 and Q31–36, which used `--group-rows 524288 --scratch DIR`. The build used for local scans omitted the optional remote package. Compare headerless output using tabs and `NULL` for missing values. Measure elapsed seconds and maximum resident set size with macOS `/usr/bin/time -l`. Memory figures below are rounded to the nearest MiB.

| Query | bduck s | DuckDB s | bduck MiB | DuckDB MiB | Additional sort keys |
| ---: | ---: | ---: | ---: | ---: | --- |
| 1 | 0.24 | 0.54 | 255 | 334 | — |
| 2 | 0.45 | 0.55 | 256 | 337 | — |
| 3 | 2.26 | 0.61 | 256 | 339 | — |
| 4 | 1.13 | 0.74 | 257 | 346 | — |
| 5 | 2.25 | 0.90 | 783 | 715 | — |
| 6 | 4.09 | 1.29 | 1106 | 1250 | — |
| 7 | 4.49 | 0.57 | 256 | 334 | — |
| 8 | 0.51 | 0.64 | 256 | 367 | `AdvEngineID` |
| 9 | 5.04 | 1.15 | 707 | 839 | `RegionID` |
| 10 | 11.21 | 1.39 | 708 | 852 | `RegionID` |
| 11 | 4.08 | 0.96 | 278 | 442 | `MobilePhoneModel` |
| 12 | 4.78 | 0.95 | 286 | 441 | `MobilePhone, MobilePhoneModel` |
| 13 | 18.01 | 1.55 | 330 | 1327 | `SearchPhrase` |
| 14 | 20.14 | 1.76 | 352 | 1682 | `SearchPhrase` |
| 15 | 22.45 | 1.64 | 355 | 1434 | `SearchEngineID, SearchPhrase` |
| 16 | 20.33 | 1.24 | 283 | 898 | `UserID` |
| 17 | 42.27 | 2.50 | 335 | 2655 | `UserID, SearchPhrase` |
| 18 | 63.13 | 4.29 | 340 | 2622 | `UserID, SearchPhrase` |
| 19 | 61.14 | 5.90 | 358 | 3562 | `UserID, m, SearchPhrase` |
| 20 | 0.43 | 0.90 | 257 | 353 | — |
| 21 | 16.57 | 2.87 | 317 | 608 | — |
| 22 | 15.85 | 2.28 | 319 | 643 | `SearchPhrase` |
| 23 | 24.31 | 2.82 | 388 | 688 | `SearchPhrase` |
| 24 | 80.47 | 1.11 | 353 | 719 | `WatchID` |
| 25 | 6.15 | 0.70 | 266 | 363 | `SearchPhrase` |
| 26 | 4.19 | 0.99 | 266 | 375 | — |
| 27 | 6.57 | 0.68 | 265 | 363 | — |
| 28 | 26.01 | 2.10 | 322 | 624 | `CounterID` |
| 29 | 133.77 | 15.47 | 662 | 2780 | `k` |
| 30 | 0.73 | 0.58 | 256 | 344 | — |
| 31 | 12.88 | 1.35 | 363 | 933 | `SearchEngineID, ClientIP` |
| 32 | 15.59 | 1.45 | 364 | 1215 | `WatchID, ClientIP` |
| 33 | 71.99 | 4.22 | 353 | 3320 | `WatchID, ClientIP` |
| 34 | 117.56 | 5.26 | 781 | 3651 | `URL` |
| 35 | 165.72 | 5.30 | 804 | 3630 | `URL` |
| 36 | 57.37 | 1.45 | 350 | 924 | `ClientIP` |
| 37 | 0.73 | 0.72 | 423 | 478 | `URL` |
| 38 | 0.50 | 0.66 | 276 | 356 | `Title` |
| 39 | 0.51 | 0.69 | 275 | 394 | `URL` |
| 40 | 1.03 | 0.74 | 774 | 557 | `TraficSourceID, SearchEngineID, AdvEngineID, Src, Dst` |
| 41 | 0.38 | 0.61 | 267 | 353 | `URLHash, EventDate` |
| 42 | 0.37 | 0.62 | 260 | 349 | `WindowClientWidth, WindowClientHeight` |
| 43 | 0.41 | 0.60 | 257 | 347 | — |

### Follow-up on wide projections and grouped spills

The next two changes were measured separately on the unsigned build with the same typed data and sort keys. The integrated build matched all 43 queries on the first million rows both with default settings and with `--spill-rows 65536`.

* Q24 used the minimum and maximum of decoded narrow integers to validate rows outside the final selection, counted repeated text dictionary entries in runs and transferred selected strings to the SQL batch. In five-run Blood profiles on one million rows, median time fell from 644 to 308 ms. Peak RSS fell from 26.7 to 20.8 MiB. Allocations fell from 2.07 million to 1.06 million.
* Q33–35 used 32-bit group tags for the initial sort and merge, full SQL comparisons on collisions and the original ordinal to break ties. The changes also transferred strings into sorted pages and skipped copies for an unchanged output projection. With 524,288 rows per run, three-run medians on one million rows fell from 584 to 367 ms for Q33, 1,089 to 424 ms for Q34 and 1,069 to 606 ms for Q35. The logical cost of the sort indexes increased from 16 to 24 bytes per row within the 128 MiB run limit.

On the full dataset, both follow-up runs matched the DuckDB output byte for byte. Q34 used at least 20.55 GB of scratch space, sampled every 300 ms. The earlier full run above used the signed build. These single runs include competing work on the machine.

| Query | Earlier bduck s | Updated bduck s | DuckDB s in follow-up | Updated bduck MiB | DuckDB MiB |
| ---: | ---: | ---: | ---: | ---: | ---: |
| 24 | 80.47 | 36.50 | 1.25 | 344 | 792 |
| 34 | 117.56 | 87.82 | 5.88 | 748 | 3,460 |

### Text scans and grouped results on one million rows

The following paired measurements use the first million rows, the same explicit sort keys as the full run, and the default in-memory grouping settings. Each row covers eight alternating pairs after warmup. The earlier executable included the pivot and attachment changes through [16e834ca6](https://github.com/ryanmiville/blood/commit/16e834ca6). Queries 13, 17, 29 and 34 compare it with [a09f41df5](https://github.com/ryanmiville/blood/commit/a09f41df5), which includes regex and grouping changes. Query 24 adds the [sparse projection and text filter changes](https://github.com/ryanmiville/blood/commit/97e4cbaa5). Each pair had identical output.

| Query | Earlier median | Updated median | Earlier RSS | Updated RSS |
| --- | ---: | ---: | ---: | ---: |
| 13 | 52.51 ms | 21.84 ms | 14.8 MiB | 12.2 MiB |
| 17 | 81.40 ms | 40.38 ms | 45.6 MiB | 36.4 MiB |
| 24 | 332.46 ms | 237.00 ms | 23.4 MiB | 18.9 MiB |
| 29 | 433.84 ms | 254.41 ms | 25.6 MiB | 25.8 MiB |
| 34 | 204.77 ms | 114.49 ms | 179.2 MiB | 97.3 MiB |

Grouping in memory retains one copy of each plain text key and can use compact codes for a second text or integer key. The external grouping path still builds sorted runs. A wide top-k projection with an eligible text filter avoids allocating rejected strings while checking every page and charging all projected bytes.

### Five full-scale checks

These are separate single runs on 99,997,497 rows under the full-dataset settings above, with other builds running. DuckDB 2.0.1 ran first in each pair. All five ordered outputs matched byte for byte. Blood spent more time and used less peak RSS than DuckDB on each of these queries. The small-input benchmark above cannot predict the cost of spilling to disk.

| Query | Blood s | DuckDB s | Blood MiB | DuckDB MiB |
| --- | ---: | ---: | ---: | ---: |
| 13 | 9.45 | 1.98 | 311 | 1,309 |
| 17 | 33.59 | 2.22 | 327 | 2,693 |
| 24 | 34.25 | 1.11 | 278 | 721 |
| 29 | 131.80 | 18.30 | 668 | 2,830 |
| 34 | 105.34 | 5.89 | 687 | 3,723 |

### Merge fan-in and join filtering

The [updated spill merge](https://github.com/ryanmiville/blood/commit/7cfbe9663) can combine up to 256 sorted runs per pass within the same logical page budget. It skips the string dictionary probe on temporary runs, which can increase scratch space for repeated text. The same four grouped queries ran once each on the full dataset. All four outputs matched DuckDB byte for byte. Other builds were active during both sets of measurements. The lower times here came with higher peak memory on queries 29 and 34. On one million rows with forced spilling, queries 13 and 17 were slightly slower than before.

| Query | Blood s | DuckDB s | Blood MiB | DuckDB MiB |
| --- | ---: | ---: | ---: | ---: |
| 13 | 8.30 | 1.56 | 312 | 1,322 |
| 17 | 28.07 | 2.56 | 347 | 2,605 |
| 29 | 87.26 | 15.54 | 697 | 2,812 |
| 34 | 66.44 | 5.42 | 775 | 3,610 |

The same executable also includes [earlier filtering of native join inputs](https://github.com/ryanmiville/blood/commit/3a3648bb0). All 22 TPC-H queries at scale factor 0.1 on the writable database kept the previous output. In six alternating pairs after warmup, median peak RSS fell from 185.3 to 95.6 MiB on query 12 and from 160.2 to 92.1 MiB on query 14. Host load made the timing comparison inconclusive.

## Native key probes and file scans on 30 December 2026 UTC

### Native primary keys

A Blood driver opened 50,000 shuffled BIGINT keys and looked up the payload with a bound equality predicate. The loaded case first ran an update in a transaction. The reopen case used a separate handle for each lookup. These eight alternating pairs compared the [primary key changes](https://github.com/ryanmiville/blood/commit/08a31674f) with the previous lookup algorithm on the same file. All checksums matched. The new lookup won each pair, but host load made the timing ratios inconclusive. Retaining sorted row IDs costs four bytes per row plus a vector header.

| Workload | Before ms | After ms | Before MiB | After MiB |
| --- | ---: | ---: | ---: | ---: |
| 100 probes after open | 17.20 | 2.85 | 8.5 | 9.6 |
| 100 probes after update | 171.93 | 5.74 | 11.0 | 10.0 |
| Four opens and probes | 32.89 | 10.82 | 9.8 | 11.2 |

### Two Parquet files

Each file held one million rows. A query with `union_by_name` and `filename` filtered on `k % 4 = 1`, grouped by file and key, sorted by total descending with file and key tie breakers, and skipped seven groups. Blood used a private scratch directory with `group_rows = 8192` and `sort_rows = 2048`. Both ordered outputs matched DuckDB. The [grouped scan](https://github.com/ryanmiville/blood/commit/287d05900) and DuckDB columns show medians of three runs after warmup with a single thread. Before the change, one warmed run with the limit took 719.21 ms and 629.5 MiB. Loads varied between runs.

| Output rows | Blood ms | DuckDB ms | Blood MiB | DuckDB MiB |
| --- | ---: | ---: | ---: | ---: |
| 30 | 387.63 | 46.72 | 29.6 | 35.9 |
| 4,997 | 469.12 | 53.30 | 31.6 | 36.2 |

### DuckDB row groups

The [streaming checkpoint reader](https://github.com/ryanmiville/blood/commit/047a85b0b) queried the same closed storage 69 file as DuckDB 2.0.1. The file contained 12,000,123 generated rows in groups of 32,768, followed by five deletes and a checkpoint. The remaining 12,000,118 rows occupied 22,818,816 bytes on disk. The former materializing reader exceeded its decoded batch limit on a filtered three-column aggregate.

Blood used `read_duckdb('big.duckdb','facts',immutable=true)` in place of `facts`. Both commands ran in fresh processes with one thread. Six alternating pairs after warmup produced identical output. The table gives median time and peak RSS.

```sql
SELECT sum(id), min(id), max(id), sum(k), count(*) FROM facts WHERE id % 5 <> 4;
SELECT k, count(*), sum(id) FROM facts GROUP BY k ORDER BY k;
```

| Query | Blood ms | DuckDB ms | Blood MiB | DuckDB MiB |
| --- | ---: | ---: | ---: | ---: |
| Filtered | 1,828.95 | 58.50 | 31.7 | 51.5 |
| Grouped | 665.37 | 64.08 | 29.4 | 52.1 |

With [integer vectors and shared row groups](https://github.com/ryanmiville/blood/commit/fe659fa40), both queries matched DuckDB in eight alternating pairs after warmup at each thread count. Each engine used the indicated thread count. These medians include startup. Host load reached 7.76 on 12 cores, so the timing differences between runs are approximate. DuckDB remained faster in all four comparisons.

| Query | Threads | Blood ms | DuckDB ms | Blood MiB | DuckDB MiB |
| --- | ---: | ---: | ---: | ---: | ---: |
| Filtered | 1 | 156.51 | 62.15 | 31.7 | 51.5 |
| Grouped | 1 | 167.62 | 83.64 | 29.4 | 52.2 |
| Filtered | 4 | 66.04 | 43.88 | 47.4 | 52.3 |
| Grouped | 4 | 63.00 | 44.34 | 47.0 | 53.2 |

### Native storage and single-row commits

[Narrow integer storage](https://github.com/ryanmiville/blood/commit/4d8798a9d) reduced the scale factor 0.1 TPC-H database from 81,222,719 to 63,700,255 bytes, a 21.6% reduction. All 22 query results matched the preceding native format byte for byte. The DuckDB database in the original comparison was 29,372,416 bytes. The new storage format keeps the declared SQL types. Older readers reject files with narrowed columns.

[Incremental commits](https://github.com/ryanmiville/blood/commit/bbb7b95bc) were measured separately. Each invocation created a 32,768-row table with an integer and a repeated string, added a view, checkpointed, then committed 32 individual inserts with distinct strings. The count and sum from the view matched DuckDB. The uncheckpointed file fell from 5,395,396 to 124,724 bytes and peak RSS from 82.7 to 14.4 MiB. One run took 0.31 s against 0.24 s previously. Sync times vary, so this test establishes the space savings only.

### Streaming CSV scans

[CSV streaming](https://github.com/ryanmiville/blood/commit/0c4ac96d6) kept peak RSS below 6 MiB on these inputs. The first workload exceeded the previous Blood materialization limit, so it compares the default CLI settings of both engines. The other workloads compare the new and previous Blood builds. Each row shows medians of six alternating pairs after warmup with verified matching output.

| Workload | Comparison | Blood ms | Comparison ms | Blood MiB | Comparison MiB |
| --- | --- | ---: | ---: | ---: | ---: |
| 8 million rows, count, sum and minimum | DuckDB 2.0.1 | 1,332.34 | 90.23 | 5.4 | 187.5 |
| 1 million rows, filtered groups | Earlier Blood | 175.25 | 154.82 | 5.1 | 127.4 |
| 1 million rows, text with limit | Earlier Blood | 2.25 | 65.48 | 4.0 | 154.1 |

Both CSVs had a header, consecutive IDs starting at zero, `k = id % 37` and `v = id * 7`. The smaller file also had a label column containing `item ` followed by the ID. Inferred types require a pass over the selected fields. The text query could stop after reading eight records.

```sql
SELECT count(*), sum(v), min(k) FROM read_csv('large.csv') WHERE id >= 23;
SELECT k, count(*), sum(v) FROM read_csv('million.csv') WHERE id % 5 = 1 GROUP BY k ORDER BY k LIMIT 5;
SELECT id, label FROM read_csv_auto('million.csv', all_varchar=true) LIMIT 5 OFFSET 3;
```

## TPC-DS and streaming exports on 30 December 2026 UTC

The [tested release](https://github.com/ryanmiville/blood/commit/f746a3ce2) read closed DuckDB checkpoints generated by the signed TPC-DS extension for DuckDB 2.0.1. The two engines ran each original query in separate processes. The CLI comparison checks the entire output byte for byte before timing. Times below sum the per-query medians of six timed runs per engine, including startup. These are local comparisons on a shared development machine. They are sensitive to load and are not audited TPC results.

| Scale | Checkpoint bytes | Exact matches | Empty matches | Blood faster | Blood ms | DuckDB ms |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 0.01 | 11,284,480 | 99/99 | 27 | 82/99 | 1,748.54 | 2,278.70 |
| 0.1 | 37,236,736 | 98/99 | 14 | 20/98 | 8,211.12 | 2,448.06 |

At 0.01, Blood also led on 60 of 72 queries with nonempty results. At 0.1, it led on 16 of 84 matching nonempty queries. The larger totals omit query 39 for both engines. Its five rows had the same keys and means, with three ratios differing by one unit in the last binary place. The largest time gaps came from queries 4, 78 and 80. The executable sizes were 5,641,786 bytes for Blood and 59,709,960 bytes for DuckDB. Their feature coverage differs.

### Native append recovery

[Keeping the original Arrow frames](https://github.com/ryanmiville/blood/commit/dea191fd2) avoids unpacking and re-encoding an unconstrained flat table on open. A 262,144-row base and 16 single-row commits produced 262,160 rows. Each timed process opened the same file and ran `SELECT count(*), sum(id) FROM t`. All eight alternating pairs matched at each thread count.

| Threads | Before ms | After ms | Before MiB | After MiB |
| ---: | ---: | ---: | ---: | ---: |
| 1 | 11.02 | 3.57 | 44.5 | 6.0 |
| 4 | 11.02 | 2.92 | 45.1 | 6.6 |

### Native JSON dictionaries

On December 31, the native writer stored three recurring JSON documents
in a dictionary alongside a sequential BIGINT identifier. Every seventh
document was SQL NULL. The table shows checkpoint size and medians for
opening the file and running `SELECT count(doc), count(*), min(id), max(id)
FROM events`. Six paired CLI runs followed two warmups, alternating the
first executable. All four results matched on every run.

| Rows | Plain bytes | Dictionary bytes | Plain ms | Dictionary ms | Plain peak MiB | Dictionary peak MiB |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 245,777 | 9,371,484 | 1,261,259 | 32.05 | 23.45 | 13.88 | 6.20 |
| 2,000,000 | 76,251,204 | 10,251,636 | 239.26 | 160.68 | 77.67 | 14.78 |

The [plain build](https://github.com/ryanmiville/blood/commit/6f58f4c14)
and the dictionary build both measured 5,906,918 bytes. The file savings
depend on repetition. Queries still charge expanded documents against
the materialization limit. The smaller table also matched DuckDB's
`json_group_structure` output for all five groups on `id % 5`.

The next run used the same dictionary files for both executables. On the
two-million-row file, a profile of [f264d5445](https://github.com/ryanmiville/blood/commit/f264d5445)
put 50 of 58 samples in `consume_groups`, including 26 in the generic
accumulator. Direct column counts and extrema now read borrowed values
and retain only the winning extrema. The same paired method measured
22.38 to 11.02 ms on the smaller file and 160.36 to 67.25 ms on the
larger one. Peak RSS on the larger file was 14.78 and 14.82 MiB,
respectively. The release CLI grew by 16 bytes. A separate 12,300-row
case matched DuckDB for filtered counts, null-only groups and collated
text ties in serial and with four workers.

### CSV aggregation and file export

[Single-pass integer aggregation](https://github.com/ryanmiville/blood/commit/633dd2b39) improved the CSV workloads above. In six alternating pairs, the eight-million-row scan took 265.99 ms and 4.7 MiB against DuckDB at 107.57 ms and 187.6 MiB. The one-million-row grouped scan took 36.45 ms and 4.7 MiB against the previous Blood build at 190.47 ms and 5.1 MiB. All outputs matched. A later type change or unsupported expression still requires the general scan.

[Streaming exports](https://github.com/ryanmiville/blood/commit/e650fb0b8) wrote `SELECT i AS id, i%37 AS k FROM range(8000123) t(i)` to CSV and Parquet. Peak RSS in one run was 4.6 MiB for the 84,728,048-byte CSV and 31.7 MiB for the 32,361,491-byte Parquet file. DuckDB verified the row count, both sums and the minimum and maximum ID. The Parquet file contained 66 row groups, with 12,923 rows in the last group.

## Parquet joins and repeated reads on 30 December 2026 UTC

### Shared Parquet comparison

The [comparison tool](https://github.com/ryanmiville/blood/commit/07605d462) runs DuckDB's 22 TPC-H queries in order against the same eight Snappy-compressed Parquet files in both engines. Each process opens temporary views over those files. Query text comes from DuckDB's installed TPC-H extension. The check compares the complete ordered output byte for byte.

```sh
./bduck-trust --bduck /tmp/bduck --group tpch --scale 1 --lazy --check-only
```

The [baseline](https://github.com/ryanmiville/blood/commit/d601d1b62) matched 22/22 at each of 0.001, 0.01 and 0.1. At scale 1, it matched nine queries and hit the batch limit on the other 13. The [streaming joins](https://github.com/ryanmiville/blood/commit/8cfce7928) matched all 22 queries at all four scales. The [timed release](https://github.com/ryanmiville/blood/commit/a51cfb3e8) includes a filter on the small side of the Q9 join and an ordered lookup for Q21 under a join budget. At scale 1 it read the same 323,379,465 bytes of Parquet files as DuckDB. Both CLIs checked the output once before six timed runs per engine. The medians include process startup and view creation. Other local work was running during this comparison.

DuckDB won all 22 queries. The sum of Blood medians was 18.6 times DuckDB's. The Blood CLI was 5,840,586 bytes and the installed DuckDB CLI was 59,709,960 bytes. The size comparison covers different sets of features.

| TPC-H scale 1 | Blood ms | DuckDB ms |
| --- | ---: | ---: |
| Q1 | 1304.340 | 44.409 |
| Q2 | 113.217 | 27.856 |
| Q3 | 687.742 | 38.884 |
| Q4 | 632.071 | 31.566 |
| Q5 | 677.613 | 38.791 |
| Q6 | 826.277 | 29.391 |
| Q7 | 1215.734 | 40.764 |
| Q8 | 586.506 | 42.860 |
| Q9 | 1102.362 | 60.078 |
| Q10 | 624.073 | 56.053 |
| Q11 | 81.021 | 24.884 |
| Q12 | 941.576 | 33.640 |
| Q13 | 748.568 | 53.438 |
| Q14 | 661.307 | 36.833 |
| Q15 | 593.029 | 32.090 |
| Q16 | 155.349 | 37.016 |
| Q17 | 962.203 | 47.364 |
| Q18 | 923.542 | 55.329 |
| Q19 | 622.875 | 39.787 |
| Q20 | 930.764 | 38.874 |
| Q21 | 2492.233 | 68.047 |
| Q22 | 137.433 | 35.364 |
| Sum of medians | 17,019.835 | 913.318 |

In a separate comparison on the same files, [compact integer keys](https://github.com/ryanmiville/blood/commit/276302a18) reduced Q21 peak resident memory from 1,952 to 498 MiB. The default join path keeps only the lowest and highest non-null inequality values for each integer equality key. With an explicit join budget, the existing ordered fallback remains available. The new release matched all 88 results across the four scales and all 22 at scale 0.01 with a 17-row join budget. The table above predates this change.

### Date and decimal ranges

On the same scale 1 data, [batch comparisons](https://github.com/ryanmiville/blood/commit/be36e5905) cut Q6 from 810 to 140 ms with the original SQL and eight temporary views. The two Blood releases ran seven times each in alternating order. Median instructions retired fell from 27.31 billion to 4.23 billion. The CLI grew from 5,840,570 to 5,857,082 bytes.

For a separate four-worker test, replace the `lineitem` view in Q6 with a direct call to `read_parquet('lineitem.parquet')`. Use `--threads 4` for Blood and `SET threads=4` for DuckDB. After one warmup per engine, the median of six alternating runs was about 40 ms for Blood and 30 ms for DuckDB. Median peak RSS was 31.5 and 79.2 MiB respectively. These short runs include process startup and use the 10 ms resolution of macOS `/usr/bin/time -l`. Every output matched the original reference.

### Four-worker ClickBench on the first public partition

The [parallel Parquet release](https://github.com/ryanmiville/blood/commit/5f62d3040) matched DuckDB on all 43 queries over the 1,000,000 rows of `typed0.parquet`. These runs use the explicit tie-breakers described in the full public dataset section and a direct `read_parquet('typed0.parquet')` in place of `hits`. They also use a fresh CLI process per query, with `--threads 4` for Blood and `SET threads=4` for DuckDB. This measures CLI startup, scanning and result output together. The worker count is a ceiling. Queries with little work may run serially.

Direct parallel coverage went from 9 queries to 28 with [mixed groups](https://github.com/ryanmiville/blood/commit/a11654572), 35 with [distinct counts](https://github.com/ryanmiville/blood/commit/109d9caeb), 39 with [text and date extrema](https://github.com/ryanmiville/blood/commit/39812a487) and 43 with [ordered limits](https://github.com/ryanmiville/blood/commit/5f62d3040). Previously unsupported queries could already run through the serial API.

Every run matched the DuckDB reference output byte for byte. After one warmup per engine, six runs alternated execution order. The table reports medians of elapsed time and peak resident memory. Blood was faster on 22/43 and used less peak memory on 34/43. The summed medians were 2425.28 ms for Blood and 1387.44 ms for DuckDB. Q33 took 390.76 ms and reached 604.9 MiB in Blood. The largest grouped queries dominate total time and peak memory.

| Query | Blood ms | DuckDB ms | Blood MiB | DuckDB MiB |
| --- | ---: | ---: | ---: | ---: |
| Q1 | 4.44 | 22.25 | 8.7 | 33.7 |
| Q2 | 6.24 | 23.33 | 10.4 | 36.7 |
| Q3 | 8.32 | 23.60 | 10.8 | 37.5 |
| Q4 | 6.83 | 24.13 | 11.0 | 38.3 |
| Q5 | 8.95 | 24.01 | 14.1 | 43.3 |
| Q6 | 12.69 | 24.11 | 15.8 | 43.1 |
| Q7 | 28.98 | 22.01 | 10.0 | 33.8 |
| Q8 | 6.53 | 23.74 | 10.6 | 37.2 |
| Q9 | 18.87 | 25.93 | 19.2 | 46.8 |
| Q10 | 40.60 | 29.20 | 20.6 | 51.4 |
| Q11 | 10.47 | 25.10 | 13.7 | 44.7 |
| Q12 | 13.02 | 25.23 | 15.4 | 45.8 |
| Q13 | 16.67 | 24.88 | 20.9 | 46.8 |
| Q14 | 22.74 | 26.05 | 40.0 | 52.0 |
| Q15 | 19.78 | 25.59 | 23.4 | 48.1 |
| Q16 | 11.25 | 25.07 | 22.8 | 46.9 |
| Q17 | 41.89 | 28.52 | 65.4 | 59.3 |
| Q18 | 41.76 | 28.69 | 65.5 | 59.3 |
| Q19 | 144.57 | 36.05 | 292.2 | 95.4 |
| Q20 | 4.70 | 21.17 | 8.8 | 34.3 |
| Q21 | 38.35 | 38.02 | 37.9 | 83.8 |
| Q22 | 42.25 | 31.06 | 39.5 | 89.7 |
| Q23 | 78.62 | 38.03 | 63.8 | 98.2 |
| Q24 | 71.36 | 55.54 | 38.1 | 157.0 |
| Q25 | 22.91 | 25.67 | 14.8 | 44.7 |
| Q26 | 18.74 | 23.99 | 12.8 | 39.0 |
| Q27 | 23.07 | 25.67 | 14.8 | 44.9 |
| Q28 | 45.33 | 34.98 | 38.5 | 86.3 |
| Q29 | 95.13 | 147.11 | 36.0 | 88.5 |
| Q30 | 6.65 | 26.60 | 10.8 | 42.3 |
| Q31 | 26.45 | 26.92 | 23.2 | 50.3 |
| Q32 | 37.94 | 27.97 | 66.5 | 62.1 |
| Q33 | 390.76 | 41.29 | 604.9 | 123.0 |
| Q34 | 164.19 | 45.58 | 256.7 | 172.4 |
| Q35 | 175.15 | 46.32 | 290.1 | 175.7 |
| Q36 | 13.17 | 25.18 | 28.1 | 46.3 |
| Q37 | 133.64 | 35.15 | 154.6 | 121.6 |
| Q38 | 64.58 | 26.45 | 31.5 | 53.3 |
| Q39 | 55.01 | 29.04 | 36.1 | 90.1 |
| Q40 | 299.43 | 51.23 | 399.9 | 207.3 |
| Q41 | 50.80 | 25.99 | 23.1 | 53.9 |
| Q42 | 47.25 | 25.54 | 17.3 | 48.2 |
| Q43 | 55.14 | 25.46 | 14.7 | 47.6 |

### Ranking before projection

The [next release](https://github.com/ryanmiville/blood/commit/f8f4d4410) can rank merged groups before copying the projected rows. Repeating the four-worker comparison on the first partition gave 43/43 exact matches again. Blood won 22/43 on time and 37/43 on peak memory. The sums of query medians were 2167.50 ms in Blood and 1390.16 ms in DuckDB. Blood's median peak memory on Q33 fell to 521.6 MiB and elapsed time to 321.12 ms. Q40 took 242.78 ms. The full set of groups still has to fit before ranking.

The four ordered projections also matched DuckDB byte for byte on all 99,997,497 rows of `typedfull.parquet`. Each query read the file directly. Both engines had four workers available, DuckDB had a 3 GB memory limit, and DuckDB ran first in each pair. These are single runs with startup included. Blood used less peak memory in all four comparisons. DuckDB finished each one faster.

| Full file | Blood seconds | DuckDB seconds | Blood MiB | DuckDB MiB |
| --- | ---: | ---: | ---: | ---: |
| Q24 | 11.52 | 0.89 | 365.9 | 753.1 |
| Q25 | 2.18 | 0.30 | 276.6 | 368.0 |
| Q26 | 1.73 | 0.52 | 277.4 | 370.4 |
| Q27 | 2.18 | 0.25 | 277.8 | 361.0 |

### Parallel Parquet scans with disk-backed grouping

The [parallel spill build](https://github.com/ryanmiville/blood/commit/be0e30736) matched DuckDB 2.0.1 byte for byte on Q33–35 over all 99,997,497 rows. Q33 ran once in 45.95 seconds at 355 MiB peak RSS in Blood. For Q34 and Q35, each row below is a fresh pair of processes with startup and output included. Scratch was empty after each run. The first Q34 timer reported elapsed time but could not read peak RSS.

| Query | First engine | Blood seconds | DuckDB seconds | Blood MiB | DuckDB MiB |
| --- | --- | ---: | ---: | ---: | ---: |
| Q34 | Blood | 77.57 | 3.53 | unavailable | 3,562 |
| Q34 | DuckDB | 75.21 | 3.47 | 664 | 3,540 |
| Q35 | Blood | 82.29 | 3.76 | 667 | 3,532 |
| Q35 | DuckDB | 82.00 | 3.80 | 629 | 3,533 |

Use the full-file tie-breakers above and replace `hits` directly with `read_parquet('typedfull.parquet')`. Set four threads in each engine, a 3 GB memory limit in DuckDB and `--group-rows 65536 --scratch DIR` with a fresh directory in Blood. The group limit controls rows per run. It does not cap total resident memory or scratch space.

The same 5,873,746-byte release matched all 43 queries on the first million rows with four threads, 1,000 differential cases with seed 20261229 and all 88 shared-Parquet TPC-H queries at scales 0.001, 0.01, 0.1 and 1.

### Fewer intermediate runs

The Q35 profile above the disk-backed group limit showed 44,615 samples in the merge out of 71,110 after excluding `__ulock_wait2`. Of those merge samples, 15,212 were in page body reads and 6,128 in page body writes. These stack counts include I/O waits. The merge now stops writing intermediate runs as soon as the remaining inputs and the newly written runs fit in one final pass. For example, five runs with four readers require merging only two runs before the last pass.

Two alternating pairs used the same full-file Q35 settings and the same [baseline](https://github.com/ryanmiville/blood/commit/be0e30736). All four outputs matched DuckDB byte for byte, and every scratch directory was empty on exit. Mean elapsed time fell 3.9% from 78.61 to 75.58 seconds. Peak RSS varied in both directions. The revised CLI was 5,873,748 bytes, two bytes larger.

| First build | Baseline seconds | Revised seconds | Baseline MiB | Revised MiB |
| --- | ---: | ---: | ---: | ---: |
| Baseline | 79.04 | 76.89 | 685 | 656 |
| Revised | 78.18 | 74.26 | 653 | 717 |

One full-file Q34 run with the revised merge matched the same DuckDB reference in 68.16 seconds at 633 MiB peak RSS and left scratch empty.

### Repeated correlated comparisons

This synthetic case reuses 64 keys across 16,384 probes. Create the file once with bduck. Run only the second statement for timing.

```sql
COPY (SELECT j%64 AS account, j%1000 AS cost FROM range(131072) l(j))
TO 'order-items.parquet' (ROW_GROUP_SIZE 2048);

SELECT count(*) FROM range(16384) o(i)
WHERE i > ALL (SELECT avg(cost) FROM read_parquet('order-items.parquet') f
               WHERE f.account=o.i%64);
```

The [original comparison implementation](https://github.com/ryanmiville/blood/commit/6cec104e9) evaluated the aggregate for each probe. The revised build groups eligible inner inputs once and uses the empty aggregate value for missing keys. This case uses BIGINT keys whose observed values fit exactly in FLOAT. It still materializes the inner input to verify the keys. The benefit depends on key reuse.

Each engine ran six times in fresh processes, reversing the order of the three engines on alternate runs. Blood used its serial API and DuckDB 2.0.1 used one thread. Elapsed time includes startup, the macOS time wrapper and output. All 18 results were exactly `15888`. The first revised run took 128.80 ms, and the next five took 14.97–15.13 ms.

| Build | Median ms | Median peak MiB |
| --- | ---: | ---: |
| Blood before | 1,236.20 | 31.75 |
| Blood after | 15.11 | 21.14 |
| DuckDB | 189.62 | 40.95 |

### Ordered Parquet scans with a text filter

With four threads over 99,997,497 rows, full Q24 took 11.85 s in the
[baseline](https://github.com/ryanmiville/blood/commit/766327934) and 0.91 s
in DuckDB 2.0.1. Restricting the projection to `URL, EventTime, WatchID`
exposed a separate cost. Blood copied rejected strings when every requested
column was a filter or sort key. A single profile before and after applying
the filter during decoding reported 95.33 million and 2.12 million allocations.
The reader still checks UTF-8 and charges the original bytes for each block.

Four alternating pairs on that narrower projection reduced median elapsed
time from 4.08 to 2.685 s and median peak RSS from 474.7 to 396.2 MiB.
All eight outputs matched DuckDB byte for byte. DuckDB took 0.45 s in
one reference run. Full Q24 already used the filter during decoding and
still reads and validates the remaining columns even in groups with no winners.

### Dictionary validation and bounded integer projections

Four alternating pairs against [cadc265f5](https://github.com/ryanmiville/blood/commit/cadc265f5)
used the same full file and four workers. For columns that need no narrow
integer range check, the reader now validates dictionary references without
recording which entries appeared. Full Q24 tied once and improved three times.
Median elapsed time went from 12.055 to 11.86 s. Median user CPU time fell
from 27.31 to 26.505 s. Peak RSS varied from 353 to 373 MiB before and
349 to 378 MiB after. Keeping the same filter and ordering but projecting
`URL`, `EventTime` and all 27 INTEGER and BIGINT columns reduced the median
from 3.555 to 3.37 s. All 16 outputs matched DuckDB 2.0.1 exactly.

Selecting just those 27 integer columns with `ORDER BY WatchID LIMIT 10`
previously hit the 512 MiB batch limit. Prioritizing the bounded sort over
the parallel integer projection returned the same ten rows as DuckDB in
1.42 s at 266 MiB peak RSS. DuckDB took 0.47 s at 640 MiB in the reference
run. These are single runs. The batch limit is unchanged.

### Native CLI builds

Three builds of [the same revision](https://github.com/ryanmiville/blood/commit/2c483f6e5) ran the 43 ClickBench queries on the first million rows of `typed0.parquet` with four threads and the explicit tie-breakers above. Each of six rounds used a different permutation of the three builds for each query. All 774 results matched the saved DuckDB output byte for byte. Time includes the macOS time wrapper, process startup and output. The table sums per-query medians. Q33 had the highest median peak RSS for each build.

| Flags on `blood build bduckcli.main` | Executable bytes | Sum of medians (ms) | Q33 peak MiB |
| --- | ---: | ---: | ---: |
| Default | 5,873,781 | 2,148.62 | 521.2 |
| `--lto full` | 5,610,824 | 2,065.23 | 521.7 |
| `--opt z --lto full` | 3,541,445 | 3,496.49 | 520.7 |

Full link-time optimization alone was faster than the default on 40 of 43 queries. Optimizing for the smallest executable was slower on all 43. These results cover the Apple silicon CLI with Blood 0.0.26. Measure the application separately when embedding the engine.

### WebAssembly builds

The [tested engine](https://github.com/ryanmiville/blood/commit/2c483f6e5) used Blood 0.0.26, wasm-ld 23.1.6 and Node 26.15.1 on Apple silicon. Build the [freestanding module](../../pkg/bduck/cabi/README.md#webassembly) with the flags below. Gzip sizes use `gzip -cn9`. All five modules instantiated with no host imports. Each passed exact Arrow IPC checks for a correlated comparison, an ordered correlated aggregate and JSON extraction. The checks also covered IPC registration, diagnostics, short reads and closed handles.

| Flags | Module bytes | Gzip bytes | Group median ms | Ordered median ms |
| --- | ---: | ---: | ---: | ---: |
| Default | 4,177,679 | 1,568,243 | 2.172 | 5.102 |
| `--opt s` | 3,558,343 | 1,353,904 | 2.294 | 5.639 |
| `--opt z` | 3,225,635 | 1,236,636 | 2.409 | 5.997 |
| `--lto full` | 3,909,170 | 1,466,743 | 2.050 | 5.013 |
| `--opt z --lto full` | 2,914,086 | 1,140,871 | 1.964 | 5.695 |

Each workload used a fresh Node process with one open session per build. After ten warmups per build, 30 measured rounds alternated forward and reverse build order. Timing includes copying SQL into the module, executing it and copying out the Arrow stream. It excludes module loading, opening the session and comparing the result. All 300 measured outputs matched the equivalent projections below byte for byte. These are short, warm in-memory operations. They do not measure browser startup or file scans.

```sql
SELECT i%64 AS k,count(*) AS n FROM range(262144) t(i) GROUP BY k ORDER BY k;
-- Expected
SELECT i AS k,4096::BIGINT AS n FROM range(64) t(i) ORDER BY i;

SELECT i,concat('sku-',i::VARCHAR) AS label FROM range(32768) t(i)
WHERE i%7=0 ORDER BY i DESC LIMIT 20;
-- Expected
SELECT (32767-i*7) AS i,concat('sku-',(32767-i*7)::VARCHAR) AS label FROM range(20) t(i);
```

### December 31 native and WebAssembly measurements

The [December 31 engine](https://github.com/ryanmiville/blood/commit/57f51ab7a)
passed 2,361 integrated tests, 1,000 differential cases with seed 20261229
and all 22 TPC-H queries at each of SF 0.001, 0.01, 0.1 and 1. Each
of the three native builds matched DuckDB on 99/99 TPC-DS queries at
SF 0.01 and 98/99 at SF 0.1. Q39 still differed in the same three ratios.
Separate JSON comparisons matched 4,096 structure combinations, 14,404
containment cases and 12 pretty-printed documents.

The full LTO build and single-threaded DuckDB ran all 99 SF 0.1 queries
once to warm up and three more times in alternating order. Across the 98
matching queries, Blood was faster on 20 and took 5,665.73 ms summed over
query medians, versus 2,321.35 ms for DuckDB. The four largest gaps were
Q78 (269.16 versus 32.51 ms), Q4 (241.71 versus 33.85 ms), Q59 (228.25
versus 26.94 ms) and Q9 (211.35 versus 31.32 ms). Each engine reproduced
its own previous Q39 output in all four rounds. Q39 remains excluded.

On the first million ClickBench rows, the native runs used four threads,
one warmup and three timed launches per query and build. The default
and size builds alternated first and last, with full LTO in the middle.
All 516 outputs including warmups matched DuckDB. The times below sum
the 43 per-query medians.

| CLI flags | Bytes | Total ms |
| --- | ---: | ---: |
| Default | 5,923,574 | 2,064.54 |
| `--lto full` | 5,660,421 | 1,976.81 |
| `--opt z --lto full` | 3,558,100 | 3,416.98 |

The full LTO CLI also ran the three spill queries on all 99,997,497 rows.
Each query ran once in Blood followed by DuckDB 2.0.1, with four threads
each, a 65,536-row group limit in Blood and a 3 GB memory limit in DuckDB.
Every output matched byte for byte and all three scratch directories
were empty afterward. These single runs show the remaining speed gap.

| Query | Blood seconds | DuckDB seconds | Blood peak MiB | DuckDB peak MiB |
| --- | ---: | ---: | ---: | ---: |
| Q33 | 33.37 | 2.65 | 351 | 3,316 |
| Q34 | 73.33 | 3.59 | 699 | 3,547 |
| Q35 | 74.18 | 3.54 | 712 | 3,522 |

For WebAssembly, the two queries above used the same warmup and round
counts, with the two builds of 8d17cee12 as controls. All 240 timed
Arrow streams matched their expected projections. Each new module also
passed ten comparisons with an earlier module and six SQL result checks
covering JSON, left joins and aggregates. Registration, short buffers
and closed handles were checked separately.

| Wasm flags | Bytes | Gzip bytes | Group median ms | Ordered median ms |
| --- | ---: | ---: | ---: | ---: |
| `--lto full` | 3,995,571 | 1,489,632 | 2.041 | 4.996 |
| `--opt z --lto full` | 2,958,889 | 1,151,892 | 1.916 | 5.610 |

### TPC-DS follow-up

The [December 30 follow-up](https://github.com/ryanmiville/blood/commit/52d15cf2b) used the same TPC-DS method described above. Each time column sums medians over queries with exact output. Other local builds were running during the comparison, so timing differences between releases are indicative.

| Scale | Exact matches | Empty matches | Blood faster | Blood ms | DuckDB ms |
| --- | ---: | ---: | ---: | ---: | ---: |
| 0.01 | 99/99 | 27 | 83/99 | 1,542.71 | 2,173.00 |
| 0.1 | 98/99 | 14 | 18/98 | 6,770.88 | 2,460.24 |

Among matching nonempty results, Blood was faster on 60/72 at 0.01 and 14/84 at 0.1. At 0.1, Q39 still differs at the last bit of three ratios and is excluded from the timing totals. The release CLI was 5,807,418 bytes and the installed DuckDB CLI was 59,709,960 bytes. Their feature sets differ.

The [spill merge build](https://github.com/ryanmiville/blood/commit/7574528c1) reproduced the three Q39 differences at scale 0.1. Recording the quantities passed to `stddev_samp` showed opposite input orders in each affected group. For item 65 in January, Blood saw `[47, 963, 158, 149]` and DuckDB saw `[149, 158, 963, 47]`. Ordering the aggregate by `inv_date_sk` made the engines agree byte for byte in both ascending and descending tests. Descending order also reproduced DuckDB’s original five rows. These diagnostic variants leave the original unordered Q39 mismatch open.

#### Short integer join keys

On December 31, a Blood profile of SF 0.1 Q78 attributed 15 of 188 samples
to key encoding under `join_key`. The join index and correlated probes now
keep two or three signed integers inline. A null, a different representation
or a fourth field falls back to the existing encoding.

The table compares release CLIs against 641b6b079 on the same database.
Each cell is the median of six end-to-end runs after two warmups, alternating
which executable ran first. Every output matched DuckDB byte for byte.

| Query | Before ms | After ms |
| --- | ---: | ---: |
| Q78 | 330.75 | 296.74 |
| Q4 | 256.39 | 258.23 |
| Q59 | 227.65 | 227.95 |
| Q9 | 211.11 | 212.43 |

Q78 median peak RSS stayed at 547 MiB. The other three medians rose by
less than 1% each. The CLI grew by one byte to 5,890,359 bytes. The release
matched 99/99 at SF 0.01 and 98/99 at SF 0.1, with the same Q39 differences.
It also matched 1,000 seeded differential cases, 43 ClickBench sample
queries and 22 TPC-H queries at each of SF 0.001, 0.01, 0.1 and 1.

#### Integer grouping and aggregate dispatch

Profiling Q78 again on [9f2499487](https://github.com/ryanmiville/blood/commit/9f2499487)
found 10 of 154 samples formatting or appending group keys and eight
comparing aggregate variants. Appending integers directly to the composite
key preserved the existing bytes and took Q78 from 294.48 to 286.91 ms.
Matching the relevant aggregate variants directly gave the following
combined result in a separate run using the same paired method.

| Query | 9f2499487 ms | Combined ms |
| --- | ---: | ---: |
| Q78 | 294.80 | 272.73 |
| Q4 | 256.91 | 257.67 |
| Q59 | 229.54 | 227.96 |
| Q9 | 212.07 | 211.62 |

All timed outputs matched. Q78 median peak RSS remained 547 MiB.
The release CLI was 5,890,358 bytes.

#### Left joins filtered on a missing key

An ordinary equality cannot match a null key. When the only filter is
`IS NULL` on that right key, the left join can track existence and emit
only the unmatched rows. It still returns every right column as NULL.
With two 12,000-row inputs split evenly across two keys, the previous
release hit its batch limit materializing 72 million pairs. The filtered
query now returns zero rows, as in DuckDB. Testing a nullable payload
or joining with null-safe equality still retains matching nulls.

On SF 0.1 Q78, gathering joined columns accounted for 19 of 156 profile
samples on [ac735db36](https://github.com/ryanmiville/blood/commit/ac735db36).
With the same six paired runs, Q78 went from 271.80 to 267.15 ms and
median peak RSS from 546.79 to 519.42 MiB. Q4 went from 256.24 to 257.22 ms,
Q59 from 229.35 to 228.64 ms and Q9 from 212.78 to 212.97 ms. All timed
outputs matched. The release CLI grew by 48 bytes to 5,890,406 bytes.

### Grouped JSON reports

The [first grouping build](https://github.com/ryanmiville/blood/commit/87832d3b0)
spent 12 of 66 profile samples in type inference. Binding still checks each
expression. JSON constructors can encode integer, boolean and null cells
without inferring their declared types again for every row.

```sql
SELECT i%17 AS k,
       json_group_array(CASE WHEN i%9=1 THEN NULL ELSE i END) AS ids,
       json_group_object((i%101)::VARCHAR,json_object('s',i,'paid',i%2=0)) AS orders
FROM range(262144) t(i) GROUP BY k ORDER BY k;
```

After two warmup pairs the revised CLI won all 12 alternating pairs.
Median elapsed time including startup and output fell from 167.57 to 157.42 ms.
Both builds used 38.1 MiB median peak RSS and measured 5,890,342 bytes.
All 24 measured outputs matched the 9,539,015-byte single-thread DuckDB
reference. DuckDB 2.0.1 took 0.05 s at 128 MiB in that single reference run.

Passing a constructed JSON object or array straight to the enclosing
aggregate avoids encoding and parsing an intermediate document. Against
[the inference change](https://github.com/ryanmiville/blood/commit/ee7fedfb5),
the median in a fresh set of 12 alternating pairs fell from 158.39 to
138.62 ms. All 24 outputs matched the same reference. The new CLI grew by
16 bytes. The enclosing aggregate and constructor both count toward the
JSON nesting limit.

### Embedded Blood and Arrow IPC

* The [JSON merge build](https://github.com/ryanmiville/blood/commit/c11b5ce88) matched DuckDB 2.0.1 on all 1,728 ordered triples of 12 input documents and a separate numeric array. A typed Blood app updated a JSON document twice beside a DuckDB checkpoint. DuckDB replayed the 690-byte WAL and returned `{"paid":true}`, JSON `null` and SQL `NULL` in id order, unchanged after checkpoint and read-only reopen. The full-LTO CLI was 5,627,349 bytes. The full-LTO and size-optimized WebAssembly builds were 3,922,815 and 2,922,314 bytes. Both returned byte-identical Arrow IPC to reference queries for JSON extraction, merging, scalar key conversion, quantified comparisons and ordered correlated aggregation.
* A standalone Blood app pinned to [766327934](https://github.com/ryanmiville/blood/commit/766327934) wrote two transactions beside a closed DuckDB 2.0.1 checkpoint with an INTEGER id and a JSON payload. It updated a document, inserted a row, updated that inserted row, deleted an original row and inserted JSON and SQL nulls. The original checkpoint stayed byte-identical. DuckDB replayed the 784-byte WAL on a copy and returned four JSON-typed rows. The object, boolean, JSON `null` and SQL `NULL` remained distinct after DuckDB checkpointed and reopened the copy read-only.
* [Statement reuse](https://github.com/ryanmiville/blood/commit/8b258a7b7) cut median elapsed time from 151.89 to 116.08 ms for 50,000 executions of a two-parameter sum over a three-row in-memory table. The same Blood program ran against the old and new adapters in ten paired trials after two warmups. Both used 4.3 MiB peak RSS. The new executable grew by 16,543 bytes.
* [Arrow IPC reductions](https://github.com/ryanmiville/blood/commit/4fa6f6467) scanned 20 million rows in 9,766 record batches. A count and two sums took 1,727 ms before the integer path, 514 ms with it and 147 ms with four workers. Peak RSS was 5.5, 5.5 and 7.2 MiB respectively. These are medians of three runs after one warmup. A separate read and export reproduced all 242,109,914 bytes of the source file exactly.
* The [NDJSON reader](https://github.com/ryanmiville/blood/commit/d601d1b62) used 5.8 MiB for a grouped scan of 100,000 records, down from 33.8 MiB. Its schema pass still visits every record before delivering results.

## Moving windows on 30 December 2026 UTC

Two queries over `range(8192) t(i)` used the same frame for every expression, `ORDER BY i ROWS BETWEEN 1024 PRECEDING AND 1024 FOLLOWING`. An outer query summed each output column. Both sums of extrema and all three totals for the second query matched DuckDB 2.0.1. The measurements compare release builds of bduck before and after the window changes, on the same machine as above. Each `blood profile --bin` result is the median of three runs after one warmup. The profile checksums matched across builds.

| Window functions | Instructions before | Instructions after | Median before | Median after | Peak RSS before → after |
| --- | ---: | ---: | ---: | ---: | ---: |
| `min(i)`, `max(i)` | 7.789 billion | 53.15 million | 268.01 ms | 2.87 ms | 5.1 → 5.2 MiB |
| `sum(i)`, `avg(i)`, `count(i)` | 14.194 billion | 80.19 million | 472.81 ms | 4.39 ms | 5.7 → 5.8 MiB |

The extrema use a deque of candidates. The other query uses one prefix total per partition row. Both strategies trade extra memory for fewer repeated evaluations. A separate alternating run under heavier load had inconclusive wall-clock timings. These results apply to the two fixed frames tested here. Exclusions on extrema, retreating boundaries and order-sensitive reductions can still require repeated scans.

## Focused Parquet measurements on 30 December 2026 UTC

Each row compares the release builds immediately before and after the named engine change. Times and peak resident memory are separate medians of three fresh processes measured with `/usr/bin/time -l` on the same Mac. The commands ran in alternating order with other work on the machine. Time includes startup and printing. The timer reports hundredths of a second, so the 0.01 s result has limited precision.

| Query | Engine change | Before (s) | After (s) | Before (MiB) | After (MiB) |
| --- | --- | ---: | ---: | ---: | ---: |
| Grouped decimals, 1.2 million rows | [Exact decimal vector operations](https://github.com/ryanmiville/blood/commit/cc0d509e8) | 0.20 | 0.03 | 7.75 | 7.30 |
| ClickBench Q29, 1 million rows | [Regex matching](https://github.com/ryanmiville/blood/commit/d48d22bb3) | 0.96 | 0.50 | 25.25 | 27.02 |
| ClickBench Q36, 1 million rows | [Dependent grouping keys](https://github.com/ryanmiville/blood/commit/13eeeade6) | 0.27 | 0.01 | 49.22 | 21.86 |
| ClickBench Q36 with spill | Same change | 0.32 | 0.08 | 27.52 | 16.20 |

For Q29 and Q36, use the `typed0.parquet` conversion above and the additional sort keys from the full run. Create the `hits` view and execute one query per invocation. For the spill case use `--group-rows 65536 --join-rows 65536 --sort-rows 65536 --scratch "$scratch"` with an empty temporary directory. Outputs matched DuckDB and each pair of bduck builds produced identical bytes. These measurements cover two selected queries. The full run above still shows substantial performance gaps.

For the decimal case, generate the input once in DuckDB.

```sql
COPY (
    SELECT (i%4096)::INT AS k, (i%41)::SMALLINT AS qty,
           CASE WHEN i%57=0 THEN NULL ELSE ((i%23424)-12567)::DECIMAL(12,2)/100 END::DECIMAL(12,2) AS amount,
           CASE WHEN i%105=0 THEN NULL ELSE (i%67)/100 END::DECIMAL(6,3) AS rate
    FROM range(1200000) t(i)
) TO 'input.parquet' (FORMAT PARQUET, ROW_GROUP_SIZE 40960, COMPRESSION SNAPPY);
```

Run this query in memory in both CLIs. With `SET threads=1`, DuckDB 2.0.1 returned identical rows in a median 0.04 s and used a median 35.47 MiB. The one-tick timing difference is too small to establish a consistent lead.

```sql
SELECT k, count(*), sum(amount), min(rate), max(amount), avg(amount), count(rate)
FROM 'input.parquet' GROUP BY k ORDER BY k;
```
