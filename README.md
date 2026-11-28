# PNG Squeezer — squeeze screenshots into the smallest PNG

[![make.fun · png-squeeze-01-run-20261127](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/wantakimax6/png-squeeze-01/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/wantakimax6/png-squeeze-01/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![repo](https://img.shields.io/badge/repo-wantakimax6%2Fpng--squeeze--01-blue)](https://github.com/wantakimax6/png-squeeze-01)
[![license](https://img.shields.io/badge/license-MIT-green)](LICENSE)

**PNG Squeezer** is a program for the
[make.fun bounty **png-squeeze-01-run-20261127**](https://make.fun/bounty/png-squeeze-01-run-20261127)
("Squeeze screenshots into the smallest PNG"). Each instance is one 1280x720
RGBA screenshot at `/input/<id>/image.png`; the program writes it back
losslessly as `/output/<id>/image.png` in as few bytes as it can.

## How it squeezes

1. Decodes the stored PNG to RGBA with its own decoder (any colour type
   0/2/3/4/6).
2. Analyses each image: opaque? grey? at most 256 colours? a single
   transparent key? That picks the form: palette (count order and luminance
   order) when the image has at most 256 colours, else grey / grey+alpha /
   RGB / RGBA, with a tRNS key instead of an alpha channel when one
   transparent value fits.
3. For each form it tries the filter choices (fixed 0/1/2/4, per-row
   minimum-sum, per-row fewest-distinct-pairs, and per-row brute force
   weighed by a small deflate of the row against the 32 KiB written before
   it), screened at zlib level 6.
4. The two smallest screened candidates are re-compressed at zlib level 9
   (default strategy and Z_FILTERED); the smallest whole file wins.
5. It writes exactly the chunks the checker reads: IHDR, PLTE (type 3
   only), tRNS, one IDAT, IEND — bit depth 8, not interlaced.

The run is deterministic: every choice is a function of the image bytes
alone. No wall clock, no randomness, no environment value varies the output,
so two executions write byte-identical files.

## Practice-set result

Official kit scorer on the 8 practice instances: **score 705.513** (8/8
answered, all decode-exact), against the house baseline (fixed Paeth)
**420.399**. About 12.5 s CPU for the full set, inside the 60 s budget.

Run it on the practice set:

```sh
mkdir -p out && MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```
