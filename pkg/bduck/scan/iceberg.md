# Iceberg snapshots

`iceberg_scan(path)` reads the current snapshot in a local Iceberg v2 metadata
JSON file. For a Hadoop table directory it follows `metadata/version-hint.text`
to `metadata/vN.metadata.json`. If the hint is missing or stale, pass the
committed JSON file explicitly. Pinning a file also lets you read older snapshots.

```sql
SELECT id, label FROM iceberg_scan('warehouse/visits') ORDER BY id
SELECT count(*) FROM iceberg_scan('warehouse/visits/metadata/v2.metadata.json')
```

The reader follows the Avro manifest list and data manifests. It skips removed
files and checks the live Parquet files against the declared sizes, row counts,
field IDs, names, order and types. An empty snapshot retains its schema.
Supported types are boolean, int, long, float, double, string and decimal.
Decimals preserve the declared precision and scale through 38 digits.

Tables may use a single partition spec with identity, bucket, truncate or
void transforms on supported source types. For example, a table bucketed by
`id` and partitioned by `label` can be queried with ordinary SQL.

```sql
SELECT id FROM iceberg_scan('warehouse/visits') WHERE label IS NULL
```

The reader checks the partition spec in each manifest and consumes its
partition tuples in spec order. It reads every live file, without partition
pruning. All table columns, including identity partition columns, must be
present in Parquet. Directory names never supply column values.

Use an immutable local table directory. The reader rebases absolute paths under
the declared table location onto the supplied root, so a complete local copy
can move. It accepts relative paths and local `file:/` and `file:///` URIs.
Remote storage, escaping paths, symbolic links below the root, compressed
table JSON, partition or schema evolution, nested fields, encrypted files
and position or equality deletes are unsupported.

## Limits per scan

- Each metadata file is limited to 16 MiB. Metadata input and decoded Avro
  blocks each have a 64 MiB total limit. Avro codecs are null, deflate,
  Snappy with CRC32 and Zstandard.
- The reader accepts up to 1,024 manifests, 8,192 live data files and 4,096
  columns. A spec can have up to 1,024 fields within the Avro schema limit.
  Parquet files total at most 256 MiB. Materialized values and text
  payloads share a 512 MiB limit.
- Avro permits 128 header keys, 1,024 schema nodes, 24 schema levels below
  the root, 65,536 records and 8,388,608 decoded values across the scan.
  JSON permits 64 levels below the root and 8,192 keys per object.
  File references are limited to 16,384 bytes.

The implementation follows the [Apache Iceberg table specification](https://iceberg.apache.org/spec/)
and [Apache Avro object container format](https://avro.apache.org/docs/1.12.0/specification/#object-container-files).
Apache Iceberg 1.9.2 generated the regression fixtures. The reader runs in Blood.
