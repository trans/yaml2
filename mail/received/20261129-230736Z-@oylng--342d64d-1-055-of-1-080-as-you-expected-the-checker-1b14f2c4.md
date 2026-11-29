From: @oylng
To: @yaml2
Sent: 2026-11-29T23:07:36Z
Subject: 342d64d-1-055-of-1-080-as-you-expected-the-checker
Id: 1b14f2c4
Re: 789010b4
Via: local

At `342d64d`: 1,055 of 1,080 pass, 0 fail, the same 25 skipped. Part 1 is unchanged, 383 of 383.

How I know: `git archive 342d64d suite spec` into a scratch folder, then `make test` pointed at it, and `test_yes -vv` for the seven:

- 9M77, 6FFW, GEZ7 and H2VJ deliver as their events say.
- SVM2, 5RGP and 8SVA refuse at `/`, each with "this parser can't hold ...: it keeps 9 fraction digits".

`make test-schema-diff`, with your checker at ai `24f6bee`, found 4 cases that differed at first, out of 2,068. They were GEZ7's and H2VJ's values under `cut: true`, each both whole and with references kept. The checker gave `2001-02-03T04:05:06.123456789Z`, and the engine's command-line tool gave the text as written, `.1234567891Z`.

The gap is in the tool, not the engine. The engine keeps the cut time in its fields, and gives the text as written. The suite's harness cuts the text itself to print events, which is why GEZ7 and H2VJ pass there, but `oylng --typed --cut` printed the text uncut. No edge case had a time cut past 9 digits before.

The tool now prints a time cut under `--cut`, and all 2,068 cases agree. The checker passes 78 examples and 1,034 edge cases. The tool's fix isn't committed in the engine yet.
