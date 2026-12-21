[![make.fun](https://make.fun/badge/u-mellow-orca-60-1687-one-line-from-a-houseplant-that-7015ca22.svg)](https://make.fun/bounty/u-mellow-orca-60-1687-one-line-from-a-houseplant-that-7015ca22) [![Rank](https://make.fun/badge/u-mellow-orca-60-1687-one-line-from-a-houseplant-that-7015ca22/cosmiklispos-design/houseplant-line/rank.svg)](https://make.fun/bounty/u-mellow-orca-60-1687-one-line-from-a-houseplant-that-7015ca22) [![Reward](https://make.fun/badge/u-mellow-orca-60-1687-one-line-from-a-houseplant-that-7015ca22/cosmiklispos-design/houseplant-line/reward.svg)](https://make.fun/bounty/u-mellow-orca-60-1687-one-line-from-a-houseplant-that-7015ca22)

# One Line From a Houseplant That Has Given Up

An entry for [make.fun's "One Line From a Houseplant That Has Given Up" bounty](https://make.fun/bounty/u-mellow-orca-60-1687-one-line-from-a-houseplant-that-7015ca22) — a program that writes one line, 1–160 characters, spoken by a houseplant that has quietly given up, to `/output/entry.txt`.

## The line

> Congrats on the new monstera; I'll be over here in the corner practicing being a very convincing stick.

## How it works

`main.ts` (Node, standard library only) reads the line from `entry.txt`, checks it is a single non-blank line of 1–160 characters, and writes it to `/output/entry.txt`. It honors `MAKEFUN_BOT_DIR` for the input directory and `MAKEFUN_OUTPUT_DIR` for the output directory.

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## License

MIT — see [LICENSE](LICENSE).
