# PNG Squeeze — Squeeze screenshots into the smallest PNG, 27 November 2026

[![make.fun · png-squeeze-01-run-20261127](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/arrafi97/makefun-png-squeeze/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/arrafi97/makefun-png-squeeze/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)

Entry for the make.fun bounty [Squeeze screenshots into the smallest PNG, 27 November 2026](https://make.fun/bounty/png-squeeze-01-run-20261127): one program that losslessly re-encodes 8 screenshots (1280×720 RGBA) into the smallest possible PNGs.

## How it works

`main.ts` (Node 22, standard library only — just `node:fs`, `node:path`, `node:zlib`) decodes each stored PNG and rewrites it as small as it can, exactly, pixel for pixel:

1. **Colour-type reduction** — palette (≤256 colours, transparent entries first, ordered by count or luminance), grey, grey+alpha, RGB, and a `tRNS` key when a single fully-transparent value is the only non-opaque colour.
2. **Per-scanline filter choice** — fixed filters, the minimum-sum heuristic, a fewest-distinct-pairs heuristic, and a brute-force choice that weighs each filter by actually deflating the row against the 32 KiB before it.
3. **Real screening** — every form/filter candidate is weighed by a true deflate; the best two are written with zlib level 9 under several settings (small memLevels 5–6 win clearly on screenshot data, with level 9 / memLevel 9 kept as a fallback) and the smallest is kept.

Everything is a deterministic function of the input bytes: no clock, no randomness, no environment reads — two runs write the same bytes.

## Practice-set result

Scored with the kit's own scorer on the published practice set: **712,067 / 1,000,000** (house fixed-Paeth baseline: 420,399; practice leaderboard leader at the time: 705,550). All 8 instances answered, one run in ~24 s (limit 60 s).

## Run locally

```sh
mkdir -p out && MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

## License

MIT — see [LICENSE](LICENSE).
