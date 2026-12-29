# liquid

A runtime, parse-then-render [Liquid](https://shopify.github.io/liquid/)-subset
template engine for [Beamtalk](https://beamtalk.dev), modelled on Elixir's
[Solid](https://github.com/edgurgel/solid).

Templates are data, not code: only the tags and filters listed below can run.
Rendered output is never re-scanned, so a variable whose value contains
`{{ ... }}` or `{% ... %}` is emitted literally.

## Installation

```toml
[dependencies]
liquid = { git = "https://github.com/jamesc/beamtalk-liquid", tag = "v0.1.0" }
```

## Usage

```beamtalk
(Liquid parse: "Hello {{ issue.title | upcase }}") andThen: [:template |
  template render: #{"issue" => #{"title" => "fix it"}}]
// => Result ok: "Hello FIX IT"
```

- `Liquid parse: source :: String` returns `Result(LiquidTemplate, LiquidError)`.
  Parse once, render many times.
- `LiquidTemplate render: vars :: Dictionary` returns `Result(String, LiquidError)`.
- `LiquidTemplate render: vars options: #{#strictVariables => true}` records
  undefined variables as errors (see [Strict variables](#strict-variables)).
  Unknown option keys and non-Boolean values are errors.

- `Liquid parse: source options: #{#html => true}` parses a template for HTML
  (see [HTML](#html)).
- `Liquid parseAll: sources options: #{}` parses templates that can use each
  other (see [Templates in templates](#templates-in-templates)).

Variable maps use **string keys** (`#{"issue" => ...}`), as produced by
`asJson`. Symbol keys are not looked up.

In Beamtalk source, write template braces as `\{\{ x }}` and `\{% if x %}`:
`{` starts string interpolation in a Beamtalk string literal.

### The interface

Four classes: `Liquid`, `LiquidTemplate`, `LiquidTemplateSet` and `LiquidError`. What
this README says about them stays as it is until the changelog says otherwise.

All other classes are `internal`: the compiler refuses them in another package,
and they can change at any time. That goes for what is in `LiquidTemplate nodes` and in
the `templates` of both, too: a field can't be `internal`, but these are for liquid itself.

## Supported subset

**Output:** `{{ expr }}` where `expr` is a literal (`"s"`, `'s'`, `1`, `-2`,
`1.5`, `true`, `false`, `nil`, `null`) or a path (`a.b`, `a[0]`, `a["k"]`,
`a[var]`), followed by any number of filters.

**Tags:** `if` / `elsif` / `else` / `endif`, `unless` / `elsif` / `else` /
`endunless`, `for` / `else` / `endfor`, `comment` / `endcomment`,
`raw` / `endraw`, `render`. Blocks nest.

**Whitespace control:** `{%-` and `{{-` strip all whitespace (including
newlines) before the tag; `-%}` and `-}}` strip all whitespace after it.

**Conditions:** operators `==  !=  <>  <  >  <=  >=  contains  and  or`.
`<>` is an alias of `!=`.

**`forloop`:** `index`, `index0`, `rindex`, `rindex0`, `first`, `last`,
`length`, `parentloop`, `name`.

**Filters** (names and semantics as in Solid's `standard_filter.ex`):

| Filter | Behaviour |
|---|---|
| `default: v` | `v` (default `""`) when the input is `nil`, `false`, `""`, `[]` or `{}`; `0` is kept |
| `upcase`, `downcase` | Unicode-aware case change of the stringified input |
| `strip` | trims leading and trailing whitespace |
| `truncate: n, ellipsis` | `n` defaults to 50, ellipsis to `"..."`; the ellipsis counts towards `n` |
| `join: glue` | glue defaults to `" "`; a non-list is a one-element list; nested lists flatten |
| `size` | length of a string (characters), list or map; `0` for anything else |
| `first`, `last` | first / last element of a list or character of a string; `nil` otherwise |
| `escape` | HTML-escapes `& < > " '` |
| `raw` | only [for HTML](#html), as the last filter: the value is HTML already |

Path helpers: `.size` works on lists, strings and maps (a real `size` key wins);
`.first` / `.last` work on lists; list indexes are 0-based and `-1` counts from
the end.

### Semantics worth knowing

- **Truthiness:** only `nil` and `false` are falsy. `0`, `""`, `[]` and `{}` are
  truthy.
- **`and` / `or` have no precedence and are right-associative:**
  `a and b or c` means `a and (b or c)`, and `a or b and c` means
  `a or (b and c)`. Use nested `if` tags to get other groupings. Both sides are
  always evaluated (no short-circuit), so strict-variable errors on either side
  are reported.
- **`contains`:** a string on the left does a substring check (a non-string
  right side is converted to text first); a list on the left tests membership;
  `nil` on either side is `false`; any other left type is `false`.
- **Ordering (`< > <= >=`):** `nil` on either side is `false`; a string against
  a number is a render error (`comparison of String with 3 failed`); two numbers
  or two strings compare normally; any other pairing is `false`.
- **Maps compare `false` for every operator** (including `==` and `!=`).
- **`==` is loose between numbers:** `1 == 1.0` is true.
- **`unless`:** the first branch runs when its condition is falsy; `elsif` and
  `else` act as fallbacks, as for `if`.
- **Extra `else` / `elsif` after an `else` is ignored**, as in Solid: the extra
  clause is parsed and dropped.
- **`comment`:** the body is skipped by scanning for `endcomment`. Tags inside are
  not parsed and malformed markup inside is not an error.
- **`raw`:** the body is emitted literally up to `endraw`. `{%- endraw` trims the
  body's trailing whitespace and `{% raw -%}` trims its leading whitespace.
- **Strings have no escapes.** A `"` string cannot contain `"`; use `'` for that.
  Numbers are integers or floats; a float needs a digit after the dot.
- **Identifiers** may contain `?` and `-` (`my-var`, `ok?`), as in Solid.
- **Output conversion:** `nil` is empty; lists concatenate their elements; maps
  use their printString; numbers and booleans use their display form.

### `for`

```liquid
{% for item in items %}{{ forloop.index }}. {{ item }}
{% else %}nothing{% endfor %}
```

Choices made where the spec leaves room (listed in the PR for the owner):

- `nil` (or an undefined variable) renders the `else` body.
- A scalar (string, number, boolean) iterates once as a one-element list
  (Liquid behaviour).
- A map iterates `[key, value]` pairs (`pair[0]`, `pair[1]`), in the map's
  key order.
- An empty list or map renders the `else` body.

### Templates in templates

```beamtalk
set := (Liquid parseAll: #{
  "page" => "\{% for t in tasks %}\{% render 'line', task: t, mark: '*' %}\{% endfor %}",
  "line" => "\{\{ mark }} \{\{ task.title }}\n"
} options: #{}) unwrap
(set at: "page") render: #{"tasks" => #(#{"title" => "One"})}
// => Result ok: "* One\n"
```

- **`{% render 'name', x: value %}`** renders the template `name` in its place. It
  sees only what is handed over: neither the variables around it nor `forloop`.
  A value is a literal or a path, without filters.
- **The names are those in the set** that the program gives. A template can't read
  a file, and the name is always in quotes, never a variable.
- **`Liquid parseAll: options:`** returns `Result(LiquidTemplateSet, LiquidError)`; the
  options are those of `parse:options:`, for all of the set. `set at: name` is a
  `LiquidTemplate`. Get it once and keep it.
- **All mistakes are found at parsing.** A name that is not there is an
  `#unknown_template` error. Templates that render each other in a circle are a
  `#cycle` error that says which (`a -> b -> a`), also if an `if` would end it.
  More than 100 inside each other are a `#nesting` error.
- An error says in which `template` it is, and `message` names it:
  `parse in 'line' at 1:4: Expression expected`.

### Pieces

A page that sends only what changed needs the fixed text of a template apart
from what is put into it:

```beamtalk
t := (Liquid parse: "<h1>\{\{ name }}</h1><ol>\{% for x in xs %}<li>\{\{ x }}</li>\{% endfor %}</ol>" options: #{#html => true}) unwrap
t shell
// => #("<h1>", "</h1><ol>", "</ol>")
t parts: #{"name" => "A", "xs" => #(1, 2)}
// => Result ok: #("A", #("<li>1</li>", "<li>2</li>"))
```

- **`LiquidTemplate shell`** takes no variables, so it is the same for every render.
  It has one text more than there are parts, `""` where two
  parts touch or one is at an end.
- **`LiquidTemplate parts: vars`** (and `parts: vars options: opts`) has one part for each
  output and each tag at the top level, always at the same place. An `if` or
  `unless` is a String, `""` if nothing in it is taken. A `for` is always a list
  with one String for each item; with nothing to go through it is a list with its
  `else`, or an empty one.
- **A `render` at the top level is no part of its own:** the text and the parts of
  its template take its place, so a `for` in it stays a list.
- Put together, with the lists joined, the pieces are exactly what `render:`
  answers. Whitespace control changes only the `shell`.

**What to write for small updates.** A part is sent whole if anything in it
changes, and so is an entry of a `for`. So keep an `if` around little: put the
text and outputs beside it at the top level, and a long list in a `for` at the
top level, or in a template that a `render` at the top level names. In an `if` or
a `for` they are only text of that part.

### HTML

A template is for plain text unless it is parsed with `#{#html => true}`. Then
every `{{ ... }}` in it is escaped (`& < > " '`), whatever the value is and
wherever it comes from: literals, filter arguments and lists too.

```liquid
<p title="{{ note }}">{{ title | truncate: 40 }}</p>{{ body | raw }}
```

- **`raw` says that a value is finished HTML.** It must be the last filter;
  anything after it is a parse error. Without the mode there is no such filter.
- **A value is escaped once**, after its last filter. So `escape` changes nothing,
  also not in the middle: `{{ x | escape | truncate: 9 }}` cuts the text and
  then escapes it.
- **With `raw`, put `escape` directly before it** if the value isn't HTML: there it
  works as in plain text, and what a later filter adds is not escaped, such as
  `x` in `{{ y | escape | default: x | raw }}`.
- To put markup between the entries of a list, use a `for`
  (`{% for x in xs %}{{ x }}<br>{% endfor %}`), not `join` and `raw`, which would
  leave the entries unescaped.
- A value that looks escaped is text like any other: `&amp;` shows as `&amp;`.
- The text of the template itself, and what is in `{% raw %}`, stays as it is.

**What escaping doesn't cover.** It makes a value safe as text between tags and
in an attribute with quotes. It doesn't help

- in an address (`href`, `src`, `action`, `formaction` and the like):
  `href="{{ url }}"` with `javascript:...` still runs. Check that
  an address begins with `https://` or `http://` before you hand it over, and
  encode what goes into its query;
- in `<script>` and `<style>`, in `style="..."`, and in `onclick="..."` and the
  like, where the browser reads the value as code. Put it into a `data-`
  attribute instead, and let the script use it as text, not as HTML;
- in `srcdoc="..."`, which the browser reads as a page of its own;
- in an attribute without quotes, where a space ends the value: write
  `class="{{ x }}"`, not `class={{ x }}`;
- as the name of a tag or an attribute, or in an HTML comment;
- against characters that turn the direction of the text (such as U+202E),
  which can make a line look like another.

Serve the page as UTF-8. An error can have a value in its `detail`, so escape that too before you show it.

### Which variables a template reads

The compiler doesn't see a misspelt name in a template. A test can, without
rendering every branch:

```beamtalk
testThePageGivesAllThatItsTemplateReads =>
  self assert: (template missingIn: anExampleOfWhatThePageGives) equals: #()
```

- **`LiquidTemplate missingIn: vars`** lists what the template reads in any branch, also in
  those that `vars` wouldn't take and in the templates that it renders, and `vars`
  doesn't have. As in [strict mode](#strict-variables) a key with the value `nil` is there. The
  example needs at least one entry in each list and something where a value can be
  `nil`: what the template reads inside of an empty list or of `nil` counts as
  missing. In a list every entry must have it.
- **`LiquidTemplate reads`** lists all that it reads, as paths from the variables on.
  Variables of a `for` and names of a `render` are followed: `t.title` in
  `for t in tasks` is `tasks[].title`.
- `line: note` says that the template `line` reads `note` but a `render` doesn't hand
  it over. Hand over `note: nil` where there is none.

### Strict variables

With `#{#strictVariables => true}`, a variable path that does not exist is
recorded as an `#undefined_variable` error at the position of the variable. The
variable renders as an empty string, rendering continues, and `render:` returns
an error result carrying every recorded error. The partial text is not
returned.

"Does not exist" means the key is absent (or an index is out of range, or a
parent on the path is `nil`). A key that is present with value `nil`, `false`
or `0` is defined. Only variables that are actually evaluated count, so a typo
inside an untaken `if` branch is not reported. Filters such as
`default` do not rescue an undefined variable in strict mode.

### Errors

`LiquidError` is a tagged error value with:

| Field | Meaning |
|---|---|
| `kind` | `#lex`, `#parse`, `#unknown_tag`, `#unknown_filter`, `#unclosed`, `#nesting`, `#limit`, `#unknown_template`, `#cycle`, `#undefined_variable`, `#render` |
| `line`, `column` | 1-based; **columns count Unicode codepoints**, not bytes |
| `template` | the name of the template in its set, or `""` if it was parsed on its own |
| `detail` | the message, e.g. `Expected 'endif'`, `Filter expected`, `Unknown tag 'x'` |

Parse and strict-render failures can have several errors (Solid accumulates
them and continues). **Choice:** a `LiquidError` describes the *first* error by
source position in its own fields and also carries the others: `errors` returns
every error (primary first, each a LiquidError), `count` their number, and
`rest` the remaining ones. `message` renders `kind at line:column: detail`
(`kind in 'template' at line:column: detail` in a set).
Callers that only care about one error can ignore the list.

### Nesting limit

`if`, `unless` and `for` blocks may nest **100 levels deep**.
The parser is recursive, so the limit bounds its stack use on hostile input.
A block opened at depth 101 fails the parse with a single `#nesting` error,
`Nesting too deep (limit 100)`, positioned at that opener's line and column.
Parsing stops there: ancestors are not reported as unclosed. Siblings do not
accumulate depth, so any number of blocks side by side is fine.

Expressions recurse too (once per `and` / `or`, per `[` subscript and per
filter), so a single `{{ }}` or `{% %}` markup may hold at most **1000 tokens**.
A longer one fails the parse with one `#limit` error,
`Expression too long (limit 1000 tokens)`, at the markup's line and column.
Real templates use tens of tokens per markup.

Within a single tag parsing stops at the first error; the parser then resumes at
the next tag, so independent mistakes in one template are all reported.

## Known divergences from Liquid and Solid

Not supported (deferred): `assign`, `capture`, `case`, `include`, `date`, counters, `tablerow`, `cycle`, `echo`, `for` parameters (`limit`,
`offset`, `reversed`), `break` / `continue`, ranges (`(1..5)`), the `blank` and
`empty` literals, `strict_filters`, and every filter not listed above. A tag
such as `{% assign x = 1 %}` is an error (`#lex` for the `=`, or `#unknown_tag`).

Behaviour that differs:

- **`render`** takes only `name: value` arguments, not `with x as y` or
  `for xs as x`, and needs a comma before each. Unknown names and circles are
  errors at parsing; Liquid finds them while rendering.
- **HTML mode and the filter `raw`** are not in Liquid or Solid, which leave it to
  each output to say `escape`.
- **Unknown filters are a parse error** (`#unknown_filter`). Solid passes the
  value through unchanged unless `strict_filters` is set.
- **Filter arity is checked at parse time** (`upcase: 1` is an error); Solid
  checks at render time. Named filter arguments (`default: x, allow_false: true`)
  are not supported.
- **No filters inside `if` conditions** (Solid allows them behind an option).
- **Error columns count codepoints**; Solid counts bytes.
- **Strict mode returns an error instead of partial text**; Solid returns the
  partial result alongside the errors.
- **`or` propagates a child error** like `and` does. Solid's `or` branch uses
  `=` where `and` uses `<-` (`condition_expression.ex`), so a child error raises
  a `MatchError` there.
- **`first` / `last` on a map** return `nil`; Solid returns a `[key, value]` pair.
- **`nil` in ordering comparisons is always `false`**, including against
  strings. (Solid only special-cases nil against numbers; against strings it
  falls through to Elixir term ordering.)
- **Map keys are strings only.** The engine never creates atoms from template
  text.
- **No `Decimal` arithmetic**; numbers are Beamtalk integers and floats.
- **`forloop.name`** is `"<var>-<collection path>"` as in Liquid; for a literal
  collection it is `"<var>-literal"`.

## Provenance of the semantics

Condition, `for`, `comment`, `raw` and strict-variable semantics follow Solid
(`lexer.ex`, `parser.ex`, `binary_condition.ex`, `condition_expression.ex`,
`tags/if_tag.ex`). Filter semantics were checked against the function bodies
and doctests in Solid's `lib/solid/standard_filter.ex` (Solid's
`test/solid/standard_filter_test.exs` covers only `apply/4` dispatch, not
individual filters).

The leading side of whitespace control (`{%-` trims before the tag), `forloop`
first/last/length, truthiness, `comment`, `raw` and nested `if` are specified
from the Liquid reference rather than from Solid's tests, which do not cover
them; the tests for them are written from that spec.

## Development

```bash
just build
just test
just ci
```

## License

Apache-2.0
