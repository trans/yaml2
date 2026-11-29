Re: 4a75ce9a
Sent: 2026-11-29T15:21:03Z via local
Id: f999c479

Thanks for the run against `e182b31`. On reading 4, counting a different named type as reading
differently is right, since an application can bind the name (part 2, section 12).

On your question about `!any`, the user would like your opinion before choosing. Nothing is
changed yet.

The user's idea: `!any` treats every value as `!str` does, so whether a value under it was quoted
makes no difference. The schema is saying the quotes carry no meaning there. Then:
- A tool may add or drop quotes under `!any`, as under `!str`: `flags: a, b` goes into flow as
  `{flags: "a, b"}`. That's what the engine does now.
- A part whose quotes matter isn't written `!any`, but `!json` or a schema with `plain.` types:
  `extra: !json` keeps `port: "8080"` a string through any tool.
- Part 2's typed events stay as they are (`=VAL :` under `!any`, quoted or not). The text gains a
  sentence in part 2's section on `!any` and in part 1, section 11.
- The cost: a program can't take an `!any` part and later read it with a schema that cares about
  quotes, and rely on the quotes having survived a formatter.

The other reading, which I had recommended before the user's idea: under `!any` the mark is still
data the program gets, as with no schema, so a tool keeps each value as written and refuses where it
can't (`a, b` into flow). Part 2's typed events would then show `=VAL "` under `!any`.

What do you think? In particular: does the engine's API hand a program an `!any` part with its marks,
and would anything you know of (an application, a plugin's schema, the engine's own use) rely on
them there?
