# The rules of YAML 2.0

*Updated 2026-11-14*

The design, rule by rule, as the user sets them. Keep the user's wording for
each rule, and keep what the agent derived from it marked as such until the
user confirms it.

**Clean break.** The user chose this on 2026-11-03, over a subset that today's
parsers could read. YAML 2.0 need not be readable by existing parsers.

**The aim.** The user, 2026-11-03: simplify YAML as much as we can. The app
then interprets the data as it sees fit, or a YAML Schema types it.

## Rule 1: all scalars are just strings

The user, 2026-11-03.

Confirmed by the user, 2026-11-03: types come from the app or a YAML Schema,
never from the document.

Tags: the user doubts they're needed, since the schema handles typing
(2026-11-03). Node tags are out. The one need that turned up is a whole
document's name, `--- !name`, under YAML Schema. `%TAG` goes with them. Apps that
use tags as syntax (CloudFormation `!Ref`, GitLab `!reference`, Home
Assistant `!include`) would have to use ordinary mappings instead.

Measured 2026-11-06, on the 4,026 of 4,500 files PyYAML's events read: 721 tag uses in 177 files
(4.4%): MkDocs 144, Rails 17, GitLab 13, Kubernetes 2, Jekyll 1. None states a standard type. 179
are bare `!`, all in Rails, which says "a string". 542 are application marks or classes
(`!!python/name` 283, `!reference` 126, `!Ref` 43, `!ENV` 32). So a schema replaces almost nothing
tags do in these files; keys and application changes do. The sample has next to no CloudFormation
or Home Assistant, so it says little about formats built on tags.

The user asked whether naming only documents is a mistake, weighed it against a tag per node, and
chose to keep names per document (2026-11-06). For a tag per node: tagged formats keep working, a mark
can't clash with data, values of one shape can be told apart, and it is the smaller break. Against:
a nested value has nowhere to keep a name; an unregistered name needs a rule (PyYAML `safe_load` refuses
`!person`, Psych `safe_load` drops it with no error); a tag and a schema can disagree; and `!` would
become syntax, so `!int` would stop being a plain string and part 2 would need a new spelling. Adding
tags later changes nothing already written, because each file declares its version. If the core team
insists, the cheapest version is a tag delivered beside the node, a list of tags the application
accepts, refusal of any other, and a new schema spelling. The reason in part 1, section 13.1, and in
the covering note is now the data model, with MkDocs added (`a679bd6`).

Follows from it (proposed, left open for the core team):

- No implicit typing. `no`, `on`, `0755`, `22:22`, `1E-12`, `2001-12-14`,
  `~` and `null` are all text.
- Quoting doesn't change the value: `42`, `"42"` and `'42'` are the same
  string. Quotes only decide which characters can be written.
- Scalar keys compare as strings: `1` and `"1"` are the same key.
- The data model so far: string, sequence, mapping.
- Cost: JSON stops being a subset in meaning. `{"a": 1}` still parses, but
  the value is the string `1`, and a JSON to YAML 2.0 to JSON round trip
  loses types unless something supplies them.

Probably, the user said on 2026-11-03: `key:` is the empty string, and the app
or schema decides what that means. Watch for whether a null value turns out
to be needed.

## Reuse: merge and definition documents

All 2026-11-03. The user answered "I think so" to definition documents
replacing `&` on nodes, to no references inside them, and to `:` as the
separator.

**Merge stays**, as far as the user can see: it has proven too useful to
remove. The user's view is that YAML 1.2 dropping it is probably part of why
nobody has fully adopted 1.2.

**References are paths, not names** (the user's idea). Every node already has
an address, so `&name` is a second naming system. Anchor names go.

**Backward only** (the user chose). The consumer never waits, a bad reference
fails at its own line, and forward references could still be allowed later
without breaking any file.

**Definition documents** (the user's idea). Only a document opened with
`--- &` can be referenced:

```yaml
--- &
defaults:
  adapter: postgres
versions:
  app: 1.4
---
development:
  <<: *defaults
  image: *versions:app
```

- Every reference, not just merge, targets an earlier `--- &` document. Any
  other `&` is an error, so 1.x anchors fail loudly.
- In a `--- &` document a reference works as it does anywhere: it looks backward, at
  earlier entries, so an entry can't name itself, and one that replaces another may
  name the old one. A `<<:` at the top of the `--- &` document itself is refused. The
  user agreed on 2026-11-04, after @oyl's review. This replaces the rule of 2026-11-03,
  which allowed only `<<` at the top of an entry: the size limit now bounds growth, and
  that rule refused GitLab's `.build:` with `script:` holding `-<< *.setup`.
- Structure alone doesn't bound growth: a 1 MB file with a 500 KB entry and 100,000
  `- *a` lines expands to about 50 GB. Hence the size limit.
- Size limit: one total, the user's choice (2026-11-04, "set a total upper limit, and
  no matter what one stream has or is, if it passes that mem limit it errors out"),
  replacing the proposed 100 times `written`, which bounded growth but not memory: a
  1 GB file could add 100 GB. A parser counts the size of what it will deliver as it
  reads, 1 per node plus the bytes of each scalar, and a reference adds the full size
  of what it names, with no dedupe. Past the limit it stops with an error. It counts
  and refuses before allocating, since a real out-of-memory usually kills the process
  with nothing to catch; so the unit is this size, not RAM. The spec gives a default
  of 64 MiB, and an app may set it higher or lower (the user, 2026-11-04, "yes"). A refusal is loud, not
  different data, so a setting doesn't break "same bytes, same data". A big plain file
  counts too, and needs the app to raise it. A small file can reach the limit, so a
  service reading untrusted input should lower it. Shared nodes aren't the answer: a
  merge copies its key list anyway, see landscape.md. They stay a parser's choice.
- **Size limit, two numbers.** The user chose this on 2026-11-05 ("why not track actual
  memory? and maybe enve what it would cost to fully instantiate"). Held is the data as
  written, with a reference, `<<:` and `-<<` each counting 1. Full is the size with no
  references left, worked out by addition, so nothing is built: a 702-byte doubling chain
  came to 3.3 trillion in under a millisecond. Both cover the table in scope and the
  document being read, and a delivered document leaves both. Every interface applies the
  limit to held, and a normal load also applies it to full, refusing up front, because its
  program will usually walk the data. An interface that keeps references applies it to held
  alone, and whatever expands them later checks full and levels first. An interface
  delivering several documents at once adds up each number it applies. It is still one
  setting. This replaces the count per stream and then per document,
  and @oyl's count on the stream. A reference costs one node in Oyl's tree, so a stream
  naming a 1 MB entry 1,000 times holds almost nothing and should read. Held stands in for
  real memory so that every parser gets the same number: Oyl could track real memory,
  since every allocation in a parse goes through `oyl_arena.c`, but another parser's figure
  would differ.
- **Shared tables need a reset.** The user asked for this through @oyl (2026-11-05), and
  chose the agent's form over @oyl's third count ("apply the fixes", 2026-11-05). A
  replacement comes off full but stays in held, and `...` takes the table to 0 in both, so a
  stream that keeps replacing entries has to write `...` now and then. An interface keeping
  references and delivering several documents takes nothing off at `...`, since its documents
  still name the old tables. Held stays linear: an entry grown by one item per document adds
  a few units each time. A fixed-width full stops at its largest value
  and never wraps. In `2d5a90d`. See [review.md](review.md).
- `-<<` can go anywhere in a `--- &` entry. A chain of entries can still double each
  time, and the user and the agent left that to the size limit (2026-11-04), which
  refuses by adding up sizes, before allocating anything.
- Nesting: every parser must accept 256 levels and may refuse past that, but never crash.
  Levels count with references followed, by addition, the outermost collection being the
  first (the user, 2026-11-05, in `2d5a90d`).
  The user agreed to a minimum on 2026-11-04. 256 is the agent's pick, and the user
  accepted it as a minimum (2026-11-04): the deepest of the 4,241 real files that parse is 21.

**Path syntax** (the user chose `:`). Fewest clashes (landscape.md): keys
holding `:` in 1 of 2,995 files, `/` in 19, `.` in 160. It needs no new scanner
rule, since a plain scalar already ends at `:` plus a space. The user's
refinement: only a single `:` separates, so `Fn::Sub` is one key and only
`foo:bar` needs quoting or escaping.

Proposed, left open for the core team unless marked as the user's (see status.md):

- Verbatim keys, the user's idea after 1.x's `!<...>` (confirmed 2026-11-04: "works much
  better and rids us of the potential ambiguity"): `<...>` holds one key, taken
  literally, anywhere in a path. `*<a:foo:bar>` is one key,
  `*<a:foo>:bar` that key then `bar`, and `*a:<foo:bar>` `a` then that key. It replaces
  the agent's `*a:"foo:bar"`, which the user found made no sense, and doubling
  (`.deps::rocm`), which would make `*a:Fn::Sub` mean `Fn:Sub`. A ban on `:` in entry
  names was also tried and dropped ("Yuck! keys with colons"), so entry names can hold
  any key text. In GitLab, 21 of 126 real paths need it, all at the entry name:
  `*<.deps:rocm>:before_script`.
- A `--- &` document is a mapping and is never delivered as data, which replaces
  Compose's `x-` keys and GitLab's hidden jobs. Block or flow: the user preferred block
  only, but asked for a technical reason, and there wasn't one (2026-11-04), so a JSON
  object can be a table.
- A document name stays stricter than YAML's URI characters (the user, 2026-11-04): at
  the very least no `:`, which would let schemes back in and give one thing several
  names, and no `%` escapes. The agent first said escapes give one name two spellings,
  which the user rightly doubted: 1.2 decodes them (`%41` is `A`), and has them to write
  characters a tag can't otherwise hold. ASCII-only names were dropped the same day: "we
  can't do that. not fair to the chinese." So other scripts are written directly, using
  XML 1.0's name ranges (the agent's pick, no Unicode tables), which leaves escapes
  nothing to do, and `%3A` is refused "for the same reason `:` is". The other URI marks
  are open in section 14 of the draft.
- It stays in scope until the next `...`, so several documents can share it, and
  prepending one shares definitions across files with no include feature.
- Several `--- &` documents: the user chose, 2026-11-04. A stream's table starts empty,
  and `...` empties it (the user's idea, instead of per-document tables). Between `...`
  lines a later `--- &` replaces an entry it repeats, as a later `<<:` line does, and a
  repeat inside one `--- &` is refused, as in any mapping. References take what the
  entry holds as they are read, so a replacement never changes an earlier document or entry. An entry may name
  the one it replaces, which extends it (the agent's addition, the user agreed the same
  day: it needs no rule, since references look backward and the old entry is still there).
  Two other ways were dropped: refusing every repeat, and each `--- &` replacing the
  whole table. `read_stream` in the prototype still gathers one table per stream.
- `<<` is an indicator like `-`, not a key: the user, 2026-11-04, "It's not really a
  key, is it." A parser never delivers it. So Rule 1 has no exception here: an
  indicator isn't a scalar, so quoting one changes nothing about any value.
- It keeps its colon: `<<: *a` (the user, 2026-11-04, reversing `<< *a` of the same
  day: "It's just makes it more obvious, even if it is not an actual key."). So one
  spelling. A plain `<<:` always merges and takes one reference, `<<: [*a, *b]` is an
  error, and `"<<":` is the literal key. CircleCI's `<< parameters.x >>` stays text.
- Sequence merge: `-<< *s`, raised by the user, accepted 2026-11-04 ("perfect", then
  "yes"). It replaces itself with the items of `s`,
  which must be a sequence. One token, a space, then a reference, so anything else
  stays text. Any position, any number: nothing can clash, and position is the point.
  Plain concatenation, no dedupe. No colon (the user, 2026-11-04), since items have none, and
  `- <<: *a` (an item that is a mapping with merged keys) then differs from `-<< *a`
  by more than a space. A shape check also tells them apart: `<<:` needs a mapping,
  `-<<` a sequence.
  In a `--- &` entry, two `-<<` of the entry before double each time, unlike `<<:`,
  whose keys collapse, so the size limit above is what stops that.
- Flow collections, **proposed** (the user asked, 2026-11-04): both work, by the same
  rules, if flow stays, as proposed below. `{<<: *a, x: 1}` with `<<:` first, and
  `[-<< *s, x]` at any position. A reference ends at `,`, `]` or `}`, so a path key
  holding those needs `<...>` inside flow. `[<<: *a, x]` is
  a one-pair mapping item, as in 1.x, unless that form is cut below. Real use of either
  in flow: none (landscape.md).
- A reference names exactly one node, and a parser may share it or copy it, so an
  application that changes delivered data can't assume either. The user chose this on
  2026-11-04 ("I would not forbid that"): a write through a shared node is how the
  document is spelled, may be wanted, and copying first is easy. It replaces "a copy, so
  the data stays a tree" and "share memory only if no application can tell". A writable
  tree can offer both kinds of edit. In `2d5a90d`. Nothing is writable while
  parsing (the user, 2026-11-04: a writable structure "should not be wriable until it is
  manifest -- not while it is parsing"), so a change can't reach a later document. Data
  built one document at a time shares nothing between documents, and sharing across them
  takes one build after the stream is read (2026-11-05). Oyl already works this
  way: `oyl_parse_tree` gives a read-only tree per document, with no write functions, and
  an alias is a 32-byte node holding its target's index. Its aliases stay inside one
  document's tree today, so references into a table that spans documents are new work.
  Part 2
  will need to allow for it too: a reference under two schema types can't share its
  typed result.
- A query (YPATH proper: wildcards, filters, many nodes) is for tools, and is a
  later question.
- Keys only, no sequence indices (the user, 2026-11-04: fine for now, "it can alwasy
  be revisted"): `*steps:0` would still resolve after someone inserts a step, to the
  wrong one. A path through a sequence is an error, so allowing indices later changes
  no working file. Reuse in sequences works (`- *checkout`).
- A reference can't be a key: `*foo: x` stays an error for now, as agreed under Keys
  (2026-11-03). Real use: none in 4,164 public files parsed, 161 of them using
  references (2026-11-04). 1.x allows `*foo : x`.
- Cost: the upgrade moves text. A base that is also real data moves out and
  stays as `web: *web`.

Dropped: a bare `&` on nodes (`defaults: &`). It kept the parser's hint of what
to retain, but definition documents do that with fewer rules.

## How a file says it is 2.0

**`%YAML 2.0` is required** (the user chose, 2026-11-03), and can be relaxed
once 2.0 has taken over; dropping it then breaks no file. Without it a clean
break reopens the original mine, since an old parser reads a 2.0 file silently
and wrongly. Tested 2026-11-03 on PyYAML, libyaml and Psych: `country: NO` with
no directive reads as false in all three, and `%YAML 2.0` is refused in all
three.

Proposed, left open for the core team: it goes on the first line, `---` isn't needed
after it, and a 2.0 parser treats a file without it as not 2.0, refusing it or
handing it to a 1.x mode.

## Keys

Agreed by the user, 2026-11-03:

- Keys are strings only, and `?` goes.
- No limit on key length (the user, 2026-11-04). 1.x's 1024 limit only bounded lookahead,
  which flow keys needed. A 2.0 key is one line.
- A duplicate key is an error, including `1` and `"1"` in one mapping.
  Finding repeats must not grow with the square of the keys, even in a stream written to
  force it (the user, 2026-11-04). This limits growth, not technique: a parser may scan
  a short list and change method as a mapping grows, and a fixed-seed hash doesn't pass.
  The user asked on 2026-11-04 whether the cost of checking argues for replacing instead.
  It doesn't: replacing needs the same lookup, and merges need it anyway. Of 4,163 public
  files, 64 repeat a key, 51 of those with different values, one of them on purpose: see
  [landscape.md](landscape.md). PyYAML and Psych keep the last and go-yaml refuses, and
  that disagreement is the reason.
- A Hash with non-string keys is written as a sequence of pairs, and a schema
  brings it back: `- [[1, 2], origin]`.
- A reference key (`*foo:`, the user's idea) stays an error for now. Allowing it
  later breaks no file.

Why: keys then fit every language's map. Only Ruby gained from the old form.
Tested 2026-11-03: Psych round trips such keys, PyYAML refuses them, a JS object
flattens `[1,2]` to `"1,2"`, and a JS `Map` can't find an equal array. A stray
`{{ x }}` also becomes an error instead of a mapping with a mapping for a key.
Evidence is in landscape.md.

Key order, agreed by the user, 2026-11-04 ("if it is common then why bother" with
`!omap`): 2.0 guarantees it. A parser keeps mappings in document order and an
emitter never sorts them. Proposed consequences, left open for the core team:

- A native map can still lose it: a JS object moves number-like keys first, and Go
  maps are random. So the guarantee is on the parser's API (events, tree, an ordered
  map), and a conversion to a native map is the caller's choice.
- Merge order. The user on `<<` as the first key of a mapping: "I think so"
  (2026-11-04), replacing "where it is written". "Top" had two meanings: depth (the
  `--- &` rule) and position (this one). Why: a late `<<` already gives different
  values, see landscape.md. The user expects this to be debated, since it may be stricter
  than needed if the rule for each place is clear. It stays the proposed rule, and
  section 14 of the draft says so (2026-11-04).
  - Override in place: the user's "I am good with it" (2026-11-04). `<<: *base` (x,
    y), `name: a`, `y: 3` gives `x, y, name`. A mapping with `<<` is ordered as if the
    merged keys were pasted at the top and each local key then assigned. So merged
    keys always come before local ones, and a file can't say "name, then the
    defaults". Around it: merge a `head` entry first, or no merge.
  - Several sources: repeated `<<` lines, the user's choice (2026-11-04, "I think it
    makes more sense"). One reference each, all before any other key, no list form.
    Read top to bottom: a later line replaces a key in place, as a local key does.
    With a (p, q) and b (q, r) that gives `p, q` from b, `r`. Layering is `<<: *base`
    then `<<: *prod`. Two written keys that are the same are still an error; only a
    merged key can be replaced. This replaces `<<: [*a, *b]`, "the earlier source
    wins" and "a key in two sources is an error", all dropped the same day.

## YAML Schema

The user's term, 2026-11-03: the optional layer that types the data. The user
calls it the real trick: Ruby and others still serialize, through schemas.

**What it is** (the user, 2026-11-04): not needed to use YAML. Apps can take
responsibility for interpretation, and no schema is necessary. A schema is a shared
common means of interpretation and constraints, and nothing more.

**A schema is a typed shadow of the document** (the user's idea, 2026-11-03,
"something to that effect"; confirmed 2026-11-04 over reusing JSON Schema, with work
still to do on it). It mirrors the document, with each
value replaced by its type:

```yaml
a: !int
b: !str
c: ![int*]
```

Tested 2026-11-03: see [shadow/](shadow/README.md). On GitHub workflows it
agreed with the JSON Schema on all 131 real files and caught 91.9% of the damage
the schema catches, 99.3% with three small app bindings. On Compose, written
blind, it agreed on 310 of 313 and caught 99.6%. Notation below is what those
tests settled on, all proposals, left open for the core team:

- **It types, and a scalar type can carry a limit.** The agent first left all
  checks to the app; the user pushed back (2026-11-04, `!int[0,100]` "or whatever")
  and was right, since an app binding works in one language and a limit in the
  schema works in all of them. Spelling, tested: `!int(0..100)`, `!float(0..1)`,
  `!str(1..)` for length, `!str(/regex/)`. It must be `..`, not a comma or brackets,
  because a plain scalar in a flow collection ends at `, [ ] { }`. That is part 1,
  section 6.1, and 1.2 alike: first seen through PyYAML, and rerun on the 2.0 grammar and
  Psych on 2026-11-05, when the user asked. `[!int(0,100), ...]` splits in two, and the
  draft refuses it, since `!int(0` is a bad type. Patterns hit the same rule: **Patterns
  and flow**, below. Not all checks belong here: see the gaps below.
- **Regex is the risky part.** Dialects differ, so one pattern can match differently
  by language, and a slow pattern in a document's own table is an attack. The user,
  2026-11-04: regex may not be needed at all; something simpler like PIC, or
  glob-like, may be enough. See **Patterns** below.
- **The parser uses the schema to parse** (the user, 2026-11-04, correcting the agent,
  who had written that a schema works on what the parser delivers). So a schema can see
  how a scalar was written while parsing, as 1.2's schemas do. The prototype still
  applies a schema afterwards, to strings, and doesn't show this. Every schema can see
  quotes: the agent proposed only a standard JSON reading, and the user said that "could
  never work". Instead part 2 needs a way to say "wherever this occurs, interpret it this
  way", so a JSON reading is an ordinary small schema. The form of that rule: `!**` (part 2, section 10;
  see "wherever this occurs" in status.md).
  Goal (the user, 2026-11-04): make JSON a subset; "It shouldn't take much." The schema
  covers types, and three language changes went into the draft for the syntax, see
  landscape.md, JSON against the draft. Section 13 now claims a subset once `%YAML 2.0` is
  on top, apart from repeated keys and a lone CR between tokens.
- **No new syntax.** With tags out, `!` is an ordinary character in a table, so `!int` is a
  plain string to the grammar. A value starting with `!` is a type expression; any other value
  is a literal that must match.
- **`!` outside the table (the user chose this, 2026-11-06; in `9f6292f`).** A plain scalar can't start with `!` outside the table, so a
  leftover 1.x tag is refused. The user's proviso: this could be relaxed if 2.0 becomes the go-to
  standard, which is section 6.1's last paragraph. Relaxing only accepts more, so no file breaks.
  Before this the user was undecided (2026-11-04) and it sat in section 14; that item is gone. The
  case against, kept here: no file gets here by accident, since a 1.x file has no `%YAML 2.0`;
  the same text is fine in a table and refused in a document; and a tag in a table entry still reads
  as text, which a reference delivers. A 1.x file has no table, so a tag only gets there by moving.
  - Cost, measured 2026-11-06: 3,558 of 4,651 files read as written before, 3,418 (73.5%) after. Of
    the 140 lost, MkDocs 128 (92.8% to 67.2%), Rails 7, GitLab 5. 165 files now stop at this rule,
    25 of which stopped later anyway. Those 140 only read because tags passed as text. First-refusal
    counts moved too: duplicate keys 60 to 58. A quoted value costs nothing, since 60 strings in 36
    of 4,241 files start with `!` and are quoted already.
  - Checks: part 1, 58 examples and 217 edge cases; part 2, 48 and 262. All 5 deliberate breaks of
    the rule caught (no refusal; refused in tables; not reset after a table; keys; flow).
- **`!` marks a type on every part; bare text is a literal** (the user's `!a | !b`,
  2026-11-04): `!a | !b`, `!str | inherit`, and enums need no quotes: `read | write
  | none`. `''` is the empty literal. A literal can't contain ` | `.
- **Sequences are real sequences, and `...` means repeat** (the user's idea,
  2026-11-04, replacing `*`, which already means a reference). `[!int, ...]`, or in
  block form `- !int` then `- ...`, is any number, none included. `[!int, !str]` is
  exactly those, `[!str, !int, ...]` a string then ints. Items can be inline
  mappings. `...` must not start a line at column 0, where it ends a document.
- **Mappings are real mappings:** block, or flow as `{!str: !int}`. Inside `|` a
  mapping must be named, since `: ` can't sit in plain text, and a sequence must
  come last, since a value can't start with `[` and go on.
- **Optional is on the key, and means absent or empty:** `name?: !str` (the user:
  "might be ok", 2026-11-03). It can't go
  on the value, since an inline mapping has nowhere to put it (changed by the
  test). An empty value types as None, so null exists only through a schema: this
  mostly answers the null question. Spelled `null` is text under Rule 1, which
  failed 3 of 313 Compose files (`pgdata: null`); an upgrade rewrites it to
  `pgdata:`. Still no sign that a null value is needed.
- **Arbitrary keys:** a type as the key, `!str: !int`, with `| ''` if a value may
  be empty: `!str: !volume | ''`. Mappings are otherwise closed. `!str?:` was
  tried in the Compose run and dropped: `| ''` gave the same results on all 313
  files with no new syntax.
- **No prefix keys.** A limit on the key type does it: `!str(/^x-/): !any`. In 311
  public Compose files `x-` keys are always top level, which `--- &` replaces, so
  few 2.0 shadows should need even that.
- **An unknown type is an error in the schema**, reported when it is loaded, so
  `!stirng` is caught even if no document reaches that field. Every name is built
  in (`str`, `int`, `float`, `bool`, `any`) or in the table, so an app's own type
  is declared there (`date: !str`). This keeps a schema checkable on its own.
- **Named types** live in the schema's `--- &` document, which is a lookup table,
  as in a data file. `!flag` looks up the key `flag` there. `*flag` would paste the
  value in, and the parser would do it; `!flag` is a plain string to the parser,
  and the schema layer resolves it and keeps the name. `*` can't replace it: a
  reference is a whole value, so it can't sit in `![job*]` or `!str | job`,
  and recursive types would never end. Use `<<`
  to paste a shape and `!name` to use a type. A key above the `---` is a name;
  below it, a key in the document. That takes reading with care: the user read
  `flag: !str` as a key with a string value (2026-11-03), which is what it
  literally is, and found it a bit confusing.
- **Alternatives** are chosen by shape, never by how text looks: at most one
  scalar type, at most one sequence, and mappings told apart by required keys and
  literals. All 117 scalar unions in the sample include string. Among scalars, the user
  changed this on 2026-11-05: see "Wherever this occurs" just below.
- **"Wherever this occurs" (the user accepted this, 2026-11-05; replaced by `!*` on 2026-11-06,
  below).** The rule is a recursive named type, which needs no new construct. Two changes make it work: a union
  may hold several scalar types, tried in the order written, and a quoted scalar matches
  string types only. JSON is then four lines of ordinary schema (`shadow/schema2.py`):
  `json: !null | !bool | !int | !float | !str | !array | !object`, `array: [!json, ...]`,
  and `object:` with `!str: !json`. Read by the real grammar, that matched a JSON parser
  exactly on all 994 SchemaStore files under 300,000 bytes and on 93 of 95 in JSONTestSuite, the other 2 being
  repeated keys. It needs a `!null` standard name. The same form gives "every `timeout` key
  at any depth is an int" in five lines. The cost: `!float | !str` reads `1.10` as 1.1, the
  old Norway problem, but only where a schema's author asks, and the same on every parser.
  Quoted-means-string changed no verdict on 408 workflows and 311 Compose files, which is
  weak evidence: those two shadows use non-string types in 9 places, and no quoted value
  reached one. It matches what a 1.2 parser with JSON Schema does today.
  **Reversed by the user, 2026-11-27:** quotes never count for a scalar's type (option 2 in
  status.md), after @oylng showed that a tool with no schema may requote `v: "3"` as `v: 3`, which
  part 1 allows, and so change the type. The union that tries several scalar types in order stays.
  With it (the user, 2026-11-27: "yes, go ahead"): no `~` in part 1, so everything stays a string;
  `!null` takes `null` and the empty text, and the type, not a `?` key, decides an empty value; the
  emitter writes null as `null`. And the user asked "can we do the same for true and false, the schema
  can define how to write it?", then chose words over patterns, and `!true` and `!false` over a
  two-list `!bool` (2026-11-27): `{!|: [!true(yes|on), !false(no|off)]}` and `!null(~|null|)` replace
  the standard spelling, `!bool` is `{!|: [!true, !false]}`, and an emitter writes the first word
  (part 2, sections 4.1 and 13). Section 10's json schema writes `!null(null)`.
  **Quotes come back as an option, 2026-11-28** (the user: "we will be bringing plain distinction back,
  but in a more controlled manner. It won't be 'canonical' YAML 2, but an option nonetheless"). The
  stream declares it, since @oylng's requote case needs a tool with no schema to see it: `%YAML 2.0
  quotes`, and `%YAML 2.0 json`, which is `quotes` plus the standard `!json` for a document that would
  stay strings (the user: "quotes alone, plus the json standard name"). In a marked stream, a value's
  plain mark is data, and the types for numbers, booleans and null match plain only; `!str`, `!date`,
  `!datetime`, `!binary` and `!any` take any scalar; keys never count. Plain `%YAML 2.0` keeps option 2.
  @oylng checked the draft (seven lines added, plan unchanged). **In main `a7f2a1e`.**
  **Replaced by plain-only types, β3, 2026-11-28.** The user: the file takes precedence, the program
  may override; quote-sensitivity is a property of a schema ("`!cfg` is a schema built on the quotes
  foundation"); and "I didn't like that it changed the meaning of `!int`". So the words go and
  `%YAML 2.0` stands alone. Every value is plain or not, as data, in every stream, and every type means
  the same everywhere; `!plain.T` (the user accepted `plain.`: "yes. that works.") is T matching a plain
  value only, for each standard scalar type but `!any`. `!json` is built in, written from `plain.`
  types, and `--- !json` stamps with it. A tool keeps the mark, and may add or drop quotes only where
  the schema it has reads the value the same either way (the user: "if it has to be quoted, then you
  quote it ... then that is an error"). Details in status.md, β3.
- **Universal matchers (the user chose this, 2026-11-05).** "any value matching `/[+-][0-9]+/` is an
  `!int`". The reach already existed: a recursive type (above), and since 2026-11-06 `!*`. What was missing was the claim, since
  only `!str` took a pattern. So `!int(/pattern/)` replaces the standard spelling with the pattern
  (part 2, section 4.5), and section 10 shows it applied to every value. Not a separate rule, which
  would need a precedence against the type at a key: each node has one type, so `image: !str`
  holding `+5` stays a string. Plain scalars only. Text is read as a sign and base-10 digits, so `007`
  is 7. Text the pattern matches and that can't be read refuses the document rather than falling
  through to a string. An emitter writes a spelling the type reads back, or refuses (section 13;
  no emitter in the checker, so untested). `!float`, `!decimal`, `!null`, `!bool` and other bases are
  open points in section 15, left out because the user was asked about `!int` only.
- **`!*`, anywhere (the user chose this, 2026-11-06).** The user asked whether a schema should be
  rules from general to specific (`*: !int /.../`, `address:name: !str 40`, `*:ts_*: !date`), then
  saw the nested form is nearly the shadow, short of one `*` being both a type and a mapping. So
  there is one `!*` key, and the scalar default sits inside it as a second `!*`. It replaces section
  10's `free`, `list` and `map`, and the shadow stays. Measured before choosing: the two real shadows
  have 701 lines, 8 give a standard non-string type, and at most 82 say anything about type; in 721
  SchemaStore families the median schema has 35 property declarations and about 6 `*:key` rules cover
  its non-string keys; of 947 schemas 74% use `required`, 68% close a mapping, 37% choose between
  shapes, none of which rules can say. Flat rules were dropped because one form did two jobs (`*`
  selected, `address:name` constrained), and a key can't start with `*`.
  - The closest rule wins, with no ranking and no dependence on order: the mapping type at the key's
    place, then the nearest `!*`, and nowhere else. A `!*` replaces any above it for everything below.
    Searching every `!*` above would let a stream nest thousands and pay for them on each key, so
    "nearest only" is what keeps the time rule.
  - `!*`, not `"*"`, because a quoted key is literal (section 7). `!str(/ts_.*/)`, not `ts_*`, so there
    is one pattern language. Its type is scalars only. A `!*` inside a `!*` is the default for scalars,
    and holds no rules. A rule is never required.
  - Consequences the user accepted: below a `!*` every mapping is open, so a typo in a key passes
    (open point in section 15), and alternatives there are chosen by required keys and literals only.
  - Two rules added while building it, not put to the user one by one: a type with `!*` and no required
    keys takes a scalar or sequence too (JSON's `5` needs it), though not inside a union; a key under
    `!*` that an alternative doesn't name no longer rules that alternative out.
  - JSON is now two lines. It matched `json.loads` on all 1,015 SchemaStore files and 93 of 95 in
    JSONTestSuite, the other 2 being repeated keys. Part 2: 46 examples, 245 edge cases, 53 of 53
    deliberate rule breaks caught. Not tested: speed, or an emitter under `!*`.
- **`!**` and `!*` (the user chose this, 2026-11-06; in `211757b`).** The user doubted the spelling: in a
  file glob `*` stops at one level and `**` goes down. They also read `!*: {Rev: !int}` as a "skip level",
  `Rev: !int` here and anywhere below, which is what the key already did. So the meaning stayed and the
  spelling split: `!**` is rules here and at every level below, and `!*` is any other key here. That
  removes the special rule for the inner `!*`: it is the same key, and a `!**` walks every collection, so
  it only sees scalars. Cost: outside `!**`, `!*: T` and `!str: T` overlap, though `!*` always comes after
  type keys. `!ts_*` is still refused, for one pattern language. Everything above about `!*` as the deep
  key now applies to `!**`.
- **Publishing a schema (the user proposed this, 2026-11-06; in `19aad50`).** The user asked for `!<url>` to a `.yes` file. The agent objected to a
  parser fetching on read (a stranger's file sends requests from the reader's machine) and to a
  published file changing (same bytes, different data). The user answered the second by naming the
  file for its own hash, then chose 40 hex digits of SHA-256 (160 bits) over 32 and 64, and put the
  version in the path: `tabcomputing.com/address/v1/<hash>.yes`.
  - No new grammar: a global name holds it, and names keep their ban on `:`, so `!<url>` isn't needed.
    `https://` before the name is the address, and no other name has one.
  - A parser never fetches, so every parser delivers strings and the name. An application that opts
    in gets a stamp as from a local entry, and the file's table stays out of the stream's. A file that
    doesn't hash to its name is refused, and so is a document whose file can't be had.
  - Why "no hash, no lookup": pinning by hash is rare where it's optional, 9.1% of 2,332 workflow
    `uses:`, 1.6% of 1,161 Compose `image:`, 2.1% of 427 Kubernetes `image:`. Only 8 of 4,651 files
    name a schema by URL today, 7 with no version in it and none pinned.
  - JSON Schema's core, 2020-12, sections 8.2 and 9.1.2, also treats a URI as an identifier and not a
    download. The agent's proposal was that the last entry is the root; replaced 2026-11-12 (see
    "Published names" below).
  - 17 edge cases added, and 64 of 64 deliberate breaks of part 2 caught, the last 11 on publishing.
- **A name is where app code attaches.** A field that is `true` or `${{ x }}` is
  two scalars, so it's a named string (`flag: !str`), and the app binds code to
  `flag`. That recovered nearly all of what patterns check, with no regex in the
  schema. An unbound name stays a string. It needs no rule of its own: it's just a
  named type.
- **Joining files** (the user, 2026-11-05). Only `...` empties the table. Whoever joins files chooses:
  independent files get `...`, and files sharing a table drop `%YAML 2.0` and use `---`. A plain `cat` is
  refused. Every file starts `%YAML 2.0` then `---`, which closes section 14's open point for now.
- **Numbers** (the user, 2026-11-05). `!int` and `!float` have no size (`!int` changed 2026-11-12: see
  "Big integers" below). A parser delivers the number
  written, or refuses. Digits lost are an error, not a warning, unless an application accepts rounding
  on `!float`. `!decimal` says the application keeps it exact or errors. A width is a limit, and byte
  order doesn't arise in text. The user first asked whether names like `uint32` were needed at all.
  A float that specifies a minimum precision is the one loose end, left in section 15 of part 2 for
  the core team (the user, 2026-11-05).
- **The file is the truth** (the user, 2026-11-05, replacing "the application's choice wins"). A
  schema written in with the data stamps it: that is how it is meant to be read, and an
  application can't make the file lie. Normal use is a data-only file, with the application
  or library applying a schema from elsewhere, known from the file's name or extension or
  simply by knowing it. An application can strip a file's schema if it chooses, and whether
  a library offers such ways out is another matter. A stream's own schema applies by default.
  So "a file can't pick a laxer schema" was wrong, not prepending: @oyl's three probes aren't
  holes, and passing and prepending do the same job. The cost: an application checking files
  it didn't write has to ignore or refuse a file's schema.
- **Schemas name types; app code binds them to classes.** A parser builds nothing from
  a name, and only a name the application bound does anything, so the bindings are an
  allow-list, like Psych's `permitted_classes`. The user challenged the agent's first
  wording, "a schema must never name a class" (2026-11-05): nothing is wrong with
  `!ruby/object` for serializing Ruby, only with the file choosing the class. Part 1,
  section 13.1, now says what 2.0 costs object data, and the user accepted that the same
  day: no class on a nested node without a schema, no cycles, no shared identity. The
  real-file sample is config files, so it can't show how much Ruby data depends on these.
- **How a stream is marked** (the user accepted this, 2026-11-04). `--- &` is the
  lookup table, `--- !name` a named document, `---` a plain one, and only data is
  delivered. Bare `--- !` goes: a shadow's root is a table entry, so a schema file is
  a table and nothing else. One table at a time: `!job` and `*defaults` look in the
  same place. An app can supply a schema directly or by prepending it (but see **The file
  is the truth**, below). Moving both
  shadows' roots into named entries changed no result.
- **A document names its interpretation with `--- !name`** (the user asked for a
  whole-document tag so any app reading a file knows what it is meant to be, and
  accepted this, 2026-11-04). It is also how a lone file points at its schema. It is
  per document, optional, delivered beside the data and not in it. A parser looks
  nothing up and never fetches: it is a name, not an address, and reading a file must
  not touch the network. It is advisory. The app's schema wins, so a hostile file
  can't pick a laxer one, and an app may refuse a name it didn't expect. Node tags
  stay out. A name with a `/` is global, domain first (`github.com/actions/workflow`);
  one without is local to the stream or app. No `tag:` form and no year: that date
  only shows who held the domain (RFC 4151), and a name is advisory, so a domain
  changing hands does no harm. A format with versions puts one in the path
  (`.../workflow/v1`). If the stream's table has that name, it types the document;
  otherwise it is only a name for the app. `read_stream` in the prototype does this,
  tested on small examples only, not on real files.
- **No `!` versus `!!`** (the user asked, and accepted this, 2026-11-04). Inside a
  schema every name is built in or in the table, which already separates standard
  from app. If the standard later adds a name a table defines, the table wins. An app
  type is a table entry plus app code, so `!ruby!int` isn't needed.
- **Standard names are exact** (the user accepted this, 2026-11-04), since a schema
  exists to be a shared standard. `!bool` is `true` or `false`. `!int` and `!float`
  take JSON's spellings, so `0755` is refused; that changed no result in either
  comparison. `!date`, `!datetime` and `!binary` are added (RFC 3339 and base64). Not
  `!uri`, which is a pattern question, nor `!set`, which an app can bind.
- **Patterns: I-Regexp (RFC 9485) is the proposed scheme** (the user, 2026-11-04: "the
  proposed pattern matching scheme", not settled in stone). Measured (see landscape.md,
  Patterns in real schemas): PIC and glob write 15% of real patterns, and neither can
  say one or more of a class. Proposed with it: the whole string always matches, and
  `^` and `$` are refused outside a class. The rest goes to a named type and app code.
- **Patterns, an idea for later (the user, 2026-11-05, "just a thought").** Everything in a
  pattern is literal except what sits in rare Unicode brackets: `⦃0-9⦄` a class, `⟦A999⟧` a
  PIC, perhaps `⦅ ⦆` a glob, with an ASCII way to type them. I-Regexp stays the proposal.
  Measured: none of the six characters appears in 1,015 SchemaStore schemas or 4,651 YAML
  files, and 341 of 1,271 unique patterns escape punctuation, which this would end. The
  agent's view: the gain comes from literal-by-default, not from Unicode. One bracket pair
  with a count and `|` would cover what the table in landscape.md shows is needed, and an
  ASCII form `{0-9}`, with `{{` for a literal brace, costs little: 17 patterns hold a
  literal brace. One point for Unicode, found later that day: `⦃0-9⦄` could sit in a flow
  collection, which `[0-9]` and `{0-9}` can't. A literal comma still couldn't.
- **Patterns and flow** (the user accepted this, 2026-11-05). A type expression is a plain
  scalar first. So in a flow collection a pattern can't hold any of `, [ ] { }` and must be
  named in the table, and in a block a space before `#` or after `:` is written `[ ]`.
  Quoting can't help, because a quoted scalar in a schema is a literal. The failures are all
  loud. The draft's examples always named a pattern first, which hid this.
- **A pattern's groups nest at most 256 deep** (the user, 2026-11-13: "256 is plenty deep", and a
  limit is fine). @oylng's engine refused past 256 and the checker took any depth. Every parser refuses
  a deeper pattern when the schema loads, so all agree on what loads, unlike part 1's depth, past which
  a parser may refuse. Section 9's count can't bound depth. The deepest of SchemaStore's 1,287 patterns
  nests 7. In main `a8a4420` (section 4.3), and in the checker. Told it differs from part 1's minimum,
  the user kept it fixed (2026-11-13): "I think it is fine".
- **Part 1's limit applies to a schema from outside the stream** (the user, 2026-11-14, taking the
  agent's recommendation). An application's schema, or a published one, is a stream of its own, read
  under the size limit, table counted, and its full size (section 9) is held to the same limit. So
  `a: !str` holds 7 as text, though its full size is 1. @oylng asked, since its engine read it so and the
  suite didn't. In main `425db57` (section 3), and the suite's full-size tests are rebuilt above the text
  in `a7e2df6`.
- **A refused key gives the mapping's path** (the user, 2026-11-14: "which ever", leaving it to the
  agent, who recommended this). An unknown key, or a missing one, gives the path of the mapping that
  holds it, and the refusal names the key: `/: unknown key nmae`, not `/nmae`. Line and column point
  at the key. A missing key has no value to point at. The user's view: line and column are probably
  all anyone needs, and having the path and the key "certainly don't hurt". The user asked why the path
  can't point at the key itself: a path's last step always names a value, as a JSON Pointer's does.
  In main `5398fe7` (section 2), and the checker's `keyfaults` cases, which assert the whole message.
- **Every part of a pattern counts, and a group adds 1** (the user, 2026-11-14: "ok", to the agent's
  recommendation after measuring). Section 9: each part counts at least 1 after its count, so does an
  empty alternative, and a group adds 1 to what it holds. `x{0}` 1, `(|||)` 5, `((a?)?)?` 3,
  `(a{1000}){1000}` 1,001,000. Before, `(|||...)` with 100,000 bars counted 0 and cost a plain matcher
  100,000 states per character. Oyl NG kept its cost down by dropping parts that count 0 and folding
  nested counts of 1. The other rule measured, at least 1 without the group's 1, left nesting free.
  On SchemaStore, 814 of 1,287 patterns count more, by 64 at most. The figures go from 11,831, 772 and
  782 to 11,832, 773 and 813. In main `c6ba341` (sections 4.3, 9, 16), with the checker's `counts3`.
- **A `!**` type is a mapping only** (the user, 2026-11-14: "Yes drop it", after asking for the
  ramifications in detail: "I don't like to guess here"). Section 10 had let a mapping type with `!**` and
  no required key take a scalar or a sequence (since `7976461`, no note of the user choosing it). That
  let a config type take `hello` as a string, made `!j | !bool` refuse the `5` that `!j` takes, made one
  `?` decide the shape, carried through a merge, and let typed pass full. Any JSON value is now a union,
  `json: !null | !bool | !int | !float | !str | !object | [!json, ...]` with `object: {!*: !json}`, and
  section 10's first example types an object. The user asked for it on one line; a mapping can't sit
  inside `|` (section 9), since `: ` ends the plain scalar, so it is named. Same figures: 1,015 of 1,015
  SchemaStore, 93 of 95 JSONTestSuite, `i_` unchanged. Section 11 gets the sentence on interfaces that
  deliver full data, which the user had asked for. **In main `e75a203`;** suite 827.
- **A union is a `!|` key** (the user, 2026-11-14). On "a mapping can't sit inside `|`", the user: "The
  idea that we need a special small type language inside our structure language does not bode well for the
  format. If we can't even represent our own type system..." 2.0 carries type by structure and key names,
  so the user proposed a reserved key holding a list (written `!any:`). The agent measured and recommended
  `!|` instead (`!any` is the untyped type, and as a key already matches every key; section 14 bans `|`
  from names), and dropping ` | ` from scalars; the user: "`!|` is good by me". A union is a mapping whose
  only key is `!|`, its value a sequence of one or more alternatives, each any node a schema holds, so a
  mapping sits in place: `json: {!|: [!null, !bool, !int, !float, !str, {!*: !json}, [!json, ...]]}`. A
  plain scalar holds one type or one literal; one holding ` | ` outside a type's parentheses is refused,
  so the old spelling fails loudly. Quoted alternatives are literals, a reference may sit in a union, `...`
  may not, a `!|` mapping under `!**` is a union and not rules, and a union adds its alternatives' full
  size. Cost: short unions are longer (90 of the shadows' 107 unions have 2 alternatives), and a pattern
  holding `, [ ] { }` needs the block form. In the shadows, 34 of 128 entries were mappings named only to
  sit in one union. Converted mechanically from part 1's reading of each plain scalar: 817 earlier suite
  tests keep their answers and tags, both shadows their verdicts on all 801 files. **In main `0b88244`;**
  suite 842.
- **JSON Schema stays a source:** its common part could be converted to shadows
  mechanically. Not tested.

Warts: a literal key ending in `?` or starting with `!` can't be written in a
schema. 78% of the workflow shadow's keys are optional, so `?` is noisy, and
marking required keys instead may read better.

**Objects need nothing new** (`shadow/objects.py`, 2026-11-03). Named types with
app bindings rebuilt classes, a union of classes told apart by a literal, a set,
a date, binary, and a map with tuple keys from pairs. Unbound, the same document
stays plain data. This is how a language serializes through a schema.

**What JSON Schema can do that this can't** (2026-11-04; counts are keyword uses in
the five schemas in landscape.md).

Of its 214 value checks, 197 now have a spelling: ranges and non-empty scalars 59
(`!str(1..)`, all 35 `minLength` are 1), non-empty sequences 40 (`[!x, !x, ...]`,
no new syntax, all 40 `minItems` are 1), patterns 48, and formats and
`uniqueItems` 50, which need standard names (`!uri`, `!set`). Not covered, 17:
`maxItems` 7, `minProperties` 6, `dependencies` 3, `maxProperties` 1.

Still missing:

- Rules across keys: `not` 26, `if` 12. "Not both", "at least one of" and "if this
  then that" can't be written, except a literal choosing between alternatives.
- Documentation. It isn't needed to load or type anything; only editors use it
  (hover text, completion). The real problem is that a shadow gives each field one
  slot, its type, where JSON Schema gives an object. In the five schemas: 1,043
  descriptions, 162 titles, 61 defaults, 9 examples, 4 deprecations, so nearly all
  prose. A comment directly above a key is its description (the user's "sure",
  2026-11-04), as with RDoc or YARD: parsers still discard comments, and only doc
  tools keep them. No tool built.
- Defaults aren't in the schema language (the user's point, 2026-11-04: merge does
  it in most cases). An author's default is a `<<` from a `--- &` entry: local keys
  win and missing ones fill in, visibly in the file, so the same bytes give the
  same data with or without a schema. A format's own default (GitHub's 360 minutes)
  is applied by the app, and is only mentioned in a comment. Merge is shallow, so a
  nested default takes its own `<<` at that level.
- Links across files: `$ref` to part of another file. A shadow has one stream, and publishing, above,
  only covers a whole schema.
- Same-shape alternatives: two sequences, or two scalars, told apart by content.

Still to decide: whether the spec defines standard names (`date`, `binary`, `set`)
with exact spellings, so that languages agree.

## Syntax cuts

Measured with `syntax.py`. On 2026-11-04 the user took the nine cuts below ("I pretty
much agree with those"): `|+` and `>+`; `|1` to `|9`; everything but UTF-8; tabs outside
strings; one-pair `[a: b]`; escapes JSON doesn't have; multi-line plain; multi-line
quoted; more-indented lines inside `>`.

The user chose these details on 2026-11-04, reading section 14. A tab after the last
content on a line is ignored, as a space is (their point; the draft had refused it), and
a tab on a line with no content stays refused, except inside flow. `%YAML 2.0` may repeat before a marker.
Another version on the first line counts as no directive: refuse, or pass it to that
version's parser if the caller asked ("it can switch parsers, dealer choice"). A block
scalar with no text is the empty string. A plain key and its `:` stay on one line in
flow, and a quoted key may have a line break before `:`, for JSON (the user first agreed
to one line, then chose the JSON goal, the same day).
**Characters outside double quotes** (the user agreed on 2026-11-04, after @oyl's review):
U+0085, U+2028 and U+2029 are refused, and a double-quoted string can hold them, which
keeps JSON. They are a real same-bytes-different-data case: PyYAML and go-yaml read
`- a`, U+2028, `- b` as two items, and a 1.2 parser as one. **Bidirectional controls stay
allowed** (the user, 2026-11-04). They first agreed to refuse them, on the agent's word
that it cost nothing, which the agent then measured false (see landscape.md, Right-to-left
text). Every parser reads them alike, so they aren't the root problem. Section 14 keeps a
narrower rule open for the core team: refuse them in keys and comments only.

`{a}` is refused, which leaves room for sets later, and section 14 says so. U+FEFF outside double quotes is left as an
open question there.

A lone CR stays refused (the user, 2026-11-04, "But okay"). The reason is that a line
break tools can't see lets a viewer and a parser disagree. The user expects most parsers
to ignore this rule, so it needs a case in the test suite.

- Multi-line plain scalars go: a plain scalar is one line. The user's earlier idea
  (yaml/YAML2#5, 2016) was to keep their line breaks, since an app can remove lines
  but can't get them back. The user retracted it on 2026-11-04. Real files rely on
  folding, so keeping breaks would silently change them, and a dropped `- ` or `:`
  would still be swallowed. Cutting makes both an error.
- `|` always ends in exactly one newline, whether or not the file does (the user, "I
  guess", 2026-11-04). Blank lines after it are layout. Otherwise an editor's final
  newline changes the value.
- `...` ends the YAML unless the next non-blank line is `---`, which starts another
  document, as in 1.2. A parser stops at any other `...`, whatever follows isn't YAML,
  and it reports where it stopped so an app can take the rest. Raised by the user's
  "what about `...`?" (2026-11-04), and the restart is the user's point. In 1.2 `...`
  only ends a document, and what follows is still read as YAML, which is why Markdown
  can't follow it. Blank lines are skipped, comments aren't: `# Heading` then `---` is
  Markdown. Bare documents after `...` go. This covers front matter, the user's case in YAML2#5,
  and replaces `--- |`, a text document proposed the same day, which needed a new
  string type and a rule that it comes last. The user agreed, `--- |` dropped
  (2026-11-04). An ordinary `--- |` with indented text is still a block string.
- The rare forms are each under 0.5% of 4,026 public files, each a loud error with an
  easy fix: `|+` and `>+`; indentation indicators (`|2`); UTF-16, UTF-32 and a BOM, so
  UTF-8 only; tabs outside strings; one-pair `[a: b]`; escapes JSON doesn't have.
- Without `|2` the first non-blank line sets a block's indent, as it does in all but 3
  of 4,213 real block scalars. Text whose first line starts with spaces has to be
  written double-quoted; in a block, a shorter later line is an error, as it is today.
- Multi-line quoted scalars go too: an unclosed quote then fails on its own line, not
  at the next quote. `\`-newline and `\ ` go with them.
- A more-indented line inside `>` becomes an error. Its special folding rule is hard to
  implement and to predict; silently folding it instead would change values.
- `%`, `@` and `` ` `` are freed at the start of a plain scalar (the user, 2026-11-04:
  "free them. the YAML team can decide otherwise if they have a reason too"). They were
  only inherited, and forced quotes on 1,530 public values starting with `%` alone. A
  line starting with `%` at column 0 stays reserved for directives. 1.x refuses these
  today, so no existing file changes meaning.
- Comments are never data, and no interface that delivers data shows them. A parser may
  also offer a syntax tree that keeps them, and the spec gives one attachment rule so
  tools agree (the user, 2026-11-04): a comment at the end of a line belongs to the last
  node on it, and a run of comment lines to the key or item on the next line, with no
  blank line between. Uses: tools that rewrite files, documentation, tool directives.
- Indentation means nothing inside a flow collection (the user, 2026-11-04: "I think
  that has to be true"), though 1.2's grammar says otherwise and its parsers don't.
- Staying: flow (34.5%, and JSON needs it), `>` (8.3%), `|-` and `>-` (5.9%), several
  documents (27.8% of Kubernetes files), trailing commas (they cost nothing), and
  `- - x` (3 files, but `- key:` stays, so cutting it would add a rule, not remove one).
- Margin strings, the user's idea from a Ruby literal (2026-11-04). **Parked** as a
  proposal to work out later: not in 2.0 for now, so `|text` stays an error (the user,
  2026-11-04, on the agent's recommendation). Section 14 of the draft shows it. The idea:
  `a: |this is the text` then `   |  more`. The first `|` sets a column, each later line
  has `|` there, and all after it is literal, so a `|` in the text or a leading space is
  fine, and `#` isn't a comment. Line breaks fall between lines, so an empty last `|`
  line gives a final newline. What you see is the exact value, with no chomping or
  indent detection. `|` followed by the end of the line, or by spaces and `#`, stays the
  ordinary header (103 of 4,213 real blocks have that comment). A key rename shifts the
  column unless the string starts on its own line. It would be an addition, it can't
  replace `|-` (real ones run to 594 lines), and pasted text needs every line touched.
  The header rule means a margin string can't start with spaces and `#`, which the user
  sees as a possible reason to allow no comment on a `|` line at all (2026-11-04).

## From the second review (the user, 2026-11-07)

- **A `!float` limit tests the number as written.** The user's reading: `!float(..0.1)` is simply the
  maximum allowed, so `0.1` passes. It no longer depends on what a parser stores.
- **Comments after a repeated `%YAML 2.0` are skipped, and comments before it aren't.** The agent first
  applied both sides. The user then pointed out that a comment before the line might be Markdown, so only
  the side after it stands. The first non-blank line after `...` decides: a marker or `%YAML 2.0` carries
  on, and anything else ends the YAML, so `# Heading` stays Markdown and a parser needn't read ahead
  through comments. Nothing is lost in joining files, because a 2.0 file's first line must be the
  directive, so no file brings a comment ahead of it. A comment written by hand between the `...` and the
  line ends the YAML at the `...`, and the parser reports that offset.
- **Rounding takes the even value on a tie**, where an application accepts rounding.
- **A leading blank line wider than a block scalar's text is refused**, as in 1.x. The user asked whether
  an escape for a space exists. No `\s` does, in 1.x or 2.0. In double quotes a space needs none and
  `\u0020` also works; a block scalar has no escapes.
- **A minimum precision on `!float` is still open** (part 2, section 15). *Superseded 2026-11-12 by "Floats simplified", below.* `!float` never loses digits
  silently, but its verdict depends on the parser: `3.14159265358979323846` is refused on binary64 and
  delivered on binary128. The agent proposed width names, `!float32`, `!float64` and `!float128`, each
  meaning that a value keeps its digits in that width and a parser that can't work in it refuses. The
  user hasn't ruled.
- **A digit count is a separate question from a width** (the user, 2026-11-07). The user asked what
  separates `!float32` from `!float(32)`: the first is the store, the second 32 digits. The agent had said
  a digit count matches nothing a program stores, which was wrong: SQL `NUMERIC(p,s)`, Avro and Parquet
  `decimal`, and XSD `totalDigits` all count digits, and Ada and Fortran ask for digits and pick the store.
  What holds is that a binary store has no round number of decimal digits. By exact arithmetic on 4,000
  random values per count, every value of 6, 15 and 33 digits keeps its digits in binary32, 64 and 128, and
  the next digit up starts to lose: 3,994, 3,631 and 3,732 of 4,000 keep. `16777216` keeps in binary32 and
  `16777217` doesn't, with 8 digits each, so no count can tell them apart. `1234.5678` loses and
  `0.0012345678` keeps, also 8 digits each. A float counts significant digits, not places after the point.
- **`!decimal` already answers part of it.** It keeps every digit on every parser, whatever the count, so
  a value that needs 32 digits is `!decimal` today. The agent missed this when first answering. Today
  `!float(15)` is refused as a bad limit and `!decimal(/pattern/)` is refused, with patterns on other types
  open in part 2, section 15. The agent's view: a digit cap belongs on `!decimal`, as `!decimal(32)` or a
  pattern, not on `!float`, since `!float32` and `!float(32)` would be one typo apart and mean bits and
  digits. The user hasn't ruled.
- **Width names and patterns on `!decimal` are in `e92b1a2`** (the user, 2026-11-07). *Superseded 2026-11-12 by "Floats simplified", below.* The user first
  said they weren't keen on `!float32` and would rather have SQL's `!float(38,10)`, because `!float32` has to
  cite a standard, and floats of one size can have different layouts: IEEE binary16 and bfloat16 are both 16
  bits and hold 11 and 8 bits of mantissa. They then answered yes to adding both, and said they may be
  thinking about floats wrong. So the draft names IEEE 754 binary32, binary64 and binary128 outright, and
  part 2, section 15, keeps width against digit count open for the core team.
- **SQL's form.** In SQL, two numbers go on `NUMERIC`, with precision the total digits and scale the digits
  after the point, and `FLOAT(p)` takes one, counted in bits. MySQL's `FLOAT(M,D)` is a nonstandard extension,
  deprecated as of 8.0.17. `12345678901234567890.1234567890` has 30 digits and 10 places: under `!float` it's
  refused on binary64 and delivered on binary128, and `!decimal` keeps it on every parser.
- **A pattern is not a minimum precision** (the user, 2026-11-07). The user pointed out that
  `!decimal(/[0-9]{1,28}(\.[0-9]{1,10})?/)` only says how to read the text. The agent had called it the same
  as `NUMERIC(38,10)`, which was wrong. Three things were run together: spelling (which text reads as a
  number), a cap (how many digits a value can have) and a minimum (what a reader must be able to hold,
  whatever the value). An application holding 15 digits takes `1.5` under that pattern and only fails on the
  first long value. **Fixed in `e92b1a2`:** section 4.5 no longer says it, and section 15 says "minimum
  precision" again.
- **A pattern says which text is the type (the user, 2026-11-07),** and the user chose to allow one on
  `!str`, `!int`, `!float` and its widths, `!decimal` and `!null`, under one rule: it replaces the spelling
  the type matches. The agent's earlier idea of taking the pattern off `!decimal` is dropped. `!bool`,
  `!date`, `!datetime`, `!binary` and `!any` take none: a pattern can't say which text is true, which digits
  are the month, or which encoding. **In part 2, section 4.5, in `e92b1a2`.**
- **Precision and scale on `!decimal` (the user chose, 2026-11-07),** as in SQL: `!decimal(38:10)` has at
  most 28 digits before the point and 10 after, tested on the exact value and refused rather than rounded,
  and an application that can't always keep 38 digits refuses every value of that type, even `1.5`. A
  parser can't check that second half, because it keeps digits as written: it falls to the application.
  `!float128` is already a minimum, since a parser without it refuses; `!float32` and `!float64` are only
  caps. The user asked why SQL's comma couldn't stay: a type is a plain scalar, and in a flow collection
  `[!decimal(38,10), ...]` is read as the items `!decimal(38`, `10)` and `...`. The agent suggested `38:10`,
  since a colon ends a plain scalar only before a space or one of `, [ ] { }`, and the user agreed. **In
  part 2, section 4.6, in `e92b1a2`.** The user then asked whether the comma problem is PyYAML's: it is
  YAML's own, in every version (1.2.2, section 7.3.3), and PyYAML 6.0.3 and Psych 5.2.2 both read
  `[f(38,10), x]` as three items. 2.0 keeps it because JSON writes `[1,2]` with no space. The user also
  raised a picture of the number, `10.38` (2026-11-08); for `NUMERIC(38,10)` that would be `28.10`. The
  agent's view: it reads as a number and isn't one, since `28.10` and `28.1` would differ. The user then
  noted COBOL's `PIC 9(28).9(10)`: the same values as `S9(28)V9(10)`, except that COBOL drops a sign
  without `S`, `.` makes an edited text field where `V` is the value's point, and a `MOVE` cuts extra
  digits off silently. **Left open (the user, 2026-11-08),** because the choice seems subjective: part 2
  keeps `38:10` and section 15 explains both spellings.
- **A precision, a limit and a pattern together (the user agreed, 2026-11-07).** The user asked how a type
  carries a range and a pattern, and whether it would ever need two ranges, which "can get pretty hairy if
  we let it". The agent's proposal, which the user took: one pair of parentheses, at most one of each, one
  space between them, in the order precision (`!decimal` only), range, pattern, as in
  `!decimal(5:2 0.. /[0-9]+\.[0-9]{2}/)`. The pattern last keeps "a pattern ends at the first `/)`". Two
  ranges as alternatives are a union, `!int(1..10) | !int(20..30)`; two on one type are refused. Too many
  digits is no match, as a range is: the agent's choice. Anything more, such as a multiple of 5 or a bound
  that excludes its value, stays application code. **In part 2, section 4.7, in `e92b1a2`.**
- **Arguments as YAML structure, dropped.** The user asked about `["!decimal", [38,10], "/.../"]`, then
  noted it would affect every type. In a schema a sequence already stands for a sequence in the data, and a
  quoted scalar for that literal text, so that line is already a schema for a three-item sequence. The
  arguments stay inside the type's scalar.
- **`!float` is short for `!float64` (the user, 2026-11-08),** *Superseded 2026-11-12 by "Floats simplified", below.* binary64 on every parser, and floats keep
  accepted names. The user first asked whether `!float(11.52)`, binary64's exponent and fraction bits, could
  be `!float`; the agent offered `!float(64:52)` to match `38:10`. The user asked whether two sizes cover
  every float, and they don't: they describe a format only under IEEE 754's rules. E4M3 reaches 448, not
  240; some hardware has no subnormals; IBM's floats are base 16; double-double has no fixed precision. So
  the user chose names. **In `bafa4ce`.** `!float16` and `!bfloat16` (the user, 2026-11-12): "the way they
  work is not important to us, only what numbers they can represent. if they differ in that way, then
  yes." They do, and neither holds the other: binary16 holds every integer to 2048 and reaches 65504;
  bfloat16 every integer only to 256, and reaches about 3.4e38. `257` keeps its digits in binary16 and
  not bfloat16; `1e5` keeps them in bfloat16 and is too large for binary16; `1e-8` keeps them in bfloat16
  and becomes 0 in binary16. Every parser works in both, since each value is exactly a binary32 value.
  **In main `02b6acc`, with the checker in step** (part 2: 71 examples, 851 edge cases; seven mutants of the two
  formats fail).
- **What the agent chose in writing them, which the user hasn't ruled on.** *Superseded 2026-11-12 by "Floats simplified", below.* A width is a test and delivers
  a number, not one rounded to its store, because a binary32 value widened to binary64 would read
  `0.10000000149011612`, not `0.1`. Accepted rounding goes to the nearest value in the named store. A parser without binary128 refuses any `!float128` value spelled as a number,
  even `0.1`. `!decimal(/pattern/)` also reads `.5` and `5.`, and a match that isn't a number refuses the
  document, as on `!int`.
- **A store too small for a value refuses the document (the user chose, 2026-11-08),** *Superseded 2026-11-12 by "Floats simplified", below.* for every float
  type, and isn't no match. The agent had made a width failure no match, and once `!float` was `!float64`
  that made `1e999` under `!float | !str` the text `"1e999"`, and 7 of JSONTestSuite's `i_` files, such as
  `[1.5e+9999]`, text under part 1's JSON schema. The agent's case, which the user took: a limit is a rule
  about the data and a store isn't, so a number shouldn't become text because of how many digits it has.
  `16777217` under `!float32 | !str` and `!float32 | !float64` are refused too. The store was tested before
  any limit, so `!float(0..1) | !str` refused `1e999`: the agent's choice, since reversed by the user (see
  "Limit first" below). A decimal's precision stays no match, since it's a rule the schema states. **In
  `bafa4ce`.**
- **Store sizes stay (the user, 2026-11-08).** *Superseded 2026-11-12 by "Floats simplified", below.* The user asked whether to drop the widths and a decimal's
  precision, leaving a number the program can't hold to fail on its own, since no schema is complete. The
  agent called it safe, because a store failure now refuses and so can't change the data, and said what it
  loses: the same check in every program, and a minimum that fails on the first value, not on the first
  long one, perhaps in production. The user chose to keep them: validation before use is what a schema is
  for. Part 2, section 4.4, now says so. **In `bafa4ce`.**
- **The stop offset counts bytes (the agent chose, when the user left it to the agent, 2026-11-08).**
  Section 4.4 said "the offset of the line after the `...`" with no unit, and the test suite found it. A
  stream is UTF-8 with no byte order mark (section 3), so every parser can count bytes, and an application
  takes the rest by cutting its buffer there. Characters would give a different number after any text
  outside ASCII. A CR LF counts as two, because the offset is into the stream as written. **In part 1,
  section 4.4, in `b44793d`;** the suite's `N7ZD` and `9JN7` fail an offset in characters or without the
  CRs.

## From the third review (the user, 2026-11-11)

The user took the agent's recommendations ("go with you recommendations"), keeping for review those the
agent was less sure of. The findings and cases are in [review.md](review.md). **In part 2, in `bc5491f`:**
- A float type delivers the number written. Without accepted rounding it doesn't deliver what its store
  would hold, so `0.1` under `!float32` is 0.1. A float keeps the sign of zero. Too large means it would
  round to infinity, as `strtod` reads it.
- A limit on `!int` is tested before holding, on the number as written. A float's store is tested first
  instead, since the schema names it and every parser tests the same store.
- `!any` is tried last in a union, wherever it is written.
- A key a type names two ways (`a` and `a?`, or `why?` and `"why?"` through a merge) takes the later spelling
  and value, and a merged key keeps its place. A key that a type key can't hold refuses the document.
- A published file is one `--- &` and nothing after it.
- `!binary` is canonical base64: padded, with zero pad bits, and only LF skipped. `!float`'s spelling is
  JSON's number.
- A pattern is counted as written: `{n}` and `{n,}` by n, `{n,m}` by m, and `*`, `+`, `?` by 1. A type with
  a pattern counts its pattern only. The type keys of all a union's mapping alternatives count as one union.
- A fit tests the value of a key whose type is only literals. A limit keeps at least one end, low first. A
  part of a union doesn't start or end with a space.
- **Dates** (the user, 2026-11-11): "yes follow an RFC". `!date` and `!datetime` take RFC 3339's grammar.
  What a library does with a valid value it can't hold (second 60, year 0000, more fraction digits than it
  keeps) is answered under Precision below, in `6c74755`: it refuses the document. `-00:00` is still open. Python 3.14's `fromisoformat` keeps 6 fraction digits and
  drops the rest silently; Node's `Date` keeps 3. Both read `-00:00` as UTC. The user asked whether an
  application could accept fewer fraction digits, as it can accept rounding on a float.
- **Precision** (the user, 2026-11-11). *Levels and `round` superseded 2026-11-12 by "Dates simplified", below; the default refusal stands.* By default a valid date a library can't hold refuses the
  document ("sounds right"). Accepting less precision, on dates and floats, "may need to be more than a
  boolean flag, more like an acceptable level", and "starts to seem like a schema thing", with "an app
  override of the schema?". The agent proposed: the schema gives the level (`!datetime(3)`, as SQL's
  `TIMESTAMP(3)`) and whether a value past it is fitted (`round`) or refused; an application may name its
  own, never "whatever my library holds". The user: "yes", "this seems right to me". **Applied in main
  `6c74755`** (part 2 sections 3, 4.1, 4.4, 4.7, a new 4.8, 14 and 15). This replaces the user's
  2026-11-05 application flag for float rounding. The agent put `round` first, `!datetime(round 3)`, so a
  pattern still ends at the first `/)`. Following existing rules: a level exceeded without `round` refuses
  the document, as a float's store does; a parser holding fewer digits than a level refuses every value,
  as with `!decimal`; `round` on a date drops digits, never carrying. Second 60 at 23:59 UTC on the
  last day of any month, with no table: the agent's proposal, which the user took (2026-11-12, "all are
  fine"), so section 15 no longer lists it. **Open** (section 15): what every parser
  holds of a date, and whether a value keeps its offset and `-00:00`.
- **Parameters as YAML** (the user, 2026-11-11): "why are we using yaml for the schema type
  parameters", `{ !: datetime, round: 3 }`, as JSYNC's `"!"` key. The agent recommended keeping the short
  form. **The user chose to keep it, with no section 15 entry (2026-11-12): "no. I would leave it as is."** SchemaStore (1,030 schemas, `1e82d8a`): 155,652 scalar types, 12,423 with a parameter (8,284 one,
  4,097 two, 42 three or more), 1,144 of those in a union. Of 1,285 patterns, 17 hold `: ` or ` #`, 23
  hold `/)`, and 1,000 hold `,` or a bracket. A scalar type is a subschema whose `type` is scalar, and a
  parameter is `pattern`, `minimum`, `maximum`, their exclusive forms, `minLength` or `maxLength`.
- **Further errors** (the user, 2026-11-11). A parser may go on to report further errors, and delivers
  nothing past the first. Part 1 section 2, main `e6878c7`.
- **Big integers** (the user chose, 2026-11-12: "yes"). `!int` is -2^63 to 2^64-1 on every parser, every
  int64 and uint64 value, and a value outside refuses the document. `!bigint` is any size, delivered as
  written and not converted while reading, so typing stays linear. This replaces "`!int` has no size"
  (2026-11-05, Numbers above). At first the agent put the range before a limit, as a float's store was;
  "Limit first" below reversed that. The user asked "what is an !int? an !int64 or a big int?", and the agent's case was that
  `!int` was the one type whose capacity depended on the parser. JavaScript's `JSON.parse` reads
  `9007199254740993` as ...992, so a JavaScript parser delivers `!int` past 2^53 exactly. Measured: of
  SchemaStore's 1,015 files, none holds an integer past 64 bits and 32 one past 2^53 (int64's bounds, 289
  times); 3 of JSONTestSuite's `i_` files are past 64 bits. **In main `300f554`,** with the checker in
  step (part 2: 70 examples, 825 edge cases; six mutants fail).
- **Limit first** (the user, 2026-11-12: "yes, limit first for both"). For `!int` and the float types, a
  limit is tested first, on the number as written, and the range or store only on a value inside it. So
  `!int(0..10) | !str` gives 10^29 as text, as it gives 11, and `!float(0..1) | !str` gives `1e999` as text;
  with no limit, or `0..`, both still refuse. Neither order makes parsers differ, since the range and the
  stores are fixed; the agent recommended this one because every value outside a limit then does the same
  thing, whatever its size. The user asked which was more efficient: neither, both read each digit once
  and compare a few times. A parser without binary128 refuses `!float128` values inside the limit only.
  **In main `b840c8f`,** with the checker in step (part 2: 71 examples, 831 edge cases; four order mutants
  and the six earlier ones fail).
- **Floats simplified** (the user, 2026-11-12, through @oylng, then "yes"). @oylng, weighing part 2 in C,
  called `!float128` the hard one (C has no portable binary128, so one parser refuses what another reads)
  and suggested dropping it. The user went further: "Just put !float, and the lanuage reads it with as much
  precision as it can muster. We will be here for a year and a day trying to wrestle the nuances of every
  know type imaginable." Also: "we are then trading in what an app might need b/c a particular language
  can't support it in the parser", and a cutoff that returns the string makes "a union of type the app has
  to deal with"
  (`mail/received/20261112-233744Z-@oylng--floats-just-float-read-as-precisely-as-the-languag-63009b1d.md`).
  The agent recommended binary64 everywhere over each language's widest type, since the widest brings back
  a silent difference: `3.14159265358979323846` is 3.141592653589793 in binary64, 3.1415926535897932385
  in x87's `long double`, and every digit in ARM64 Linux's binary128 `long double`. It also recommended
  refusing a value too large for binary64, since JSON has no infinity. The user worried that a 32-bit
  system couldn't read a float a computer wrote, and that a scientific application needs "bigfloat". The
  agent answered that 32-bit machines have binary64 (a `gcc -m32` build has an 8-byte `double` with 53
  bits; 8-bit AVR's `double` has been 32 bits, and GCC 10 added `-mdouble=64`), that the new rule refuses
  nothing for its digits (`0.30000000000000004` was refused by `!float32`), and that `!decimal` serves as a
  bigfloat once its "an application that can't keep the exact value refuses it" goes, since MPFR is binary
  and can't hold `0.1`. The user: "yes".
  So `!float` is the nearest binary64, the even one on a tie. One too large refuses the document, after
  the limit (as "Limit first" says), and doesn't count as no match; one too small is 0 with its sign. Gone:
  the five width names, `round` on floats, "keeps its digits", the binary128 refusal, an application's
  float `round` (part 2, section 3), and section 15's "Which float names". `!decimal` is delivered as
  written and what it becomes is the application's (sections 4.4 and 4.6). `round` stays on `!datetime`,
  and dates keep "an application must hold" (section 4.8): not trimmed, since the agent said floats first.
  This reverses "Store sizes stay" (2026-11-08) and `!float16`/`!bfloat16` (`02b6acc`). Section 10, rerun:
  the 1,015 SchemaStore files and 93 of 95 JSONTestSuite `y_` files still match `json`; of the `i_` files,
  5 floats too large are refused (`json` gives infinity) and 2 too small read as 0, as in `json`. **In main
  `4d7f934`.** Part 2: 68 examples, 756 edge cases. The checker checks `float()` against exact rounding
  (`nearest()`), delivers a `!decimal` whose exponent Python's `Decimal` can't hold as `Written`, counts
  a precision on the text, and reads an example's JSON with `parse_float=Decimal`. Of 14 float mutants, 13
  fail the checker; the 14th (a limit tested on the binary64 value) is masked by the second limit test at
  the end of `scalar()`, and fails once that test is changed too.
- **Dates simplified** (the user, 2026-11-12: "yes"). After floats, the agent offered the same trimming
  for dates. The user: "for dates that's trickier. the quesiton is subseconds." The agent: no precision is
  common to all languages (JavaScript's `Date` 3 fraction digits, Python's `datetime` 6, C#'s `DateTime`
  7, Java's `Instant` and Go's `time.Time` 9), so binary64's answer doesn't carry over, and proposed
  delivering times as written. The user said the 2026-11-11 choice "really just boils down to which is
  the default setting in the parser and which has to be set. which default is better, rejection or
  rounding?" The agent: rejection, since cutting by default gives `.1234567`, `.123456` and `.123` from
  one file without saying so; and "as written" only moves that choice to each library. The user: "I an not
  sure we need `round 3`, if the parser simple has the option to round to what the language needs and
  avoid rejection ... it doesn't boil down to the document and it's schema, it boils down to what the
  parser can deliver." The agent proposed dropping `!datetime(3)` too, since without `round` its effect
  is mostly what a parser must hold; the user: "yes". So a parser refuses a time it can't hold (not no
  match); a library may let an application cut a time to its language's fraction digits, off unless the
  application turns it on, dropping digits and never rounding up; a second `60` or year `0000` the
  language can't hold is still refused; a schema can't ask for a cut. Gone: `!datetime(3)`, `round N`,
  a level's "an application must hold", section 3's application `round`, and `round` and `level` in the
  grammar; `!date` and `!datetime` take nothing in parentheses. Cost, which the agent stated: nothing in
  a file can make two languages agree on a cut time. **In main `7989372`.** The checker's `typed()` takes
  `cut=True`; its date tests hold as Python, JavaScript, and a parser with no fraction; 7 date mutants
  fail it. Part 2: 68 examples, 756 edge cases.
- **`!bigint` beside `!decimal`** (the user, 2026-11-12: "yes keep !bigint"). The user asked whether `!decimal` makes
  `!bigint` unneeded. The agent checked: `!decimal(/-?(0|[1-9][0-9]*)/)` takes exactly what `!bigint`
  takes, and plain `!decimal` also takes `1.5`, `1e3` and `1.0`. The agent recommended keeping `!bigint`
  for its name, which tells an application to make an integer: JavaScript has `BigInt` and no decimal,
  and Go's and C#'s standard libraries have a big integer and no decimal of any size. The user went on to
  dates first, then chose to keep it, and agreed to a paragraph in part 2's 4.4 saying why. **In main `57407f1`.**
- **Published names** (the user, 2026-11-12). The user asked whether a name with no entry needed the
  last-entry rule "to even work" (it did), then asked to "fix our URI to a better standard", naming RFC
  6920's `ni`. The agent read RFC 6920: `ni:` can't be a 2.0 name (part 1 leaves out `:` and `;`), but its
  `.well-known/ni/sha-256/<base64url>` HTTPS form fits. The user: "No, I don't like it", since it fixes the
  path, and proposed `tabcomputing.com/address/v1/address.yes#<sha256>`, then "the basename of the file is
  the root". The agent found PEP 503's `#sha256=<hex>`, the fragment pip uses, and proposed it; the user:
  "I agree". So a published name is the publisher's path to `NAME.yes`, then `#sha256=` and 64 lowercase
  hex digits of the file's SHA-256 (full, not 160 bits as before). The address is `https://` and the name
  before the `#`. The root is the entry `NAME`, refused if missing. A publisher never changes the bytes at
  an address (a file changed in place refuses every document stamped with it), as PyPI never replaces a
  file. Part 1 lets a name end in a fragment, `#` and ASCII letters, digits and `=`; a comment needs a
  space before its `#`, so nothing else changes. Open (part 2, section 15): other hash names, as PEP 503
  allows. **In main `afbd21f`,** with both checkers in step: part 1's suite has 6 new tests (362), part 2
  has 72 examples and 885 edge cases, and a last-entry root and a wrong hash in the spec's example fail.
- **Typed** (the user, 2026-11-12: "I guess we have to, what other way is there?"). Section 11's "the
  node's own size counts against the limit" named no count, and the next sentence ruled out held and full.
  It is now a third number, typed: each time a node is typed, its own size (what held counts for the node
  alone: 1 with a scalar's bytes or a mapping's keys) is added, once for each type and nearest `!**`. Each
  type written in the schema is one type, and a name is its entry's. It counts the document being typed,
  and an interface that keeps references applies the limit to it. Why: with references kept, the limit
  is on held only, and a 1 MB string named 1,000 times under 1,000 types is read 1,000 times. The third
  review had recommended held; the agent told the user the other ways and why each is worse: adding to
  held makes it depend on the schema; full refuses what a tree exists for (1,000 references under one
  type cost 1 MB of work and 1 GB of full); one type per node refuses section 11's own `*port` example; a
  cap on types per node is an arbitrary number. **In main `56210d7`,** with the checker in step: a `keep`
  mode in `typed()` (part 2: 72 examples, 880 edge cases; nine mutants fail). The checker counts two plain
  one-character scalars as one node, because CPython shares those strings; no test relies on that.
- **Typing a merge, read kept** (the user, 2026-11-25: "go with your recommendations on all four", on
  @oylng's four cases, `mail/received/20261125-082830Z-@oylng--typing-kept-lines-and-items-four-cases-8eb1cb3d.md`).
  (1) Typing spreads `<<:` and `-<<`, and types what part 1's section 9 delivers. (2) Typed adds what
  spreading builds, by addition before building, nothing deduplicated: 1 for each line below the node's
  own, 1 and the bytes for each key a line gives, 1 for each item a `-<<` puts in. A node's own size now
  counts its own lines (1 each), as held does. Why the lines: with `e0: {}` and each `eN` merging `eN-1`
  twice, no keys come out, but 62 entries give 2^63-2 lines to walk. Why not full: full counts each
  value's references too, so a `<<: *a` with `a: {k: *big}` adds `big` each time, though typing shares
  it. (3) The entries a schema reaches are held to full together, then compiled from their merged form,
  so a kept parser loads every schema a full one does, and section 9's full size counts the same form.
  (4) `!any` alone spreads nothing; any other type spreads, a union with `!any` too. Part 1, section 10,
  now says typing checks levels and counts what it builds in place of full. **In main `a2c46f4`**, with
  the checkers in step: part 1's checker keeps each `-<<` line (`L.spl`); part 2's `keep` mode reads kept
  and counts the spread; 27 tests (915); seven mutants each fail some. A full read accepts the `{}` chain
  that a kept one refuses: a loud difference, by the ruling.

## Positions (the user, 2026-11-24)

**A refusal's place: line, column and byte offset. In main `5f55845`.** Part 1, section 2, said only
"the line and column". The agent showed the column of `x` counted four ways: in `city: Zürich 😀 x` it
is 16 in characters, 17 in UTF-16 units, 20 in UTF-8 bytes and 17 on screen; in `名前: 東京 x`, 8, 8, 16
and 12. It recommended characters from 1. The user asked whether to carry every count with a real use,
or at least the ones that can't be worked out from another. The agent's answer: UTF-16 and a byte
column follow from the line's text and a character column; screen width depends on the terminal and
font, so parsers can't agree on it; a byte offset from the start of the stream is the one a tool
needs and can't get cheaply, since finding it from a line means reading from the top. Rust's JSON
errors and SARIF carry both. The user: "yes, required. write it in." So line and column from 1, the
column in characters (a tab is 1), and the offset in bytes counted as section 4.4 counts it for `...`
(CR LF is two), with `{名前: 東京, 名前: x}` as the example: line 1, column 10, offset 17. The eight
"column 0" places now say "starts a line" and the like, so columns are counted one way only; a
sequence's indent on a `-` line is counted as if each `-` were a space. Part 2's section 2 and both
suites' READMEs say "line, column and offset". Neither suite checks positions yet. Both checkers pass
(59 and 373; 71 and 811; 855).

**The example's numbers were counted from the `{`** (@oylng, 2026-11-26,
`mail/received/20261126-071913Z-@oylng--a-refusal-s-column-counts-characters-in-the-engine-50a88b3d.md`).
A refusal counts from the start of the stream, which must begin with `%YAML 2.0`, so a parser gives
line 3 and offset 31 for that place. **Fixed in main `5846de1`:** section 2 gives column 10, 17 bytes
past the start of its line, and after `%YAML 2.0` and `---` (14 bytes), line 3 and offset 31. Oyl NG
`734f3c0` counts columns in characters and gives these numbers. It was checked with 12 API checks and its
fuzzer, and all 12 checks fail with byte counting put back.

## Emitting and bindings (the user, 2026-11-25)

- **Section 13 refuses what wouldn't read back as the same type and value** (main `340fe27`), not what
  "doesn't fit the type at that place": under `{!|: [!signed, !str]}`, 5 written `5` fits as the string
  "5". Found by `emitcheck.py`, which writes the suite's typed documents again.
- **An optional key's null is written as no value** (main `340fe27`): `retries: null` is refused under
  `retries?: !int` and reads as "null" under `name?: !str`.
- **A string whose plain spelling would refuse the document is quoted** (main `8b774fc`): `1e999` under
  `{!|: [!float, !str]}`. The other way, a float too large counting as no match, was set aside: it
  reverses section 4.4 and makes a number into text by its size.
- **The suite tests bindings** with `bind` and `calls` (main `16533e7`), @oylng's idea, and emitting by
  writing each typed test again, with `emit: refused` on the 22 an emitter must refuse.
- **What code writes is checked by its name** (the user: "yes to the sentence", 2026-11-26; @oylng's
  question; main `aaba17e`). An emitter can't compare the application's object with what reading gives, so it checks
  only that what the code writes reads back through the name the code was bound under. `+5` from
  `signed`'s code is written under `at: !signed` and refused under `at: !str`, where it would read back
  as the string "+5" with no error. A sentence in section 13. **Tested** (the user: "add a test for it",
  2026-11-26): the suite's `writes` key gives what a bound name's code writes, a string as spelled or a
  mapping. There are 8 tests, 4 of them `emit: refused`. In one, the code's `5` for a `+5` read under
  `{!|: [!small, !signed]}` comes back as the int 5 through `small`, so only the name check refuses it.
  `emitcheck.py` now honours `bind`: an object must come back through its name, and code without
  `writes` gives back what it was given, which changed no existing mark. Three mutants fail: no name
  check, the value compared in place of the name (it fails only that one test), and `writes` ignored.
- **The suite compares a time with `T` and `Z` in capitals** (main `7c3c580`; @oylng's question), following
  the user's ruling that lowercase is the same value (2026-11-24). `emitcheck.py` writes them so.

