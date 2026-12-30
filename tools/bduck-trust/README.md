# bduck-trust

See the [measured CLI results](results.md) for timings, file sizes and the effect of reading a shared DuckDB checkpoint.

This standalone Blood project compares the bduck CLI with an installed DuckDB CLI. It uses the Blood standard library and runs both executables directly. The commands below build the harness outside the compiler workspace using the installed Blood toolchain and its sealed standard library.

```sh
work=$(mktemp -d)
cp tools/bduck-trust/*.blood "$work/"
cd "$work"
blood load --stage-only .
blood test
blood check
blood lint
blood build bduck_trust.main -o "$work/bduck-trust"
```

Pass a release build of bduck and a DuckDB CLI that supports `-no-agent` and `-no-init`. The reference was checked with DuckDB 2.0.1. Both executable names default to their names on `PATH`.

```sh
./bduck-trust --bduck /tmp/bduck --check-only
./bduck-trust --bduck /tmp/bduck --duckdb /opt/homebrew/bin/duckdb
./bduck-trust --bduck /tmp/bduck --group parquet
```

The default `all` group runs 11 queries. Select a group with `--group`.

| Group | Workloads |
| --- | --- |
| `range` | Ordered integer expressions and an empty range |
| `aggregate` | Empty and million-row scalar aggregates, plus a 17-group sum |
| `filter` | A million rows with a bounded interval and a remainder predicate |
| `join` | A 200,000 by 50,000 equality join and a small join with repeated keys |
| `order` | Top 20 of 100,000 rows with an explicit tie-breaker |
| `parquet` | Filtered and grouped sums over a million rows in an uncompressed two-column file |

DuckDB writes the Parquet file once in a fresh temporary directory. Both CLIs read the same file. Fixture generation happens before timing. The harness removes the directory on exit.

Each built-in query runs in a fresh `:memory:` database. The harness passes the same SQL argument to both CLIs and configures DuckDB to match bduck's tab-separated, headerless output with `NULL` for nulls. It compares the full output, including row order and trailing newlines. A query fails on a mismatch, invalid UTF-8, a nonzero exit, a timeout after 30 seconds, or a capture exceeding 1 MiB.

The first two lines report executable sizes in bytes after resolving symlinks. With `--check-only`, each query runs once per CLI. Otherwise that first comparison warms up both CLIs. Six timed runs per CLI follow, alternating which CLI runs first. Every result must match the original reference before the harness prints the median wall time in milliseconds. The measurements include process startup, SQL execution, formatting and output capture.

Exit status is 0 when every comparison passes, 1 for query failures and 2 for usage, setup or harness I/O errors.

## Spill checks

```sh
./bduck-trust --bduck /tmp/bduck --spill-rows 4096 --check-only
./bduck-trust --bduck /tmp/bduck --group differential --seed 42 --cases 72 --spill-rows 2
```

`--spill-rows N` passes the same positive row budget to bduck's `--sort-rows`, `--join-rows` and `--group-rows`. The harness creates a private scratch directory for that run and removes it with the other temporary files. DuckDB uses its default operator settings. Whether a query actually spills depends on the chosen plan and the number of rows reaching each operator.

## Local SQL workloads

```sh
./bduck-trust --bduck /tmp/bduck --workload queries.sql --check-only
./bduck-trust --bduck /tmp/bduck --workload queries.sql --parquet hits.parquet --table hits --spill-rows 4096 --check-only
./bduck-trust --bduck /tmp/bduck --workload queries.sql --parquet hits.parquet --lazy
./bduck-trust --bduck /tmp/bduck --workload queries.sql --parquet hits.parquet --lazy --timeout-seconds 120
```

Supply a trusted UTF-8 file with one read-only SQL query per line. The harness runs each line verbatim in both CLIs, skips blank lines and standalone `--` comments, and reports the original one-based line number. Use explicit ordering for multirow results. SQL runs with your local account's privileges.

For long-running local workloads, set `--timeout-seconds N` to a positive whole number of seconds. The default is 30. The limit applies separately to each bduck and DuckDB process, including Parquet imports, correctness checks and each timed repetition. Only `--workload` accepts this option. All other modes, including SQLLogicTest, keep their 30-second limit.

Without `--parquet`, each query uses a fresh in-memory database. With `--parquet`, both engines first import the same local file into separate temporary databases using `CREATE TABLE ... AS SELECT * FROM read_parquet(...)`. The table defaults to `hits`. Use `--table` to match the name in the SQL. The harness excludes imports from timing and includes opening the database for each query.

With `--lazy`, both CLIs run in fresh `:memory:` databases. The harness prepends `CREATE TEMP VIEW hits AS SELECT * FROM read_parquet('...');` to each original SQL line, using the same resolved path and `--table` name on both sides. Each timed invocation includes view creation and any file reads performed by the query. The report identifies the chosen setup and whether it contributes to timings.

For example, you can supply a local ClickBench query list that references `hits` and a compatible Parquet sample. Both engines must support the file's schema and compression. Table imports must fit their materialization limits, and each result must fit the 1 MiB capture limit. A smaller or differently distributed dataset can change query plans and results. These comparisons measure local CLI behavior and do not constitute certified benchmark results.

## DuckDB SQLLogicTest files

```sh
./bduck-trust --bduck /tmp/bduck --slt /path/to/duckdb/test/sql/function/generic/test_if_null.test
```

Use one trusted local `.test` file per invocation. The harness compares live DuckDB and bduck results for `query` blocks in fresh in-memory databases. It reads SQL up to the `----` separator and uses the header's column types and sorting mode. It does not validate the stored answer or hash. Queries run once, with DuckDB's `-safe` option and the same timeout and capture limit as other workloads. [DuckDB test format](https://duckdb.org/docs/current/dev/sqllogictest/intro) · [Upstream test files](https://github.com/duckdb/duckdb/tree/v1.4.4/test/sql)

The supported headers use `I`, `T` and `R` columns. The harness compares `I` and `T` as printed and rounds numeric `R` cells to three decimal places, preserving `NULL` and Boolean results as printed. The default `nosort` compares rows in order. `rowsort` sorts complete rows and `valuesort` sorts individual cells. Both retain duplicates. DuckDB treats these legacy letters as column counts, so a Boolean expression can appear under an `R` header. This is a differential check with explicit rounding, independent of DuckDB's own expected-result comparison rules. [Result verification](https://duckdb.org/docs/current/dev/sqllogictest/result_verification)

The harness admits a conservative subset of `SELECT`, `VALUES` and nonrecursive `WITH` queries. It permits comparison operators followed by `ANY (SELECT …)` or `SOME (SELECT …)` and checks the nested query too. It restricts SQL words and functions, excludes file sources, comments and multiple statements, and rejects quoted filenames after `FROM` or `JOIN`. The CLI's tab-separated output requires values without embedded tabs or newlines. Use trusted inputs because queries can still consume local resources.

The query allowlist includes pure scalar functions such as `round_even`, `prefix`, `concat_ws`, `extract` and arithmetic aliases such as `add`. It also includes integer casts, `arg_min` and `arg_max`, aggregate `FILTER` clauses, `LATERAL` subqueries, `SEMI` and `ANTI` joins, star edits and window expressions such as `ntile` and `last_value` with explicit row frames. The same source and function restrictions apply inside filters, joins and window expressions.

For `statement ok`, the harness accepts local `CREATE TABLE` with simple typed columns or an admitted query, `INSERT INTO` with an optional list of declared columns and a `VALUES` list or an admitted query, `UPDATE`, `DELETE`, `TRUNCATE`, `DROP TABLE`, `BEGIN`, `COMMIT` and `ROLLBACK`. Both engines replay successful setup before each record. A `TRUNCATE` query also compares its result and updates the replay. Omitted mutations and failed setup skip subsequent records to avoid comparing stale data. DuckDB's `-safe` mode locks configuration. The harness skips verification pragmas and the exact legacy `SET default_null_order='nulls_first'` fixture statement, so those queries use each engine's defaults. Other omitted settings, including `RESET`, block subsequent records. For `statement error` with no required diagnostic text, both CLIs must return a recognized SQL error. A missing setup table, unsupported feature, timeout, crash or failed launch cannot satisfy that check.

Each result identifies the header's one-based line number. `PASS` means the normalized results matched. `SETUP` and `REJECT` count successful setup and expected errors separately. `FAIL` reports a difference, `UNSUPPORTED` identifies an explicit bduck unsupported-feature response, and `ERROR` covers other execution and result-format failures. `SKIP` includes unsupported headers or SQL, missing setup tables and conditional blocks. Stateful directives such as `loop` and `require` cause following records to be skipped. The exit status is 1 for any failure, unsupported response or error, 2 when no queries or expected errors were verified, and 0 otherwise.

## Seeded differential checks

```sh
./bduck-trust --bduck /tmp/bduck --group differential --seed 20261229 --cases 1000
./bduck-trust --bduck /tmp/bduck --group differential --seed 20261229 --case 17
```

This group checks correctness once per query. It cycles through scalar expressions, three-valued logic with NULLs, and small relational queries over generated `VALUES` rows. Relational cases cover grouping, joins, sorting, limits, window functions, distinct values, subqueries, unions, intersections and differences. They also cover ASOF joins, lateral unnest with ordinality, maps, JSON, structs, array products, list aggregates and decimal reductions. Every query that returns multiple rows has an explicit order.

The default seed is 1 and the default count is 60. Set `--cases` from 1 to 1000, or use `--case` to replay one zero-based index. A case depends only on its seed and index. On failure the harness prints both, then tries removing individual SELECT expressions or VALUES rows. It retains a deletion only after both CLIs reproduce a row mismatch or the same bduck rejection. The report shows the reduced SQL and the first differing line, or the rejection.

## TPC-H

The optional `tpch` group requires the [DuckDB TPC-H extension](https://duckdb.org/docs/current/core_extensions/tpch) installed for the chosen DuckDB version and platform. The harness disables automatic installation. For an installation outside DuckDB's default location, pass the directory containing the versioned extension folders.

```sh
./bduck-trust --bduck /tmp/bduck --group tpch --check-only
./bduck-trust --bduck /tmp/bduck --group tpch --extension-directory /path/to/extensions --scale 0.01 --check-only
./bduck-trust --bduck /tmp/bduck --group tpch --scale 0.1 --shared-checkpoint
./bduck-trust --bduck /tmp/bduck --group tpch --scale 1 --lazy --check-only
```

DuckDB generates the eight tables at scale factor 0.001 by default. Use `--scale 0.01` or `--scale 0.1` for larger inputs. The 30-second limit applies separately to generation, import and each query. DuckDB exports each table to CSV with a header. bduck reads the fields as text using `read_csv(..., all_varchar = true)` and casts each column to its DuckDB schema type during table creation. This preserves the original decimal text through the cast to `DECIMAL(15,2)`. The harness gets all 22 queries from `tpch_queries()` and sends their original text to both CLIs. Each CLI opens its own temporary database for each query. Timed runs include opening the database and exclude fixture generation and import.

With `--shared-checkpoint`, DuckDB checkpoints the generated tables and closes the file. Both CLIs then open that same file for each query. This skips CSV conversion and exercises bduck's DuckDB storage reader. The harness prints both database sizes before the first query in either mode.

With `--group tpch --lazy`, DuckDB exports all eight tables to Snappy-compressed Parquet files. Each invocation creates eight temporary views before running the original query. Both CLIs read the same files. Timings include the view setup and exclude generation. The harness reports the combined Parquet size. This mode also supports scale 1, where limits on materialized rows can prevent some queries from finishing. Choose either `--lazy` or `--shared-checkpoint`.

The comparison is byte-for-byte. Differences in printed precision or trailing zeros count as failures. This small-scale comparison covers CLI behavior and SQL compatibility.

## TPC-DS

The optional `tpcds` group requires a locally installed, signed [DuckDB TPC-DS extension](https://duckdb.org/docs/current/core_extensions/tpcds) for the selected DuckDB version and platform. Use `--extension-directory` for a directory containing the versioned extension folders. The harness disables automatic installation and loading before explicitly loading `tpcds`.

```sh
./bduck-trust --bduck /tmp/bduck --group tpcds --extension-directory /path/to/extensions --check-only
./bduck-trust --bduck /tmp/bduck --group tpcds --scale 0.01 --shared-checkpoint
```

DuckDB runs `dsdgen` with three threads at scale 0.01 by default. The other supported scale is 0.1. TPC-DS always uses a shared DuckDB checkpoint, so `--shared-checkpoint` is optional. The generator checkpoints and closes the database before either CLI runs a query.

The harness reads all 99 numbered queries from `tpcds_queries()` and sends the original SQL to both CLIs. A successful comparison of two empty outputs is marked `(empty)`. Failures report the query number, SQL and diagnostic. The harness continues through all queries and exits with status 1 if any fail.

The same byte comparison, 30-second process limit and 1 MiB capture limit apply. With timing enabled, each successful query gets six timed repetitions per CLI. Timings include opening the checkpoint and exclude generation. These local checks measure SQL and storage compatibility at small scale.
