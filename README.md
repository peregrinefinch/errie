# Errie

[![Package Version](https://img.shields.io/hexpm/v/errie?style=for-the-badge&color=75618E)](https://hex.pm/packages/errie)
[![Hex Docs](https://img.shields.io/website?url=https%3A%2F%2Ferrie.hexdocs.pm%2F&style=for-the-badge&label=hex&up_message=docs&up_color=FF891F&down_message=not%20found&down_color=lightgrey)](https://errie.hexdocs.pm/)
[![Tests](https://img.shields.io/github/actions/workflow/status/peregrinefinch/errie/test.yml?branch=main&style=for-the-badge&label=tests)](https://github.com/peregrinefinch/errie/actions/workflows/test.yml)

Turn byte ranges into readable diagnostics with source excerpts, carets, and notes.

## Installation

```sh
pooka add errie
```

```pooka
module main

import errie
import pooka/io

main() {
  let source = errie.Source("example.txt", "let count = @")
  let report = errie.error("Unexpected character")
    .at(errie.Span(12, 13), "a value should start here")
    .with_note("Try a number or a name")
  io.eprintln(errie.render_with(source, report, errie.unicode()))
}
```

See the [guide](docs/guide.md) for lexer and parser integration and terminal themes.

## Licence

Apache 2.0. See [LICENSE](LICENSE).
