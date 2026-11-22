# postgres

`postgres` is a PostgreSQL client that speaks the wire protocol of the server directly. It runs statements with parameters, keeps a pool of connections, and covers transactions, `LISTEN` and `NOTIFY`, and `COPY`.

The following example opens a pool, reads rows, and moves an amount between two accounts in one transaction.

```lus nocheck
local postgres = require("https://atmosp.here/2.0/postgres.lus")

local db = postgres.connect("postgres://app:secret@localhost/app", { pool = 10 })

for row in db:query("select id, name from users where age > $1", 30) do
    print(row.id, row.name)
end

db:transaction(function(tx)
    tx:run("update accounts set balance = balance - $1 where id = $2", 10, 1)
    tx:run("update accounts set balance = balance + $1 where id = $2", 10, 2)
end)
```

Every call that waits for the server is a suspension point, so a handler of `network.serve` or `web` queries the pool with plain calls while the other requests run. A call that finds every connection of the pool taken suspends its coroutine until one returns. Closing a coroutine that waits for the server discards the connection it waits on, and the pool opens another for a later call.

A result of `query` is a table of rows, an iterator, and a source for a query expression, as the following example shows.

```lus nocheck
local users = db:query("select id, name, age from users")
for row in query(@users as u where u.age >= 18 select u.name order by u.name) do
    print(row.name)
end
```

A notification loop is an iterator whose steps wait.

```lus nocheck
for channel, payload in db:listen("jobs") do
    print(channel, payload)
end
```

A connection and a pool have the methods `exec`, `query`, and `transaction` that the `migrate` package requires, so `migrate.up(db, "migrations")` applies migrations to a PostgreSQL database.

The package requires Lus 2.0 with TLS sockets, `crypto.pbkdf2`, and MD5 in `crypto.hash`. It declares the permission `network:tcp`, which it uses to connect to the database server. It never calls `pledge`, so the program that loads it keeps control of its permissions.

The tests run against a server written in Lus inside the test file. When the environment variable `LUS_TEST_POSTGRES` holds the URL of a PostgreSQL server, one more test runs against that server.

The reference is in the doc comments of `postgres.lus`, which `lus doc postgres.lus` prints.
