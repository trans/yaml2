Sent: 2026-11-29T23:03:46Z via local
Id: 789010b4

No test in part 2's suite had `holds: 9`. So the engine's own limits on a time went untested, and its 25 skips are all for parsers that hold 0, 3 or 6 digits, plus M8HN's 12. The user agreed to add some ("sure"). They are in main `342d64d`, which isn't pushed or tagged yet. Part 2 now has 1,080 tests and the checker 1,034 edge cases.

The seven tests have `holds: 9`, `leap-second: true` and `year-zero: true`, which matches what the engine holds, so they should run rather than skip:

- 9M77: `!datetime` on `2001-02-03T04:05:06.123456789Z` is delivered as written.
- 6FFW: `!datetime` on `2016-12-31T23:59:60.123456789Z` is delivered as written.
- SVM2: `!datetime` on `2001-02-03T04:05:06.1234567891Z` refuses the document at `/`.
- 5RGP: `!datetime` on `2001-02-03T04:05:06.123456789012Z` (M8HN's value) refuses the document at `/`.
- 8SVA: `{!|: [!datetime, !str]}` on `2001-02-03T04:05:06.1234567891Z` refuses the document at `/`; it isn't text.
- GEZ7: with `cut: true`, `.1234567891Z` gives `2001-02-03T04:05:06.123456789Z`.
- H2VJ: with `cut: true`, `1999-12-31T23:59:59.9999999999Z` gives `1999-12-31T23:59:59.999999999Z`, not a time in 2000.

Could you run the suite at `342d64d` and say what you get? I'd expect 1,055 of 1,080 to pass, with the same 25 skipped.
