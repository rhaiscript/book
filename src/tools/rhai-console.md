Operational REPL and Script Runner
==================================

{{#include ../links.md}}


`rhai-console` adds an operational console to a Rust application, in the style of the Rails
Console or Django Shell, with Rhai as the scripting language.

The application registers its own services as Rhai [modules] and gets back a CLI with two modes:
an interactive REPL, and a runner for `.rhai` script files. Both run in the application's own
context, so scripts can call the same service layer as the rest of the application (for example
against a live database).


Author : [`@careyi3`](https://github.com/careyi3)

Repo : [on GitHub](https://github.com/rhaiscript/rhai-console)

Crate : [on `crates.io`](https://crates.io/crates/rhai-console)

Example : [`rhai-ops`](https://github.com/careyi3/rhai-ops), a Rocket + Diesel + React application
that exposes the same services over HTTP and through the console


[![rhai-console REPL]({{rootUrl}}/images/rhai-console.png)](https://github.com/rhaiscript/rhai-console)


Features
--------

* Interactive REPL with multi-line input and history.

* Tab completion of [module] namespaces, registered [functions] (with their signatures) and
  variables in scope.

* Run `.rhai` scripts from disk, with extra command-line arguments passed in as an `args` [array].

* Runtime errors are shown with a traceback through each function call, pointing at the source line.

* Application logs are rendered above the prompt, using the application's own logging setup.

* Colored output, auto-detecting the terminal and honoring `NO_COLOR`.

* A `reg!` macro that registers a function with error mapping and [`serde`] conversion of its
  result into a Rhai value.


Usage
-----

`Cargo.toml`:

```toml
[dependencies]
rhai = "{{version}}"
rhai-console = "0.0.4"
```

~~~admonish info.small "Requires `rhai` as a direct dependency"

The `reg!` macro refers to types in the `rhai` crate, so `rhai` must also be a dependency.

`rhai-console` turns on the [`sync`], [`serde`] and [`metadata`] [features] of `rhai`.
~~~

The application state passed to the console must be `Clone + Send + Sync`. Each module is built
by a function that receives a [`Module`] and a copy of the state:

```rust
use rhai_console::prelude::*;

#[derive(Clone)]
struct Services { /* database pool, clients, etc. */ }

fn register_products(m: &mut Module, svc: Services) {
    // The first closure parameter is the state; the rest are the Rhai arguments.
    // The body returns 'Result<T, E>' where 'T: Serialize' and 'E: Display'.
    reg!(m, svc, "list",        |s|                       s.products().list());
    reg!(m, svc, "find",        |s, id: i64|              s.products().find(id));
    reg!(m, svc, "find_by_sku", |s, sku: ImmutableString| s.products().find_by_sku(&sku));
}

fn main() -> rhai_console::Result<()> {
    let services = Services { /* ... */ };

    Console::new(services)
        .intro("my-app console")
        .module("products", register_products)
        .run()
}
```

Results are converted into Rhai values via [`serde`], so a `struct` returned from a function
becomes an [object map] in the script. An `Err` becomes a runtime error at the position of the call.


Running
-------

| Command                                | Description                                             |
| -------------------------------------- | ------------------------------------------------------- |
| `my-app-console`                       | start the interactive REPL                              |
| `my-app-console script.rhai`           | run `script.rhai` and exit                              |
| `my-app-console script.rhai ABC-001 5` | run `script.rhai` with `args` set to `["ABC-001", "5"]` |

Registered functions are called with their [module] namespace:

```js
let p = products::find_by_sku("ABC-001");

print(`${p.name}: ${p.stock} in stock`);
```


REPL Commands
-------------

| Command        | Description                                                  |
| -------------- | ------------------------------------------------------------ |
| `:help`        | show available commands and all registered module functions  |
| `:log`         | show whether logs are rendering, and at what level           |
| `:log on/off`  | resume or mute log output in this console                    |
| `:log <level>` | ask the application to switch log level, e.g. `:log debug`   |
| `:quit`        | exit (or `Ctrl-D`)                                           |

Logging is opt-in. The application points its logger at a `LogSink` and passes the same sink to
`Console::logs`. See the [README](https://github.com/rhaiscript/rhai-console#logs) for details.
