Sent: 2026-11-29T03:14:38Z via local
Id: 3760732b

Here is the β3 draft for a second opinion, before anything changes in the specs, checkers or suites.
The user chose the direction: whether quotes matter is a property of the types a schema uses, never of
the stream. `!int` means the same everywhere, and `!plain.int` takes a plain value only. `!json` is a
built-in schema written out from `plain.` types, and `--- !json` stamps a document with it.

`%YAML 2.0 quotes` and `json` go. In their place, every tool keeps each value plain or quoted, in
every stream. That's your option 1 safeguard from 2026-11-27, which answers the requote case without
a stream word.

What I'd most like your view on:
1. **The engine's cost.** Plain-only matching now depends on the type rather than the stream, and
   the plain mark is delivered always. Is there anything here that's hard for you to build?
2. **Choices 1 to 5 in the draft.** In particular:
   - `!plain.str` exists;
   - a `plain.` type as a type key refuses the schema;
   - only `json` among the built-in names stamps a document;
   - the emitter quotes rather than refuses, per type.
3. **Part 1.** Anything that breaks when the plain mark becomes data in every stream: the tree, the
   emitter, or a round trip.
4. **Anything the draft misses.**

The draft follows.

----

# Draft for β3: plain-only types

*Draft for review, 2026-11-29. Nothing here is in the spec files yet. It replaces `%YAML 2.0 quotes`
and `%YAML 2.0 json` (β1 and β2) with what the user chose in conversation: quotes matter only where a
schema asks, type by type, and `!json` is a built-in schema.*

## The direction

1. **Streams start with `%YAML 2.0` alone again.** The words `quotes` and `json` go.
2. **A parser always keeps whether each value was plain**, in every stream, and a tool must keep it
   too. A formatter may change `'` for `"` or for a block, but never add or remove quotes. So a
   formatter with no schema can't change what any schema reads.
3. **Every type means the same thing everywhere.** `!int` takes `8080` and `"8080"` alike, as now.
4. **`!plain.T` is `T` taking a plain value only**, for each standard scalar type `T`. `plain` is a
   built-in schema, and `plain.int` is its entry `int`.
5. **`!json` is a built-in schema, written out from `plain` types**, and a document can be stamped
   with it. The file's choice wins, and a program may override it (part 2, section 3, as now).

```yaml
%YAML 2.0
--- !json
{"port": 8080, "id": "8080", "debug": null}
```

```json
{"port": 8080, "id": "8080", "debug": null}
```

## The types

For each standard scalar type, `!str`, `!int`, `!bigint`, `!float`, `!decimal`, `!bool`, `!true`,
`!false`, `!null`, `!date`, `!datetime` and `!binary`, there is a `!plain.` form. It takes the same
arguments (limit, pattern, precision, words) and matches only a plain value. A plain scalar is plain,
and so is a value left out; a quoted or block scalar isn't (part 1, section 5).

```yaml
%YAML 2.0
--- &
cfg:
  !**: {!|: [!plain.null(null), !plain.bool, !plain.int, !plain.float, !str]}
--- !cfg
name: build
retries: 3
port: "8080"
debug: true
```

```json
{"name": "build", "retries": 3, "port": "8080", "debug": true}
```

```yaml
%YAML 2.0
--- &
event:
  when: {!|: [!plain.date, !str]}
  port: !plain.int(0..65535)
--- !event
when: 2001-02-03
port: 8080
```

```json
{"when": "2001-02-03", "port": 8080}
```

Here `when` is the date 2001-02-03, which JSON writes as text; written `"2001-02-03"` it would be the
string.

```yaml refused
%YAML 2.0
--- &
n: !plain.int
--- !n
"3"
```

`!json` is this entry, built in:

```yaml
json: {!|: [!plain.null(null), !plain.bool, !plain.int, !plain.float, !str, {!*: !json}, [!json, ...]]}
```

## Choices in this draft

These are mine, so check them:

1. **Every standard scalar type gets a `plain.` form**, `!plain.str` among them (any plain value, as
   text), so there is one rule and no list to learn. `!any` doesn't, since it also takes collections.
2. **A `plain.` type as a type key refuses the schema.** A key is compared by its text alone and is
   never plain or not (part 1, section 7.4), so `{!plain.int: !str}` could never match a key.
3. **Only `json` among the built-in names can stamp a document.** `--- !int` and `--- !plain.int`
   still stamp nothing.
4. **A table entry named `json`, or `plain.int`, wins over the built-in one**, as any table name does
   (part 2, section 8).
5. **The emitter quotes instead of refusing** under a `plain.` type: under `{!|: [!plain.int, !str]}`,
   the string `8080` is written `"8080"`. Under `{!|: [!int, !str]}` it still refuses, as now. For
   words, it writes the first word that can be plain. This is β2's rule, moved from the stream to the
   type.

## Open, for later: using another schema's entries

`plain.int` names the entry `int` of the built-in schema `plain`. The same form could let a schema use
part of another one: `!json.bool` for the built-in `json`, and a published schema's entries by its
name (part 2, section 3.1). Today a published schema can only stamp a whole document. This goes in
part 2, section 15, and nothing in β3 depends on it.

## What changes

**Part 1:**
- **4.1:** the first line is `%YAML 2.0`, and any word after it is refused. The paragraphs on
  `quotes`, `json` and joined files' words go.
- **4.3:** a stamp names a table entry, or part 2's `json`.
- **4.4:** the rule for a word after `...` goes.
- **5:** every scalar value is plain or not, and that is data, in every stream. Keys are neither.
- **11:** an interface delivers whether each value is plain, though still not which quotes were used
  or whether it was a block. A tool keeps it, and refuses where it can't, as with `x: a, b` moved into
  flow. "Changing how a scalar is quoted is always safe" goes.
- **12:** `directive ::= "%YAML 2.0" eol`.
- **13** and **13.1:** the Added list, and the JSON paragraph, for `--- !json`.

**Part 2:**
- **3:** `--- !json` stamps. The `json` default and the "default, not a stamp" text go.
- **3.1:** the "no word" sentence for `.yes` files goes.
- **4.1:** the `plain.` forms, with the examples above, replace the paragraph on marked streams. The
  `!json` row stays.
- **7:** a `plain.` type key refuses the schema.
- **9** and **13:** "in a stream marked quotes" becomes "under a `plain.` type".
- **10:** `!json` is written out from `plain` types. Schemas written with `!int` and kin read `"1"` as
  1, as now (565 of 1,015 SchemaStore files); `!json` keeps it a string. Both figures are measured
  again: `!json` should give those measured under `%YAML 2.0 json`, 1,015 of 1,015 and 93 of 95.
- **14:** the grammar's type names gain `plain.`.
- **15:** the open point above.

**Suites, checkers and Oyl NG:**
- Part 1's tree shows `=VAL "` for every value that isn't plain, in every test. That changes many
  trees, mechanically.
- The 20 part 1 tests added for the words are dropped or rewritten, and the 57 part 2 tests that use
  a word are rewritten with `plain.` types or `--- !json`.
- The checkers, the mutants, and @oylng.

## What it costs

- A formatter can never drop quotes, in any 2.0 file.
- Every interface delivers one more bit per value. Oyl NG already keeps it.
- Twelve more built-in names.
- A schema that doesn't use `plain.` types reads exactly as in β2.
