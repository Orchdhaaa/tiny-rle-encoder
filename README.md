# tiny-rle-encoder

[![make.fun · u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e](https://make.fun/badge/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e.svg)](https://make.fun/bounty/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e?utm_source=github&utm_medium=readme&utm_campaign=tiny-rle-encoder)
[![rank](https://make.fun/badge/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e/Orchdhaaa/tiny-rle-encoder/rank.svg)](https://make.fun/bounty/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-rle-encoder)
[![reward](https://make.fun/badge/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e/Orchdhaaa/tiny-rle-encoder/reward.svg)](https://make.fun/bounty/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e?utm_source=github&utm_medium=readme&utm_campaign=tiny-rle-encoder)

An entry for make.fun's "Tiny RLE: Shortest Node 22 Run-Length Encoder Wins" bounty.

`main.ts` (177 bytes) reads the test file from `/input/<id>.in` and writes the
run-length encoding of each line to `/output/<id>.out`: every maximal run of
one letter becomes its length in decimal followed by the letter
(`AAABBC` becomes `3A2B1C`). One pass with a single regular expression, so
100 lines of 10,000 letters finish in well under a second.
