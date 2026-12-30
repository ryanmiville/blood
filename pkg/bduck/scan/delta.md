# Delta Lake snapshots

`delta_scan(path)` reads a local table directory. It lists `_delta_log` once
to select the latest commit. Use `version => n` to pin a specific commit.
Both forms use the complete JSON history when available. After log cleanup,
the reader starts at the latest classic Parquet checkpoint at
or before the selected version. It requires every JSON commit from the next
version through the selected one. Only active data files are opened.

```sql
SELECT city, count(*) FROM delta_scan('data/visits') GROUP BY city;
SELECT city FROM delta_scan('data/visits', version => 2) ORDER BY city;
```

The reader supports partitioned and unpartitioned tables with reader protocol 1
and writer protocols 1 through 6. Supported types are boolean, byte, short,
integer, long, float, double, string, binary, date and decimal. Data columns
can also contain nested structs, arrays and maps. These become SQL STRUCT,
LIST and MAP values. Struct fields must match by name, order and type.
The reader checks field, array element and map value nullability whenever
the enclosing value is present. Map keys must be non-null.
Binary columns use SQL BLOB. Binary partition values use the UTF-8 bytes of
the decoded JSON string.
Decimals preserve the declared precision and scale through 38 digits.
A snapshot with no active files still returns its declared schema.

Partition columns must be scalar. Each file's `add.partitionValues` supplies
the partition columns in the result.
The directory name and any copies of those columns in Parquet are ignored.
Each key declared in `partitionColumns` must occur exactly once. JSON null
and empty strings represent SQL NULL. Dates use `YYYY-MM-DD`, booleans use
`true` or `false`, and integer and decimal values must fit without rounding.
At least one column must be a data column. Data columns must match the names,
order and types declared when the file was added. Later metadata can append
nullable data columns. Older files return NULL for those columns. Renames,
reordering, removals, partition changes, type changes and changes in
nullability are unsupported, including changes inside nested columns.
A checkpoint lists active files without their
original schema versions. Those files must match the checkpoint schema.

The version must be a nonnegative integer within the BIGINT range. A bound SQL
parameter works too. A pinned scan ignores later versions. Missing history or
vacuumed data files fail the query. There is no fallback to a different version.

Classic checkpoints can use one file or numbered parts. For example,
`00000000000000000003.checkpoint.0000000002.0000000003.parquet` is part 2
of 3 at version 3. The reader requires one complete set numbered from 1,
with a consistent schema and part count. All parts share the log byte
budget and decoded value limit. The reader processes row groups in vectors
and waits for all parts before applying additions.

The optional `_last_checkpoint` marker cannot override the selected version.
When it describes the checkpoint being read, the reader checks the part
count, total row count and any advertised byte and add counts. Each row
must contain one action. The whole checkpoint must include exactly one
protocol and one metadata action. Removal records describe files already
absent at that version. V2 checkpoints and staged commits are unsupported.

Protocol changes, column mapping, deletion vectors and unknown actions in the
selected history fail the query. Whole-file removals are part of ordinary
replay. Data paths must be relative to the table directory after a single URI
decoding pass. Size mismatches and invalid records fail the query.

Use an immutable local directory during the scan. The reader checks path
components and uses a bounded, no-follow read for the final file.

The format follows the [Delta transaction log protocol](https://github.com/delta-io/delta/blob/master/PROTOCOL.md).
