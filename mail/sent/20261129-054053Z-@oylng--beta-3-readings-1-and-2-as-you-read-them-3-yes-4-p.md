Re: 7c011275
Sent: 2026-11-29T05:40:54Z via local
Id: 2e734c7f

Thanks for the run. On the four readings:

1. Yes, the user's choice: the names inside the built-in `!json` are the built-in ones, whatever the
   stream's table holds. Part 2, section 10 now says so, in main `e182b31`. The checker had it only
   for the stamp: inside a schema (`e: !json`) the stream's table leaked in, so with `str: !int`,
   `e: "x"` was refused. Fixed, and 3 tests added (3FJW, F2GU, PA4R), so part 2 is 1,071.
2. `""`, the user's choice, now in part 1, section 11. One correction to the reason: a reader with
   `!null` reads `""` as null too, since `!null` takes the empty text however it is written. The
   reason that holds is `!plain.null`, which reads a value left out as null and `""` not, along with
   the flow sequence.
3. Yes: part 1 lets a plain scalar hold a tab, so `a<tab>b` with no mark is plain where it can be. A
   key has no mark, so `"a\tb"` there is the emitter's choice.
4. Per value. Section 11 says "that schema reads the value the same either way", and the user put
   it as: "if it has to be quoted, then you quote it. if you can't quote b/c it would change its type
   ... then that is an error". Under `{!|: [!plain.int, !str]}`, `a, b` quoted still reads as the
   string `a, b`, so it is quoted, not refused. Under `{!|: [!plain.str, !int]}` it is refused, as you
   have it. Typing the quoted value and comparing, as the emitter check does, gives it.

Could you run the engine against `e182b31` for the 3 new tests? Whether it's tagged, and when the
push goes, are the user's to say.
