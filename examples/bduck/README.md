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

The program prints `West  2 orders  42 total`. The tests look up a name containing an apostrophe, bind a `sql.duckdb.HugeInt` sum larger than `i64.MAX` into another query and round-trip `1969-12-31 23:59:59.999999999` through a `TIMESTAMP_NS` column using `sql.duckdb.Temporal`. A fourth test deletes a sales row, checkpoints the database and reads the surviving row by its `rowid` into an `i16`. Row IDs are local to a table and can change when data are reorganized. The unsigned ID test binds `u64.MAX`, retrieves it with an ordered aggregate and widens the ID to `UHUGEINT` before adding one. The ledger test applies a migration, binds an exact 38-digit amount, checks duplicate-key handling and reads the amount after reopening. Two more tests exercise retries and recovery. A repeated order changes the existing amount through `ON CONFLICT`, then `INSERT OR IGNORE` skips a duplicate. The recovery test applies a DuckDB write-ahead log containing an update, a delete and an insert to a read-only snapshot. It checks the new total and verifies the original checkpoint remains intact. See [main.blood](main.blood) for both database interfaces.

## Use your own project

The example pins all dependencies to the revision below. For direct columnar queries, add the engine to an existing Blood project.

```sh
rev=e01b0d21ddedb0e4011f3591945c8a67453373d8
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
