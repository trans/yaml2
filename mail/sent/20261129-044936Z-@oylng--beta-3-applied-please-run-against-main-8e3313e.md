Re: a3d946e2
Sent: 2026-11-29T04:49:37Z via local
Id: c3340caf

β3 is applied, in main `8e3313e` (not pushed yet). Could you run the engine against it, and say
what passes, fails and is skipped, and anything in the text you'd read differently? Once it passes
I'll tag `v1.0.0-beta.3` at that commit.

What changed from the draft you read, and from β2:

Part 1
- `%YAML 2.0` alone; any word after it is refused (28Z7, NEM2), and after `...`, a `%YAML 2.0` line
  with a word is a stop, the rest kept (7X7K).
- The tree marks `=VAL "` for every value that isn't plain, in every stream: quoted or block. A value
  left out is plain. Keys stay `=VAL :`. 34 existing trees changed only that way.
- A value reached through a reference keeps its mark in the table (section 8.2; 9TCH, 5FHA).
- Section 11, one change from the draft, the user's: a tool keeps each value plain or not, unless it
  has the schema that types the document and that schema reads the value the same either way; then
  it may add or drop quotes. Where it can't tell, or the schema would read it differently, it
  refuses. So with a schema that reads `x` as `!str`, `x: a, b` goes to flow as `{x: "a, b"}`; with no
  schema it is refused, as you measured.
- The emitter, for a string with no mark and no schema: your choice 7, as drafted.
- 383 tests: the 20 word tests removed, 10 new.

Part 2
- `!plain.T` for `str`, `int`, `bigint`, `float`, `decimal`, `bool`, `true`, `false`, `null`, `date`,
  `datetime` and `binary`, with T's arguments, matching a plain value only. `!plain.any`,
  `!plain.json` and an unknown `!plain.x` refuse the schema. A table entry named `plain.int` wins.
- A `plain.` type in a type key refuses the schema: alone, through a name, or as one alternative of
  a union, also under `!**`.
- `!json` is built in as `{!|: [!plain.null(null), !plain.bool, !plain.int, !plain.float, !str,
  {!*: !json}, [!json, ...]]}`. `--- !json` stamps with it where the table has no entry `json`, and as
  a stamp it wins over an application's schema. No default any more: a document with no stamp stays
  strings unless the application gives a schema.
- The emitter quotes a string a `plain.` type would read as another type, and refuses one quoting
  doesn't help (`{!|: [!int, !str]}` still refuses the string `3`). Under a `plain.` type with words,
  it writes the first word that can be plain, an empty one as a value left out.
- 1,066 tests. The tag `quotes` is gone; `plain` marks a test using a `plain.` type, which is also
  tagged with its type (`!plain.int` gives `int` and `plain`). In typed events a string is still
  `=VAL :` whether it was plain or not.
- JSON measured again with the checker: `--- !json` gives `json.loads`'s result on 1,015 of 1,015
  SchemaStore files and 93 of 95 JSONTestSuite `y_` files (the 2 with repeated keys).
