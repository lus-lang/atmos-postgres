# Changelog

## 1.0.0

**Release date:** TBD

Version 1.0.0 is the first release of `postgres`, which runs on Lus 2.0.

- Added the `postgres` package.
  - `postgres.connect`: Connects to a PostgreSQL server and returns a connection, or a pool with the `pool` option.
  - `postgres.options`: Reads a connection URL and options into the settings that `postgres.connect` uses.
  - `postgres.array`: Marks a table as a PostgreSQL array for use as a parameter.
  - `postgres.null`: The value of a null array element, and a parameter that binds as `NULL`.
  - `postgres.decoders`: The functions that convert column values, keyed by the OID of the column type.
  - `postgres.iserror`: Returns true for an error object that `postgres` raised.
- Added the methods of a connection and a pool.
  - `exec`: Runs one or more SQL statements separated by semicolons.
  - `query`: Runs one statement with parameters and returns its rows.
  - `run`: Runs one statement with parameters and returns the number of rows it affected.
  - `transaction`: Runs a function inside a transaction, or a savepoint when transactions nest.
  - `listen`: Returns an iterator over the notifications of one or more channels.
  - `notify`: Sends a notification to the listeners of a channel.
  - `copy_from`: Sends data to a `COPY ... FROM STDIN` statement.
  - `copy_to`: Runs a `COPY ... TO STDOUT` statement and returns its data.
  - `close`: Closes the connection or the pool.
