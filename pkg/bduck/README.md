# bduck

bduck is an embedded analytical SQL engine written in Blood. It parses and executes a subset of DuckDB SQL, reads columnar data and stores its own databases. The core has no DuckDB or Python dependency. Use the upstream DuckDB CLI as an independent reference in the [comparison suite](../../tools/bduck-trust/README.md).

## Try it

For a standalone Blood app, start with the [sales report](../../examples/bduck/README.md). It includes a pinned package manifest, a lockfile and a test that reads back committed data.

```sh
blood build bduckcli.main -o /tmp/bduck
/tmp/bduck --header :memory: "SELECT i % 3 AS bucket, sum(i) AS total FROM range(10) t(i) GROUP BY bucket ORDER BY bucket"
```

The totals are 18, 12 and 15. To save a table, give the [CLI](../../apps/bduck/README.md) a file name in place of `:memory:`. Use a separate path for each database format.

In a Blood workspace add `Dep { name: "bduck", caps: [.Fs, .Scheduler] }`. The package declares the scheduler for parallel queries. Ordinary database calls need only a filesystem provider. A memory database can still access files if its provider allows it. For a private in-memory session without host file access, use `std.sys.Fs.Empty`.

```blood
provide { std.sys.Fs.Empty } {
    let db = bduck.Database.memory()
    let _ = db.query("CREATE TABLE sales(region VARCHAR, price DECIMAL(9,2))")?
    let _ = db.query_params("INSERT INTO sales VALUES (?, ?)", [.Text("West"), .Text("8.50")])?
    let result = db.query_params("SELECT sum(price) FROM sales WHERE region = ?", [.Text("West")])?
    assert result.rows == 1
    assert result.columns[0].values[0].format() == "8.50"
}
```

`query` executes a script and returns its last result. `query_params` accepts a single statement with bound values. Use trusted SQL and bind data separately. `Batch` stores named, typed columns, a row count and the count of changed rows. Empty results retain their schema. For row mapping and transactions through `sql.Db`, use [sql.duckdb](../sql/duckdb/README.md).

Prepare a reusable query with `let report = bduck.prepare("SELECT sum(price) FROM sales WHERE region = ?")?`. Run `report.query(db, [.Text("West")])?` to collect a batch or `report.query_batches(db, params, consume)?` to stream. For supported parallel reductions, use `report.query_parallel(db, params, threads)?`. Each call binds to its own database snapshot, schema and values. `report.parameter_types()` returns a hint per slot for unambiguous direct casts. Preparation accepts one `SELECT`, `WITH`, `VALUES`, `FROM`, `PIVOT` or `UNPIVOT` query with consecutive positional parameters. Use `query_params` for writes.

`SHOW TABLES` lists tables and temporary views in name order. Use `SHOW TABLES FROM main` for tables alone. `DESCRIBE main.orders`, `DESC orders` and `PRAGMA table_info('orders')` inspect types, nullability, keys and defaults in column order. Native defaults show the converted value, so an expression like `18 + 1` appears as `19`. These statements read catalog metadata or a temporary view's Parquet footer.

## Ordering defaults

Use `db.query("SET default_order = 'DESC'; SET default_null_order = 'NULLS FIRST'")?` to change omitted ordering clauses on a database handle. Explicit `ASC`, `DESC` and `NULLS FIRST` or `NULLS LAST` clauses take precedence. The initial settings are ascending order with NULLs last. The `SQLite` and `Postgres` presets switch NULL placement with sort direction.

Use `SET SESSION` for a per-setting override and `RESET SESSION default_order` to remove it. Unqualified and `GLOBAL` settings belong to this handle. They survive rollback and are not saved to disk. A Blood prepared query resolves omitted ordering clauses each time it binds to a database. DuckDB's SQL `PREPARE` fixes the defaults during preparation.

## Temporary scalar macros

A session can name a scalar expression and reuse it in queries or writes.

```sql
CREATE TEMP MACRO gross(price, rate := 0.05) AS price * (1 + rate);
SELECT gross(20), gross(20, rate := 0.10);
DROP MACRO gross;
```

Use `CREATE OR REPLACE TEMP MACRO` to update a definition. Prepared queries see the current definition when executed. Definitions belong to one open database handle. Create or drop them outside transactions. Recursive, typed, overloaded and table macros are unsupported. A body cannot contain an aggregate, window or subquery.

## Files and Arrow

Use `EXCLUDE`, `REPLACE` and `RENAME` in that order to edit a projection. For example, `SELECT * EXCLUDE (notes) REPLACE (price * 2 AS price) RENAME (sku AS id) FROM read_parquet(?)` keeps the original column order. On a single local Parquet source, both ordinary and streaming queries can skip excluded columns. Columns referenced by filters, sort keys or replacement expressions still need to be read.

Use `COLUMNS(*)` or a regular expression to apply one expression to several columns. For example, `SELECT max(COLUMNS('^cost_(.*)')) AS "peak_\1" FROM costs` produces one maximum per matching column. A numbered capture supplies part of each output name, and `\0` supplies the entire original name. In `WHERE`, every matching column must pass the predicate. In `ORDER BY`, matches become successive sort keys in source order. The selector must match at least one column. Lambda selectors are unsupported.

```sql
CREATE TABLE orders AS
    SELECT id, amount::DECIMAL(15,2) AS amount
    FROM read_csv('orders.csv', all_varchar = true);
COPY orders TO 'orders.parquet' (FORMAT PARQUET);
SELECT sum(amount) FROM read_parquet('orders.parquet') WHERE amount > 10;
COPY (SELECT * FROM orders ORDER BY id) TO 'orders.arrow' (FORMAT ARROW);
```

* CSV input expects a header by default. Use `read_csv('sales.txt', skip=1, header=false, delim='|', names=['sku','units'], nullstr=['NA','-'])` to skip a preamble line, set the column names and replace the default NULL marker. Choose one delimiter byte or `\t`. Explicit NULL markers also match quoted fields unless `allow_quoted_nulls=false`. Without custom markers, plain empty fields are NULL and quoted empty fields are empty strings.
* Declare names and types together with `columns={'sku':'VARCHAR','units':'INTEGER'}`. Use `types={'sku':'VARCHAR'}` or `types=['VARCHAR','INTEGER']` to override selected fields by name or position. `dtypes` and `column_types` are aliases. A scan with types for every selected field skips inference. Set identifier columns to `VARCHAR` to preserve leading zeros.
* `read_csv` and `read_csv_auto` accept a local file, a pattern or a list such as `['east/*.csv','west/*.csv']`. Later files must contain every name from the first header. Fields align by name and extra fields are ignored. Type inference spans the selected fields across files. When later files reorder text and numeric fields, bduck can widen a field to text where DuckDB rejects the input. A count without a filter or an `all_varchar` scan can skip that pass. Eligible integer aggregates combine inference and execution in one pass. If a later record widens a column, the engine discards the partial sums and uses the inferred types. Use `query_batches` or simple reductions to avoid collecting all rows. Materialized results, individual records and `COPY FROM` remain subject to size limits. Use `all_varchar = true` to preserve leading zeros before casting.
* `COPY orders TO 'orders.parquet' (COMPRESSION ZSTD, ROW_GROUP_SIZE 8192)` writes a compressed file. Choose `SNAPPY` (default), `ZSTD`, `GZIP` or `UNCOMPRESSED`. The default group size is 122,880 rows. The writer flushes the page that reaches the requested size, so a group can contain up to 2,047 extra rows. A group can close early to stay within size limits.
* CSV, JSON, Parquet and Arrow exports consume result batches and publish the file only after the query and all writes succeed. Arrow keeps its footer index and dictionary state until the last batch. Streaming queries can produce files larger than the materialized batch limit. A plan that needs the entire input still has to fit its execution budget.
* [Parquet](../parquet/README.md) reads top-level scalars, LIST, STRUCT and MAP fields. A selected nested field reads all its children for each requested row group. NULL containers, empty lists, NULL elements and absent structs remain distinct. Use `parquet.find_field` for field indices passed to `Batch.read_parquet_with` and `bduck.remote.File.read`. A selected MAP requires both key and value fields. The writer accepts flat and nested columns. Untyped NULL leaves retain the Parquet `UNKNOWN` annotation. The engine reads the footer, filters row groups using available scalar statistics and requests the column chunks it needs. A count from metadata can succeed without inspecting data pages. Unannotated `BYTE_ARRAY` columns read as `BLOB`. Use `read_parquet(?, binary_as_string=true)` to read them as UTF-8 text. The decoder validates strings as it reads them. Explicit annotations such as BSON keep their original interpretation.
* Use `read_parquet(['east.parquet', 'west.parquet'], union_by_name = true, filename = true)` to scan an ordered list of up to 4,096 local files. A bound list also works. Repeated paths repeat their rows. By default the first file supplies the schema and subsequent files match selected columns by name. With `union_by_name`, all headers contribute and missing columns produce NULL. Shared fields must convert to a common type.
* Select `filename` explicitly to see the source path when no physical column has that name. Set `filename = true` to include it in `*`, or name it with `filename = 'source_path'`. All files must exist when scanning starts. The reader checks each footer and rechecks file identity before reading data pages. Simple batch projections and eligible reductions can cross files without collecting the input rows.
* `read_parquet('lake/zone=*/part-?.parquet')` expands local patterns before Hive detection. Each pattern in a list expands separately. Use `*`, `?`, `[a-z]`, `[!0-9]` or one `**` directory to include nested folders. Bound paths also expand. A literal filename containing wildcard characters is used only if a pattern finds no matches.
* `SELECT file FROM glob('lake/**/*.parquet') WHERE file NOT GLOB '*archive*'` lists matching regular files. A missing match returns no rows from `glob` and an error from `read_parquet`. Directory walks skip symlinks in listings and allow 64 levels below the fixed prefix, 16,384 listings, 1,048,576 inspected entries and 4,096 matches.
* Direct Parquet scans discover matching `key=value` directories, decode escaped values and infer integers, dates and timestamps. Partition columns replace same-named physical fields. Simple partition predicates can skip data pages after footer checks. Use `hive_types_autocast = false` for text or `hive_partitioning = false` to read only physical fields. Temporary views and parallel scans require partition discovery to be off for partitioned paths.
* Use `db.query_params("CREATE TEMP VIEW sales AS SELECT * FROM read_parquet(?)", [.Text(path)])?` to name a local file for this session. Queries reopen it through the caller's filesystem. Keep the file stable during reads. If its identity or metadata changes, use `DROP VIEW sales` and create the view again. Create and drop views outside transactions. Checkpoints and exports of the database omit them.
* `read_arrow` accepts Arrow IPC files and streams. For a local IPC file, eligible projections and serial aggregates use the footer to read one record batch at a time. The footer, dictionaries, aggregate state and each decoded record still need to fit in memory. IPC streams and plans that need a full input use the materialized reader. Use `Database.register` for an Arrow record batch or `register_ipc` for bytes. Both can replace an unconstrained table. `Batch.to_arrow` returns a record batch.
* `BLOB` uses `Value.Blob(Vec<u8>)` and compares bytes in unsigned lexicographic order. Native storage and Arrow export use `Binary`. Arrow input also accepts `LargeBinary`. Parquet export uses unannotated `BYTE_ARRAY`. Older native readers reject tables containing binary fields. DuckDB checkpoints and WALs preserve arbitrary bytes. Only VARCHAR values require valid UTF-8.
* Native storage preserves `VARCHAR COLLATE NOCASE` in `LargeUtf8` fields with the `bduck.nocase` extension, including struct fields and list and array elements. Earlier native readers reject these fields. DuckDB checkpoints and WALs preserve the collation of scalar columns. Standard Arrow, CSV and Parquet exports reject collated fields to avoid losing their comparison rules.
* Arrow and native storage preserve `HUGEINT` and `UHUGEINT` using the `bduck.hugeint` and `bduck.uhugeint` extensions. Each stores 16 little-endian bytes, with two’s complement for signed values. Readers without these extensions see binary data. Parquet export follows DuckDB 2.0.1 and writes these integers as `DOUBLE`, which can lose precision. Use Arrow, a DuckDB checkpoint or an explicit cast to `VARCHAR` to preserve every digit.
* `COPY TO` creates a new CSV, JSON, Parquet, Arrow or DuckDB file. It refuses to overwrite an existing path. A database rollback does not undo an exported file.
* [Delta Lake](scan/delta.md) and [Iceberg](scan/iceberg.md) scans read supported local Parquet snapshots, including partitioned tables. Delta reads typed partition values from the transaction log and accepts a pinned version. If older log entries have been removed, it can start from a classic single-file checkpoint. Iceberg applies supported position and equality deletes, accepts one partition spec and requires all data columns in the Parquet files. Both scan every live data file. Keep directories stable during a scan.
* [bduck.remote](remote/README.md) uses a caller-provided HTTP client for ranged reads from a trusted URL. It supports presigned URLs. Run `file.query("SELECT sum(amount) FROM data WHERE amount >= ?", [.Int(8)])?` to request only matching groups and required columns from the open object. The application chooses the URL. For other transports use `bduck.query_parquet_with`.

Use `db.append("sales", move batch)?` to insert an owned `bduck.Batch` into an existing native table and get the inserted row count. Pass a third argument such as `["region", "amount"]` to select target columns in input order. SQL casts and defaults apply. The write is atomic.

```sql
COPY sales (region, amount) FROM 'orders.csv' (FORMAT CSV, HEADER true);
COPY sales FROM 'orders.parquet' (FORMAT PARQUET);
COPY sales FROM 'orders.json' (FORMAT JSON, ARRAY true);
```

`COPY FROM` accepts a bound path. JSON uses field names, while CSV and Parquet use column positions. Specify `HEADER false` for headerless CSV containing only text. A quoted empty CSV field remains an empty string. Imports materialize within the batch and file limits.

## JSON

A `JSON` column stores validated text as `Value.Text` with `Type.Json`.
A cast from VARCHAR keeps the original whitespace, member order and duplicate
keys. Equality compares the stored text. Use `json(text)` to remove insignificant
whitespace. An object lookup returns the first key with the requested spelling.

```sql
CREATE TABLE events(id INTEGER, doc JSON);
INSERT INTO events VALUES (1, '{"tags":["sale",null]}'), (2, '{}');
SELECT id, doc ->> '$.tags[0]' AS tag, json_exists(doc, '$.tags[1]') AS has_second
FROM events ORDER BY id;
```

JSON arrays start at zero. `->` and `json_extract` return JSON. A missing path
returns SQL NULL. A present JSON null remains a JSON document with the text
`null`. Both produce SQL NULL with `->>` or `json_extract_string`. Parenthesize
an arrow expression before comparing it to another value. Paths accept
JSON Pointer, object names, quoted JSONPath keys, array indices, wildcards
and lists of paths. Recursive descent and filters are unsupported.

Use `json_contains(doc, needle)` to search a document and its descendants
for a JSON value. Both arguments accept JSON or JSON text. For example,
`json_contains('[{"paid":true,"id":7}]', '{"paid":true}')` returns true.
Object keys must match at the same level. Array membership ignores order
and allows repeated matches. Integer and floating tokens are distinct.

`json_pretty(doc)` returns VARCHAR with four spaces of indentation per
level. It also accepts lists, structs and maps. The engine checks the
formatted size against the materialization limit.

Use `json_merge_patch(doc, patch, ...)` to apply two or more JSON or VARCHAR
arguments from left to right. For example, the following update replaces
the tags array and removes the `draft` member.

```sql
UPDATE events SET doc = json_merge_patch(doc, '{"tags":["paid"],"draft":null}')
WHERE id = 1;
```

When both documents are objects, nested objects merge recursively. Untouched
members keep their order, followed by the patched members in patch order.
Otherwise the next document replaces the current one. SQL NULL clears the
current document. A later argument can supply a new one. A final JSON
`'null'` returns a JSON document, while a final SQL NULL returns SQL NULL.

`json_group_array(value)` collects values in input order.
`json_group_object(key, value)` retains repeated keys and rejects SQL NULL keys.
Both return SQL NULL for an empty input and write null values as JSON `null`.
VARCHAR values become JSON strings. Cast a document to JSON to embed it.
Both support `OVER` with frame ordering. Aggregate argument ordering,
`DISTINCT` and `FILTER` are unsupported, including in window calls.

Use `json_structure(doc)` to inspect a document and `json_group_structure(doc)`
to merge the shapes of the documents in a group. Both return JSON. Arrays
describe one shared element type. Object keys retain first-seen order.
Incompatible members become `"JSON"`, and date-like strings remain
`"VARCHAR"`. The scalar function parses VARCHAR input. For the aggregate,
use `json_group_structure(raw_text::JSON)` to inspect documents stored as
strings. The aggregate returns SQL NULL for no rows and `"NULL"` for a
nonempty group of nulls. It uses the bounded JSON array accumulator and
rejects `OVER`, `DISTINCT`, `FILTER` and argument ordering. Structure
inference shares the file reader's limit of 65,536 schema nodes.

Use `read_json(path)` or `read_json_auto(path)` for local files.
A single array supplies one record per element. `read_ndjson(path)` expects
one document per line. The reader infers a shared schema, fills missing
fields with SQL NULL and retains incompatible values as JSON.
The `format` argument accepts `auto`, `array`, `newline_delimited` and
`unstructured`. Input records are limited to 16 MiB each and the inferred
schema to 65,536 nodes. Offset-bearing timestamps remain strings.
Use `read_ndjson`, `read_ndjson_auto` or `format='newline_delimited'` for
bounded scans. The first pass infers the schema and checks every record
on one open file. Projections and eligible serial aggregates consume
batches on the second pass. Cancelling a batch consumer stops that pass.
Automatic detection, arrays and unstructured input still materialize
the file. The reader requires strict JSON. DuckDB also
accepts some extensions, including trailing commas and non-finite numbers.

```sql
COPY events TO 'events.ndjson';
COPY events TO 'events.json' (FORMAT JSON, ARRAY true);
SELECT * FROM read_json('events.json');
```

Native snapshots and Arrow IPC preserve the JSON tag and original text.
Parquet uses the JSON annotation. DuckDB checkpoints preserve JSON
columns, including nested values. Scalar JSON edits also round-trip through the DuckDB WAL. The [Blood adapter](../sql/duckdb/README.md) can bind and decode
a `std.json.Value` with `sql.duckdb.Json`.

## Lists and fixed arrays

Use `INTEGER[]` for a list and `INTEGER[3]` for an array of exactly three elements. Elements can themselves be lists or arrays. A NULL list, an empty list and a one-element list containing NULL are distinct.

```sql
CREATE TABLE samples(id INTEGER, prices DECIMAL(9,2)[], point INTEGER[2]);
INSERT INTO samples VALUES
    (1, [1.25, NULL, 3.50], array_value(4, 5)),
    (2, [], array_value(6, 7)),
    (3, NULL, array_value(8, 9));
SELECT id, prices[-1], list_count(prices), point[1]
FROM samples ORDER BY id;
```

Positive indexes start at one. Negative indexes count from the end. An index of zero or a missing element returns NULL. Slice endpoints are inclusive. Use `prices[1:2]` for the first two elements and `prices[::-1]` to reverse the list. `array_length` includes NULL elements and `list_count` counts only non-NULL elements.

Reduce a single list with `list_aggregate([3, NULL, 7], 'sum')` or `list_sum([3, NULL, 7])`. Both return 10. Use `list_avg`, `list_median` or `list_stddev_samp` for numeric summaries. The aggregate name must be constant. `array_to_string(['red', NULL, 'blue'], ', ')` skips NULL elements and returns `red, blue`.

Use `list_distinct` or `array_distinct` to remove NULL elements and duplicates. These functions return a variable-length list. Use `list_unique` or `array_unique` to count those elements as a UBIGINT. An empty input returns an empty list or zero. A NULL input returns NULL. Element order can differ across engines.

Use `list_inner_product` (also `list_dot_product`), `list_negative_inner_product` (also `list_negative_dot_product`), `list_distance`, `list_cosine_similarity` and `list_cosine_distance` with equal-length numeric lists or arrays. The operators `<->` and `<=>` compute Euclidean distance and cosine distance, respectively. For example, `SELECT [1,0] <-> [4,4]` returns `5.0`.

The corresponding `array_` functions require equal fixed lengths and at least one `FLOAT` or `DOUBLE` array. `array_cross_product` also accepts three-element numeric lists and returns a fixed array of length three. Arithmetic uses `DOUBLE` by default. A `FLOAT` input selects single precision unless the other input uses `DOUBLE`.

A NULL container produces NULL. NULL elements and unequal dimensions raise errors. Two empty lists give zero for dot product and Euclidean distance, and NULL for both cosine functions. A nonempty zero vector or a non-finite element gives NaN for cosine.

Use `list(price ORDER BY id)` or `array_agg(price ORDER BY id)` to collect values in order, including NULLs. The aggregate returns NULL for an empty group. `UNNEST` expands a single level. In the select list, shorter inputs are padded with NULLs and an empty or NULL input alone emits no rows.

In `FROM`, `UNNEST` takes one list or array expression. It can reference earlier inputs in a cross, inner or left join. The `LATERAL` keyword is optional. `WITH ORDINALITY` numbers elements from one within each input list, before filtering. A left join keeps a row with NULL element and position when the list is empty or NULL, or when no element passes `ON`.

```sql
SELECT t.id, u.item, u.position
FROM (VALUES (1, [4, 8]), (2, [])) t(id, items)
LEFT JOIN UNNEST(t.items) WITH ORDINALITY AS u(item, position) ON u.item > 5
ORDER BY t.id, u.position;
```

Recursive expansion and lateral `UNNEST` over deferred correlated tables are unsupported.

For a typed Blood parameter, declare the element type once and pass owned values to `ListValue.new`. The constructor checks the element type, decimal precision and fixed length. Use `Value.Null` for a missing container.

```blood
let pair = bduck.ListType.new(.Integer, .None, .Some(2))?
let point = bduck.ListValue.new(pair, [.Int(4), .Int(5)])?
let result = db.query_params("SELECT ?[2]", [.List(move point)])?
```

Native tables retain list types and dimensions through checkpoint and reopen. Arrow exports use List and FixedSizeList. Imports also accept LargeList. Nested tables decode Arrow buffers during validation and read. Flat tables keep their existing layout. Native list defaults use a checked, single-cell Arrow stream capped at 64 MiB. Older readers reject tables with nested fields. Parquet export stores LIST and ARRAY as standard variable-length LIST. Array lengths in the schema are lost. DuckDB storage 69 preserves LIST and fixed ARRAY dimensions.

Use `list_transform`, `list_filter` and `list_reduce` with a lambda to process a list or fixed array. An optional last parameter receives the one-based position. A lambda can read surrounding columns, bound parameters and outer lambda values. Its own parameters take precedence over unqualified outer names.

```sql
SELECT list_transform([10,20], lambda x,i: x+i),
       list_filter([1,NULL,3], lambda x: x>1),
       list_reduce([1,2,3], lambda acc,x: acc+x, 0);
```

These return `[11, 22]`, `[3]` and `6`. A NULL list yields NULL. Reducing an empty list requires an initial value. Subqueries inside a lambda, lambdas in `CHECK` constraints and the legacy arrow form are unsupported.

## Named structs

A `STRUCT` combines named fields of different types in one value. The field order follows the declaration. SQL lookup ignores ASCII case. The field names retain their original spelling. A NULL struct and a struct whose fields are all NULL are distinct.

```sql
CREATE TABLE parcels(id INTEGER, destination STRUCT(city VARCHAR, stops INTEGER[]));
INSERT INTO parcels VALUES
    (1, {'city': 'Oslo', 'stops': [7, 9]}),
    (2, struct_pack(city := 'Bergen', stops := [])),
    (3, NULL);
SELECT id, destination.city, destination['stops'][1]
FROM parcels ORDER BY id;
```

Use `destination.*` to project the fields, or select a table alias to return the whole row as a struct. Bind a struct by passing `StructField` declarations to `StructType.new` and the corresponding values in order to `StructValue.new`. The typed SQL adapter uses [`sql.duckdb.Struct`](../sql/duckdb/README.md#structs).

A text cast can use field names or positions. For example, `CAST('{id:7, stops:[2,4]}' AS STRUCT(id INTEGER, stops INTEGER[]))` and `CAST('(7,[2,4])' AS STRUCT(id INTEGER, stops INTEGER[]))` return the same value. Text keys must match the declared spelling. Missing fields become NULL. With `TRY_CAST`, a failed child conversion becomes NULL and valid siblings are kept. A malformed outer container makes the whole result NULL.

Native databases and Arrow preserve named fields, nested lists, decimal precision and NULL values. Parquet export stores the field names in order and preserves the parent validity mask independently of the child values.

## Maps

A `MAP` stores key-value pairs in insertion order. The keys share a type and must be unique and non-NULL. Values share a second type and can be NULL. Use `map_keys`, `map_values` or `map_entries` to read them in order. `cardinality` counts the entries.

```sql
CREATE TABLE settings(labels MAP(VARCHAR, VARCHAR));
INSERT INTO settings VALUES (map(['region', 'owner'], ['west', NULL]));
SELECT labels['region'], map_contains(labels, 'owner'),
       map_extract(labels, 'owner'), map_extract(labels, 'missing')
FROM settings;
```

The query returns `west`, `true`, `[NULL]` and `[]`. Bracket lookup and `map_extract_value` return NULL for both a missing key and an entry with a NULL value. `map_extract` and `element_at` distinguish the cases by returning a list.

Use `MapType.new` and `MapValue.new` to bind a typed map, including one with no entries. Native storage and Arrow preserve entry order, key and value types, and the difference between a NULL map and an empty map. Parquet input and output require key and value fields. Export rejects keys containing 128-bit integers because converting them to `DOUBLE` could make distinct keys equal. DuckDB storage 69 preserves MAP columns.

## Opening databases

For a writable database use `Database.open("sales.bduck")`. A path ending in `.duckdb` opens an existing upstream file read-only. All other paths open or create a **BDUCK v2** database. Each handle sees a stable snapshot. `BEGIN`, `COMMIT` and `ROLLBACK` group changes within a writable handle. Earlier autocommits survive an error in a script.

`CREATE TABLE` accepts `NOT NULL` on a column and `PRIMARY KEY` or `UNIQUE` on a column or list of columns. A table may have one primary key and every part must be non-null. A unique key permits repeated tuples if any part is null. Constraint labels are accepted and discarded. Use `item INT REFERENCES products(id)` or a table constraint such as `FOREIGN KEY(tenant, item) REFERENCES products(tenant, id)`. Omitting the referenced columns selects the primary key.

A foreign key references an entire primary or unique key in declaration order. Types must match, including decimal precision and scale. Any NULL component exempts a row. Checks run on each statement and again during recovery. A missing parent or removal of a referenced key raises `Error.ForeignKeyViolation`. Drop dependent tables before dropping the parent. Self-references, nested keys, referential actions and adding foreign keys with `ALTER TABLE` are unsupported.

```sql
CREATE TABLE items(
    tenant INT, id BIGINT, label VARCHAR DEFAULT 'new' NOT NULL, sku VARCHAR,
    PRIMARY KEY (tenant, id), UNIQUE (tenant, sku), CHECK (id > 0)
);
INSERT INTO items (tenant, id) VALUES (1, 10);
INSERT INTO items VALUES (1, 11, DEFAULT, 'a');
UPDATE items SET label = DEFAULT WHERE id = 11;
```

A column or table `CHECK` can compare unqualified columns of the same row. False raises `Error.CheckViolation`. NULL passes, so add `NOT NULL` separately when a value is required. The native journal stores each expression in up to 16 KiB of normalized SQL and verifies its column references and rows on recovery. Use comparisons, arithmetic, casts, `CASE`, `IN`, `BETWEEN` and selected scalar functions such as `abs`, `length`, `lower` and `coalesce`. Parameters, subqueries, aggregates, windows, string concatenation and volatile functions are unsupported. Renames update column references. Dropping a column removes checks that reference only that column and fails if a check also references another column. Adding a check requires a new table.

`ALTER TABLE` supports one change per statement. Use `ADD COLUMN`, `DROP COLUMN`, `RENAME COLUMN … TO` or `RENAME TO` inside or outside a transaction. Added columns fill existing rows with the declared default or NULL. They can carry `NOT NULL` or `UNIQUE`. Use `ALTER COLUMN … SET DEFAULT` or `DROP DEFAULT` to change future substitutions, and `SET NOT NULL` or `DROP NOT NULL` to change nullability. Use `ALTER TABLE sales ALTER COLUMN amount TYPE DECIMAL(18,2) USING amount / 100.0` to convert existing rows with a scalar expression. The expression sees the original row and cannot use parameters. Dependent key and check constraints can prevent type changes. The engine converts a stored default separately during `ALTER`, so an incompatible default can fail earlier than in DuckDB. Changes preserve row IDs and check all existing rows. Adding a primary key, removing its null restriction, and dropping the last column or a column at or before a key column are unsupported.

`DEFAULT` accepts deterministic scalar expressions, including casts, arithmetic and built-in scalar functions. The engine evaluates and converts the expression when the default is declared. An invalid constant can therefore fail earlier than in DuckDB. Columns, parameters, subqueries, aggregates, windows, sequences and time-dependent defaults are unsupported. The native catalog stores the resulting constant and checks its type on recovery.

An omitted column receives its default, including in `INSERT BY NAME`. Use `INSERT INTO t DEFAULT VALUES` for one row of defaults. In a direct `VALUES` list or `UPDATE SET` assignment, `DEFAULT` must occupy the whole expression. A column without a default receives NULL. An explicit NULL stays NULL. Constraints apply after these substitutions.

Use `INSERT OR IGNORE` or `ON CONFLICT DO NOTHING` to skip rows that collide with a primary or unique key. To update an existing row, name the key and refer to incoming values through `excluded`. The key list is optional when there is only one key.

```sql
INSERT INTO items(tenant, id, label) VALUES (1, 11, 'shipped')
ON CONFLICT (tenant, id) DO UPDATE SET label = excluded.label
WHERE items.label = 'new' RETURNING id, label;
```

`INSERT OR REPLACE` requires exactly one primary or unique key. On a match it updates only the supplied non-key columns. Omitted columns keep their stored values. Explicit `DEFAULT` resets a column, and `DEFAULT VALUES` supplies every column. A table consisting of a single key column skips matching rows.

With `BY NAME`, supply every target key column. Only supplied columns are visible through `excluded`. The first candidate for each matching key participates. Updates with `RETURNING` or a key assignment receive fresh row IDs. Partial index predicates and `ON CONSTRAINT` are unsupported.

Use `UPDATE items AS t SET label = s.label FROM incoming AS s WHERE t.id = s.id` to update from other tables or derived queries. `DELETE FROM items AS t USING obsolete AS s WHERE t.id = s.id` removes each matched target once. `RETURNING` exposes target columns. A duplicate match can make the chosen update depend on join order. Use a unique join key for a deterministic result.

Use `MERGE INTO` to apply the first applicable action per match, or to handle rows present on just one side. The source can be a table, a query or a `VALUES` clause. Use `ON` for a join condition or `USING (key)` for common key columns.

```sql
MERGE INTO items AS t
USING (VALUES (1, 11, 'sent'), (1, 12, 'new')) AS s(tenant, id, label)
ON t.tenant = s.tenant AND t.id = s.id
WHEN MATCHED THEN UPDATE SET label = s.label
WHEN NOT MATCHED THEN INSERT (tenant, id, label) VALUES (s.tenant, s.id, s.label)
RETURNING merge_action, tenant, id, label;
```

`WHEN NOT MATCHED BY SOURCE` can update or delete target rows without a source match. `DO NOTHING` skips a row. Multiple source matches can depend on join order, so use a unique source key when the selected row matters. Different actions on the same target row and `THEN ERROR` are unsupported.

Each write checks the entire proposed table before publication. A violation rejects the statement and leaves earlier changes in place. Duplicate keys raise `Error.UniqueViolation` and missing required values raise `Error.NotNullViolation`. Open and refresh validate stored rows in new or changed constrained tables. For a single-column primary key on a signed integer through BIGINT, unsigned integer through UINTEGER, plain VARCHAR or BLOB, validation retains the sorted row order in memory. It costs four bytes per row plus the vector header. A direct equality with a matching literal or bound parameter can use binary search on loaded and flat stored tables. The order is rebuilt on open and when a table changes. Composite keys and NOCASE comparisons keep the scan path. `CREATE TABLE AS` copies data without constraints.

The journal tags constrained tables, including those with defaults. Readers that predate constraints reject journals containing any tagged entry. Readers that recognize keys reject tables with a default or check they cannot decode. After dropping all constrained tables, run `CHECKPOINT` to remove their history before using an older reader.


Native tables can store integer columns in narrower physical slots when the non-NULL values fit and the encoding saves space. The `bduck.integer` Arrow extension on FixedSizeBinary records the declared integer type. SQL and standard Arrow exports keep the original type and width. The reader accepts both native layouts. Older binaries reject files that use the extension.

Native decimal columns store their signed coefficients in the smallest of 1, 2, 4 or 8 bytes that holds every non-null value. The `bduck.decimal` Arrow extension uses little-endian `FixedSizeBinary` slots and records the declared precision and scale as `decimal(p,s)` in the extension metadata. Wider coefficients use `Decimal128`. Readers without the extension reject tables with compact decimals. Arrow exports always use `Decimal128`.

`db.begin(.ReadOnly)` and `BEGIN TRANSACTION READ ONLY` start a read-only transaction on the current snapshot, including an upstream checkpoint. The engine rejects changes to tables and Arrow registrations until commit or rollback. Read-only mode still allows file scans and exports through the supplied filesystem provider.

Use `db.refresh()` outside a transaction to see commits by other writers to a native database. Refresh preserves execution options and leaves the old snapshot intact on error. It never creates a missing file. If the file identity and every byte of the previous snapshot still match, refresh validates only the appended journal records and reuses the unchanged table layouts. A changed prefix or replacement file requires full recovery.

Explicit native transactions use snapshot isolation at table granularity. If two transactions write different tables, both can commit. The later writer sees the combined snapshot after commit. A committed write to the same table name conflicts, even if it affected different rows or dropped and recreated the table. Reads alone do not conflict, so transactions that read the same data and update different tables can both succeed.

An autocommitted `INSERT`, `UPDATE`, `DELETE` or `TRUNCATE` can merge intervening commits if its target and all native input tables are unchanged. For example, `INSERT INTO dst SELECT * FROM src` conflicts with writes to either `src` or `dst`. The check includes nested queries and CTE names. A successful merge advances the handle to the combined snapshot. Autocommitted schema changes, Arrow registrations, writes that read files or temporary views, and checkpoints require a current snapshot. A file replacement, including a checkpoint by another handle, requires a refresh or reopen before writing.

A base table exposes a hidden `BIGINT` column named `rowid`. Select it explicitly or use it in a predicate. `SELECT *` omits it. A physical column of the same name takes precedence. Use a separate application key for durable identity. Inserts in a transaction have temporary IDs until commit. The native journal keeps gaps from deleted rows through checkpoint and reopen. DuckDB can renumber rows during physical reorganization. Exports and newly created tables start their own sequences.

The journal starts with a checkpoint and appends checksummed transactions containing changed Arrow IPC tables, view definitions and dropped names. A transaction that only appends to an existing table through plain `INSERT`, `COPY FROM` or `Database.append` can store just the new rows when that record is smaller. Mixed edits and checkpoints store complete tables. Each append records the prior row count. Recovery checks schemas and constraints. For an unconstrained flat table, the reader usually keeps the original Arrow batches and scans each with its own integer widths and dictionaries. Nested and constrained tables, and tables whose batch metadata exceeds the budget, use a reconstructed snapshot. Refreshing a snapshot with reconstructed tables requires a full reread. Readers predating append records reject those journals. `CHECKPOINT` folds the new rows into complete tables.

Open validates the journal and the visible table layouts. For a top-level VARCHAR or JSON column in a flat table with repeated values, the writer can store a dictionary of up to 65,536 strings and 8 MiB of text with one- or two-byte indexes. It uses this encoding only when the estimated size including IPC overhead is smaller. Readers check every index, validate every JSON dictionary entry and count expanded text against the payload limit. Tables with nested columns keep plain text and JSON columns. Files containing dictionary columns require a reader with this support. Existing plain columns and public Arrow exports keep their original encoding. A query loads the columns it needs. Recovery ignores a torn final append, which the next writer truncates. `CHECKPOINT` rewrites the committed snapshot outside a transaction. File creation uses hard links. Writers require one link to the database and coordinate through a sibling lock file. Keep the lock file in place. After a stale-writer conflict, roll back any active transaction and refresh or reopen.

Commits request an ordered flush of the body and a stable flush of the commit marker. Creation and checkpoint replacement also sync the parent directory. Durability depends on the operating system, filesystem and device. Errors before publication leave an explicit transaction active. An uncertain commit ends the transaction and blocks further writes on the handle. Reopen and check the committed state before retrying.

The file limit is 256 MiB. Decoded value slots, text and binary payloads are limited to 512 MiB per materialized batch and across the native catalog. The catalog limit also includes row ID and constraint metadata. These limits exclude other working memory. There is no row-level concurrent update or automatic refresh.

To read an existing **DuckDB** database, checkpoint it and close its writer first. `Database.open_duckdb(path)` opens the main schema read-only regardless of the file extension. Column data are checked when queried. To import individual tables into a writable session, use the following SQL.

```sql
SELECT * FROM duckdb_file_columns('sales.duckdb');
SELECT count(*) FROM read_duckdb('sales.duckdb', 'orders');
```

Eligible aggregates and unordered projections through `Database.query_batches` decode one projected row group at a time from `read_duckdb(path, table)`, an open DuckDB checkpoint or a read-only attachment. `Database.query_parallel` can also reduce integer expressions on checkpoint tables in these snapshots. Persisted deletions are applied before filtering, offsets and aggregation. A result can span more rows than fit in one batch. Each decoded group and the accumulated aggregate state must still fit their budgets. A consumer that returns false stops the scan before the next group.

For a trusted, closed local file larger than 256 MiB, use `read_duckdb('sales.duckdb', 'orders', immutable = true)` or `duckdb_file_columns('sales.duckdb', immutable = true)` with SystemFs on macOS or Linux. The literal option maps a single-link file of up to 64 GiB for the query. Metadata, decompression and result limits still apply. The default file reads, byte APIs and WAL operations keep their existing limits.

Keep the file and its directory unchanged for the entire mapped query. The reader checks the file, obtains a shared lock and rejects a WAL sidecar. Locks are advisory. **A writer that ignores the lock and truncates the file can crash a process reading mapped pages.**

The reader targets unencrypted DuckDB checkpoints with storage versions 64 through 69. Tests include files from DuckDB 1.4.4, 1.5.2 and 2.0.1. It supports ordinary main-schema tables with selected numeric, decimal, temporal and string encodings, including Roaring-compressed BOOLEAN values and null masks. FLOAT and DOUBLE scans decode ALP and ALPRD, including raw vectors inside compressed segments. Storage 69 also supports LIST, named STRUCT, MAP and fixed ARRAY columns up to 64 levels and 65,536 descendants per column, including uncompressed, RLE and bit-packed list offsets. ARRAY widths range from 1 to 100,000. A MAP counts as a list and an entry struct for nesting limits. WAL changes targeting tables with nested columns remain unsupported. Storage 69 scans apply persisted deletions and preserve the physical `rowid` of each surviving row. Non-contiguous row groups and deletion vectors from older storage versions are unsupported. Some upgraded files with mixed layouts may be rejected. Checkpoint readers reject WAL sidecars and unsupported catalog entries or compression. Keep the source file unchanged. `Database.open` and `Database.open_duckdb` are read-only for DuckDB files. For writes, see [editing a DuckDB checkpoint](#editing-a-duckdb-checkpoint-in-blood). Exports use storage version 69.

For a closed storage 69 database with a complete version 2 WAL, use `bduck.Database.open_duckdb_snapshot("sales.duckdb")`. It reads the checkpoint and `sales.duckdb.wal` under shared locks and returns an independent read-only database. Both files must be regular files with one link each in a trusted, stable local directory on macOS or Linux. The call leaves both files unchanged and rejects checkpoint or recovery sidecars.

Given an immutable copy of a closed storage 69 checkpoint and its matching version 2 WAL, call `bduck.Database.from_duckdb_snapshot(database_bytes, wal_bytes)` to query the recovered tables together. This read-only database owns the rows of every ordinary table in `main` and keeps their physical row IDs, including gaps from deletes. For a single owned batch use `bduck.read_duckdb_snapshot(database_bytes, wal_bytes, table)`. It validates all WAL targets but skips the row data of untouched, unrequested tables. Both functions borrow the input slices during import. Ensure there are no checkpoint or recovery sidecars.

Replay accepts complete transactions with ordinary table definitions, inserts, deletes and scalar updates across tables. All table definitions must precede row changes within a transaction. Each chunk holds up to 2,048 rows. Update and delete IDs must increase within a chunk and span at most 2,048 positions. Read-only replay also accepts bulk row groups stored as constants or in complete, checksummed blocks appended to the database file. Keep the entire database file with its WAL. The reader rejects reused checkpoint blocks and overlapping ranges. Writable continuation of a log containing bulk groups is unsupported. Other schema changes and incomplete tails are rejected. The WAL limit is 64 MiB and 65,536 records. Loaded tables and staged edits share a 512 MiB expansion budget.

### Querying the catalog

To list columns in the current snapshot, use `SELECT table_catalog, table_name, column_name, data_type FROM information_schema.columns ORDER BY 1, 2, ordinal_position`. You can also query `information_schema.tables`, `views`, `table_constraints` and `key_column_usage`. The functions `duckdb_tables()`, `duckdb_columns()`, `duckdb_views()` and `duckdb_constraints()` expose additional metadata on user objects. Filter or join these relations like other query inputs. Object IDs are local to the snapshot.

The catalog includes temporary views and attached snapshots. Registered Parquet views keep the schema from registration, so inspecting that schema does not reopen the file. File-backed views have no stored SQL text. Other definitions can differ in formatting from the original DDL. Constraint queries reject checkpoints with incomplete definitions. The name `information_schema` is reserved. Catalog relations are read-only and cannot be sources in stored views.

### SQL views

```sql
CREATE VIEW daily(region, total) AS
    SELECT region, sum(amount) FROM sales GROUP BY region;
CREATE TEMP VIEW large_days AS SELECT * FROM daily WHERE total > 1000;
SELECT * FROM large_days ORDER BY region;
```

A native view stores its SQL and output aliases. Each query reads the caller's current snapshot. Creation and removal of persistent views participate in transactions. Use `CREATE OR REPLACE VIEW`, `CREATE VIEW IF NOT EXISTS` or `DROP VIEW IF EXISTS` as needed. Drop dependent views before changing a source schema or replacing a view. Create and drop temporary views outside transactions.

Persistent definitions can use native tables, other persistent views, nonrecursive CTEs, derived queries and `VALUES`. They cannot use parameters, session macros, attached databases, table functions or dynamic reshaping. A temporary SQL view can also read a named temporary Parquet view. Definitions are limited to 64 KiB and 16 levels of view references. Reopening the database validates dependencies without running the stored queries. Readers predating persistent views reject their journal records. DuckDB checkpoint export rejects a catalog with persistent views so that definitions cannot be lost silently.

### Querying another database

Use `db.attach_read_only("history.duckdb", "archive")?` or `ATTACH 'history.duckdb' AS archive (READ_ONLY)` to query an existing database through `archive.orders` or `archive.main.orders`. You can join its tables to native tables or other attached snapshots. Name resolution for unqualified tables stays local.

`db.detach("archive")?` and `DETACH archive` release the pinned snapshot. Detach and attach again to see later commits. Use session SQL outside a transaction to change attachments. A .duckdb path requires a closed, supported DuckDB checkpoint.

### Editing a DuckDB checkpoint in Blood

To change a closed, unencrypted storage 69 database with no outstanding sidecars, open a `DuckdbTransaction`. This example stores one transaction in a new `sales.duckdb.wal` beside the original file.

```blood
let tx = bduck.DuckdbTransaction.open("sales.duckdb")?
let _ = tx.query("UPDATE orders SET amount = ? WHERE id = ?", [.Int(42), .Int(7)])?
let published = tx.commit()?
```

After publication keep the checkpoint and WAL together. Use `open_snapshot` for each subsequent transaction while the WAL exists. The checkpoint path stays the same.

```blood
let next = bduck.DuckdbTransaction.open_snapshot("sales.duckdb")?
let _ = next.query("UPDATE orders SET amount = amount + 1 WHERE id = 7")?
let changed = next.commit()?
let db = bduck.Database.open_duckdb_snapshot("sales.duckdb")?
```

Use a trusted, stable local directory on macOS or Linux with byte-range locks, hard links, atomic rename and directory sync. Both files must be regular files with one link each. Avoid concurrent moves and writers that bypass DuckDB locking. The initial read uses shared locks. Commit consumes the transaction and returns `false` for no net change. For changes it acquires exclusive locks, verifies file identities and bytes, and rejects unexpected sidecars. It syncs a temporary file, links the first WAL into place or atomically replaces the expected WAL, then syncs the directory. A replacement creates a new private file. If publication or durability is uncertain, inspect both files before retrying. Direct publication has been tested on macOS.

Continuation requires a complete log whose existing targets are also unconstrained and unindexed. An update frame must fit in a single physical vector. For rows inserted by previous transactions, only single-row update frames can be verified. The writer splits edits to those rows accordingly. Size, record and replay limits apply to the combined log. Use DuckDB to recover and checkpoint the pair before starting a fresh WAL.

For in-memory work, start from immutable checkpoint bytes. A `DuckdbTransaction` keeps its own copy. Each call to `query` accepts one statement and optional bound values. Queries can read earlier changes in the same transaction. A failed statement leaves earlier changes intact. Drop the transaction to discard them.

```blood
let tx = bduck.DuckdbTransaction.from_checkpoint(database_bytes)?
let _ = tx.query("UPDATE orders SET amount = ? WHERE id = ?", [.Int(42), .Int(7)])?
let _ = tx.query("DELETE FROM orders WHERE amount IS NULL")?
let totals = tx.query("SELECT sum(amount) FROM orders")?
if tx.wal()? is .Some(wal) {
    let recovered = bduck.Database.from_duckdb_snapshot(database_bytes, wal)?
    assert recovered.is_read_only()
}
```

To continue a complete in-memory pair, use `bduck.DuckdbTransaction.from_snapshot(database_bytes, wal_bytes)`. The transaction owns copies of both inputs. `wal()` returns the entire combined WAL with the original bytes intact and one more transaction, or `None` if nothing changed. Keep the existing WAL on a no-op.

Use `CREATE TABLE [main.]name (...)` with up to 256 explicit scalar columns and names up to 4,096 bytes. You can issue it alongside `INSERT`, `UPDATE`, `DELETE` and `TRUNCATE`. A newly created table is immediately visible to the transaction. The writer places all definitions before row changes, including definitions of tables that remain empty.

Only unconstrained, unindexed tables in `main` accept changes. The SQL writer rejects `IF NOT EXISTS`, `OR REPLACE`, `CREATE TABLE AS`, temporary tables, constraints, defaults, generated columns, nondefault compression, nested types, `DROP` and `ALTER`. The transaction owns commit and rollback. File exports are unavailable.

The writer collects edits before publication. `wal()` emits the final value of each modified cell once. It omits inserts deleted in the same transaction and preserves physical IDs of surviving committed rows. It leaves the checkpoint unchanged.

For applications that already hold columnar changes, `encode_duckdb_wal` accepts the edits directly and generates a new version 2 WAL with one transaction. The encoder validates every main table against the replay limits and never writes to disk.

```blood
let wal = bduck.encode_duckdb_wal(database_bytes, [
    .Update { table: "orders", row_ids: [3, 9], values: move revised_prices },
    .Delete { table: "items", row_ids: [15] },
    .Insert { table: "orders", values: move new_orders },
])?
let recovered = bduck.Database.from_duckdb_snapshot(database_bytes, wal)?
```

Supply nonempty `DuckdbEdit` operations in the order to write them. Inserts append all columns in checkpoint order. Updates name a subset of columns in any order and supply one row per ID. In this example, the two rows of `revised_prices` correspond to physical row IDs 3 and 9. Names ignore ASCII case. Types and decimal precision must match exactly, even when every cell is NULL. Targets with constraints or indexes are unsupported.

Use physical `rowid` values from the original checkpoint, in strictly increasing order within each update or delete. Rows already deleted in the checkpoint and inserts in this transaction cannot be targeted. Different edits may change separate columns of one row. Both WAL writers reject updates that only change the sign of floating-point zero because DuckDB can skip them during recovery. The encoder rejects repeated assignments to a cell, repeated deletes and any row targeted by both an update and a delete. The recovered database preserves gaps left by deletes in both the checkpoint and the WAL.

Keep the WAL and its exact checkpoint together. For DuckDB recovery of an in-memory result, stage a new private copy of the checkpoint and its matching `.wal` file before opening either. Never append bytes to a live log, manually overwrite an existing pair or add a WAL to an open database.

To exchange data in the other direction, use the bduck export syntax below. The output is a new DuckDB checkpoint containing uncompressed tables in the `main` schema. `COPY orders` preserves the source name. Query exports use `data` by default. `EXPORT DATABASE` includes all tables visible to the session, including uncommitted edits. A rollback leaves the exported file in place. The DuckDB writer omits indexes and rejects named tables with constraints, including tables in a read-only upstream checkpoint. Use `COPY (SELECT …)` for a data-only export. CSV, Parquet and Arrow outputs also carry data only.

```sql
COPY orders TO 'orders.duckdb';
COPY (SELECT id, amount FROM orders WHERE amount > 0)
    TO 'positive.duckdb' (FORMAT DUCKDB, TABLE sales);
EXPORT DATABASE 'snapshot.duckdb' (FORMAT DUCKDB);
```

`encode_duckdb(batch, table)` and `db.encode_duckdb()` produce the corresponding bytes in memory. Identical snapshots share a deterministic database ID. The writer supports BOOLEAN, signed and unsigned integers through 128 bits, FLOAT, DOUBLE, VARCHAR, BLOB, INTERVAL, the seven unzoned temporal types below and fixed decimals with explicit precision through 38. The writer also supports LIST, named STRUCT, MAP and fixed ARRAY up to 64 levels with at most 65,536 descendants per column. JSON columns use DuckDB’s VARCHAR alias and require strict JSON. Empty STRUCT and nested WAL edits remain unsupported. Untyped NULL columns become nullable VARCHAR. Identifiers may be up to 4,096 bytes. Each table is limited to 256 columns. Catalog metadata and table data share a 256 MiB file limit.

The writer stores VARCHAR and BLOB values of 4,096 bytes or more in linked overflow blocks. The reader supports uncompressed VARCHAR and BLOB values and ZSTD frames spanning multiple blocks. It limits cumulative ZSTD input to 256 MiB. Decoded text and binary payloads share the 512 MiB materialization budget with the other columns.

## Execution limits

The engine handles CTEs, joins, scalar and correlated subqueries, grouped reductions, aggregate `FILTER`, window functions and set operations. Windows support `ROWS`, `GROUPS` and `RANGE` frames with `EXCLUDE CURRENT ROW`, `EXCLUDE GROUP`, `EXCLUDE TIES` and `EXCLUDE NO OTHERS`. `QUALIFY` filters window results before `DISTINCT`, sorting and limiting. It supports select aliases and grouped queries. Correlated `QUALIFY` and `QUALIFY` with `GROUP BY ALL` are rejected.

Use `ASOF JOIN` to match each left row to the nearest qualifying right row.
For example, this query finds the most recent quote at or before each trade.
`ASOF LEFT JOIN` keeps trades with no matching quote.

```sql
SELECT t.symbol, t.traded_at, q.quoted_at, q.price
FROM trades t ASOF LEFT JOIN quotes q
ON t.symbol = q.symbol AND t.traded_at >= q.quoted_at
ORDER BY t.symbol, t.traded_at;
```

Use one direct column comparison with `>`, `>=`, `<` or `<=`. Optional equality
conditions, including `IS NOT DISTINCT FROM`, partition the candidates.
With `USING (symbol, ts)` the last name supplies the ordering key and the
comparison is `left.ts >= right.ts`. Qualify the right key to see its value.
NULL ordering keys never match. The right index stays in memory and a positive
`join_rows` limit caps its entries. Extra residual predicates, lateral
`UNNEST` and other ASOF join kinds are unsupported.

Finite `RANGE` offsets require one ordering key. Numeric keys use numeric distances. Dates and timestamps accept calendar intervals, as in `sum(amount) OVER (ORDER BY paid_at RANGE INTERVAL 1 MONTH PRECEDING)`. Dates also accept integer day offsets. A month shift clamps to the last valid day of the destination month. With descending order, `PRECEDING` moves toward later dates. A NULL date or timestamp, or a typed NULL interval, uses the corresponding edge of the current peer group.

Declare `city VARCHAR COLLATE NOCASE` or apply `city COLLATE NOCASE` in a query. `Type.NoCaseText` keeps the original `Value.Text` spelling. SQL comparisons, grouping, joins, ordering and window partitions use Unicode lowercase keys. Accents remain significant. Plain `UNIQUE` and `PRIMARY KEY` checks compare stored spellings, so `'A'` and `'a'` can coexist. `ON CONFLICT` matches by collation. Other collations and combinations of collations are unsupported.

`WITH RECURSIVE` evaluates the anchor once and makes only the previous iteration's rows visible to the recursive term. The anchor fixes the column types. `UNION ALL` keeps duplicates. `UNION` discards previously seen rows, so a graph traversal can stop on cycles. For example, `WITH RECURSIVE t(n) AS (VALUES (1) UNION ALL SELECT n+1 FROM t WHERE n<5) SELECT * FROM t ORDER BY n` returns 1 through 5.

Use `ORDER BY`, `LIMIT` and `OFFSET` on the outer query. A recursive CTE materializes before an outer limit applies. Each recursive result and its retained distinct keys share a 512 MiB budget. A statement can evaluate recursive terms at most 100,000 times.

Use `fill(reading ORDER BY observed_at) OVER (PARTITION BY device)` to interpolate missing numeric readings. One numeric, date or timestamp key sets the distance. The function extrapolates at the ends when possible. A missing key cannot locate a gap. As in DuckDB, very large nearby keys can coincide at double precision.

Moving `MIN` and `MAX` without exclusions visit each input at most once while both frame boundaries move forward. They keep the first spelling on `NOCASE` ties and the later value on numeric ties, which matters for signed zero. Moving `COUNT`, `COUNT_IF`, and integer or boolean `SUM` and `AVG` can use prefix totals, including with exclusions. This requires one total per partition row and excludes `DISTINCT`, order-sensitive reductions and integers wider than 64 bits. Other wide frames can still take quadratic time.

An aggregate can order its own inputs, as in `string_agg(name, ', ' ORDER BY score DESC, name) FILTER (WHERE active)`. For a window aggregate, the window determines which rows survive the frame and exclusions, then the aggregate processes those rows in its own order. Ordered reductions can sort runs on disk with `group_rows` and `scratch`. They can require materializing the source, even on local Parquet. For a correlated aggregate with a residual predicate, each matching row contributes sort keys and a source position. Each aggregate follows its own order. These sorts run in memory and return `Limit` if the matching row count exceeds a positive `sort_rows` or `group_rows`. Parallel reductions still exclude orders that affect the result. `WITHIN GROUP` and aggregate `ORDER BY ALL` are unsupported.

Declare a named window before `QUALIFY`, as in `SELECT sum(x) OVER w FROM t WINDOW w AS (PARTITION BY g ORDER BY x)`. Within that `SELECT`, `OVER w` reuses the whole definition. A later declaration or an expression such as `OVER (w ROWS 2 PRECEDING)` can add missing clauses to a window with the default frame.

Ranking and navigation functions except `dense_rank` also accept their own `ORDER BY`. For example, `rank(ORDER BY score DESC) OVER (ORDER BY played_at)` ranks each score against the games through that timestamp. Tied scores share a rank. `lead` and `lag` use the frame when given their own ordering and the whole partition otherwise. With a function-level ordering, only `first_value`, `last_value` and `nth_value` allow exclusions among these functions. Navigation functions accept `IGNORE NULLS` or `RESPECT NULLS` after the arguments and any ordering. The default is `RESPECT NULLS`.

Use `PIVOT sales ON quarter USING sum(units) GROUP BY store` to turn quarter values into columns. Add `IN ('Q1', 'Q2')` after the pivot key to select and order the columns. Without an `IN` list, the engine determines the labels on each execution. Dynamic columns are limited to 1,024. Multiple axes form a product. Use the standard `FOR (a,b) IN (...)` form to specify tuples.

`UNPIVOT sales ON jan, feb, mar INTO NAME month VALUE amount` converts columns to rows. A tuple produces one row with multiple values. By default, a tuple with any NULL is omitted. Use `INCLUDE NULLS` to keep it. Both operations materialize their input.

`GROUPING SETS` computes multiple groupings over one filtered input. `ROLLUP(region, city)` produces `(region, city)`, `(region)` and the grand total `()`. `CUBE(region, city)` also groups by city alone. Parenthesized keys enter or leave a rollup or cube together. Comma-separated items form a Cartesian product. Repeated sets produce repeated rows.

`GROUPING(region, city)` and `GROUPING_ID(region, city)` return a BIGINT. The low bit is set when city is omitted and the next bit when region is omitted. A NULL in an included key leaves its bit clear. With no arguments, both functions use all grouping keys in declaration order. Up to 63 arguments are supported.

Grouping sets accept up to 64 key expressions and expand to at most 65,535 sets. Each set can spill independently with `group_rows` and `scratch`. The input and combined results must each fit the batch limit. Correlated subqueries with grouping sets and parallel reduction across grouping sets are unsupported.

`GROUP BY ALL` groups by the selected nonaggregate expressions that reference input columns. Query-level `ORDER BY ALL` sorts the visible result columns from left to right, including columns with repeated labels. A direction and null placement, as in `ORDER BY ALL DESC NULLS FIRST`, apply to every key. A lone `*` in place of `ALL` works in both clauses. `OFFSET` can precede or follow `LIMIT`.

`UNION BY NAME` and `UNION ALL BY NAME` match output names case-insensitively. Each branch needs unique names. The result keeps the left branch's names and order, appends new names from the right and fills missing values with typed NULLs. Matching columns use the same type conversions as `UNION`. Omit `ALL` to remove duplicate rows after alignment. Query-level `ORDER BY` accepts a column position written as `2` or `#2`.

`DISTINCT ON (key, ...)` keeps the first row per key under the query's `ORDER BY`, then applies `OFFSET` and `LIMIT`. Without ordering, the first row encountered wins. Keys can reference output aliases, positions or expressions outside the select list. Ordered selection sorts the full input and can spill with `sort_rows` and `scratch`. Correlated `DISTINCT ON` with an inner data source is unsupported.

Use `ANY` (or `SOME`) and `ALL` with a comparison operator and a single-column subquery, as in `price > ALL (SELECT cost FROM parts)`. An empty result gives false for `ANY` and true for `ALL`, including when the left operand is NULL. For other results, a true comparison settles `ANY` and a false comparison settles `ALL`. Otherwise an unknown comparison makes the result NULL. Correlated comparisons support outer columns in the projection, filter and sort keys. A correlated comparison can also use a global aggregate or group by an outer column. For example, `i > ALL (SELECT avg(j) FROM readings WHERE j < i)` returns NULL when no readings match because the aggregate returns a single NULL. An explicit outer group produces no row in that case, so `ALL` returns true. Simple integer reductions can share a result per equality key when conversion to FLOAT preserves every key. Wider integer keys require checking the actual input values. Other cases evaluate the aggregate per outer row. Inner grouping keys, `HAVING`, set operations and window functions are unsupported in correlated comparisons.

For an uncorrelated subquery with multiple columns, use a row on the left of `IN`, `NOT IN`, `ANY`, `SOME` or `ALL`, as in `(sku, region) IN (SELECT sku, region FROM offers)`. The field counts must match. Equality compares each field by position. A mismatch rules out a candidate even when another field is NULL. Ordered comparisons use the first differing field and sort NULL last. This syntax also accepts `ROW(sku, region)`. It does not support standalone row values or lists of rows on the right of `IN`.

`SELECT * FROM repeat(42, 3)` returns three rows. Use string literals for text values. A missing identifier is an error. Derived tables, CTEs and `CREATE TABLE AS` disambiguate repeated column names with numeric suffixes. A top-level query can return duplicate labels.

`BLOB 'A\x00\xFF'` and `'A\x00\xFF'::BLOB` both produce three bytes. Casts from text accept ASCII and `\xHH` escapes. The CLI and casts to `VARCHAR` escape non-printable bytes, quotes and backslashes. Use `encode('é')` for the UTF-8 bytes of text and `decode(b)` to validate and read UTF-8 bytes as text. `hex(b)` and `from_hex('00FF')` convert between bytes and hexadecimal text. `octet_length(b)` counts bytes and `b || b` concatenates two blobs.

Later select items and `WHERE` can reference earlier select aliases. Input columns take precedence over aliases. For example, `SELECT price * qty AS cost, cost * 2 AS doubled FROM sales WHERE doubled > 100` can reuse both names. The engine limits alias expansion to 65,536 expression nodes.

`EXPLAIN` shows the logical plan. Correlated scalar aggregates can compare inner columns to outer expressions. Equality keys narrow the search. Eligible correlated scalar aggregates over a single Parquet file group the input by the inner equality keys as they read it. Each key retains its aggregate state. If a floating-point comparison could merge distinct numeric keys, the engine defers aggregation until it can compare the outer value. A Parquet scan that discovers an out-of-range integer key during reduction can read the input again. An absent key uses the aggregate’s empty-input value. Without equality keys, each outer row scans the filtered inner input. A derived table inside a correlated subquery can capture an outer column before joining. These joins respect `join_rows` and run in memory. A derived `SELECT` or parenthesized `VALUES` list can reference earlier inputs in a cross, inner or left join, with or without `LATERAL`. For example, `FROM range(3) a(i), LATERAL (VALUES (a.i), (a.i + 1)) t(j)` produces two rows for each `i`. A lateral `SELECT` applies ordering and limits for each input row before testing the join condition. Correlated `VALUES` does not accept its own ordering or limit. Correlated queries with explicit grouping, set operations or windows have restrictions. SQL coverage, type coercion and error behavior differ from upstream.

Correlated scalar, `EXISTS` and comparison subqueries apply `ORDER BY`, `OFFSET` and `LIMIT` separately for each outer row. For example, `SELECT id, (SELECT amount FROM sales WHERE customer_id = c.id ORDER BY sold_at DESC LIMIT 1) FROM customers c` returns each customer's latest sale amount, or NULL if there is no match. These sorts run in memory. If a probe needs to retain more rows than a nonzero `sort_rows` budget allows, the query returns a limit error.

`typeof(expression)` reports the bound SQL type, including the width and scale of a fixed decimal. `pg_typeof` uses lowercase. These functions inspect the type without converting each argument value. `DATE(expression)` applies the same conversion as `CAST(expression AS DATE)`.

Signed integers through 64 bits use a checked `Value.Int(i64)` cell. Read `column.ty` to distinguish their declared widths. Arrow, Parquet and DuckDB checkpoints preserve those widths. A previously stored 64-bit column remains `BIGINT` when reopened.

| SQL type | Blood column type | Bits |
| --- | --- | --- |
| `TINYINT`, `INT1` | `Type.TinyInt` | 8 |
| `SMALLINT`, `INT2` | `Type.SmallInt` | 16 |
| `INTEGER`, `INT`, `INT4` | `Type.Integer` | 32 |
| `BIGINT`, `INT8` | `Type.Int` | 64 |
| `HUGEINT`, `INT128` | `Type.HugeInt` | 128 |
| `UTINYINT`, `UINT8` | `Type.UTinyInt` | 8 |
| `USMALLINT`, `UINT16` | `Type.USmallInt` | 16 |
| `UINTEGER`, `UINT32` | `Type.UInteger` | 32 |
| `UBIGINT`, `UINT64` | `Type.UBigInt` | 64 |
| `UHUGEINT`, `UINT128` | `Type.UHugeInt` | 128 |

Unsigned integers through 32 bits use nonnegative `Value.Int` cells. Use `Value.UInt(u64)` and `Value.UHugeInt(uint.U128)` for wider unsigned parameters and results. The [SQL adapter](../sql/duckdb/README.md) provides `sql.duckdb.UBigInt` and `sql.duckdb.UHugeInt`. A direct `INSERT … VALUES` casts each value to the destination type before sorting and limiting. A derived `VALUES` table infers its own schema first.

CSV inference preserves integers through `HUGEINT` and selects `UHUGEINT` for larger unsigned values. A column that combines negative integers with values above the signed 128-bit maximum, or contains an integer beyond both ranges, stays text. DuckDB can infer `BIGNUM` for those columns.

A bound `Value.Int` has type `BIGINT`. Bind with `?::INTEGER` for a checked 32-bit operand. Ordinary integer literals start at `INTEGER` and can adopt a narrower operand's type when they fit. Widen the operand before arithmetic to change the overflow boundary. For example, `127::TINYINT + 1` overflows, while `127::SMALLINT + 1` returns 128. A later cast cannot recover an overflow.

Integer bitwise operations include `&`, `|`, `~`, `<<`, `>>` and `xor(a, b)`. The caret `^` computes a `DOUBLE` power. Both shift operands participate in width selection. For example, `1::UTINYINT << 7` returns 128 and `1::TINYINT << 7` overflows. Left shifts reject negative inputs and negative counts. Right shifts preserve the sign and return zero for counts outside the bound width.

`HUGEINT` and `INT128` use [uint.I128](../uint/README.md). Signed integer and boolean sums, unsigned sums through `UBIGINT`, `count_if`, `factorial(n)` and `n!` return `Value.HugeInt`. Factorials accept integers from 0 through 33. For those integer widths, `avg` accumulates a signed 128-bit total before converting to double. As in DuckDB, `UHUGEINT` sums and averages use `DOUBLE`, as do comparisons mixing `UHUGEINT` with `HUGEINT`. These operations can lose precision. A sum of `HUGEINT` inputs can overflow. Window frames check the rows included in the frame, so an overflow on an excluded row can differ from DuckDB.

`FLOAT`, `REAL` and `FLOAT4` use `Type.Float` and round to 32 bits. `DOUBLE` and `FLOAT8` use `Type.Real` and retain 64 bits. Both return `Value.Real(f64)` cells. For a hand-built `FLOAT` column, use `cast(value, .Float)?` or widen an `f32` exactly. Use `value.format(column.precision, column.ty)` for the shortest SQL spelling at the column’s width. Arrow, Parquet, native tables and DuckDB checkpoints preserve both widths. Earlier tables recorded as `DOUBLE` retain that type.

Bound `Value.Real` parameters have type `DOUBLE`. Use `?::FLOAT` to round before arithmetic. A finite `DOUBLE` that overflows `FLOAT` fails the cast, while text such as `'1e308'::FLOAT` yields infinity. Single-precision arithmetic rounds after each operation. A `DOUBLE` operand promotes the result to `DOUBLE`. Sums and averages of `FLOAT` also use `DOUBLE`.

Fixed-point columns use [decimal.Decimal128](../decimal/README.md) with a precision of 1 through 38 and a scale from zero through the precision. Bind a `Value.Decimal` directly or pass text to `?::DECIMAL(p,s)` to specify the width. The [SQL adapter](../sql/duckdb/README.md#exact-decimals) accepts `sql.duckdb.Decimal` parameters. Decode the result as `sql.duckdb.Decimal` or `str`. A bare decimal value retains its scale. To reproduce the SQL spelling of `DECIMAL(p,p)`, pass the result column’s precision to `value.format(column.precision)`.

Arithmetic checks intermediate widths. For example, a product of two `DECIMAL(18,0)` columns can overflow its 18-digit result before a later cast. Widen one operand to `DECIMAL(38,0)` before multiplication when needed. Decimal quantile interpolation uses exact arithmetic and can differ from DuckDB on long fractional values. Window aggregates only check the selected frame rows for overflow. Text casts to `HUGEINT` round before checking the final range. DuckDB can reject long scientific mantissas even when the result fits.

`DATE`, `TIME`, `TIME_NS`, `TIMESTAMP_S`, `TIMESTAMP_MS`, `TIMESTAMP` and `TIMESTAMP_NS` return `Value.Temporal`. Existing text columns stay text. Use `CAST(column AS VARCHAR)` to read a formatted string. A date counts days from 1970-01-01. A clock counts ticks after midnight and a timestamp counts ticks from the same epoch. Plain `TIME` and `TIMESTAMP` count microseconds. These types have no time zone. A numeric offset in text leaves the local clock unchanged. Arrow and Parquet imports reject zoned or UTC-adjusted timestamps.

```blood
provide { std.sys.Fs.Empty } {
    let db = bduck.Database.memory()
    let day = bduck.Temporal.parse(.Date, "2024-02-28")?
    let result = db.query_params("SELECT ? + 1", [.Temporal(day)])?
    assert result.columns[0].values[0].format() == "2024-02-29"
}
```

Native storage uses the `bduck.temporal` Arrow extension to preserve infinite dates and timestamps and the clock endpoint `24:00:00`. Standard Arrow interchange rejects those special values and ambiguous sentinel counts. DuckDB checkpoints preserve each unit. Parquet reads normalize second and millisecond timestamps to microseconds and reject overflow. Millisecond exports keep their unit, and second exports use microseconds. The text parser accepts a wider range of seconds and milliseconds than DuckDB 2.0.1. Date arithmetic accepts `TINYINT`, `SMALLINT`, `INTEGER`, `UTINYINT` and `USMALLINT` day offsets. Cast bound integer parameters to `INTEGER`.

Subtracting two dates returns a `BIGINT` day count. For `DATE`, `TIMESTAMP_S` and `TIMESTAMP_MS`, `avg` and `mean` convert each input to `TIMESTAMP_NS` before applying the aggregate filter. Finite inputs must fit the nanosecond range. Other timestamps and clocks retain their input type. Averages use a 128-bit tick total and skip nulls. Like DuckDB 2.0.1, they divide toward zero and add one tick only when the signed remainder exceeds half the count. Either infinity dominates finite values. A frame or group containing both signs of infinity returns `NULL`.

Use `strftime(timestamp_value, '%Y-%m')` to format dates and timestamps. `strptime` accepts a constant format or a list of formats to try in order. `try_strptime` returns NULL on a failed parse. Parsing zone names or offsets is unsupported. Formatted results have a 16 MiB limit.

For dates and timestamps, `range(start, stop, step)` excludes the stop and `generate_series(start, stop, step)` includes it when aligned. A call in the select list returns a list. A call in `FROM` produces a timestamp column. Calendar steps advance from the preceding value, so a month after 29 February is 29 March. Use `query_batches` for a long series.

For example, this query returns every month in the interval, including those without sales.

```sql
WITH events AS (
    SELECT time_bucket(INTERVAL '1 month', try_strptime(raw, ['%d/%m/%Y', '%Y-%m-%d'])) AS bucket,
           sum(amount) AS total
    FROM (VALUES ('03/01/2024',3), ('2024-01-22',4), ('2024-03-01',11), ('unknown',16)) t(raw,amount)
    GROUP BY 1
)
SELECT strftime(d, '%Y-%m') AS month_name, coalesce(total,0) AS total
FROM generate_series(DATE '2024-01-01', DATE '2024-04-01', INTERVAL '1 month') m(d)
LEFT JOIN events ON bucket=d ORDER BY d;
```

Use `time_bucket(INTERVAL '15 minutes', event_time)` to group dates and timestamps. Fixed intervals align to Monday, 3 January 2000. Month intervals align to 1 January 2000. A third argument can supply a typed origin or an interval offset. The width must be positive and cannot combine months with days or time. Timestamp results have microsecond precision.

Use `make_timestamp`, `make_timestamp_ms` or `make_timestamp_ns` to construct unzoned timestamps from integer ticks. `epoch_ms`, `epoch_us` and `epoch_ns` extract integer ticks. The raw timestamp minimum of −2⁶³ is reserved. Unlike DuckDB 2.0.1, `epoch_ms` can read `TIMESTAMP_S`, `TIMESTAMP_MS`, `TIMESTAMP_NS` and `TIME_NS` directly.

`INTERVAL` stores three independently signed fields in `Value.Interval`. Bind `bduck.Interval { months: 1, days: -2, micros: 500000 }` or use SQL literals such as `INTERVAL '1 month -2 days 00:00:00.5'` and `INTERVAL (n + 1) DAY`. In a string, `INTERVAL '1.5 days'` includes twelve hours. With a trailing unit, `INTERVAL '1.5' DAY` truncates to one day. Only trailing `SECOND` and `MILLISECOND` retain fractions. Text accepts a final signed clock with hours above 23. ISO 8601 durations and nanosecond units are unsupported.

Date and timestamp shifts apply calendar months first, clamping to the last valid day, then days and microseconds. For example, `DATE '2024-01-31' + INTERVAL 1 MONTH` returns midnight on February 29. Shifts return `TIMESTAMP` except that `TIMESTAMP_NS` keeps nanoseconds and `TIME` wraps at midnight, ignoring days and months. `TIME_NS` arithmetic is unsupported. Subtracting two timestamps or a timestamp and a date returns an interval of signed days and microseconds. Each operand first converts to `TIMESTAMP`. Infinite timestamps cannot be subtracted from one another or a finite timestamp.

Comparisons, joins, grouping and distinct keys count each month as 30 days and each day as 24 hours. Use `EXTRACT` or `date_part` for the stored components. Integer epoch functions also use 30-day months. `epoch` counts each complete year as 365.25 days. `avg` checks each component sum, divides the fields separately and adds the signed microsecond remainder to the result, matching DuckDB 2.0.1. `sum` is unsupported. Division and fractional multiplication use floating point and may lose precision for large values.

Native storage and Arrow use `bduck.interval` on `FixedSizeBinary(16)`, with no extension parameters. The signed little-endian fields are 32-bit months, 32-bit days and 64-bit microseconds, matching the DuckDB checkpoint and WAL representation. `Interval.to_le_bytes` and `Interval.from_le_bytes` encode and decode a single cell. The checkpoint reader accepts uncompressed interval segments. Native updates retain the supplied fields. WAL export rejects a change between equal durations with different fields, since DuckDB may skip that update. Parquet reads 12-byte INTERVAL fields as unsigned months, days and milliseconds, rejecting month and day counts above the signed limit. Parquet export is unsupported. Use Arrow to preserve signed fields and microseconds.

Use `POSITION('é' IN 'café')` to find the one-based character position of a substring. It returns 4 here and 0 for a missing substring. For a comma-separated call, use `strpos('café', 'é')` or the quoted function `"position"('café', 'é')` with the text first.

`regexp_matches`, `regexp_full_match`, `regexp_extract` and `regexp_replace` use Blood's regex engine. Syntax and the timing of pattern errors can differ from DuckDB. Extraction returns text for the whole match or a numbered capture. The translated pattern is limited to 4,096 bytes, with up to 64 captures and a 16 MiB output limit per replacement result.

Use `product`, `sem`, `skewness`, `kurtosis` or `kurtosis_pop` on numeric inputs. The corresponding `list_` functions reduce list elements. `bit_and`, `bit_or` and `bit_xor` retain the input integer width. `weighted_avg(value, weight)` and `wavg` expand into a ratio of sums. A NULL value excludes its weight from the denominator. Multiplication checks the operand types before summation. These two macros do not accept `DISTINCT`, `FILTER`, `OVER` or argument ordering.

`covar_pop`, `covar_samp`, `corr` and the `regr_*` aggregates use pairs of `DOUBLE` values and skip rows where either input is null. Regression arguments are ordered as `(y, x)`. For example, `regr_slope(revenue, units)` estimates the change in revenue per unit. Floating-point results can vary with input order.

Eligible integer scans run in vectors. On native files the engine reads projected non-null integer columns directly from the Arrow snapshot for supported queries. A single-table scan can also use leading text and temporal comparisons in `WHERE` to skip rows before decoding projected columns. It evaluates the full condition on the remaining rows. A scan that needs `rowid` skips this pruning and the stored vector path to retain original positions. Other supported aggregate queries on flat native tables read the projected columns in batches of up to 2,048 rows. They keep the group states across batches, including exact decimal sums and distinct counts. Ordered aggregates, lists and windows use the general executor. Group keys and distinct values still consume memory as their counts grow.

The regular session API runs serially. `Database.query_batches` delivers up to 2,048 rows per Arrow batch and stops when the consumer returns false. Simple unordered projections and filters on sequences, CSV, Parquet, `read_duckdb` and flat native snapshots stream directly. Native scans read only the chosen columns and keep offsets across append records. Loaded or nested native tables, `rowid` and edited stars can require full materialization. Some ordered and grouped Parquet queries also stream through scratch files as described below.

Use `db.query_parallel(sql, params, threads)` to split a reduction over a flat native snapshot, one or more local Parquet files, a local Arrow IPC file, a temporary Parquet view, a `read_duckdb` scan or an integer sequence. A positive thread count caps the number of workers. DuckDB checkpoint workers can reduce supported integer expressions with at most one grouping key. Each worker scans consecutive row groups from the same snapshot, applies deletion masks and shares the metadata and grouping budgets. If a partition exceeds its share, the engine retries in source order. Native workers share checked Arrow views, including text dictionaries, and reduce consecutive vector ranges. They support multiple grouping keys, integer counts and sums, averages, unfiltered DECIMAL sums and averages, and integer, BOOLEAN or DECIMAL extrema. A partial group budget or decimal overflow risk causes a retry in input order. Ordered Parquet file lists support grouped and global integer reductions, including `union_by_name`, filenames and Hive keys. Lists still reject DECIMAL totals. Parallel scans over native tables, Parquet and Arrow support `COUNT(DISTINCT column)` on ordinary text and up to 64-bit integer columns. Each worker skips nulls, and the merge charges a value to its group only once even when it appears in multiple partitions. Parallel `MIN` and `MAX` also support text and temporal columns. Replacing a text value releases its previous charge against the group memory budget. Arrow workers share the file index and dictionaries, read consecutive record batches and use independent decompression buffers. Parallel Arrow queries require a random-access IPC file. Each Parquet worker reads one projected row group at a time and holds its own aggregate state. The merge follows input order and retains exact integer totals for `SUM` and `AVG`. The standalone `bduck.query_parallel` needs only `std.tasks.Tasks` and accepts sequences only.

```blood
provide { std.sys.SystemFs, std.tasks.PoolTasks } {
    let db = bduck.Database.memory()
    let sql = "SELECT region, sum(units) FROM read_parquet(?) WHERE units > 0 GROUP BY region"
    let result = db.query_parallel(sql, [.Text("units.parquet")], 3)?
}
```

Supported queries can combine comparisons, `IS NULL` and `IS NOT NULL` with `AND` and compute `COUNT`, `SUM`, `AVG`, `MIN` and `MAX`. Group by one key, or group by an integer column and supported integer expressions of that column, as in `GROUP BY k, k - 1, k % 5`. The engine checks all grouping expressions for overflow, including ones absent from the output. NULL keys form one group. Each aggregate skips its own NULL arguments, while `COUNT(*)` counts every matching row. For an ordered limit on a single Parquet file, workers can each retain `OFFSET + LIMIT` candidates. The merge processes workers in file order so ties keep the earliest matching rows. Other projections run serially.

Parquet vectors accept integer columns and `DECIMAL` columns stored as `INT32` or `INT64`. Filters also accept `DATE` columns compared with dates, including bound parameters. Use `BETWEEN` for inclusive ranges on columns with simple bounds, as in `WHERE shipped >= ? AND discount BETWEEN 0.05 AND 0.07`. The engine retains exact coefficients for grouping and aggregation, including products such as `sum(price * quantity)` when each product has at most 18 digits of declared precision. Comparisons use the same scale on both sides. The engine can rescale a literal or parameter exactly.

For a single flat Parquet file or temporary view, `query_parallel` can also group by multiple text and numeric keys, use `HAVING` and compute exact `DECIMAL` sums and averages through 38 digits. If partial totals risk hiding a decimal overflow, the scan retries in source order. For eligible `GROUP BY … LIMIT` queries on one file, set `group_rows` and `scratch` to use disk-backed grouping. Workers decode up to one row group each at a time. A single writer consumes them in file order and the merge runs serially. Other external grouping plans return `Unsupported` from `query_parallel`. Use `query_params` for the full serial SQL subset.

Set `db.options.scratch` to an existing private directory before setting the following nonzero row limits. Zero keeps the corresponding operator in memory.

| Option | Working data moved to scratch |
| --- | --- |
| `sort_rows` | Row IDs for sorted runs and merging |
| `join_rows` | Hash buckets, chains and match flags for large joins |
| `group_rows` | Projected values for bounded grouped Parquet scans, or sorted row IDs and per-row markers for other grouped plans |

Local Parquet scans can compute global and grouped aggregates such as `sum`, `avg`, `count`, `min` and `max` across row groups. Eligible queries retain the footer, one projected row group, a vector of SQL values and state for each distinct group. The hash aggregation path charges group keys, retained strings and reduction states against the batch limit. For `COUNT(DISTINCT expression)` the scan retains one key per distinct non-null value per group. High cardinality can exhaust the limit. The hash table's spare capacity and the active row group add to process memory. Other distinct aggregates, quantiles, string aggregation, windows and plans that request grouping spill can require materialization.

For local Parquet scans, including ordered file lists with `union_by_name` or `filename`, and supported single-file inner joins, setting `group_rows` and `scratch` lets an eligible `GROUP BY … LIMIT` query sort the filtered grouping keys and aggregate inputs in a private scratch file. It merges these runs in pages, accumulates one group at a time and retains the best `OFFSET + LIMIT` rows. Ties use each group's first input position. `HAVING`, aggregate filters and one `COUNT(DISTINCT …)` with order-independent companion aggregates can use this path. A run holds at most `group_rows` rows or 128 MiB of logical data and sort indexes. Individual spill rows above 32 MiB are rejected. A merge can read up to 256 runs in 256 KiB pages within a 64 MiB logical input budget. Wider individual rows reduce the number of runs per merge. Scratch pages store plain strings, so repeated values can require more disk space than native dictionary storage. The file can contain two passes of uncompressed Arrow pages during merging. Provide sufficient space for both.

Global and grouped aggregates can stream an inner join such as `SELECT d.region, sum(f.amount) FROM read_parquet(?) f JOIN dim d ON f.k = d.k GROUP BY d.region`. The first source may also be a temporary Parquet view, `read_duckdb` or a table in a DuckDB checkpoint. Right inputs can be resident tables, stored native tables or checkpoint tables. The first right input must have at most as many rows as the left. The combined dimension count must fit `join_rows` when set. To stream several explicit inner equijoins, use order-independent aggregates and order grouped output by every key. The engine reads one projected row group at a time, probes the dimension index and reduces up to 2,048 joined rows per batch. Duplicate matches retain their original order. With `group_rows = 0`, grouped joins retain state for each group. With a positive `group_rows` and a scratch directory, eligible grouped queries spill the joined rows that pass `WHERE`. Duplicate matches each count toward the run size. Outer joins, joins without an equality key in `ON` and aggregates that require sorting use the general executor.

A grouped comma join between single-file Parquet scans or their temporary views can also stream when equality predicates connect every source. The largest input supplies the rows to probe against the other tables. The engine restores the original column order before grouping and checks the full filter. An outer aggregate over a simple derived projection can consume these batches directly. Use explicit tie breakers in `ORDER BY` when equal sort keys matter. If the largest input cannot fit a batch, the streaming join uses its physical order for ties.

Correlated `EXISTS` and `NOT EXISTS` over one Parquet file can retain one row per equality key. With one extra integer `<>` condition, the engine retains the smallest and largest matching values for each key. This avoids keeping every matching row. Indexes, projected dimension tables and grouped results still consume memory. Multiple subqueries can each retain an index.

For a top-level grouped Parquet scan or supported inner join without `LIMIT`, the engine can write projected groups to a second scratch file and merge them in `ORDER BY` order. Ties follow the first matching row of each group. Without `ORDER BY`, the merge restores that encounter order. The output run size is capped by `group_rows` and by `sort_rows` when positive. Both scratch files can be live during the fold. `Database.query_batches` delivers the final merge in pages of up to 2,048 rows. A consumer that stops early avoids reading the remaining output pages. The input scan and grouping finish before the first page is delivered. `Database.query` collects the result under the batch size limit. Queries with CTEs, subqueries, windows or unsupported sort expressions can still require materialization.

For eligible integer scans and reductions, `strlen` and `octet_length` can read UTF-8 byte lengths directly. The decoder validates the referenced text and preserves nulls. A query that also needs the original text receives strings for that column. `length` counts Unicode scalar values.

For a simple ordered Parquet projection without a limit, `query_batches` can write sorted runs and stream the final merge. Set `sort_rows` and `scratch`. This works for local files, file lists and captured views. Sort keys may be hidden from the output. Edited stars and unsupported expressions can require materialization.

For a single local Parquet source with direct column projections and sort keys, `ORDER BY … LIMIT n OFFSET m` can retain just the best `n + m` rows while scanning. Earlier rows win ties. The reader can delay copying wide payloads until it knows which rows survived each group. It still validates the projected pages and charges the full group against the projection budget. Computed sort keys, windows and `SELECT DISTINCT` can require the general executor.

Outside the grouped Parquet path, spill operators keep their input and output batches resident. A single group's strings or quantile samples can still grow with the group. These settings do not impose a process memory limit.

## Embedding and verification

* [bduck.cabi](cabi/README.md) exposes a Blood-specific in-memory Arrow IPC interface for native C and freestanding WebAssembly.
* [bduck.compat](compat/README.md) implements selected DuckDB C calls for a thread-pinned, in-memory connection on supported 64-bit hosts. Check its ABI and runtime trap limits before use.
* Run `blood test pkg/bduck/ pkg/parquet/ pkg/sql/duckdb/ apps/bduck/` for the integrated tests. The [standalone harness](../../tools/bduck-trust/README.md) checks complete CLI output against DuckDB, including seeded SQL, TPC-H queries and forced spills. Its timings include process startup and output formatting.
