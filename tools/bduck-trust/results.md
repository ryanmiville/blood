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
