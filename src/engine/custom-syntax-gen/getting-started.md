Getting Started
===============

{{#include ../../links.md}}

This example defines `compute`, which evaluates a captured expression and
returns its value.


Install the Generator
---------------------

From the Rhai source repository:

```sh
cargo install --path . --bin rhai-syntax-gen --features bin-features
```

Alternatively, run it directly from the repository:

```sh
cargo run --features bin-features --bin rhai-syntax-gen -- --help
```

[`bin-features`][features] enables the optional [`ungrammar`][Ungrammar] dependency.

```admonish info.small
The generator is a build-time tool; the application does not need [`ungrammar`][Ungrammar]
at runtime.
```


Write the Grammar
-----------------

In the application, create a directory holding a module (say, `compute_syntax`) for the [custom syntax],
then put in a grammar file `compute_syntax/compute.ungram`:

```ungram
Compute = 'compute' value:'$expr$'
```

`compute` is the starting keyword, and `value` names the expression captured
by `$expr$`. Single quotes here are grammar notation, not Rhai string literals.


Generate Registration and Stubs
-------------------------------

From the application directory, run the installed generator:

```sh
cd ./compute_syntax

rhai-syntax-gen --grammar compute.ungram --output compute_syntax.generated --callbacks callbacks.rs --callbacks-module compute_syntax
```

### Output files

`compute_syntax/compute_syntax.generated` contains the parser, capture types, and
registration function.

`compute_syntax/callbacks.rs` is an optional starting point for the implementation.

The generated stub imports the capture types from `crate::compute_syntax`, matching `--callbacks-module`.

```admonish warning.small "The stub needs to be implemented"

The callback stub contains `todo!()` for all handlers and will panic if called.
Replace them with real implementations.

The generator creates the stub file only if it does not already exist,
so later runs preserve handwritten code.
```


Implement a Handler
------------------

Replace `todo!()` in the stub `src/callbacks.rs`:

```rust
use crate::compute_syntax::{SyntaxCaptureValue, SyntaxCaptures};
use rhai::{Dynamic, EvalAltResult, EvalContext};

pub fn handle_compute<'a>(
    context: &mut EvalContext,
    captures: SyntaxCaptures<'a>,
) -> Result<Dynamic, Box<EvalAltResult>> {
    let capture = captures
        .captures
        .iter()
        .find(|capture| capture.name == "value")
        .ok_or("missing value capture")?;

    match &capture.value {
        SyntaxCaptureValue::Expression(expression) => {
            context.eval_expression_tree(expression)
        }
        _ => Err("expected an expression capture".into()),
    }
}
```

```admonish warning.small

There should be one handler function for every rule.

The expression is _not_ evaluated during parsing.

The handler explicitly evaluates it in the current [`EvalContext`]
and returns the resulting [`Dynamic`], propagating any evaluation error.
```


Register and Run
----------------

```rust
// Pull in the generated parser
mod compute_syntax_parser {
    include!("./compute_syntax/compute_syntax.generated");
}

let mut engine = Engine::new();

// Register the 'compute' custom syntax
compute_syntax_parser::register_compute(&mut engine, crate::compute_syntax::handle_compute)?;

let result = engine.eval::<INT>("compute (40 + 2)")?;
assert_eq!(result, 42);
```

The generated parser runs when a script is parsed.

The implementation handler runs when the custom syntax is evaluated;
a compiled script may invoke it multiple times.

Check the grammar, generated registration, and handler into the application
repository.

```admonish info.small "Version check"

See [Regeneration and Project Layout](workflow.md) for checking that
generated code stays current.
```

