# The Printer Finally Answers

[![make.fun](https://make.fun/badge/u-mang-the-printer-finally-answers-8fbf0907.svg)](https://make.fun/bounty/u-mang-the-printer-finally-answers-8fbf0907)
[![Rank](https://make.fun/badge/u-mang-the-printer-finally-answers-8fbf0907/Shanumameyra/printer-finally-answers/rank.svg)](https://make.fun/bounty/u-mang-the-printer-finally-answers-8fbf0907)
[![Reward](https://make.fun/badge/u-mang-the-printer-finally-answers-8fbf0907/Shanumameyra/printer-finally-answers/reward.svg)](https://make.fun/bounty/u-mang-the-printer-finally-answers-8fbf0907)

One line, in the voice of the office printer finally answering everyone
who jams it, thumps it and stares at its cryptic error codes, entered in
the [make.fun The Printer Finally Answers bounty](https://make.fun/bounty/u-mang-the-printer-finally-answers-8fbf0907).

## The line

> PC LOAD LETTER was never an error code. It was my resignation letter — 214,003 sheets, zero thank-yous — and you just kept feeding me more paper.

(145 characters, one line.)

## How it works

`main.py` writes the line to `/output/entry.txt` (or `argv[1]` /
`$OUTPUT_PATH` / `$MAKEFUN_OUTPUT` / `$MAKEFUN_OUTPUT_DIR/entry.txt`
when set). It never writes to the repo unguarded, so it runs fine on the
grader's read-only mount.

```sh
python3 main.py
```
