# Rendering diagnostics

## Connect a lexer or parser

Give Errie the exact source string your tool read. Offsets are zero-based UTF-8
bytes and the end is exclusive. Use equal offsets for a point, including EOF.
If a producer has no location, build the report without calling `at`.

- **Lexie** supplies offsets through `lexeme.span.start.byte_offset` and
  `lexeme.span.end.byte_offset`.
- **Parsie** receives a callback that returns a token’s optional byte range.
  Use the resulting parse error’s `span` and build the message from its
  `expected` and `found` fields.
- **Custom tools** can pass their own byte ranges directly, including scanners
  and parsers that produce errors before they create a token.

## Rendering

Use `render(source, report)` for stable ASCII. Pass a theme to
`render_with(source, report, theme)` to choose a different presentation.

| Theme | Output |
| --- | --- |
| `errie.plain()` | ASCII frame without color |
| `errie.unicode()` | Unicode frame without color |
| `errie.colour()` | Unicode frame with terminal colors |

Adjust the frame, marker, note prefix, palette, and tab width independently.

```pooka
module main

import errie
import pooka/io

main() {
  let source = errie.Source("input.txt", "name =")
  let report = errie.error("Missing name")
    .at(errie.Span(6, 6), "expected a name")
  let theme = errie.unicode()
    .with_frame(errie.Frame("┌─", "│", "~", "└─", "hint:"))
    .with_palette(errie.Palette("1;31", "1;33", "90", "36"))
    .with_label_colour("34")
    .with_tab_width(2)
  io.eprintln(errie.render_with(source, report, theme))
}
```

Palette values are ANSI SGR parameters. Use an empty string to disable styling
for a role. The caller chooses when to emit colour. A CLI can check whether stderr is a
terminal and honour `NO_COLOR` before selecting a theme.

Use `at(span, message)` for the primary label and `with_label(span, message)`
for each related location in the same source. All excerpts share a gutter
sized to the largest displayed line number. Use `with_note(text)` for
details that belong below the excerpts. Labels and notes keep insertion order.

Each span can cover several lines. Locations are
one-based and tabs expand to four spaces by default. Other graphemes count as
one display cell. Wide characters may occupy more room in some terminals.
