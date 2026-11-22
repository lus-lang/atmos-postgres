# AGENTS.md

`lus-lang/atmos-postgres` is the repository of the `postgres` package of the atmosphere registry. Programs load the package with `require("https://atmosp.here/2.0/postgres.lus")`.

## Scope

`postgres` is a PostgreSQL client that speaks the wire protocol of the server directly. It runs statements with parameters, keeps a pool of connections, and covers transactions, `LISTEN` and `NOTIFY`, and `COPY`. The public API is every function that `postgres.lus` returns in its module table. A change to that API needs a new entry in `CHANGELOG.md` and a version change in the header.

## Layout

- `postgres.lus` is the whole package. Its header doc comment contains the package metadata and the declared permissions.
- `tests/*_test.lus` are the tests. They load `postgres.lus` from the parent of `TEST_DIR`, the directory that holds the test file. The test file contains a PostgreSQL server written in Lus, which answers statements from canned results or from an SQLite database in memory. The tests bind local ports, so they need the `network` permission of the machine that runs them.

## Commands

Run these commands from the root of the repository.

```sh
lus test tests          # run the tests
lus check postgres.lus     # lint, including the package codes
lus doc postgres.lus       # print the reference
```

## Rules

- Every public function has a doc comment that states each result and each error, following `spec/design/style.md` of the Lus repository.
- The package never calls `pledge`. A new permission is declared in the header and in the README.
- Prose follows the `lus-writing` skill, which `lus agents init` installs and https://lus.dev/agents/skills/lus-writing/SKILL.md serves. In particular, prose has no dashes or semicolons and never names the Roblox Lua dialect.
- Every bug fix comes with a test that fails without it.
- Every wait for the server is a plain blocking call, which suspends a detached coroutine. A stream such as `listen` is an iterator whose steps wait.
- A function that declares a `<close>` variable returns the values of locals. A call in its `return` statement returns an extra value in Lus 2.0.0-dev, which `transaction` and the pool avoid by closing the variable in an inner block.
