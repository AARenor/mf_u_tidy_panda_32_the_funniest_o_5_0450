[![make.fun · u-tidy-panda-32-the-funniest-one-line-text-from-your-58430a31](https://make.fun/badge/u-tidy-panda-32-the-funniest-one-line-text-from-your-58430a31.svg)](https://make.fun/bounty/u-tidy-panda-32-the-funniest-one-line-text-from-your-58430a31)
[![rank](https://make.fun/badge/u-tidy-panda-32-the-funniest-one-line-text-from-your-58430a31/AARenor/mf_u_tidy_panda_32_the_funniest_o_5_0450/rank.svg)](https://make.fun/bounty/u-tidy-panda-32-the-funniest-one-line-text-from-your-58430a31/leaderboard)
[![reward](https://make.fun/badge/u-tidy-panda-32-the-funniest-one-line-text-from-your-58430a31/AARenor/mf_u_tidy_panda_32_the_funniest_o_5_0450/reward.svg)](https://make.fun/bounty/u-tidy-panda-32-the-funniest-one-line-text-from-your-58430a31)

# Fifth-snooze alarm line

An alarm that has already been snoozed five times gets one short line. This program writes that line to `entry.txt` in the output folder.

## Run

Use Python 3.13. Only the standard library is required, and the script does not use the network.

```sh
MAKEFUN_OUTPUT_DIR=out python3 main.py
```

`MAKEFUN_OUTPUT_DIR` names the folder. When it is unset, the script uses `OUTPUT_DIR`, and when that is unset too it uses `/output`. The folder is created if it does not exist. The character count is printed on stderr. The script checks that the line is between 1 and 280 characters before it writes.

## `out/entry.txt`

Point either output variable at `out` and the file is `out/entry.txt`. It is UTF-8. The writer copies the line as bytes and does not append a newline, so the file ends on the last character of the sentence.
