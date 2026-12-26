Implementing Handlers
=====================

{{#include ../../links.md}}


Signature
---------

> `Fn(&mut EvalContext, SyntaxCaptures) -> Result<Dynamic, Box<EvalAltResult>>`

`SyntaxCaptures` provide the following:

| Field      | Description         |
| ---------- | ------------------- |
| `captures` | all named captures. |
| `branches` | all branch choices. |


Examples
--------

```admonish info.side "See also"
See [Getting Started](getting-started.md) for a complete application.
```

The examples below show techniques inside a handler whose generated types are in
`crate::generated_syntax`.


Evaluate an Expression
----------------------

### Grammar

```ungram
Compute = 'compute' value:'$expr$'
```

### Implementation

Find the named capture, check its kind, and evaluate it explicitly:

```rust
use crate::generated_syntax::{SyntaxCaptureValue, SyntaxCaptures};
use rhai::{Dynamic, EvalAltResult, EvalContext};

pub fn handle_compute<'a>(
    context: &mut EvalContext,
    captures: SyntaxCaptures<'a>,
) -> Result<Dynamic, Box<EvalAltResult>> {
    let capture = captures.captures.iter()
        .find(|capture| capture.name == "value")
        .ok_or("missing value capture")?;

    match &capture.value {
        SyntaxCaptureValue::Expression(expression) =>
            context.eval_expression_tree(expression),
        _ => Err("expected an expression capture".into()),
    }
}
```

The handler may instead inspect or ignore an expression &ndash;
a handler must explicitly evaluate the expression if that is the intended behavior.

For example, an implementation for:

```ungram
Inspect = 'inspect' name:'$ident$' '(' input:'$expr$' ')' 'then' body:'$block$'
```

can evaluate `input` while leaving `body` unevaluated:

```rust
inspect item (40 + 2) then { throw "not evaluated"; }
```


Read an Identifier
------------------

`$ident$` is also represented as `SyntaxCaptureValue::Expression`.

To read its spelling without resolving a variable, inspect the expression:

```rust
use crate::generated_syntax::SyntaxCaptureValue;

let name = match &capture.value {
    SyntaxCaptureValue::Expression(expression) => 
        expression.get_string_value().ok_or("expected an identifier")?,
    _ => return Err("expected an identifier capture".into()),
};
```

```admonish warning.small "Don't evaluate if you just want the text"
Evaluating it instead asks Rhai for the variable's value and may fail
if the variable is undefined.
```


Match a Group
-------------

A named literal is a `SyntaxCaptureValue::Literal`.

A named group is a `SyntaxCaptureValue::Group` holding a borrowed slice in segment order.

A named raw-text marker is a `SyntaxCaptureValue::Raw`.

### Grammar

```ungram
Inspect = 'inspect' group:('(' input:'$expr$' ')') 'then' body:'$block$'
```

### Implementation

Here, `group` contains `(`, the unevaluated expression, and `)`.

The nested `input` label also supplies a separate named capture.

```rust
use crate::generated_syntax::SyntaxCaptureValue::{Expression, Group, Literal};

match &capture.value {
    Group([Literal("("), Expression(expression), Literal(")")]) => {
        let value = context.eval_expression_tree(expression)?;
        // Use 'value' here.
    }
    _ => return Err("expected a parenthesized expression group".into()),
}
```

Capturing Raw Text
------------------

`$raw$` reads Unicode characters without tokenizing them.

A `$raw$` rule's registration takes an additional character callback after the evaluation handler.

### Grammar

```ungram
RawText = 'raw_text' '{' text:'$raw$'
```

### Implementation

```rust
generated_syntax::register_raw_text(
    &mut engine,
    |_, captures| {
        let capture = captures.captures.iter()
            .find(|capture| capture.name == "text")
            .ok_or("missing raw text")?;

        match capture.value {
            generated_syntax::SyntaxCaptureValue::Raw(text) => Ok(text.to_owned().into()),
            _ => Err("expected raw text".into()),
        }
    },
    |text, ch| {
        if ch == '}' {
            false
        } else {
            text.push(ch);
            true
        }
    },
)?;

assert_eq!(engine.eval::<String>("raw_text {hello 🙂}")?, "hello 🙂");
```

### Callback

The character callback runs during script compilation.

The callback receives the accumulated `String` and the newly read character.

It returns `true` to read another character or `false` to finish.

The character is always consumed, append it if it belongs in the capture.

Each `$raw$` starts with an empty accumulator.

The evaluation handler receives the resulting text as a borrowed
`SyntaxCaptureValue::Raw`, including inside a group.

The generated callback stub includes a `parse_<rule>_raw` function to
implement and pass to registration.

For a single-character terminator, `generated_syntax::raw_until('}')`
is a shortcut for the callback above.

The terminator cannot also match a following grammar literal. If the
surrounding Rhai statement needs a semicolon, provide it separately.

```admonish warning.small "Warning: EOF"
If the callback does not finish before EOF, compilation fails with an
unterminated raw-text error.
```

```admonish warning.small "Grammar restrictions"
`$raw$` rules have additional [grammar restrictions](grammar.md#raw-rules).
```

Optional and Repeated Captures
------------------------------

### Grammar


```ungram
Find = 'find' target:'$expr$' ('where' filter:'$expr$')? ('order' key:'$ident$'){1,3} mode:('ascending' | 'descending')
```

### Implementation

Use `find` or `any` on `captures.captures` to check for the optional `filter`.

Repeated labels yield separate captures, so use `filter` to visit all keys in
source order:

```rust
for key in captures.captures.iter().filter(|capture| capture.name == "key") {
    // Inspect each `key.value`.
}
```

`mode` labels an alternative and appears among the branch choices rather than
as a named capture. See [Branches and Ambiguity](branches.md).

```admonish tip.small "Tip: Use the strings interner"

Use `context.engine().get_interned_string` when the implementation needs to return
a string.
```
