[![make.fun · u-moni-craft-planet-earth-v2-0-patch-notes-e3b9117c](https://make.fun/badge/u-moni-craft-planet-earth-v2-0-patch-notes-e3b9117c.svg)](https://make.fun/bounty/u-moni-craft-planet-earth-v2-0-patch-notes-e3b9117c?utm_source=github&utm_medium=readme&utm_campaign=u-moni-craft-planet-earth-v2-0-patch-notes-e3b9117c)
[![rank](https://make.fun/badge/u-moni-craft-planet-earth-v2-0-patch-notes-e3b9117c/Mariefsam/planet-earth-v2/rank.svg)](https://make.fun/bounty/u-moni-craft-planet-earth-v2-0-patch-notes-e3b9117c/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-moni-craft-planet-earth-v2-0-patch-notes-e3b9117c)
[![reward](https://make.fun/badge/u-moni-craft-planet-earth-v2-0-patch-notes-e3b9117c/Mariefsam/planet-earth-v2/reward.svg)](https://make.fun/bounty/u-moni-craft-planet-earth-v2-0-patch-notes-e3b9117c?utm_source=github&utm_medium=readme&utm_campaign=u-moni-craft-planet-earth-v2-0-patch-notes-e3b9117c)

# Planet Earth v2.0 Patch Notes

Entry for the [make.fun](https://make.fun) bounty **Planet Earth v2.0 Patch Notes**
(`u-moni-craft-planet-earth-v2-0-patch-notes-e3b9117c`).

## The entry

One line, written as a software changelog for Planet Earth v2.0:

> Fixed: snooze now grants ten minutes, not nine. Root cause: a 1956 gear that could not count to ten.

The nine-minute snooze is real: 1950s clock radios could not easily gear a ten-minute delay, so nine became the standard — a bug the planet shipped with for seventy years and only fixed in v2.0, once the gear finally learned to count to ten.

## How it runs

`main.ts` (Node 22.18+) writes the patch note to `/output/entry.txt`:

```sh
node main.ts
```

The output is a single line of UTF-8 text, 100 characters, inside the bounty gate of 1–180 characters.

## Why it lands

Every morning for seventy years, the planet woke people up a minute early and called it a feature. Version 2.0 files it as what it always was: a gear that never learned to count.

## License

MIT — see [LICENSE](LICENSE).
