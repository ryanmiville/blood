# bduck from C and WebAssembly

Build from the workspace root. On macOS use `libbduck.dylib` as the native output
name. WebAssembly requires Clang with wasm32 support and `wasm-ld`. See the
[target guide](../../../docs/targets.md) for toolchain overrides.

```sh
blood build bduck.cabi --emit cdylib --emit-header bduck.h -o libbduck.so
blood build bduck.cabi --emit cdylib --target wasm32-unknown-unknown -o bduck.wasm
blood test pkg/bduck/cabi/
```

Each call to `bduck_open` creates an independent in-memory database. Keep the opaque
64-bit handle on its opening thread. The same Blood implementation runs on both
targets with `std.sys.Fs.Empty`. SQL has no access to host files. This API uses
bduck's SQL subset and its own ABI. It does not implement DuckDB's C ABI.

1. Call `bduck_open(&db)`. On success, `db` is nonzero.
2. Optionally call `bduck_register(db, name, name_len, ipc, ipc_len, &needed)`.
   It imports an Arrow IPC stream or file into a named table, replacing previous
   contents on success. It accepts the scalar types supported by
   `bduck.Batch.from_arrow`. Successful registration sets `needed` to zero.
3. Call `bduck_query(db, sql, sql_len, &needed)`. Scripts run in order. The
   last statement produces an Arrow IPC stream with one record batch, including
   an empty batch for statements without result columns. Earlier autocommits
   survive an error. The stream omits affected-row counts.
4. Allocate `needed` bytes and call `bduck_read(db, out, needed)`. On query
   success this copies the stream. On a query or registration error it copies
   the UTF-8 diagnostic. Reads can be repeated. A short buffer stays untouched.
   The next query, registration or close discards the response.
5. Call `bduck_close(db)` to discard the session and all its data.

Results are materialized in memory. All lengths count bytes. SQL and table names
are UTF-8 without a terminating NUL. Pass live, disjoint buffers and aligned
`uint64_t` output pointers. The caller owns the buffers throughout.

| Return value | Meaning |
| --- | --- |
| `BDUCK_OK` (1) | Success |
| `BDUCK_ERROR` (-1) | Query or registration failed. Read `needed` diagnostic bytes. |
| `BDUCK_INVALID_HANDLE` (-2) | Unknown, closed, busy or wrong-thread handle |
| `BDUCK_SHORT_BUFFER` (-3) | Retry the read with at least `needed` bytes |
| `BDUCK_HANDLE_LIMIT` (-4) | The runtime could not allocate another handle |
| `BDUCK_TRAP` (0) | Native runtime trap. Check `blood_last_trap_code()` immediately. Wasm traps directly. |

## WebAssembly

For a smaller download, build with size optimization and full link-time optimization.

```sh
blood build bduck.cabi --emit cdylib --target wasm32-unknown-unknown --opt z --lto full -o bduck.wasm
```

The [build measurements](../../../tools/bduck-trust/results.md#webassembly-builds)
include module sizes and two in-memory SQL workloads. Try `--lto full` alone
when query speed matters more than download size.

Call `__wasm_call_ctors()` once when exported. Use the module's exported
memory for all pointers. The same entry points take 32-bit pointers and
slice lengths. Pass handles as JavaScript `BigInt`. Read
`db` and `needed` with `DataView.getBigUint64(offset, true)`. Allocate scratch
space with `blood_alloc(bytes, 8)`, check for zero, then release it with
`blood_free(ptr, bytes)`. Refresh views after calls that can grow memory.
