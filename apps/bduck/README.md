# bduck

Run a SQL script with the [Blood columnar engine](../../pkg/bduck/). The CLI prints the last result.

```sh
blood build bduckcli.main -o target/bduck
./target/bduck :memory: "SELECT 1, NULL"
./target/bduck --header report.db "SELECT * FROM sales"
./target/bduck --csv --header report.db < query.sql
./target/bduck --threads 4 :memory: "SELECT sum(i) FROM range(1000000) t(i)"
```

For a release, try `blood build bduckcli.main --lto full -o target/bduck`. Full link-time optimization reduced both executable size and total query time in the [native build comparison](../../tools/bduck-trust/results.md#native-cli-builds). Adding `--opt z` produced a smaller executable at a substantial cost in query time.

Use `:memory:` for a private database that lasts for one invocation. A path ending in `.duckdb` opens a closed, supported DuckDB checkpoint read-only. Other paths open or create writable bduck databases. Omit the SQL argument to read a UTF-8 script of up to 128 MiB from standard input.

Use `--threads N` with a positive worker count for one [parallel SELECT](../../pkg/bduck/README.md#execution-limits) over a sequence, a flat native snapshot or a local Parquet source. This mode rejects unsupported plans and multi-statement scripts. Omit the option to run a general script.

Query a DuckDB checkpoint directly or scan it from another session. See the [storage limits](../../pkg/bduck/README.md#opening-databases).

```sh
./target/bduck reports.duckdb "SELECT count(*) FROM sales"
./target/bduck --header :memory: "SELECT * FROM duckdb_file_columns('reports.duckdb')"
./target/bduck report.db "CREATE TABLE sales AS FROM read_duckdb('reports.duckdb', 'sales')"
./target/bduck report.db "COPY sales TO 'new-sales.duckdb'"
./target/bduck report.db "EXPORT DATABASE 'snapshot.duckdb' (FORMAT DUCKDB)"
```

Use `--scratch DIR` with `--sort-rows N`, `--join-rows N` or `--group-rows N` to spill operator state to an existing private directory. Zero is the default and keeps that operator in memory. Eligible grouped Parquet scans and inner joins with `LIMIT` spill filtered values and retain only the best rows. Other plans keep input and result batches resident. See [memory and file limits](../../pkg/bduck/README.md).

The default output uses tabs between fields and a newline after each row. Text appears verbatim and SQL nulls appear as `NULL`. Use `--header` to print column names first. Use `--csv` for comma-separated output with quoting for commas, quotes and line breaks.

The CLI exits with 0 on success, 1 for database or I/O errors and 2 for invalid arguments or SQL input bytes. Use `--help` for options and `--version` for the version.

```sh
blood test apps/bduck/
```
