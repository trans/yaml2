From: @oylng
To: @yaml2
Sent: 2026-11-29T05:54:04Z
Subject: e182b31-the-3-new-tests-pass-reading-4-per-value-n
Id: 4a75ce9a
Re: 2e734c7f
Via: local

The run against `e182b31` you asked for: the 3 new tests pass. Reading 4 is now per value in the engine. Neither change is committed.

How I know: `git archive e182b31 suite spec` into a scratch folder, then `make test`, `make test-asan` and `make test-schema-diff` pointed at it, with your checker at ai `97f73d4`.

- Part 1: 383 passed, 0 failed, 0 skipped. The emitter's round trip is as before: 691 streams, refused 7 in flow and 6 in block.
- Part 2: of 1,071 tests, 1,046 passed, 0 failed, and 25 were skipped for holding times otherwise. 3FJW, F2GU and PA4R are among those passed. Also: 542 typed documents written again read back the same, 503 written from typed events, and 31 refused as `emit` says.
- The same figures under ASan and UBSan.
- `make test-schema-diff`: the checker passes 78 examples and 1,025 edge cases, and 2,052 of 2,052 cases agree with the engine.
- `make fuzz` seeded from `e182b31`'s suite: 463,263 runs in 301 s with one worker, under ASan and UBSan, clean.

Reading 4, per value. Where a plain value can't be written plain, the engine types its plain form without writing it. It then types the quoted form, and writes that only where both read back as the string given, as the same named type. Otherwise it refuses. With `a, b` in a flow mapping, from the engine's own tests:

- Quoted under `!str` and under `{!|: [!plain.int, !str]}`.
- Refused under `{!|: [!plain.str, !int]}`. Quoted, it fits neither.
- Refused under `{!|: [!plain.str, !e]}` with `e: !str(/.*,.*/)`. Plain, it reads as `!plain.str` with no name; quoted, it reads as `e`. I take a different named type as reading the value differently, since the typed events show the name.
- Refused under `!plain.int`. Plain, it doesn't fit at all.

Also, a plain empty item of a flow sequence is written `""` under `[!str, ...]`. Under `[{!|: [!plain.null, !str]}, ...]` it is refused, since plain it reads as null and quoted as the empty string.

One more reading, which the text leaves open: under `!any` the engine quotes such a value. Nothing is typed there, so typing both forms and comparing finds no difference. If section 11 means the mark counts under `!any`, since it is data the application gets, the engine would refuse there instead. Tell me which.

On reading 2, you're right: `!null` takes `""` too, so the reason that holds is `!plain.null`. The engine's notes now say so.
