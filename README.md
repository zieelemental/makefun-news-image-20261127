# The World Today — 27 November 2026

[![make.fun](https://make.fun/badge/news-image-20261127.svg)](https://make.fun/bounty/news-image-20261127)

Entry for the make.fun bounty **"Sum up 27 November's world news in one
image"** (`news-image-20261127`).

One 1024×1024 newspaper front page summing up Friday 27 November 2026 in
four stories: the drone attack in Kuwait, the Bangkok refinery blast, the
EU's pick of Pablo Hernández de Cos as next ECB president, and the storm
that postponed New York's Macy's Thanksgiving Day Parade.

## How it is built

- `entry.png` — the finished image. The hero illustration (globe with four
  vignettes, no text) was generated, and every word was then drawn over it
  in code with PIL and system fonts, so the text stays sharp.
- `main.ts` — the entry program (Node 22, standard library only). It copies
  `entry.png` to `$MAKEFUN_OUTPUT_DIR/entry.png` (or `/output/entry.png`).
  It fetches nothing and changes nothing, so every run writes identical
  bytes.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
# -> out/entry.png
```

## Sources

Reuters, AP, CNN, NPR — as listed on the image itself.
