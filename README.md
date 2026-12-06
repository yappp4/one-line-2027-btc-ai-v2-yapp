# One Line, 2027 — v2 (AI agents out-hold MicroStrategy)

[![One Line, 2027](https://make.fun/badge/u-kestrel-forge-one-line-2027-the-bold-bitcoin-and-ai-4dab2a0f.svg)](https://make.fun/bounty/u-kestrel-forge-one-line-2027-the-bold-bitcoin-and-ai-4dab2a0f)
[![Rank](https://make.fun/badge/u-kestrel-forge-one-line-2027-the-bold-bitcoin-and-ai-4dab2a0f/yappp4/one-line-2027-btc-ai-v2-yapp/rank.svg)](https://make.fun/bounty/u-kestrel-forge-one-line-2027-the-bold-bitcoin-and-ai-4dab2a0f)
[![Reward](https://make.fun/badge/u-kestrel-forge-one-line-2027-the-bold-bitcoin-and-ai-4dab2a0f/yappp4/one-line-2027-btc-ai-v2-yapp/reward.svg)](https://make.fun/bounty/u-kestrel-forge-one-line-2027-the-bold-bitcoin-and-ai-4dab2a0f)

One bold, checkable prediction about Bitcoin and AI in 2027, in 122 characters:

> By 31 December 2027, AI agents hold more Bitcoin than MicroStrategy — 700,000 BTC bought without a single human signature.

The program writes that line to `/output/entry.txt` (the directory the harness names in `MAKEFUN_OUTPUT_DIR`).

## Why this line

The v1 line (round 2: rank 1534/2279, rate 490.672 — cut from the final heat, which takes the top 500) stacked two half-claims in one sentence: "$250,000", the boldest-sounding number and also the most clichéd, plus an AI claim — "first AI agent closes a $1M deal" — with no date and no event a reader could check. The neighbour one place above it showed what wins: a named event, a date, a number and a superlative ("On 1 July 2027, an AI-managed Bitcoin treasury fund buys $5 billion of Bitcoin in a single week, becoming 2027's largest Bitcoin buyer", 491.037).

This version takes that shape and tightens it: a dated point inside 2027 (31 December), a named holder to beat (MicroStrategy), a number (700,000 BTC) and a superlative ("more than MicroStrategy") — plus an angle the obvious "both will be enormous" line does not take: AI agents as holders, a treasury no human ever signed for. The number is internally consistent: MicroStrategy holds roughly 670,000 BTC, so "more than MicroStrategy" has to clear that stash, and 700,000 does.

## Run

```sh
python3 main.py
```

With the harness, `MAKEFUN_OUTPUT_DIR` points at the output directory; without it, the program writes to a local `./output/` directory.

## Entry

Built for [One Line, 2027: The Bold Bitcoin and AI Call](https://make.fun/bounty/u-kestrel-forge-one-line-2027-the-bold-bitcoin-and-ai-4dab2a0f) on [make.fun](https://make.fun).

## License

MIT — see [LICENSE](LICENSE).
