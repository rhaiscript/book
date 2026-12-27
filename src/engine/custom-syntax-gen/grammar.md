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
| Repetition            | `('step')*`, `('step')+`, `('step'){2,}`        |
| Repetition (bounded)  | `('step'){0,2}`, `('step'){2}`                  |
| Separated repetition  | `List = 'list' '[' item:'$ident$',* ']'`        |
| Node reference        | `Query = 'find' Part` and `Part = 'step'`       |

* `{n}` means exactly `n` repetitions; `{min,max}` includes both endpoints.

* `*` means zero or more repetitions, `+` means one or more, and `{min,}`
  means at least `min` with no maximum.

* Every named node, including a referenced node, is also validated and generated as a rule.

* Each syntax path must start with a literal discriminator and cannot be empty.

* Recursive references, unsupported markers, and duplicate or ambiguous patterns are rejected.


Unbounded Repetitions
---------------------

### Example

```ungram
Steps = 'steps' 'step'* 'done'

Orders = 'orders' ('order' key:'$ident$')+ 'done'

AtLeastTwo = 'at_least_two' 'step'{2,} 'done'
```

`orders order name order age done` supplies two `key` captures.
Repeats also report [numeric count choices](branches.md#choices).

An unbounded repeat's body must consume at least one segment on every match.
The generator checks this by walking only non-consuming graph edges from the
body's entry to its end, including optional paths and nested repeat controls.
If the end is reachable without consuming a segment, the grammar is rejected.

For example, `('step'?)*` and `('step'*)+` are rejected because their bodies can
match nothing. `'step'* 'step'*` is also rejected because multiple splits of the
same input are ambiguous.

```admonish danger.small "Warning: You trust the script if you don't specify a maximum"
Omitting the maximum opts into trusting the script's repetition length.

The generated parser imposes no hidden runtime count cap.
Specify `{min,max}` when the syntax needs an explicit bound.
```

```admonish warning.small "Parsing long clauses"
Very long, unbounded repeats can be expensive to parse.
```

### Separated Repetitions

A single bare punctuation character immediately before `*` or `+` separates
the repeated unit from the next occurrence.

For example:

```ungram
List = 'list' '[' item:'$ident$',* ']'
```

matches comma-separated identifiers, including an empty list, while:

```ungram
Dotted = 'dotted' '[' item:'$ident$'.+ ']'
```

matches one or more dot-separated identifiers.

The unit, separator, and repeat operator must be adjacent;
whitespace on either side disables this extension.

Longer punctuation runs are rejected because Rhai may tokenize them as one operator.

Separators occur only between items, so trailing separators are not accepted.

Quoted Ungrammar terminals keep their standard meaning, so `'item' ','*` is one
`item` followed by zero or more commas.


Generation Limits
-----------------

Explicit bounds must fit the generator platform's `usize`.
The following limits apply to generation:

| Limit                | Maximum                 |
| -------------------- | ----------------------- |
| Normalized grammar   | 4 MiB (4,194,304 bytes) |
| Repetition nesting   | 128 levels              |
| Graph lowering depth | 256 levels per rule     |
| Graph size           | 65,536 nodes            |
| Lookahead states     | 16,384 total            |
| Lookahead traversal  | 1,000,000 steps total   |

```admonish note.small "What these limits mean"
These are generator limits, not limits on a running Rhai script.

If generation hits a limit, reduce repetition bounds or nesting,
or give overlapping clauses more distinct literal prefixes.
```

```admonish tip.small "TL;DR &ndash; Grammar size considerations"
Each repeat stores one copy of its body, with per-path counters for nested repeats.

Fixed sequences have a precomputed capture layout and need no graph interpreter
in a module containing only fixed sequences.

Validation tracks bounded counters exactly and saturates unbounded counters at
their minimum, since further occurrences have the same possible continuations.
Large explicit bounds, nested counters, and overlapping prefixes can still
increase the number of validation states and exhaust the analysis limits.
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
