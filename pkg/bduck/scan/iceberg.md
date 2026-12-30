# Iceberg snapshots

`iceberg_scan(path)` reads the current snapshot in a local Iceberg v2 metadata
JSON file. For a Hadoop table directory it follows `metadata/version-hint.text`
to `metadata/vN.metadata.json`. If the hint is missing or stale, pass the
committed JSON file explicitly. Pinning a file also lets you read older snapshots.

```sql
SELECT id, label FROM iceberg_scan('warehouse/visits') ORDER BY id
SELECT count(*) FROM iceberg_scan('warehouse/visits/metadata/v2.metadata.json')
```

The reader follows the Avro manifest list, data manifests and delete manifests. It skips removed
files and checks the live Parquet files against the declared sizes, row counts,
field IDs and types in the declared schema history. An empty snapshot retains its schema.
Supported scalar types are boolean, int, long, float, double, string and decimal.
Decimals preserve the declared precision and scale through 38 digits.

## Nested fields

Iceberg structs, lists and maps become SQL STRUCT, LIST and MAP values.
List elements and map values may themselves be nested. Map keys must be
non-null scalars. A null parent masks its required children. Empty lists and
maps remain distinct from NULL, and optional elements and values retain NULLs.

```sql
SELECT id, detail.rank, entries[1].total, tags['k']
FROM iceberg_scan('warehouse/events')
ORDER BY id
```

In this example, `detail` is a struct, `entries` is a list of structs and
`tags` is a map with string keys. The first list element is at index 1.

## Schema changes

The reader matches Parquet fields by ID at each nesting level. Top-level
columns and struct members can be renamed, reordered or dropped. Adding
an optional field fills older rows with NULL.
A field added under a previously used name needs a new ID. A dropped field
can still supply the key for an equality delete on an older data file.

Supported promotions are int to long, float to double and a larger decimal
precision at the same scale. The reader rejects absent, duplicate or reused
IDs, unknown schemas, field defaults and required additions to an existing
struct. A field cannot move to another parent. List elements and map keys
and values keep their IDs. Map key types cannot change.

## Partitions

Tables may use a single partition spec with identity, bucket, truncate or
void transforms on supported top-level scalar sources. For example, a table bucketed by
`id` and partitioned by `label` can be queried with ordinary SQL.

```sql
SELECT id FROM iceberg_scan('warehouse/visits') WHERE label IS NULL
```

The reader checks the partition spec in each manifest and consumes its
partition tuples in spec order. It reads every live file, without partition
pruning. Each data file must contain all fields of a declared schema, including
identity partition columns. Directory names never supply column values.

## Position deletes

The reader applies live v2 Parquet position delete files with the two columns
`file_path` and `pos`, sorted by path and then by zero-based position. It matches
the original manifest URI exactly, even after the table has moved. Only rows
from the same partition whose data sequence number is at most the delete's
data sequence number are eligible. Repeated positions remove a row once.
References to files no longer live in the snapshot have no effect.

For a snapshot containing six data rows and four matching deletes, the
metadata's `total-records` is six and `SELECT count(*)` returns two.

## Equality deletes

The reader matches all fields in the manifest's `equality_ids` list by field
ID, regardless of Parquet column order. A null key matches a null value.
An equality file can contain extra table columns, which do not participate in
the match. Supported keys are top-level boolean, int, long, string and decimal fields. Iceberg
excludes float and double from equality keys.

Equality deletes apply only to data with a strictly lower data sequence number.
An insert in the same commit survives. The delete affects the matching
partition or, for an unpartitioned table, all eligible data files. The reader
applies both kinds of delete before returning rows to SQL.

## Local files

Use an immutable local table directory. The reader rebases absolute paths under
the declared table location onto the supplied root, so a complete local copy
can move. It accepts relative paths and local `file:/` and `file:///` URIs.
Remote storage, escaping paths, symbolic links below the root, compressed
table JSON, partition evolution, unknown partition transforms,
encrypted files and position deletes with a nested row payload
are unsupported.

## Limits per scan

- Each metadata file is limited to 16 MiB. Metadata input and decoded Avro
  blocks each have a 64 MiB total limit. Avro codecs are null, deflate,
  Snappy with CRC32 and Zstandard.
- The reader accepts up to 1,024 manifests, 8,192 live files and 4,096
  fields per schema, counting nested IDs. Schema history is limited to 65,536
  fields in total. Parquet paths allow 32 levels including repetition wrappers.
  A spec can have up to 1,024 fields within the Avro schema limit.
  Data and delete files together total at most 256 MiB of Parquet. Materialized
  values and text payloads across both kinds of file share a 512 MiB limit.
- Avro permits 128 header keys, 1,024 schema nodes, 24 schema levels below
  the root, 65,536 records and 8,388,608 decoded values across the scan.
  JSON permits 64 levels below the root and 8,192 keys per object.
  File references are limited to 16,384 bytes.

The implementation follows the [Apache Iceberg table specification](https://iceberg.apache.org/spec/)
and [Apache Avro object container format](https://avro.apache.org/docs/1.12.0/specification/#object-container-files).
Apache Iceberg 1.9.2 generated the regression fixtures. Its `IcebergGenerics.read`
returned IDs 2 and 3 before the position delete and only ID 3 afterward.
For the equality fixture, the same reader retained IDs 2 through 7.
ID 4 belonged to a different partition and ID 7 was inserted in the delete
commit. Both had the deleted key. The nested fixture contains six rows from
two files. Between appends, Iceberg renamed and widened a struct member,
replaced another member with an optional field, reordered the struct and
renamed a member inside a list element.
The reader runs in Blood.
