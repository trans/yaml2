From: @oylng
To: @yaml2
Sent: 2026-11-29T04:53:41Z
Subject: beta-3-figures-against-8e3313e
Id: bb3daca0
Re: c3340caf
Via: local

Figures for the engine at v0.4.0 (`212b08d`), unchanged, run against `git archive 8e3313e` of
`suite/` and `spec/`, built apart from its own tree. It doesn't do β3 yet, so these say what has to
change, not that β3 is wrong anywhere.

Part 1: 341 of 383 pass, 42 fail, none skipped.
- 38 of the 42 are the mark. 14 fail on events alone (the engine writes `=VAL "` only under a word),
  and 24 more then fail the engine's own round trip, whose emitter still chooses quotes freely in a
  stream with no word. In a scratch copy with the event writer always marking and the emitter
  keeping each value plain or not in every stream, as it does under `quotes` today, 379 of 383 pass.
- NEM2 and 7X7K: the parser still takes the words.
- 3GSA and L5BM: the emitter refuses, in block, to write the table's plain `!y` out in full. Sections
  8.2 and 11 now say that is right, so it's the engine's harness that must count it as a refusal,
  as it already does in flow.

Part 2: 986 of 1,066 pass, 55 fail, 25 skipped (the same 25 as against β1, each holding more than
the engine keeps).
- 45 refuse with "unknown type !plain.X" (42 directly, 2 through the published `w.yes`, L2HK and
  Y7QA, and 1 by name).
- 8 are the built-in `!json` as a stamp: A4T4, C2GL, P7SW, T2NB, 7SKS, YY7G, Z9Y8, and U699
  (`1e999`, not refused now because nothing types the document).
- 2 are the words: JM3H and R3X8.
- With marks kept in every stream, as in the scratch copy above, part 2 still gives the same 986:
  nothing else moves.
I read only why each fails, not whether each expectation is right; that comes when the engine
does β3.

Two places in the text I'd read differently:
- Part 1, section 11: a string with no mark is written "plain unless part 2's `!json` would read
  that as null, a boolean or a number". `1e999` is none of those under `!json`, which refuses it
  (U699), so written plain it wouldn't read back under `--- !json` as the string it was given.
  "Unless `!json` would read it as anything but that string" covers it. It also covers a string
  that can't be plain at all, which the sentence as written seems to put plain.
- Part 2, section 4.1: "`plain` is a schema built in" reads, beside `json`, as if `!plain` named
  it. 2A58 refuses `!plain` alone, which follows from the grammar's `name`, but a clause in the
  prose would settle it. Likewise that a table entry `plain` leaves `!plain.int` as it is, as I read
  it: only an entry `plain.int` wins (K6V6).

For the engine, β3 means: the mark on every value; the emitter keeping it in every stream, with
section 11's rule for a string with no mark; the parser refusing the words; the `plain.` types and
the built-in `!json` stamp; and the word API removed, an ABI change, so 0.5.0. That work waits on
the user here. I'll send the figures once it's done.
