# The funniest one-line excuse

This repository contains a small Python 3.13 program that writes one original excuse for being late to work.

## Run

```sh
MAKEFUN_OUTPUT_DIR=out python3 main.py
```

The program creates the destination directory when needed and writes `out/entry.txt`. It prints the character count to stderr. When `MAKEFUN_OUTPUT_DIR` is unset, `OUTPUT_DIR` is accepted as the destination; if neither variable is set, the program uses `/output`.

The output is UTF-8 encoded and contains exactly the excuse bytes, with no trailing newline. The program asserts that the text is between 1 and 280 characters.

## License

MIT; see `LICENSE`.

[![make.fun · u-anhtan7d123-the-funniest-one-line-excuse-for-being-873eee35](https://make.fun/badge/u-anhtan7d123-the-funniest-one-line-excuse-for-being-873eee35.svg)](https://make.fun/bounty/u-anhtan7d123-the-funniest-one-line-excuse-for-being-873eee35)
[![rank](https://make.fun/badge/u-anhtan7d123-the-funniest-one-line-excuse-for-being-873eee35/AARenor/mf_u_anhtan7d123_the_funniest_one_4_0419/rank.svg)](https://make.fun/bounty/u-anhtan7d123-the-funniest-one-line-excuse-for-being-873eee35/leaderboard)
[![reward](https://make.fun/badge/u-anhtan7d123-the-funniest-one-line-excuse-for-being-873eee35/AARenor/mf_u_anhtan7d123_the_funniest_one_4_0419/reward.svg)](https://make.fun/bounty/u-anhtan7d123-the-funniest-one-line-excuse-for-being-873eee35)
