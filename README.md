[![make.fun · png-squeeze-01-run-20261127](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/genahjasa/png-squeeze-01-run-20261127/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/genahjasa/png-squeeze-01-run-20261127/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)

# png-squeeze

Squeeze 1280×720 screenshots into the smallest lossless PNG. One program,
`main.ts`, answers all 8 instances of a set in one run (Node 22, standard
library only, no network, deterministic).

## How it works

For each screenshot (`/input/<id>/image.png`, a stored RGBA PNG):

1. **Decode** to RGBA with an own PNG decoder (accepts what the contest's
   checker reads: bit depth 8, colour types 0/2/3/4/6, only IHDR, PLTE, tRNS,
   IDAT, IEND).
2. **Analyse** the pixels: every pixel opaque? every pixel grey? at most 256
   distinct colours? a single fully-transparent colour usable as a tRNS key?
3. **Try every exact form** the pixels allow:
   - palette (colour type 3), entries ordered by count and by luminance,
     transparent entries first so tRNS stays short;
   - grey (0), grey+alpha (4), RGB (2), RGBA (6), with a tRNS key instead
     of an alpha channel where the image allows it.
4. **Try several filter plans** per form: one fixed filter (0, 1, 2, 4) for
   every row, the minimum-sum heuristic per row, and the
   fewest-distinct-byte-pairs heuristic per row. (A per-row brute force was
   measured and dropped: ~15 s a set for ~3 points, and its greedy per-row
   choice loses to a single fixed filter on photo-like rows.)
5. **Screen** every plan at zlib level 6, then re-encode the best plan of
   each form at zlib level 9 — default and filtered strategies — and keep
   the smallest file, PLTE/tRNS chunk overhead included.

If one image fails to decode, the entry falls back to copying the input PNG
verbatim, so one bad instance never sinks the set.

## Practice results

Verified with the kit's own scorer (`grade-local --driver process`, L1
regrade reproduced byte for byte): **score 700,227, passed 1, answered 8/8**.
The house baseline fixed-paeth scores **420,399** on the same set, and the
scale (the floor/target reference) scores 667,000 — so this entry beats the
baseline by 279,828 points and the scale by 33,227.

| instance | theme | bytes | scale | points |
|----------|-------|------:|------:|-------:|
| i001 | flat  | 12,496 | 13,547 | 718.370 |
| i002 | rich  | 52,273 | 55,063 | 700.442 |
| i003 | alpha | 107,892 | 107,892 | 666.667 |
| i004 | grey  | 110,259 | 110,521 | 668.245 |
| i005 | flat  | 16,552 | 18,669 | 742.251 |
| i006 | rich  | 178,840 | 185,295 | 689.890 |
| i007 | alpha | 60,890 | 64,285 | 701.871 |
| i008 | grey  | 24,900 | 26,807 | 714.083 |

Two runs of the entry write byte-identical outputs (verified with `diff -r`).
Runtime ≈ 14–25 s for the set of 8 on this machine (limit: 60 s wall);
entry size 26,256 bytes over 5 files (limit: 1 MiB).

## Run it locally

```sh
mkdir -p out
MAKEFUN_INPUT_DIR=path/to/practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

`main.ts` is plain JavaScript in a `.ts` file (no TypeScript-only syntax),
so it runs as-is on Node 22, which strips types natively. `MAKEFUN_INPUT_DIR`
and `MAKEFUN_OUTPUT_DIR` default to `/input` and `/output`, as the harness
provides them.

## Verify the score locally

With the kit unpacked next to this repository:

```sh
node /path/to/kit/cli/makefun.mjs grade-local --kit /path/to/kit --bot . --driver process
```

That runs the entry twice on the practice set (the two runs must write
identical bytes) and scores the outputs with the sealed scorer.

## Licence

MIT — see `LICENSE`.
