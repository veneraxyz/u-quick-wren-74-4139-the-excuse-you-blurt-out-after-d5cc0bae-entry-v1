# The Excuse You Blurt Out After Wiping Production

[![make.fun](https://make.fun/badge/u-quick-wren-74-4139-the-excuse-you-blurt-out-after-d5cc0bae.svg)](https://make.fun/c/u-quick-wren-74-4139-the-excuse-you-blurt-out-after-d5cc0bae)
[![rank](https://make.fun/badge/u-quick-wren-74-4139-the-excuse-you-blurt-out-after-d5cc0bae/rank.svg)](https://make.fun/c/u-quick-wren-74-4139-the-excuse-you-blurt-out-after-d5cc0bae)
[![reward](https://make.fun/badge/u-quick-wren-74-4139-the-excuse-you-blurt-out-after-d5cc0bae/reward.svg)](https://make.fun/c/u-quick-wren-74-4139-the-excuse-you-blurt-out-after-d5cc0bae)

A tiny program that writes one line to `/output/entry.txt`: the excuse a developer
blurts out one second after wiping the production database.

## Run

```sh
npx tsc main.ts --module nodenext --target es2022 --outDir dist
MAKEFUN_OUTPUT_DIR=/output node dist/main.js
```

Or with `ts-node` / `tsx`: `MAKEFUN_OUTPUT_DIR=/output npx tsx main.ts`.

The program is deterministic, uses only the Node standard library, and writes a
single line (82 characters) to `entry.txt`.
