Regeneration and Project Layout
===============================

{{#include ../../links.md}}

Generated files each define their own capture types.

Keep each generated grammar in a separate Rust module to avoid names duplication:

```rust
mod first_syntax {
    include!("first.generated");
}
mod second_syntax {
    include!("second.generated");
}
```

Their types are distinct: a handler for one module takes that module's
`SyntaxCaptures`, not the other module's type.

A convenient project layout keeps each grammar, generated registration,
and handwritten handlers together.

Generated callback stubs import from `crate::<module>` using the supplied
`--callbacks-module`; put the generated module where that import resolves,
or adjust the write-once stub.


Regenerate and Check
--------------------

Check the grammar and generated registration into the application repository.

When the grammar changes, rerun the generator with the same options.

The registration file is updated; an existing callback file is never overwritten.

Review the handler when captures or branches change.

```admonish danger.small "Important: Recompile after changes"
Recompile scripts and rebuild any [Rhai Grain] [bytecodes] using the generated syntax
after changing the generator or grammar.

A compiled [`AST`] is not portable across grammar or generator version changes.
```

Use a pinned generator version and the same options in CI:

```sh
rhai-syntax-gen --grammar src/compute.ungram --output src/generated_syntax.generated --callbacks src/callbacks.rs --callbacks-module generated_syntax --check
```

`--check` requires `--output`. It compares the registration file exactly and
fails if it is missing or different. It checks a requested callback file only
for existence, not for matching contents; it never updates either file.
Formatting the generated file, including automatic formatting of a `.rs`
file, can make the check fail.

```admonish tip.small "Test the implementation"
A freshness check does not test handler semantics.

Add application tests for actual scripts, expression boundaries,
captures, error paths, and side effects.
```


Renamed Rhai Dependency
----------------------

If Rhai is imported under a different Rust crate name, specify the same
`--rhai-crate` option when generating, creating stubs, and checking:

```sh
rhai-syntax-gen --grammar src/compute.ungram --output src/generated_syntax.generated --rhai-crate renamed_rhai

rhai-syntax-gen --grammar src/compute.ungram --output src/generated_syntax.generated --rhai-crate renamed_rhai --check
```

The option accepts one Rust identifier, including a raw identifier such as
`r#type`; it does not accept a module path.


Command Reference
-----------------

| Option                      | Meaning                                                                                  |
| --------------------------- | ---------------------------------------------------------------------------------------- |
| `--grammar <file>`          | Read the grammar. Required.                                                              |
| `--output <file>`           | Write registration; omit to print it to stdout.                                          |
| `--callbacks <file>`        | Create handler stubs if the file does not exist.                                         |
| `--callbacks-module <name>` | Module used by stub imports; defaults to `generated_syntax`.                             |
| `--rhai-crate <name>`       | Rust crate identifier for Rhai; defaults to `rhai`.                                      |
| `--check`                   | Check registration freshness and requested callback-file existence. Requires `--output`. |
| `--help`, `-h`              | Show CLI help.                                                                           |

For the complete example, see [Getting Started](getting-started.md).
