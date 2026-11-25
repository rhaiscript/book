Data Quality Functions
======================

{{#include ../links.md}}

`rhai-data-quality` provides reusable Rhai [functions] for cleaning business data: contact and
company records, dates, numbers and money, and text.

Every function is pure and uses only core Rhai, with no extra Rust functions outside of the standard
library, file access or regular expressions, so the modules run in any Rhai engine, including
sandboxed ones such as [Neblex Integration Fabric](https://www.neblex.com/integration-fabric) Code steps.

Use them from Rust as a crate, or load the `.rhai` files directly.

> On `GitHub`: [`rhaiscript/rhai-data-quality`](https://github.com/rhaiscript/rhai-data-quality)


Modules
-------

| Module                                                                                                   | Description                                                                                                                                                                                                                                                                              |
| -------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [data-quality](https://github.com/rhaiscript/rhai-data-quality/blob/main/data-quality/data-quality.rhai) | Cleans and checks contact and company records: emails (including disposable addresses), phone numbers, names, company names, domains, URLs, US ZIP codes and states, Canadian and UK postcodes, country codes, Luhn check digits, match keys for people and websites, and missing fields |
| [dates](https://github.com/rhaiscript/rhai-data-quality/blob/main/dates/dates.rhai)                      | Reads dates written in common formats into `YYYY-MM-DD`, converts Excel serial dates and Unix timestamps, counts and adds days and working days, and gives the weekday, ISO week, end of month, quarter, fiscal year and quarter, months and ages                                        |
| [numbers](https://github.com/rhaiscript/rhai-data-quality/blob/main/numbers/numbers.rhai)                | Reads numbers and amounts written in US or European formats, percentages and currency codes; banker's rounding, display formatting, percent change, safe division, durations, currency rounding, amounts in words and clamping                                                           |
| [text](https://github.com/rhaiscript/rhai-data-quality/blob/main/text/text.rhai)                         | Everyday text clean-up: remove accents, slugs, truncate at a word, initials, mask the middle of a value, left-pad codes, strip HTML snippets, count words, title, snake, camel and kebab case, hashtags and mentions, and typographic quotes and dashes to plain text                    |
