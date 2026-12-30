# parquet

Pure-Blood Apache Parquet columnar reader and writer (`namespace parquet`) with Thrift
TCompactProtocol metadata coding, row-group statistics pruning, and bounded allocation guards.

**Status:** early (alpha) · `caps: []` (no host I/O) · zero `unsafe` · zero FFI

## Reading

Callers can supply a `[u8]` slice or read selected byte ranges on demand. For the latter,
pass the file size and a callback to `parquet.read_metadata_with(size, read)` and
`parquet.read_row_group_with(size, meta, rg_idx, columns, read)`. The callback receives
a byte offset and length, and returns exactly that range as a `Vec<u8>`. A file-backed
caller can use `{ at, len => std.sys.Fs.read_exact_at(fd, at, len)? }`. Each selected
compressed chunk is read separately and limited to `MAX_PROJECTION_BYTES`.

Use `parquet.read_projected_with(size, meta, rg_idx, projections, read)` or
`parquet.read_projected_slice(file, meta, rg_idx, projections)` to mix scalar,
LIST, MAP and STRUCT fields in any order, including duplicates.

- `.Field(parquet.find_field(meta, name)?)` selects one top-level field in
  `meta.fields`. The reader decodes every leaf of that field.
- `.Value(parquet.find_column(meta, name)?)` selects a top-level scalar by its
  physical index in `meta.leaves`. The row-group, statistics and filtering APIs
  use these same physical indices. A field with several leaves shifts the
  physical indices of later fields. Use `leaf.schema_index` to access its schema entry.
- `.Utf8ByteLength(index)` takes the same physical index and returns an `Int64`
  column of byte lengths for STRING or JSON, preserving the validity mask and
  checking UTF-8 without materializing strings. Repeated dictionary values count
  against the projection limit only for the output slots and validity mask.

For a selective text filter, use `parquet.read_utf8_matches_with` on a
top-level UTF-8 leaf. Its predicate receives validated bytes. The result
retains the original row positions. NULL and rejected rows both have a
clear validity bit. Rejected values still count toward the projection and
per-block limits.

Both lookups require a unique, exact top-level name. To select a nested field
and a scalar from the first row group, use the same lookup for both.

```blood
fn read_items(file: [u8]) -> Vec<parquet.Column> fails { parquet.Error } {
    let meta = parquet.read_metadata_slice(file)?
    let items = parquet.find_field(meta, "items")?
    let id = parquet.find_field(meta, "id")?
    parquet.read_projected_slice(file, meta, 0, [.Field(items), .Field(id)])?
}
```

```blood
fn sum_price_for_region(file: [u8], region_id: i64) -> parquet.FilterSumResult fails { parquet.Error } {
    let meta = parquet.read_metadata_slice(file)?
    let region_col = parquet.find_column(meta, "region")?
    let price_col = parquet.find_column(meta, "price")?
    let preds: Vec<parquet.Predicate> = Vec.new()
    preds.push(parquet.Predicate {
        col_index: region_col,
        op: .Eq,
        value: .Int { v: region_id },
    })
    let sum_cols: Vec<u64> = Vec.new()
    sum_cols.push(price_col)
    parquet.filter_sum_slice(file, meta, preds, sum_cols)?
}
```

Other reader entry points over `[u8]`:

- `parquet.read_metadata_slice(file)` — validates header/trailer `PAR1` magic and parses the Thrift footer without reading data pages.
- `parquet.read_row_group_slice(file, meta, rg_idx, columns)` — materializes one flat row group as `Vec<parquet.Column>` in the requested leaf-index order, preserving duplicates and null positions. Pass an empty projection to skip every chunk. The combined value slots, validity masks and decoded byte payloads are limited to `MAX_PROJECTION_BYTES` (1 GiB).
- `parquet.sum_column_slice(file, meta, col_idx)` — exact 128-bit signed sum (`uint.I128`), non-null count, and null count for `INT32` / `INT64` columns.
- `parquet.stats_column_slice(file, meta, col_idx)` — exact count, nulls, and min/max across `INT32`, `INT64`, `DOUBLE`, and `BYTE_ARRAY` columns.
- `parquet.row_group_can_match(meta, rg_idx, preds)` / `parquet.stats_can_match(st, num_rows, leaf, pred)` — conservative row-group pruning checks.

For unsigned integer columns, sums and comparisons use the full unsigned value.
Integer predicate literals are signed 64-bit values. For non-null unsigned values,
`has_uint` marks exact `min_uint` and `max_uint` bounds. The signed fields
`min_int` and `max_int` are also available (`has_int`) when both bounds fit in `i64`.

Every optional column has a validity mask. STRING and JSON fields are checked for valid UTF-8 and returned as `String`.
Other byte arrays use `Binary`. Dates, times, timestamps and decimals retain their
physical integer or byte representation without rescaling.

### Nested vectors

`Column.Values.List { offsets, elements }` stores one more offset than rows.
Row `i` spans `offsets[i]..offsets[i + 1]` in `elements.view()`. Check
`Column.valid` before using that range. The rows `NULL`, `[]`, `[NULL]` have
offsets `[0, 0, 0, 1]`, parent validity `[false, true, true]` and a single
invalid element. `Column.Values.Struct(children)` holds one column per field
in schema order, each as long as the parent. A null struct masks all its child slots.

`Column.Values.Map { offsets, keys, values }` stores one range per row, shared
by `keys.view()` and `values.view()`. Both children follow file order.
Keys are required and values may be optional or required. The parent validity
mask distinguishes a null map from an empty map. The reader preserves duplicate
keys for callers to validate. A key-only MAP can be skipped during projection.

The reader compares sibling validity and repeated boundaries at each shared ancestor.
Nested projections require whole row groups without sparse selection or block byte
tracking. The projection budget includes child slots, masks, offsets and byte payloads.
Schema paths and logical field paths are each limited to 32 levels below the root.

## Writing

`parquet.Writer` writes flat and nested format-version-1 Parquet files (`DataPageV1`) with zero capabilities,
so it works in memory, streamed across row groups, and on `wasm32`. Each `write_row_group` and
`finish` appends to a caller-supplied `Vec<u8>` while tracking exact cumulative file offsets; drain
and `clear()` the buffer between calls to stream large files with bounded memory, or call
`parquet.encode` for a single row group.

```blood
fn encode_orders() -> Vec<u8> fails { parquet.Writer.Error } {
    let schema: Vec<parquet.Field> = [
        parquet.Field { name: "id", column_type: .Int64 },
        parquet.Field { name: "region", column_type: .String, nullable: true },
        parquet.Field { name: "cents", column_type: .Decimal64 { precision: 12, scale: 2 } },
    ]
    let opts = parquet.Writer.Options { codec: .Zstd, page_crc: true }
    let w = parquet.Writer.new(schema, opts)?
    w.push_metadata("producer", .Some("orders"))?
    let cols: Vec<parquet.Column> = [
        parquet.Column { values: .Int64([1, 2, 3]) },
        parquet.Column { values: .String(["us", "", "eu"]), valid: .Some([true, false, true]) },
        parquet.Column { values: .Int64([1250, 0, 9900]) },
    ]
    let out: Vec<u8> = []
    w.write_row_group(cols, mut out)?
    w.finish(mut out)?
    out
}
```

### Nested fields

For nested data, use the same column vectors as the reader and describe the children
in `Field.children`. A LIST has one child named `element`. A MAP has two children
named `key` and `value`, with a required key. A STRUCT has at least one named
child. Set `nullable` independently at each level. The writer adds the repeated
groups for standard three-level LIST and MAP encoding. A null collection must
span zero entries. A null struct still has a placeholder in each child vector.
Use `ColumnType.Null` with an optional field, `Int32` placeholders and an
all-false validity mask for the logical `UNKNOWN` annotation.

Group codec and dictionary settings apply to descendant leaves unless overridden.
The writer builds one leaf's repetition and definition levels at a time.
Each page counts level events, while the row group counts top-level rows.
`ColumnType.physical_type()` returns `None` for groups.

### Writer capabilities and limits

- **Schema:** `REQUIRED` and `OPTIONAL` columns with unique non-empty names, optional `field_id`, per-column `codec` and `dictionary` overrides, file-level `key_value_metadata`, and `created_by` (default `"blood parquet"`).
- **Physical types:** `BOOLEAN`, `INT32`, `INT64`, `FLOAT`, `DOUBLE`, `BYTE_ARRAY`, `FIXED_LEN_BYTE_ARRAY(len)` (deprecated `INT96` is omitted).
- **Logical types:** `STRING`, `INTEGER` (`Int8`..`Int64`, `Uint8`..`Uint64`), `DATE`, `TIME` (`Millis`/`Micros`/`Nanos`, `utc`), `TIMESTAMP` (`Millis`/`Micros`/`Nanos`, `utc`), `DECIMAL` (`Decimal32`, `Decimal64`, `DecimalFixed` with `len` in `1..=1024`), `UUID`, `JSON`, `BSON`, plus unannotated `Binary` and `FixedBinary`. Emits both `LogicalType` and compatible `ConvertedType` annotations.
- **Encodings & pages:** `DataPageV1`, `PLAIN` (including LSB-first `BOOLEAN`), RLE/bit-packed hybrid definition levels, and `PLAIN` dictionary pages + `RLE_DICTIONARY` data pages (bit-exact float keying) with automatic fallback to `PLAIN` when a column chunk exceeds `max_dictionary_bytes` or `max_dictionary_entries`. Splits pages at `max_page_bytes` (capped at `MAX_PAGE_BYTES` and `MAX_PAGE_VALUES`). Optional IEEE CRC-32 (`page_crc`) over compressed page payloads.
- **Compression:** `Uncompressed`, `Snappy` (raw block via `pkg/snappy`), `Gzip` (`std.compress.gzip`), and `Zstd` (`std.compress.zstd`), reusing lazily allocated scratch buffers across pages.
- **Statistics:** emits `ColumnOrder.TYPE_ORDER`, `null_count`, and modern `min_value`/`max_value` (with `is_min_value_exact`/`is_max_value_exact`), including unsigned integer ordering, unsigned lexicographic byte ordering, signed big-endian two's-complement ordering for `DecimalFixed`, and IEEE-754 float handling (`NaN` skipped; `min` `+0.0 -> -0.0`, `max` `-0.0 -> +0.0`). Byte-array bounds longer than `max_statistics_bytes` are omitted rather than truncated.
- **Not yet in the writer:** bare `REPEATED` columns, `DataPageV2`, `DELTA_*`/`BYTE_STREAM_SPLIT` encodings, Bloom filters, `ColumnIndex`/`OffsetIndex`, modular encryption, and `LZ4`/`BROTLI`/`LZO`.

## Modules

- `thrift.blood` — `Error`, allocation bounds (`MAX_THRIFT_DEPTH`, `MAX_FOOTER_BYTES`, `MAX_PAGE_BYTES`, `MAX_RG_ROWS`, `MAX_PAGE_VALUES`, `MAX_LIST_LEN`), and TCompactProtocol cursor/decoder.
- `meta.blood` — Parquet Thrift metadata types (`FileMetaData`, `RowGroup`, `ColumnChunk`, `PageHeader`, `Statistics`, `LeafColumn`) and footer/page-header parsers.
- `schema.blood` and `reader/nested.blood` — logical fields, physical leaf paths and nested vector assembly from repetition and definition levels.
- `snappy.blood` — pure-Blood raw Snappy block decompressor (with 22x expansion-ratio guard) and page codec dispatch reusing `std.compress.zstd` and `std.compress.gzip`.
- `encoding.blood` — selection/null bitsets, RLE/Bit-Packed hybrid decoder, SWAR dictionary-code filter and sum kernels, and `DELTA_BINARY_PACKED` decoder.
- `reader.blood` — pure byte-slice reader (`read_metadata_slice`, `sum_column_slice`, `stats_column_slice`, `filter_sum_slice`), dictionary pushdown, late materialization, and row-group pruning.
- `writer.blood` (and `writer/{thrift,schema,nested,encode,stats,page}.blood`) — streaming and one-shot Parquet writer (`Writer`, `Writer.Options`, `Writer.Error`, `Field`, `ColumnType`, `TimeUnit`, `Column`, `Column.Values`, `encode`).

## Supported vs Missing (Reader)

| Area | Supported | Missing |
|---|---|---|
| Direction | Read (`[u8]` slices); see Writing above for `Writer` | Positioned file I/O (callers wrap `std.sys.Fs`) |
| Pages | V1 (`DataPage`) and V2 (`DataPageV2`) | External `file_path` chunks |
| Metadata | Thrift TCompactProtocol footer and page headers, `FileMetaData.column_orders` | Bloom filters, Parquet `ColumnIndex` / `OffsetIndex` |
| Repetition | `REQUIRED`, `OPTIONAL`, `REPEATED`, LIST, MAP and STRUCT vectors | Key-only MAPs, projection of individual nested leaves |
| Physical types | Projection over `BOOLEAN`, `INT32`, `INT64`, `FLOAT`, `DOUBLE`, `BYTE_ARRAY`, `FIXED_LEN_BYTE_ARRAY` (sums over `INT32`/`INT64` into `uint.I128`) | `INT96`, logical `DECIMAL` rescaling |
| Encodings | `PLAIN`, `PLAIN_DICTIONARY`, `RLE_DICTIONARY`, `RLE` booleans, `RLE` and legacy `BIT_PACKED` levels, `DELTA_BINARY_PACKED` (`INT32`/`INT64`), `DELTA_LENGTH_BYTE_ARRAY` | `DELTA_BYTE_ARRAY`, `BYTE_STREAM_SPLIT` |
| Compression | `UNCOMPRESSED`, `SNAPPY`, `ZSTD` (`std.compress.zstd`), `GZIP` (`std.compress.gzip`) | `LZ4`, `LZ4_RAW`, `BROTLI`, `LZO` |
| Statistics pruning | Row-group min/max pruning (requires `TYPE_DEFINED_ORDER` and modern `min_value`/`max_value`; signed integers, finite `DOUBLE` excluding `!=`, and lexicographic `BYTE_ARRAY`; skips unsigned integers and `DECIMAL`/`INTERVAL`/`UUID`; NaN-safe; prunes empty/all-null row groups) plus exported `stats_can_match` helper | Automatic per-page statistics pruning, unsigned min/max pruning |
| Integrity & security | Bounded Thrift nesting, footer/page/list/row-group size limits, expansion-ratio guard, duplicate-dictionary and signed-zero handling | Page CRC verification on read, modular encryption |
| Query API | Metadata inspection, projected row-group vectors, exact `sum`, exact `stats`, predicate `filter_sum` | Row iterator |
