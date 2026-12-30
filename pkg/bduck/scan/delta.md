# Delta Lake snapshots

`delta_scan(path)` reads a local table directory. It lists the JSON commits in
`_delta_log` once, checks that versions start at zero and have no gaps, and
replays them in version order. Only files still active after replay are opened.

```sql
SELECT city, count(*) FROM delta_scan('data/visits') GROUP BY city
```

The reader supports partitioned and unpartitioned tables with reader protocol 1
and writer protocols 1 through 6. Supported types are boolean, byte, short,
integer, long, float, double, string, date and decimal.
Decimals preserve the declared precision and scale through 38 digits.
A snapshot with no active files still returns its declared schema.

Each file's `add.partitionValues` supplies the partition columns in the result.
The directory name and any copies of those columns in Parquet are ignored.
Each key declared in `partitionColumns` must occur exactly once. JSON null
and empty strings represent SQL NULL. Dates use `YYYY-MM-DD`, booleans use
`true` or `false`, and integer and decimal values must fit without rounding.
At least one column must be a data column. Data columns must match the
declared names, order and types in Parquet.

The reader rejects checkpoints, staged commits, changes to the table metadata
or protocol, column mapping, deletion vectors and unknown
actions. Whole-file removals are part of ordinary replay. Data paths must be
relative to the table directory after a single URI decoding pass. Missing files, size
mismatches and invalid records fail the query.

Use an immutable local directory during the scan. The reader checks path
components and uses a bounded, no-follow read for the final file.

The format follows the [Delta transaction log protocol](https://github.com/delta-io/delta/blob/master/PROTOCOL.md).
