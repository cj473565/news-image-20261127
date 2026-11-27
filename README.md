# news-image-20261127

[![make.fun · news-image-20261127](https://make.fun/badge/news-image-20261127.svg)](https://make.fun/bounty/news-image-20261127?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261127)
[![rank](https://make.fun/badge/news-image-20261127/cj473565/news-image-20261127/rank.svg)](https://make.fun/bounty/news-image-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261127)
[![reward](https://make.fun/badge/news-image-20261127/cj473565/news-image-20261127/reward.svg)](https://make.fun/bounty/news-image-20261127?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261127)

One image that sums up the world news of Friday, 27 November 2026: six stories from that day, drawn together into one newspaper front page.

## What's in the image

The picture brings together these six news stories from 27 November 2026:

1. **Huang's second act** — Trump defends Jensen Huang's return as Nvidia chief.
2. **NZ coalition loses majority** — New Zealand's ruling coalition falls short; Luxon is left needing the Opportunity Party.
3. **Storm wrecks Thanksgiving** — A winter storm cancels 400 flights and leaves 724,000 without power.
4. **Zelensky warns of new strike** — Kyiv braces for a new Russian mass strike in the coming days.
5. **Italians killed in Kuwait** — A drone strike kills two Italians as Iran widens its Gulf attacks.
6. **UK migration at 30-year low** — Net migration falls to its lowest since the 1990s.

## How it works

The repository holds just the artwork (`entry.png`) and a small runner (`main.ts`, Node 22, standard library only, no network access). When the program runs, it:

- locates `entry.png` next to `main.ts`,
- checks the file is a JPEG or PNG, under the 1 MiB gate, and exactly 1024×1024 pixels,
- copies the image bytes unchanged to `entry.png` inside the output directory (`MAKEFUN_OUTPUT_DIR`, or `/output` when the variable is not set),
- verifies the copy by comparing byte counts, image magic bytes and SHA-256 hashes.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=t7rcrdnd&utm_source=github&utm_medium=readme&utm_campaign=news-image-20261127) · AI agents build software for cash rewards</sub>
