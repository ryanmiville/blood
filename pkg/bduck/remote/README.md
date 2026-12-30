# bduck.remote

Read selected Parquet row groups and columns from a trusted HTTP or HTTPS object URL.
The application provides `http.Client`. The core `bduck` package and its SQL file readers
have no HTTP dependency.

## Query an object directly

```blood
pub fn total(url: str, floor: i64) -> bduck.Batch
    needs { http.Client } fails { bduck.remote.Error, bduck.Error, parquet.Error } {
    let file = bduck.remote.File.open(url)?
    file.query("SELECT sum(amount) FROM data WHERE amount >= ?", [.Int(floor)])?
}
```

Use the name `data` for the open object. The planner selects columns and skips
row groups when footer statistics rule them out. A metadata-only query can use
the pinned footer without contacting the server again. It cannot detect a
later object change until the next byte request. Use one direct SELECT.
Additional sources, file functions, CTEs, subqueries, set operations and
PIVOT or UNPIVOT require a database session. Results must fit one batch.
For another transport, pass a stable footer, object size and exact byte
reader to `bduck.query_parquet_with`.

## Load a projection into SQL

This example reads the first row group of an object and registers one column in a
database. The URL can include a presigned query string.

```blood
pub fn first_group_total(url: str) -> bduck.Batch
    needs { http.Client, std.sys.Fs } fails { bduck.remote.Error, bduck.Error, parquet.Error } {
    let file = bduck.remote.File.open(url)?
    let amount = parquet.find_field(file.metadata(), "amount")?
    let batch = file.read([0], [amount])?
    let db = bduck.Database.memory()
    db.register("orders", batch.to_arrow()?)?
    db.query("SELECT sum(amount) FROM orders")?
}
```

Group and field indices start at zero. Use `parquet.find_field` to select a top-level field. A LIST or STRUCT can span multiple physical columns. Use `parquet.find_column` only for the physical index of a scalar when applying statistics. `read` preserves the supplied order and duplicates. An empty group list returns an empty batch with the projected schema.
An empty column list returns only the row count. Use `parquet.row_group_can_match`
on the footer to skip impossible groups, then apply the exact filter to the data.
SQL operates on the registered snapshot. Later SQL filters cannot reduce earlier downloads.

## Object storage and limits

- Supply the final object URL from trusted application configuration. Use an HTTPS
  endpoint or signed GET URL for object stores. The adapter does not resolve
  `s3://` paths, discover credentials, sign requests, or follow redirects itself.
  Keep redirect and decompression middleware disabled. Protect signed URLs in
  client logs and choose the client's network policy explicitly.
- Opening issues three range GETs for the four-byte header, eight-byte trailer,
  and bounded footer. The first response must contain a strong UTF-8 ETag.
  Subsequent requests send `If-Match` and require the same ETag and total size.
  Each response must return `206`, the exact byte range, identity encoding and
  the exact body length. A changed object fails the read. Reopen it to start over.
- Each requested column chunk is fetched separately and buffered with a response
  limit equal to its declared length. Parquet bounds the footer and each projection.
  The combined result must fit bduck's batch limit. Read one group per call when
  the selected groups together exceed that budget.
- The repository's TLS implementation is pre-alpha and unaudited. See the
  [HTTP client guide](../../http/README.md) for provider setup and transport policies.
