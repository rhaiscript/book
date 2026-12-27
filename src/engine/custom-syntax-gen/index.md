Generate From EBNF Grammar
==========================

{{#include ../../links.md}}


The Custom Syntax Generator
--------------------------

The experimental `rhai-syntax-gen` tool generates Rust registration code for
[custom syntax] from a small subset of [Ungrammar] notation, extended with
bounded and unbounded repetition.

The grammar describes the _shape_ of the syntax. Generated code registers a
custom parser and delivers named captures and branch choices to handwritten
Rust handlers. Rhai itself parses expressions and statements blocks; the
handler decides whether to evaluate them.

```admonish warning "Important: Use the supported subset"

The input is [Ungrammar] with generator-specific extensions, **not arbitrary
EBNF**. The generator rejects unsupported and ambiguous grammars rather than
trying to infer the intended parse.

See the [grammar reference](grammar.md).
```


Typical Workflow
----------------

1) Write a [grammar][Ungrammar] and generate a Rust registration file.

2) Implement handlers for the generated registration.

3) Register the [custom syntax] on an [`Engine`] and test it with actual scripts.

4) Check in both grammar and generated code, and check regeneration in CI.

Start with [Getting Started](getting-started.md), then see
[Implementing Handlers](handlers.md) for capture and evaluation examples.

The [branching guide](branches.md) explains shared keywords and one-token
lookahead; [Regeneration and Project Layout](workflow.md) covers the CLI and
working with multiple grammars.

```admonish tip "Custom syntax is still custom syntax"

The generator uses the low-level custom-syntax API. The usual advice to prefer
ordinary language syntax and [custom operators] where possible still applies.
```
