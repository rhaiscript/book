Grammar Reference
=================

{{#include ../../links.md}}


Things to Know
--------------

* Each [Ungrammar] node becomes a generated `register_`_node_ function with a
  normalized snake_case Rust name.

* For example, `UserRead` becomes `register_user_read` and `HTTPServer` becomes
  `register_http_server`.

* Callback stubs use the same conversion, for example `handle_user_read`.

* Names that normalize to the same Rust identifier are rejected.

* When upgrading generated code from the earlier lowercase-only naming scheme,
  update existing callback files and registration call sites manually; callback
  files are write-once.

* Single-quoted strings denote syntax tokens &ndash; they are not Rhai characters.


Example
-------

```text
Find = 'find' target:'$expr$' ('where' filter:'$expr$')? ('order' key:'$ident$'){1,3} mode:('ascending' | 'descending')
```

This grammar accepts:

```rust
find 42 order name ascending

find 42 where true order name order age descending
```

The `filter` capture is absent without `where`. Each `order` clause supplies
another capture named `key`; `mode` identifies the selected alternative.


Supported Constructs
--------------------

| Construct             | Example                                         |
| --------------------- | ----------------------------------------------- |
| Literal token         | `'find'`, `'('`, `')'`                          |
| Rhai marker           | `'$ident$'`, `'$expr$'`, `'$block$'`, `'$raw$'` |
| Named capture         | `value:'$expr$'`, `group:('(' '$expr$' ')')`    |
| Sequence and grouping | `'open' '(' '$expr$' ')'`                       |
| Alternative           | `('small' \| 'large')`                          |
| Optional clause       | `('where' filter:'$expr$')?`                    |
| Bounded repetition    | `('step'){0,2}`, `('step'){2}`                  |
| Node reference        | `Query = 'find' Part` and `Part = 'step'`       |

* `{n}` means exactly `n` repetitions; `{min,max}` includes both endpoints.

* Bounded repetition is a generator extension to [Ungrammar].

* Alternatives and bounded repetitions are compiled into a graph, rather than
  expanded into complete variants.

* Every named node, including a referenced node, is also validated and generated as a rule.

* Each syntax path must start with a literal discriminator and cannot be empty.

* Recursive references, unbounded `*`, unsupported markers, and duplicate
  or ambiguous patterns are rejected.

Generation Limits
-----------------

There is no maximum repetition count.

However, bounds must fit the generator platform's `usize`, and the following limits apply
to the grammar as a whole:

| Limit                      | Maximum                 |
| -------------------------- | ----------------------- |
| Normalized grammar         | 4 MiB (4,194,304 bytes) |
| Bounded repetition nesting | 128 levels              |
| Graph lowering depth       | 256 levels per rule     |
| Graph size                 | 65,536 nodes            |
| Lookahead states           | 16,384 total            |
| Lookahead traversal        | 1,000,000 steps total   |

```admonish note.small "What these limits mean"
These are generator limits, not limits on a running Rhai script.

If generation hits a limit, reduce repetition bounds or nesting,
or give overlapping clauses more distinct literal prefixes.
```

```admonish tip.small "TL;DR &ndash; Grammar size considerations"
A bounded repeat adds a copy of its unit for each possible occurrence, so
large bounds, nested repeats, and reused rules can still produce large graphs.

The practical maximum bound depends on the repeated unit and the rest of the
grammar. Overlapping prefixes can also increase lookahead analysis work.
```


Markers
-------

| Marker    | Meaning            | Handler capture                   |
| --------- | ------------------ | --------------------------------- |
| `$ident$` | an identifier      | unevaluated identifier expression |
| `$expr$`  | a Rhai expression  | unevaluated expression            |
| `$block$` | a statements block | unevaluated block expression      |
| `$raw$`   | raw characters     | text from a character callback    |

```admonish danger.small "Limited markers support"

Unlike the full [custom syntax] API, only these four markers are supported.
```

### `$raw$` rules

```admonish info.side "See also"
See [Capturing Raw Text](handlers.md#capturing-raw-text) for the callback and
its termination behavior.
```

A rule containing `$raw$` uses no look-ahead. After the starting keyword it
must be a fixed sequence: alternatives, optional clauses, and variable-count
repetitions are not supported.

The starting keyword also cannot be shared with any other rule.

`$raw$` must immediately follow a literal, not another marker. A literal can
separate an expression or another marker from `$raw$`.

Other rules in the same grammar retain their usual look-ahead behavior.


Implementation
--------------

See [Implementing Handlers](handlers.md) for inspecting and evaluating captured expressions.

```admonish warning.small "Expression boundaries"

Test real scripts with your grammar, especially expressions adjacent to clause
keywords and ordinary postfix access after a completed syntax.

A successful generation does not replace tests of the behavior your application expects.
```

```admonish danger.small

Generated code uses `Engine::register_custom_syntax_with_state_raw` for ordinary
rules and `Engine::register_custom_syntax_without_look_ahead_raw` for `$raw$` rules.

Custom operators or disabled symbols needed by a grammar must be registered on the
[`Engine`] by the embedding application, as required by that API.

Grammar too complex are rejected; see [Branches and Ambiguity](branches.md).
```
