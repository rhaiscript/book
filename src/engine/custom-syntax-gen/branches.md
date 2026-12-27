Branches and Ambiguity
======================

{{#include ../../links.md}}


Choices
-------

Alternative choices are available in `captures.branches`, in grammar order.

### Grammar

```ungram
Multi = 'multi' size:('small' | 'large') length:('short' | 'long')
```

### Implementation

For `multi large short`, the branch list contains:

* `("size", Some(1))`
* `("length", Some(0))`

Alternative numbers always count from zero.

Inspect by label when the syntax contains more than one choice:

```rust
let size = captures.branches.iter().find(|branch| branch.label == "size");
match size.and_then(|branch| branch.choice) {
    Some(0) => { /* small */ }
    Some(1) => { /* large */ }
    _ => return Err("missing or unexpected size branch".into()),
}
```

`captures.branch` is the last selected branch, provided for compatibility.

```admonish info.small "Main branch"
When a match records no choices, the generator supplies one branch named after
the rule with `choice: None`. Real choices have `choice: Some(alternative)`.
```

```admonish info.small "Repetitions"
A repetition with more than one allowed positive count records a branch for
nonzero matches, including [unbounded repeats](grammar.md#unbounded-repetitions).

Index `0` means the smallest allowed positive count, index `1` means one more,
and so on. A zero match records no branch for that repeat.

For example, `'step'{1,3}` and `'step'+` report `Some(count - 1)`,
`'step'{2,}` reports `Some(count - 2)`, and `'step'*` reports
`Some(count - 1)` for positive counts.

A label on a variable-count repeat with a positive minimum names its branch;
labels inside the repeated unit still capture values.

The indices are captured at parse time and stored in the compiled syntax.
```


Rules Sharing a Keyword
-----------------------

Rhai stores one [custom syntax] parser per starting keyword.

The generator combines distinguishable paths that start with the same keyword.

~~~admonish warning.small "`$raw$` rules"
Rules containing `$raw$` are an exception: their starting keywords cannot be
shared with other rule.
~~~

### Grammar


```ungram
Lookup = 'command' 'lookup' value:'$expr$'

Remove = 'command' 'remove' name:'$ident$'
```

### Implementation

Register both using the generated keyword function, with handlers in grammar
order:

```rust
generated_syntax::register_command(&mut engine, handle_lookup, handle_remove)?;
```

```admonish info.small

`register_lookup` and `register_remove` are also available for registering
the rules individually.

However, calling both on the same [`Engine`] replaces the earlier registration.
```

One-Token Look-Ahead
--------------------

~~~admonish info.side.wide "`$raw$` rules"
For rules without `$raw$`, the generated parser uses one token of look-ahead.

`$raw$` rules instead use no look-ahead; see the [grammar restrictions](grammar.md#raw-rules).
~~~

Alternatives may share a prefix: the parser keeps both positions active until
a later token distinguishes them.

Therefore, the system supports distinguishable choices such as:

```ungram
Choose = 'choose' (name:'$ident$' | body:'$block$')

Show = 'show' ('item' 'name' | 'item' 'age')
```

* A block starts with `{`; otherwise the first decision requests an identifier.

* The second rule shares the `item` prefix and decides between `name` and `age`
  after consuming it.

### Rejected Examples

The following examples are rejected:

```ungram
Query = 'find' ('$ident$' | 'fixed')
```

* `fixed` can also be an identifier.

```ungram
Query = 'find' ('$expr$')?
```

* the expression marker overlaps the end of the custom syntax.

```ungram
Query = 'find' ('.' '$ident$')?
```

* `.` could instead begin ordinary property access on the completed result.

Postfixes and operators at a completed syntax boundary have similar restrictions.

```admonish warning.small "Conservative validation"

The generator rejects decisions it cannot prove safe.
Revise the grammar to reduce complexity instead.
```
