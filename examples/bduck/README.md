# Sales report in Blood

This standalone application writes orders in one transaction with `bduck.Database`, then opens the same catalog with `sql.duckdb.Open`. The report runs in a read-only transaction, binds an SQL parameter and decodes a row into a Blood struct. The example runs in `std.sys.MemFs`, so every run starts with an empty filesystem.

## Run the example

Use Blood 0.0.26. Copy this directory outside the Blood workspace so the compiler resolves the Git dependencies in [package.blood](package.blood). From the root of the checkout, run the following commands.

```sh
demo=$(mktemp -d)
cp examples/bduck/main.blood examples/bduck/package.blood examples/bduck/package.lock "$demo/"
cd "$demo"
blood pkg fetch
blood test --frozen
blood build --frozen -o sales
./sales
```

The program prints `West  2 orders  42 total`. The [tests](main.blood) show how to use the engine and the typed SQL interface together.

- Interpolate missing hourly readings from a CSV with two timestamp formats using `try_strptime`, `time_bucket`, `generate_series` and `fill`.
- Checkpoint an order table, append larger integers and use `query_parallel` to sum the new orders after reopening.
- Import a headerless supplier file with explicit types to preserve leading zeros. Attach a DuckDB checkpoint and sum the units sold.
- Find Parquet partitions by wildcard, export a filtered Arrow file and verify the CSV and JSON totals.
- Combine CSV files with reordered headers, run a prepared parallel reduction over Arrow, and query newline-delimited JSON with a typed statement.
- Count late shipments by region with two Parquet views, then find regions with a delay above a bound threshold.
- Count distinct warehouses by region in parallel with a 512-row group limit and scratch space in MemFs. Break ties by region name.
- Bind names containing apostrophes, handle duplicate orders with `ON CONFLICT` and `INSERT OR IGNORE`, and look up a surviving row by `rowid`. Row IDs can change when a table is reorganized.
- Run a ledger migration and preserve a 38-digit decimal amount, large signed sums, unsigned IDs and timestamps to the nanosecond.
- Store arbitrary bytes and signed calendar intervals, then read the exact values back and calculate a delivery date.
- Bind a fixed-size route and a list of nullable weights. Reopen the database, expand the weights with `UNNEST` and collect them in sorted order with `list`.
- Save a delivery address as a named `STRUCT`, search for the city with `COLLATE NOCASE` and recover the original spelling.
- Reopen a stored delivery report that uses a lateral query and list lambdas. Execute the same prepared query with a different session sort order.
- Group two Parquet exports with different column sets, write the results to a DuckDB checkpoint and consume a filtered Arrow batch.
- Run a prepared regional rollup before a `MERGE`, reject a foreign key violation and run the same query after reopening the database.
- Reconcile split deliveries by store and order, matching unnumbered lines with `IS NOT DISTINCT FROM`.
- Inspect a stored event feed before and after a refund introduces a new field and negative item counts. Decode the merged schema with `sql.duckdb.Json`, bind a partial document to find returns and format the matching refund.
- Use an ASOF join to price a sale, export nested fields to Parquet and read the original typed JSON from a DuckDB checkpoint.
- Return ordered sales as a JSON array and regional totals as a JSON object. Read an empty report as `Option<sql.duckdb.Json>`.
- Bind a JSON patch in a second transaction to remove a field and set a payment flag. Decode JSON `null` and SQL `NULL` separately with `Option<sql.duckdb.Json>`, then reopen the snapshot.
- Store warehouse counts in a MAP and distinguish a missing key from a stored NULL after reopening.
- Recover an in-memory DuckDB snapshot and run two `sql.duckdb.with_transaction` callbacks beside a closed checkpoint on macOS or Linux. The first callback creates an adjustments table. The second reads it to correct a sale from the first commit. The test reopens both commits and verifies the original checkpoint is unchanged.
- Evaluate `gamma` and `nextafter` with the embedded engine.

## Use your own project

The example pins all dependencies to the revision below. For direct columnar queries, add the engine to an existing Blood project.

```sh
rev=57f51ab7a5ad9992a0481aba4f5a884bf857b841
blood pkg add "github:ryanmiville/blood@$rev" --path pkg/bduck --name bduck --caps Fs,Scheduler
```

For typed rows, also add the two SQL packages from the same revision.

```sh
blood pkg add "github:ryanmiville/blood@$rev" --path pkg/sql --name sql --caps Clock
blood pkg add "github:ryanmiville/blood@$rev" --path pkg/sql/duckdb --name sql.duckdb --caps Clock,Fs,Scheduler
```

To construct exact decimal amounts, also add the decimal package.

```sh
blood pkg add "github:ryanmiville/blood@$rev" --path pkg/decimal --name decimal
```

Commit the generated manifest and lockfile. See the [engine guide](../../pkg/bduck/README.md) for database formats and execution limits and the [SQL adapter](../../pkg/sql/duckdb/README.md) for transaction and type mapping details.
