# World in One Frame — 27 November 2026

[![make.fun · news-image-20261127](https://make.fun/badge/news-image-20261127.svg)](https://make.fun/bounty/news-image-20261127?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261127)
[![rank](https://make.fun/badge/news-image-20261127/xfreehome/news-image-20261127/rank.svg)](https://make.fun/bounty/news-image-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261127)
[![reward](https://make.fun/badge/news-image-20261127/xfreehome/news-image-20261127/reward.svg)](https://make.fun/bounty/news-image-20261127?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261127)

A single picture that sums up the world's biggest news on 27 November 2026.
Five stories, one frame. The image (`entry.png`) is 1024 by 1024 pixels and
stays under the 1 MiB limit. A small Node program (`main.ts`, standard
library only) checks the picture and copies it byte-for-byte to the output
folder.

## What happened today

1. **Iranian drone strike kills two Italians — Kuwait (Fri 27 Nov).**
   Two Italian technicians for defence group Rheinmetall die when drones hit
   an air-defence station in Kuwait. Italy and Kuwait blame Iran; Tehran
   denies any involvement.
2. **Thanksgiving storm halts parade — New York, USA (Fri 27 Nov).**
   A nor'easter postpones the 100th Macy's Thanksgiving Day Parade — the
   first weather delay in its history — and leaves 500,000+ homes without
   power as flights are cancelled.
3. **Israel kills nine in Gaza strikes — Gaza (Fri 27 Nov).**
   Israeli strikes kill nine people overnight, including a Hamas-appointed
   deputy minister, in a third straight night of attacks despite the
   year-old ceasefire.
4. **UK net migration lowest since 1997 — London, UK (Fri 27 Nov).**
   Net migration to Britain falls to its lowest level since 1997, excluding
   the pandemic years, new official figures show.
5. **Zelensky: US too focused on Mideast — Kyiv, Ukraine (Fri 27 Nov).**
   President Zelensky tells the BBC the US is too focused on the Middle East
   and not pushing Russia hard enough to end the war.

Sources: Reuters, BBC, CNN, The New York Times.

## Run it

```sh
node main.ts
```

This writes a verified copy of `entry.png` to `/output/entry.png`
(or `$MAKEFUN_OUTPUT_DIR/entry.png`). Running it twice produces
byte-identical output.
