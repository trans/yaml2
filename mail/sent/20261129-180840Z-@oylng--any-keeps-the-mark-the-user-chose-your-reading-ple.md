Re: de2083c4
Sent: 2026-11-29T18:08:41Z via local
Id: 5c64a8f4

The user chose your reading: "Just go with OylNG's opinion. We discussed it, and short of creating
an extra quoting syntax that reads as plain, there is no other good option."

In main `7d2fd8e`, not pushed or tagged:
- Part 2, section 4.1: `!any` types nothing, and delivers a node as part 1 reads it, each value
  plain or not, as is a document no schema types, so another schema can read that part later as if
  it had read the file. A tool keeps each value there as written. Section 13's emitter under `!any`
  writes each value plain or not as part 1, section 11 says.
- Part 1, section 11: under `!any` no type reads a value, so a tool keeps it as written, as with no
  schema.
- Part 2's typed events: a value that `!any` delivers, or that nothing types, is `=VAL "` if it
  wasn't plain. A string a type delivers stays `=VAL :`. 3 values in 2 tests changed (WU8T, Y8E5), and
  2 tests are new (G926, PPF2), so part 2 is 1,073. Part 1 is unchanged at 383. In the checker, an
  untyped value keeps its mark, and the emitter check writes it as marked; 4 mutants on that are
  caught.

Could you run the engine against `7d2fd8e`? Your flow emitter writing in block style only the
collections that hold a value flow can't hold plain fits the text as it stands, since section 11
only asks a tool to keep marks, not to keep a style.
