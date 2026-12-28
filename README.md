# regex-emela

A regular expression library written in Emela with no external dependencies.
It compiles patterns into a Thompson NFA and runs alternatives in priority order.

## Example

From a test in this repository, import the library as `Lib`.

```emela
import Lib.{Match}

@test
fn ticket_numbers() {
  ticket = Lib.compile("(?i)[a-z]+-\\d+")
  assert Lib.is_match(ticket, "Fix ABC-42")
  assert Lib.full_match(ticket, "abc-7")
  assert Lib.find(ticket, "Fix ABC-42") == Some(Match(text: "ABC-42", start: 4, end: 10))
  assert Lib.replace_all(ticket, "ABC-42 and xy-1", "#") == "# and #"
}
```

## API

Call `compile(source)` once and reuse the returned `Pattern`.
Invalid or oversized patterns raise `SyntaxError(message: String)`.

| Function | Result |
| --- | --- |
| `is_match(pattern, text)` | Whether any substring matches |
| `full_match(pattern, text)` | Whether the entire input matches |
| `find(pattern, text)` | First match as `Option[Match]` |
| `find_all(pattern, text)` | Non-overlapping matches as `List[Match]` |
| `captures(pattern, text)` | First match and numbered captures as `Option[List[Option[Match]]]` |
| `replace(pattern, text, replacement)` | Replace the first match with literal text |
| `replace_all(pattern, text, replacement)` | Replace every non-overlapping match with literal text |
| `split(pattern, text)` | Fields between matches, including empty fields |

A `Match` contains `text`, a zero-based `start`, and an exclusive `end`.
Offsets count Unicode code points, so a combining mark takes its own position.
Search starts at the earliest possible position and tries alternatives from left to right.
For example, `a|ab` finds `a` in `ab`, while `full_match` succeeds with the second branch.
After an empty match, iteration advances one code point and stops if already at the end.

Capture zero is the entire match.
Groups are numbered by opening parenthesis, starting at one.
A skipped group yields `None`, and a participating empty group yields a match with equal offsets.
Replacement strings are literal, including `$1`.

## Syntax

- Literals, concatenation, alternation (`a|b`), and `.` for any code point except LF.
- Character classes such as `[abc]`, `[a-z]`, and `[^0-9]`.
- Capturing groups `(...)` and non-capturing groups `(?:...)`.
- Greedy repetitions `*`, `+`, `?`, `{n}`, `{n,}`, and `{n,m}`.
  Append `?` for lazy matching.
- Input anchors `^` and `$`, word boundaries `\b`, and non-boundaries `\B`.
- ASCII digits `\d`, word characters `\w` (letters, digits, underscore), whitespace `\s`, and their complements `\D`, `\W`, `\S`.
- Escape metacharacters with a backslash.
  Control escapes include `\n`, `\r`, `\t`, `\f`, and `\v`.
- One leading flag group such as `(?ims)` enables ASCII case folding (`i`), LF line anchors (`m`), and dot matching LF (`s`).

Backreferences and lookaround are unsupported.
Compilation limits group nesting to 100 levels, explicit repeat counts to 1,000, compiled instructions to 20,000, and expanded expression visits to 50,000.

## Development

Use Emela 0.29.2 and Node.js 22 or later.

```sh
emela check
emela fmt --check src test
emela test
```
