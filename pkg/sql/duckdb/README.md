# sql.duckdb

Use the [Blood SQL interface](../README.md) with the [bduck](../../bduck/) embedded engine. The layer reports `sql.Dialect.Duckdb` so query builders emit numbered parameters. It runs the SQL subset implemented by bduck without linking DuckDB. `Open` uses bduck's own writable format except for `.duckdb` paths, which open an existing supported DuckDB checkpoint read-only. To import a table into another session, use `SELECT * FROM read_duckdb(?, ?)` with the file and table names.

```blood
provide { sql.duckdb.Memory } {
    sql.exec_script("CREATE TABLE sales (region VARCHAR, amount BIGINT)")?
    let area = "West"
    let _ = sql"INSERT INTO sales VALUES ($area, ${42i64})".exec()?
    let total = sql"SELECT sum(amount) FROM sales WHERE region = $area".scalar<i64>()?
    assert total == 42
}
```

`Memory` gives each scope a fresh catalog and disables filesystem access. For a persistent catalog, provide `sql.duckdb.Open(path)` under `std.sys.Fs`. SQL on that connection can access files through the supplied filesystem. Use trusted statement text and bind values separately. Each connection sees its own snapshot. Reopen to see changes from another writer.

## Statements and transactions

- Bind `NULL`, boolean, signed 64-bit integer, `sql.duckdb.HugeInt`, `sql.duckdb.Temporal`, double and UTF-8 text values through `sql"…"`, `?`, `?1` or `$1`. Blob and unrecognized extension values fail with `sql.Error.Usage`. Reusable `sql.Stmt` handles bind fresh values on each call. The engine parses each execution and keeps no plan cache.
- Signed integer results through `BIGINT` decode into `i8`, `i16`, `i32` and `i64` with range checks. Integer parameters bind as `BIGINT`. Use `?::INTEGER` to enforce a signed 32-bit parameter or supply a day offset.
- Dates, times and timestamps use `sql.duckdb.Temporal` in scalar results and derived rows. Its `value` holds a `bduck.Temporal` with the original unit and signed count. Use `CAST(column AS VARCHAR)` to decode formatted text as `str`.
- For sums that can exceed 64 bits, use `.scalar<sql.duckdb.HugeInt>()` or a field of that type in a derived row. Its `value` field holds a signed [uint.I128](../../uint/README.md). Results that fit in `i64` also decode as `i64`. Wider values use a DuckDB-specific binary `sql.Val.Ext` cell and fail to decode as `i64`.
- Decimal results use text to preserve the exact value and scale. Use `bduck.Batch` for access to typed decimal columns.
- A batch runs in order under one connection lock. Earlier writes survive a later failure in autocommit mode. Use `sql.tx_write` and `batch.run_in(tx)` to roll them back together.
- One transaction can be active at a time. Use `tx` methods or `sql.InTx(tx.id())` inside it. Unrelated autocommit calls fail with `Busy`. Retired transaction IDs fail with `Transaction`. Leaving the layer discards uncommitted changes.
- Deferred, immediate and exclusive transactions use bduck's snapshot mechanism. Use `sql.tx_with(.ReadOnly)` for a read-only transaction, including on a DuckDB checkpoint. This guards database changes even through statements that return rows. It still permits file exports under the supplied filesystem provider. Savepoints are unsupported.
- Use `sql.exec_script` for multiple statements or session commands such as `sql.exec_script("CHECKPOINT")?`. A script that leaves a transaction open rolls it back and fails.
- The dialect's syntax flags describe DuckDB. Unsupported engine features such as constraint-backed `sql.migrate` tables are subject to bduck's parser and execution limits. Syntax errors report byte offset zero when the engine supplies no location. Use bduck directly for detailed messages and columnar results.
