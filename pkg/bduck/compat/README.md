# Native DuckDB C API subset

`bduck.compat` lets a C client using `duckdb.h` run in-memory SQL on bduck.
It targets 64-bit Unix hosts and the six-word `duckdb_result` layout.
A client compiled with DuckDB 2.0.1's header was tested on macOS arm64.
The library uses Blood for the database and links to libc for `strdup`,
`free` and a fixed-size copy into the caller's result storage. It has no
DuckDB library dependency.

Build from the workspace root. Use `libbduck_compat.dylib` on macOS.

```sh
blood build bduck.compat --emit cdylib -o libbduck_compat.so
blood test pkg/bduck/compat/
```

Compile the client with the official header and link it to `-lbduck_compat`.
Use a single provider of the `duckdb_*` symbols. The header must expose the
deprecated scalar getters and row count (`DUCKDB_API_ALLOW_DEPRECATED=1`).

## Supported calls

* Open with `duckdb_open(NULL, &db)` or `":memory:"`, then call
  `duckdb_connect(db, &connection)`. A database accepts one live connection.
  Use the opening thread for all calls. The handles are opaque.
* Pass NUL-terminated UTF-8 SQL to `duckdb_query`. Supply a writable
  `duckdb_result` or NULL to discard the result. Scripts return their last
  statement's result. Earlier autocommits survive a later error.
* Inspect `duckdb_result_error`, `duckdb_column_count`, `duckdb_row_count`,
  `duckdb_rows_changed`, `duckdb_column_name` and `duckdb_column_type`.
  Names and error messages belong to the result. Use accessors exclusively.
  The deprecated column buffers are unavailable.
* Check the row and column bounds before calling `duckdb_value_is_null`.
  It returns true for a SQL NULL and false for an out-of-range position.
  `duckdb_value_varchar` returns a caller-owned copy or NULL. Release each
  copy with `duckdb_free`, including empty strings.
* Call `duckdb_destroy_result` on every supplied result, including after
  an error. A result can outlive the connection. Call `duckdb_disconnect`
  and `duckdb_close` for the connection and database. Disconnect discards
  an unfinished transaction.

## Numeric getters

Use `duckdb_value_boolean`, `duckdb_value_float` and `duckdb_value_double`
for booleans and floating-point numbers. Signed and unsigned integer getters
cover all four standard widths.

| Bits | Signed | Unsigned |
| --- | --- | --- |
| 8 | `duckdb_value_int8` | `duckdb_value_uint8` |
| 16 | `duckdb_value_int16` | `duckdb_value_uint16` |
| 32 | `duckdb_value_int32` | `duckdb_value_uint32` |
| 64 | `duckdb_value_int64` | `duckdb_value_uint64` |

Numeric getters return zero for SQL NULL, a missing cell, failed conversion
or integer overflow. These cases leave `duckdb_result_error` unchanged.
Integer conversions round binary floating-point ties to even and decimal
ties away from zero. An unsigned getter returns zero for a negative result.
The 64-bit unsigned getter accepts exact decimal text through
`18446744073709551615`. A finite DOUBLE that overflows FLOAT yields zero.
NaN and infinities remain non-finite when read as FLOAT.

## Prepared statements

Call `duckdb_prepare(connection, sql, &statement)` with one query or table
mutation. On failure, `duckdb_prepare_error` returns a borrowed diagnostic
when available. Always call `duckdb_destroy_prepare(&statement)`, including
after a failed prepare.

* Use `?` or numbered parameters such as `$1`, with contiguous indices
  starting at one. `duckdb_nparams` gives the count. `duckdb_parameter_name`
  returns a decimal index string that the caller releases with `duckdb_free`.
  `duckdb_bind_parameter_index` looks up that string without a prefix.
* `duckdb_param_type` reports a direct query cast when known, then the type
  of the current binding, otherwise `DUCKDB_TYPE_INVALID`. It does not infer
  types from table schemas or surrounding arithmetic.
* Set every slot using a numeric binding below, `duckdb_bind_null`,
  `duckdb_bind_boolean`, `duckdb_bind_varchar` or
  `duckdb_bind_varchar_length`. Text bindings
  copy UTF-8 bytes. The length form takes a byte count and can bind embedded
  NUL bytes. The NUL-terminated `duckdb_value_varchar` getter returns NULL
  for such a value.
* Call `duckdb_execute_prepared(statement, &result)` and destroy the result
  as for `duckdb_query`. NULL discards the output. Executions retain the
  bindings. Rebind individual slots or call `duckdb_clear_bindings` to
  unset them all. Disconnecting invalidates execution of existing statements.

Preparation inspects parameters and parses queries without running SQL.
Table mutations defer syntax checks beyond tokenization and statement
boundaries until execution. Each execution reparses the stored SQL and
passes the bound values separately to `Database.query_params`. Catalog
and expression checks can fail at execution time.

### Numeric bindings

| Bits | Signed | Unsigned |
| --- | --- | --- |
| 8 | `duckdb_bind_int8` | `duckdb_bind_uint8` |
| 16 | `duckdb_bind_int16` | `duckdb_bind_uint16` |
| 32 | `duckdb_bind_int32` | `duckdb_bind_uint32` |
| 64 | `duckdb_bind_int64` | `duckdb_bind_uint64` |
| 128 (limited range) | `duckdb_bind_hugeint` | `duckdb_bind_uhugeint` |

All values through 64 bits bind exactly. Pass `duckdb_hugeint` and
`duckdb_uhugeint` by value. The maximum supported magnitude is
`79228162514264337593543950335` (2⁹⁶ − 1). Execution uses BIGINT for
integers in its signed range and scale-zero DECIMAL for larger magnitudes.
`duckdb_bind_float` and `duckdb_bind_double` both execute as DOUBLE.
An uncast parameter retains its binding type in `duckdb_param_type`.

`duckdb_bind_decimal` takes a `duckdb_decimal` by value. Its signed
unscaled integer must fit both the declared width and the same 96-bit
magnitude limit. Widths range from 1 to 38. Scale ranges from 0 to the
smaller of 28 and the width. Binding preserves the scale, including
trailing zeros. Out-of-range values return `DuckDBError` and leave the
previous binding intact.

## Boundaries

SQL, inferred types, type conversions, output formatting and affected-row
counts follow bduck. Integer columns use BIGINT. DML without RETURNING
produces no result columns. All queries materialize in memory. Filesystem
access is disabled. Data chunks, extensions, streaming
and the rest of the DuckDB C API are outside this subset.

This is a trusted native interface. Use valid, disjoint output storage.
A native runtime trap returns zero, the same value as `DuckDBSuccess`.
Check `blood_last_trap_code()` immediately on the same thread to distinguish
a trap from successful execution. For a separate API with explicit trap
status, Arrow buffers and WebAssembly, see [bduck.cabi](../cabi/README.md).
