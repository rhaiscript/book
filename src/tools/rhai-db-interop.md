Custom Syntax for Database Interop
==================================

{{#include ../links.md}}

[`rhai-db-interop`] provides a compact database query DSL for [Rhai] scripts.

It registers a [custom syntax] on an [`Engine`], allowing a host application to expose models
and database CRUD operations without writing raw SQL in scripts.

It is designed especially for admin consoles and ad hoc operations.  Reads return [object maps] or
[arrays] of [object maps], while writes can create, update, or delete records and participate in
transactions.

Repo : [on GitHub](https://github.com/rhaiscript/rhai-db-interop)

Crate : [on `crates.io`](https://crates.io/crates/rhai-db-interop)

```admonish warning.small "Warning: Experimental"
`rhai-db-interop` is experimental.  Its syntax and API's may change.
```


Features
--------

* CRUD lookups, filters, ordering, paging, counts, and existence checks.

* Parameterized queries &ndash; scripts never write raw SQL.

* Guard rails for mutation &ndash; `::all` is required for unfiltered writes, reads are capped,
  and mutations can be handled through a read-only mode or a host-provided guard.

* Transactions and sessions.

* Introspection for model and field names.

* Support for [SeaORM], [Diesel], [SQLx], or a custom implementation of the [`Backend`] trait.

* A ready-made console REPL.

```admonish info.small "Full records are returned"
The result of a database read is _not_ projected.

A keyed lookup returns a whole record as an [object map], and a filtered read returns an [array]
of whole records.  Select fields in Rhai after the read.
```


Quick Start
-----------

For a [SeaORM] application with SQLite:

```toml
[dependencies]
rhai-db-interop = { version = "0.3", features = ["db-sea-orm", "db-sqlite"] }
```

Register a database backend and one or more models:

```rust,ignore
use std::sync::Arc;
use rhai_db_interop::{self as db, sea_orm::SeaOrmBackend, rhai::Engine};

let pool = sea_orm::Database::connect("sqlite::memory:").await?;

// Create backend
let mut backend = SeaOrmBackend::new(pool.clone())?;

// Register models into backend
backend.register::<users::Entity>("users")?;
backend.register::<accounts::Entity>("accounts")?;
backend.register::<orders::Entity>("orders")?;
backend.register::<products::Entity>("products")?;

let mut engine = Engine::new();

db::register(&mut engine, Arc::new(backend))?;

let name = engine.eval::<String>("@users[42].name")?;
```

```admonish tip.small "Model names in scripts"
The script-facing model name is the one passed to `register`.

For example, `"users"` is used in script expressions as `@users`.
```


Syntax
------

### Basic database reads and writes

```js
@users[42]                                      // keyed lookup
@users[42].email                                // property access

@users::all                                     // all users, subject to the read cap
@users where active && age > 30                 // filtered read
@users where active order -age limit 10         // filter, order and limit
@users where age > 65 count                     // count

@users[42] do update age += 1                   // atomic update
@users where age < 18 do delete                 // filtered delete
@users::all do delete                           // explicitly delete all

@users describe                                 // print model metadata
```

### Inserts

For inserts, a draft can be prepared in Rhai and then stored:

```js
let draft = @users::new;
draft.name = "Ann";
draft.age = 30;

let saved = @users do insert => draft;
```

Inline inserts and updates are also supported:

```js
@users do insert name = "Ann", age = 30
@users[42] do update => #{ name: "Ann B" }
```

### Transactions

Transactions span evaluations or wrap a block:

```js
@>begin
@accounts[1] do update balance -= 100
@accounts[2] do update balance += 100
@>commit

@>transaction {
    @accounts[1] do update balance -= 100;
    @accounts[2] do update balance += 100;
}
```

```admonish info.small "Transactions"
Standalone statements are normally auto-committed.

A console should use a backend session per console so transactions
remain attached to the intended application state.
```

Adapters
--------

Enable an adapter and at least one database driver:

| Feature | Purpose |
| ------- | ------- |
| `db-sea-orm` | [SeaORM] adapter |
| `db-diesel` | [Diesel] adapter |
| `db-sqlx` | [SQLx] adapter |
| `db-sqlite` | SQLite driver |
| `db-postgres` | PostgreSQL driver |
| `db-mysql` | MySQL driver |
| `db-uuid` | enable UUID columns (as [strings]) |
| `db-decimal` | enable decimal columns (via [`rust_decimal`][rust_decimal]) |
| `db-big-decimal` | enable big-decimal columns |

```admonish warning.small "Mutually exclusive features"
The `db-decimal` and `db-big-decimal` features are mutually exclusive.
```

```admonish info.small "SeaORM + SQLx"
SeaORM and SQLx require [`sync`].
```

```admonish tip.small "Backend-neutral usage"
The backend-neutral crate can also be used without an adapter by implementing [`Backend`] and
registering model metadata and field types.
```


Safety
------

The DSL is guarded, but it is not a database security boundary:

* Filtered reads are capped at 100 rows by default.

* An unfiltered write requires `::all`; a literal `where true` is rejected.

* `db::register_read_only` rejects mutations.

* `db::register_with_limit` changes the read-row cap.

* `db::guard_mutations` lets the host confirm or reject a write.

* Raw SQL, DDL, stored procedures, joins, and aggregates are not exposed.

* Database permissions remain the final security boundary.


Compatibility
-------------

```admonish danger.small "IMPORTANT: Incompatible features"
Do not enable [`no_index`], [`no_object`], or [`no_custom_syntax`]; the crate requires those API's.
```

Unsupported field types and backend capabilities produce explicit errors.

The crate also has database-specific limitations.  For example, SeaORM relations through `with`
are only available with the SeaORM adapter, PostgreSQL array fields are not available on SQLite
or MySQL, and MySQL does not support timezone-aware timestamps.


Documentation
-------------

* [Syntax tutorial](https://github.com/rhaiscript/rhai-db-interop/blob/main/docs/syntax-tutorial.md)

* [SeaORM backend guide](https://github.com/rhaiscript/rhai-db-interop/blob/main/docs/sea-orm.md)

* [SQLx backend guide](https://github.com/rhaiscript/rhai-db-interop/blob/main/docs/sqlx.md)

* [Diesel backend guide](https://github.com/rhaiscript/rhai-db-interop/blob/main/docs/diesel.md)

* [Reference](https://github.com/rhaiscript/rhai-db-interop/blob/main/docs/reference.md)
