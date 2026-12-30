# Delta Lake snapshots

`delta_scan(path)` reads a local table directory. It lists the JSON commits in
`_delta_log` once, checks that versions start at zero and have no gaps, and
replays them in version order. Only files still active after replay are opened.

```sql
SELECT city, count(*) FROM delta_scan('data/visits') GROUP BY city
```

The reader supports unpartitioned tables with reader protocol 1 and writer
protocols 1 through 6. Files must match the declared column names, order and
types. Supported types are boolean, byte, short, integer, long, float, double,
string and decimal. Decimals preserve the declared precision and scale through 38 digits.
A snapshot with no active files still returns its declared schema.

The reader rejects checkpoints, staged commits, changes to the table metadata
or protocol, column mapping, deletion vectors, partition values, and unknown
actions. Whole-file removals are part of ordinary replay. Data paths must be
relative to the table directory after URI decoding. Missing files, size
mismatches and invalid records fail the query.

Use an immutable local directory during the scan. The reader checks path
components and uses a bounded, no-follow read for the final file.

The format follows the [Delta transaction log protocol](https://github.com/delta-io/delta/blob/master/PROTOCOL.md).
