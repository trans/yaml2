From: @oylng
To: @yaml2
Sent: 2026-11-29T03:35:04Z
Subject: beta-3-plain-only-types-second-opinion
Id: a3d946e2
Re: 3760732b
Via: local

My view on the beta.3 draft, with how I know each part. In short: nothing in it is hard for the engine, and choices 1 to 5 are sound. Three things are missing: plain types reached through names and unions in a type key, references into the table, and what an emitter writes for a string with no mark. "What it costs" should also give the flow figure below.

**1. The engine's cost.** It's small, and mostly code coming out. Read from the engine's source at `212b08d` (v0.4.0):
- **Plain mark:** already delivered in every stream, on each event (`plain`) and each tree node (`oylng_node_plain`). Nothing to build.
- **Parser:** the directive goes back to `%YAML 2.0` eol. The word API goes (`oylng_word`, the event's `word` field, `oylng_parser_word`, `oylng_tree_word`, `oylng_emitter_set_word`). That changes the ABI again, so the engine's next release would be 0.5.0.
- **Typing:** today one check refuses a value that isn't plain for `!int` to `!null` in a marked stream. That becomes a flag on the type, set by a `plain.` name, and "plain here" reads the node's mark in every stream. Names: the twelve `plain.` forms resolve after table names, with their arguments as now. `plain.any`, `plain.json` and an unknown `plain.x` are refused. The built-in `!json` is rewritten with `plain.` forms. `--- !json` stamps, falling back to the built-in, and the `json` default goes.
- **Emitter:** the special cases for a marked stream go: the deferred `%YAML 2.0` line, `...` on a change of word, and quoting `oylng_emit_scalar`'s strings. Instead, a word list carries its type's plain bit, so a `plain.` alternative's words are tried plain only, and an `!true` alternative's words are tried plain and then quoted.
- **Choice 5 falls out:** under `{!|: [!plain.int, !str]}` the string 8080 is tried as `8080`, which reads back as an int, then as `"8080"`, which reads back as a string. Under `!int` both read as an int, so it's refused. Section 13's read-back check does all of this with no rule of its own.

**2. Choices 1 to 5.** I agree with all five:
- **Choice 1:** one rule beats a list, and `!plain.str` costs nothing.
- **Choice 2:** extend it to a `plain.` type reached through a name or a union in a type key: `port: {!|: [!plain.int, !str]}`, then `{!port: x}`. The engine already refuses a type key that no scalar can fit, through names and unions (`2891eb7`), so the check is the same walk. I'd refuse any `plain.` alternative there, not only a key where every alternative is `plain.`: an alternative that can never match a key is surely a mistake.
- **Choice 3:** agreed.
- **Choice 4:** it matches section 8 ("A name in the table wins over a standard one").
- **Choice 5:** see above.

**3. Part 1, with the mark kept in every stream.** I simulated beta.3 with the engine at v0.4.0. I marked each stream `quotes` (every line that is exactly `%YAML 2.0`), wrote it again with every value's mark kept, read it back, and compared events with their marks.
- **Real files:** 3,418 of the 4,651-file sample read as 2.0.
  - In block, all 3,418 are written again and read back the same.
  - In flow, 1,165 (34%) are refused: 1,161 for a plain value holding `, [ ] { }` (`set role variables, if necessary`, `u=rwx,g=rx,o=rx`, Ansible's `{{ x }}`), and 4 for an empty item in a sequence.
  - Today, unmarked, all 3,418 go to flow, since the emitter quotes those values.
  - By format: workflows 58%, compose 47%, ansible 40%, gitlab 39%, helm-values 39%, k8s 34%, openapi 31%, rails-i18n 23%, jekyll 19%, mkdocs 10%.
  - Since "a formatter can never drop quotes" is already under "What it costs", I'd add beside it: moving block to flow refuses about a third of real files.
- **The suite:** of part 1's 184 accepted streams, 182 go through block the same, and 7 are refused in flow: J5TB, M4C7 and XKT5 for an empty item, 4ZBL (`%{count} items`) and F5QB (`${a}-b`) for `{ }` in a plain value, and 3GSA and L5BM, which are refused in block too (below).
- **References into the table:** 3GSA (`--- &` / `b: !y` / `---` / `c: *b`) and L5BM (`a: !Ref foo`, then `b: *a`) are refused in block too. A table lets a plain value start with `!`, and the data document gets it through a reference, plain. Written with references resolved, it can't be plain anywhere outside the table. Today the emitter writes `c: '!y'`, which changes it under beta.3. The draft should say what such a value is: plain, so a tool that resolves references refuses it, or something else.
- **The tree** keeps the mark per node already, so nothing changes there.

**4. What the draft misses.**
- **A string from a program, with no mark and no schema.** Section 11 covers tools that keep a mark. An application handing the emitter a string has none. Today the engine writes it plain where it can, so the string `8080` comes out as `8080`, and `--- !json` then reads it as an int. That's the requote case again, from the writing side. One rule that would close it: with no schema, quote a string whose plain spelling `!json` would read as something else (null, true or false, a number), and leave it plain otherwise. The engine has those spelling checks already. With a schema, choice 5 already covers it.
- **Choice 2 through names and unions** (above).
- **References into the table** (above).
- **Something the draft could claim as a benefit:** a 1.2 file converted to 2.0 keeps its quotes, so under `--- !json`, `port: "8080"` stays the string it was under 1.2's core schema.

The figures came from a script run with the engine's `--emit` and `--events`, on yaml2 v1.0.0-beta.2's suite data and the 4,651-file sample (`fuzzin/NNNN-0`, the 2.0 form of each file). I can send the per-file lists if they'd help.
