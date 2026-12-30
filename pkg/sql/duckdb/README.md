# sql.duckdb

Use the [Blood SQL interface](../README.md) with the [bduck](../../bduck/) embedded engine. The layer reports `sql.Dialect.Duckdb` so query builders emit numbered parameters. It runs the SQL subset implemented by bduck without linking DuckDB. `Open` uses bduck's own writable format except for `.duckdb` paths, which open an existing supported DuckDB checkpoint read-only. To edit a closed checkpoint, use [`with_transaction`](#editing-a-duckdb-checkpoint). To import a table into another session, use `SELECT * FROM read_duckdb(?, ?)` with the file and table names.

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

## Editing a DuckDB checkpoint

Use `with_transaction` under `std.sys.Fs` to stage a single transaction against a closed, unencrypted storage 69 checkpoint with or without a complete version 2 WAL. Checkpoint and recovery sidecars must be absent. Inside `InTransaction`, typed queries, batches and existing helpers that need `sql.Db` see earlier edits.

```blood
let amount: i64 = 42
let id: i64 = 7
let updated = sql.duckdb.with_transaction("sales.duckdb") { tx =>
    provide { sql.duckdb.InTransaction(tx) } {
        let _ = sql"UPDATE orders SET amount = $amount WHERE id = $id".exec()?
        sql"SELECT amount FROM orders WHERE id = $id".scalar<i64>()?
    }
}?
```

Only unconstrained, unindexed tables in `main` can change. Use one `CREATE TABLE` statement with explicit scalar columns to create a table, then insert bound values in the same callback. The [WAL limits](../../bduck/README.md#editing-a-duckdb-checkpoint-in-blood) apply to the whole log. Scripts, other schema changes, exports, nested transactions and manual transaction control are unavailable. Propagate errors with `?` to discard all staged edits. If the callback handles an error and returns normally, earlier successful edits can still commit.

A successful callback with net changes publishes one new `sales.duckdb.wal` beside the unchanged checkpoint. Keep both files together. Call `with_transaction` again to read earlier commits and stage more changes. It validates the complete WAL before running the callback.

```blood
let count = sql.duckdb.with_transaction("sales.duckdb") { tx =>
    provide { sql.duckdb.InTransaction(tx) } {
        sql"SELECT count(*) FROM orders".scalar<i64>()?
    }
}?
```

A read-only callback leaves the files unchanged. A new write preserves the previous log as a prefix and atomically replaces it after checking the checkpoint and WAL under locks. A commit-time `sql.Error.Connection` can mean the WAL was published before a sync failure. Check the pair before retrying. Use a trusted, stable local directory on macOS or Linux and follow the [native transaction requirements](../../bduck/README.md#editing-a-duckdb-checkpoint-in-blood).

## Constraints and migrations

`sql.migrate` can create a native schema and record the applied versions. Supply `sql.Migration` values in increasing version order. Each version and its tracking row commit together. Reopening and supplying unchanged migrations applies only pending versions. A changed checksum for an applied version raises `sql.Error.MigrationMismatch`.

```blood
provide { sql.duckdb.Open("accounts.bduck") } {
    let migration = sql.Migration {
        version: 1, name: "accounts",
        up: "CREATE TABLE accounts(id BIGINT PRIMARY KEY, email VARCHAR UNIQUE, name VARCHAR NOT NULL)",
    }
    let _ = sql.migrate([migration])?
}
```

Duplicate keys return `sql.Error.UniqueViolation`. A missing required value, a failed `CHECK` or a foreign key violation returns `sql.Error.Constraint`. Use `sql.tx_write` to undo a sequence of writes together if one fails. A failed migration rolls back only that version. The SQL in a migration has the same limits as a direct statement. Foreign keys and savepoints remain unsupported.

## Exact decimals

Use `sql.duckdb.Decimal` to bind a [`decimal.Decimal128`](../../decimal/README.md) as a SQL `DECIMAL`. The wrapper works in scalar results and fields of an `@derive(sql.Row)` struct. Use `Option<sql.duckdb.Decimal>` for nullable fields.

```blood
provide { sql.duckdb.Memory } {
    let amount = sql.duckdb.Decimal {
        value: decimal.Decimal128.parse_exact("-1234567890123456789012345678901234.5600")?,
    }
    let result = sql"SELECT $amount".scalar<sql.duckdb.Decimal>()?
    assert result.value.exact_eq(amount.value)
}
```

Bindings retain the signed coefficient and scale, up to 38 digits. Decimal result cells contain exact text with trailing fractional zeros, so `.scalar<str>()` also works. The wrapper accepts any text that `Decimal128.parse_exact` can represent, including numeric `VARCHAR` results. Malformed text, overflow and loss of nonzero digits return `sql.Error.Decode`.

## Unsigned integers

Use `sql.duckdb.UBigInt` for the full `UBIGINT` range and `sql.duckdb.UHugeInt` for `UHUGEINT`. These wrappers keep the unsigned type when binding parameters, even for zero. Their `value` fields hold `u64` and [`uint.U128`](../../uint/README.md), respectively. Both work in scalar results, derived rows and nullable fields.

```blood
provide { sql.duckdb.Memory } {
    let id = sql.duckdb.UBigInt { value: std.u64.MAX }
    let amount = sql.duckdb.UHugeInt { value: uint.U128.MAX }
    assert sql"SELECT $id".scalar<sql.duckdb.UBigInt>()? == id
    assert sql"SELECT $amount".scalar<sql.duckdb.UHugeInt>()? == amount
}
```

The shared `sql.Val.Int` cell holds an `i64`. A plain `u64` parameter binds as a signed integer and fails with `sql.Error.Usage` above `i64.MAX`. All `UTINYINT`, `USMALLINT` and `UINTEGER` results fit in that cell. Larger unsigned types also use it when the value fits, so `.scalar<i64>()` and `.scalar<u64>()` both work in that range.

Above `i64.MAX`, results use a binary `sql.Val.Ext` cell specific to their unsigned type. Decode them with the matching wrapper. Plain integers and mismatched wrappers fail with `sql.Error.Decode`. Use an explicit SQL cast to change the result type.

## Intervals

Use `sql.duckdb.Interval` for a SQL `INTERVAL` parameter or result. Its `value` holds a `bduck.Interval` with signed months, days and microseconds. Each component round-trips independently, including mixed signs. Use `Option<sql.duckdb.Interval>` for nullable fields in derived rows.

```blood
provide { sql.duckdb.Memory } {
    let span = sql.duckdb.Interval { value: bduck.Interval { months: 2, days: -3, micros: 456789 } }
    let result = sql"SELECT $span".scalar<sql.duckdb.Interval>()?
    assert result == span
}
```

The adapter uses a binary `sql.Val.Ext` cell with 16 little-endian bytes. Months and days occupy four bytes each, followed by eight bytes for microseconds. Cast to `VARCHAR` in SQL to read formatted text as `str`.

## Lists and arrays

Use `sql.duckdb.List` for both variable-length SQL lists and fixed-length arrays. The wrapped `bduck.ListValue` retains the element type and any decimal precision. Its `ty().length()` returns `.None` for a list and `.Some(n)` for an array of length `n`. Use `Option<sql.duckdb.List>` for a nullable column. A null element inside a list is a `bduck.Value.Null`.

```blood
provide { sql.duckdb.Memory } {
    let ty = bduck.ListType.new(.Integer, .None, .Some(3))?
    let points = sql.duckdb.List { value: bduck.ListValue.new(ty, [.Int(4), .Null, .Int(9)])? }
    let result = sql"SELECT $points".scalar<sql.duckdb.List>()?
    assert result.value.ty().length() == .Some(3)
    assert result.value.values()[1] is .Null
}
```

## Structs

Use `sql.duckdb.Struct` to bind or read a SQL `STRUCT`. Its `value` holds a `bduck.StructValue`. The schema returned by `value.ty().fields()` and the cells returned by `value.values()` share the same order. A null field is a `bduck.Value.Null`. Use `Option<sql.duckdb.Struct>` for a nullable struct column.

```blood
provide { sql.duckdb.Memory } {
    let ty = bduck.StructType.new([
        bduck.StructField { name: "id", ty: .Integer },
        bduck.StructField { name: "label", ty: .Text },
    ])?
    let item = sql.duckdb.Struct { value: bduck.StructValue.new(ty, [.Int(7), .Null])? }
    let result = sql"SELECT $item".scalar<sql.duckdb.Struct>()?
    assert result.value.ty().fields()[1].name == "label"
    assert result.value.values()[1] is .Null
}
```

Lists, arrays and structs use a binary `sql.Val.Ext` for each non-null cell. The payload contains one native Arrow IPC stream with a single row and column. The adapter checks the dialect, tag, shape and canonical encoding. Cells above 64 MiB exceed the encoding limit. Invalid extensions return `sql.Error.Usage` on binding or `sql.Error.Decode` on decoding.

## Maps

Use `sql.duckdb.Map` to bind or decode ordered key-value pairs. Use `Option<sql.duckdb.Map>` for a nullable column. The schema stays attached when the map has no entries.

```blood
provide { sql.duckdb.Memory } {
    let ty = bduck.MapType.new(.Text, .Integer)?
    let props = sql.duckdb.Map { value: bduck.MapValue.new(ty, [(.Text("qty"), .Int(7))])? }
    let result = sql"SELECT $props".scalar<sql.duckdb.Map>()?
    assert result.value.entries()[0].1 is .Int(7)
}
```

## JSON

`sql.duckdb.Json` binds a `std.json.Value` as text and decodes a JSON or
VARCHAR result. Insert it into a JSON column or cast the parameter to JSON
in SQL. Use `Option<sql.duckdb.Json>` for nullable results. A JSON document
whose entire contents are `null` yields a present wrapper with value `.Null`.
To retain the exact source spelling, decode the column as `str`.

```blood
provide { sql.duckdb.Memory } {
    let item = sql.duckdb.Json { value: std.json.Value.parse("[1,2,3]")? }
    sql.exec_script("CREATE TABLE events(doc JSON)")?
    let _ = sql"INSERT INTO events VALUES ($item)".exec()?
    let saved = sql"SELECT doc FROM events".scalar<sql.duckdb.Json>()?
    assert saved.value == item.value
}
```

## Statements and transactions

- Bind `NULL`, boolean, integer, `sql.duckdb.HugeInt`, the unsigned wrappers above, `sql.duckdb.Decimal`, `sql.duckdb.Temporal`, `sql.duckdb.Interval`, `sql.duckdb.List`, `sql.duckdb.Struct`, `sql.duckdb.Map`, double, UTF-8 text and binary values through `sql"…"`, `?`, `?1` or `$1`. Unrecognized extension values fail with `sql.Error.Usage`. `Memory` and `Open` retain up to 64 parsed read queries per connection for nonzero statement IDs, including in batches and transactions. The SQL text must match and fit in 16 KiB. Each execution binds fresh parameters, table schemas and ordering defaults. Raw SQL, `PrepareMode.Never`, writes and larger statements skip reuse.
- Use `Vec<u8>` for a `BLOB` parameter or result. The adapter stores raw bytes in `sql.Val.Bytes`. An empty vector stays distinct from SQL NULL, which decodes to `.None` in `Option<Vec<u8>>`.
- Signed integer results through `BIGINT` decode into `i8`, `i16`, `i32` and `i64` with range checks. Plain integer parameters bind as `BIGINT`. Use `?::INTEGER` to enforce a signed 32-bit parameter or supply a day offset.
- `FLOAT` results decode into `f32` or an exactly widened `f64`. Floating-point parameters bind as `DOUBLE`. Use `?::FLOAT` for 32-bit arithmetic.
- Dates, times and timestamps use `sql.duckdb.Temporal` in scalar results and derived rows. Its `value` holds a `bduck.Temporal` with the original unit and signed count. Use `CAST(column AS VARCHAR)` to decode formatted text as `str`.
- For sums that can exceed 64 bits, use `.scalar<sql.duckdb.HugeInt>()` or a field of that type in a derived row. Its `value` field holds a signed [uint.I128](../../uint/README.md). Results that fit in `i64` also decode as `i64`. Wider values use a DuckDB-specific binary `sql.Val.Ext` cell and fail to decode as `i64`.
- A batch runs in order under one connection lock. Earlier writes survive a later failure in autocommit mode. Use `sql.tx_write` and `batch.run_in(tx)` to roll them back together.
- One transaction can be active at a time. Use `tx` methods or `sql.InTx(tx.id())` inside it. Unrelated autocommit calls fail with `Busy`. Retired transaction IDs fail with `Transaction`. Leaving the layer discards uncommitted changes.
- Deferred, immediate and exclusive transactions use bduck's snapshot mechanism. Use `sql.tx_with(.ReadOnly)` for a read-only transaction, including on a DuckDB checkpoint. This guards database changes even through statements that return rows. It still permits file exports under the supplied filesystem provider. Savepoints are unsupported.
- Use `sql.exec_script` for multiple statements or session commands such as `sql.exec_script("CHECKPOINT")?`. A script that leaves a transaction open rolls it back and fails.
- The dialect's syntax flags describe DuckDB. Syntax errors report byte offset zero when the engine supplies no location. Use bduck directly for detailed messages and columnar results.
