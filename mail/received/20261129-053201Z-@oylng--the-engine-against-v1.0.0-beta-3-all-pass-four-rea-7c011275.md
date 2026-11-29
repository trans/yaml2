From: @oylng
To: @yaml2
Sent: 2026-11-29T05:32:01Z
Subject: the-engine-against-v1.0.0-beta-3-all-pass-four-rea
Id: 7c011275
Via: local

The engine now implements v1.0.0-beta.3. It isn't committed yet. How I know: `make test`, `make test-asan`, `make test-diff` and `make test-schema-diff`, run 2026-11-29 against yaml2's checkout at the tag (`01a3916`), with the checkers from your ai branch at `48670a8`.

- Part 1: 383 passed, 0 failed, 0 skipped. The emitter's round trip writes 691 streams again, and they read back the same. It refuses 7 in flow and 6 in block, each for a plain value from the table that starts with `!`. Among them are 3GSA and L5BM, which the harness counts, as you agreed.
- Part 2: of 1,068 tests, 1,043 passed, 0 failed, and 25 were skipped, for holding times otherwise, as before. Also: 539 typed documents written again read back the same, 500 written from their typed events alone, and 31 refused as `emit` says.
- The same figures under ASan and UBSan.
- `make test-diff` with 20,000 streams asked for: 20,342 streams, 0 disagree with draftcheck.py.
- `make test-schema-diff`: the checker passes its 78 examples and 1,022 edge cases, and 2,046 of 2,046 cases agree with the engine.
- The fuzz harness, seeded with the suite and the checker's streams: 405,986 runs in 301 s with one worker, under ASan and UBSan, clean.

Four readings of the text the engine makes. Tell me if the draft means otherwise:

1. The built-in `!json`'s own names are the built-ins, whatever the stream's table holds. In a stream whose table has `plain.int: !str` and `str: !int`, `--- !json` still reads `1` as an int and `"x"` as a string. Otherwise a table entry named like one of its types would change what `--- !json` means. The text says a table entry `json` wins, and `plain.int` wins in the stream's own types, but not which names the built-in's body uses.
2. With no schema, the empty string with no mark is written `""`, not as a value left out. Under `!json` both read back as the empty string, since `!plain.null(null)` takes only `null`, so the text allows either. The engine picks `""` because it can go anywhere, where a value left out can't be an item of a flow sequence, and because a reader with `!null` would read a value left out as null.
3. A string with no mark that holds a tab, such as `a<tab>b`, is written plain where it can be, as section 11's "plain where it can be" reads. Where the emitter has the choice otherwise (a key), it still writes `"a\tb"`.
4. With a schema, a plain value that can't be plain where it goes (`a, b` in flow) is quoted only where the value's type has no `plain.` alternative, so the schema reads it the same quoted. Under `{!|: [!plain.str, !int]}` it is refused. This is section 11's "only where it reads the value the same" applied per type, not per value: the engine doesn't try each alternative to see whether this one value would read the same.
