# Delta Lake snapshots

`delta_scan(path)` reads a local table directory. It lists `_delta_log` once
to select the latest commit. Use `version => n` to pin a specific commit.
Both forms replay consecutive JSON files from version zero through the selected
version, then open only the data files active at that version.

```sql
SELECT city, count(*) FROM delta_scan('data/visits') GROUP BY city;
SELECT city FROM delta_scan('data/visits', version => 2) ORDER BY city;
```

The reader supports partitioned and unpartitioned tables with reader protocol 1
and writer protocols 1 through 6. Supported types are boolean, byte, short,
integer, long, float, double, string, binary, date and decimal.
Binary columns use SQL BLOB. Binary partition values use the UTF-8 bytes of
the decoded JSON string.
Decimals preserve the declared precision and scale through 38 digits.
A snapshot with no active files still returns its declared schema.

Each file's `add.partitionValues` supplies the partition columns in the result.
The directory name and any copies of those columns in Parquet are ignored.
Each key declared in `partitionColumns` must occur exactly once. JSON null
and empty strings represent SQL NULL. Dates use `YYYY-MM-DD`, booleans use
`true` or `false`, and integer and decimal values must fit without rounding.
At least one column must be a data column. Data columns must match the names,
order and types declared when the file was added. Later metadata can append
nullable data columns. Older files return NULL for those columns. Renames,
reordering, removals, partition changes, type changes and changes in
nullability are unsupported.

The version must be a nonnegative integer within the BIGINT range. A bound SQL
parameter works too. A pinned scan opens the exact numbered JSON files directly.
Later commits, gaps and checkpoint markers have no effect. Missing history or
vacuumed data files fail the query. There is no fallback to a different version.

Latest-version discovery accepts classic single-file checkpoints alongside
complete JSON history. It checks checkpoint filenames and the optional
`_last_checkpoint` marker to avoid returning a stale version. The reader
does not decode checkpoint payloads, so a checkpoint cannot replace missing
JSON commits. Latest-version discovery rejects multipart and V2 checkpoints
and staged commits.

Protocol changes, column mapping, deletion vectors and unknown actions in the
selected history fail the query. Whole-file removals are part of ordinary
replay. Data paths must be relative to the table directory after a single URI
decoding pass. Size mismatches and invalid records fail the query.

Use an immutable local directory during the scan. The reader checks path
components and uses a bounded, no-follow read for the final file.

The format follows the [Delta transaction log protocol](https://github.com/delta-io/delta/blob/master/PROTOCOL.md).
