# 🌙 Sleep Steroid

**Bedtimes, cycles and sleep debt in plain numbers.**

Built for anyone fixing their sleep schedule: twelve calculators with real, standard formulas and live results, favourites, copyable summaries and JSON import/export — plus a local **Sleep log** board to track the real thing. One file, entirely in your browser: the number you need now, without another account or subscription.

![Sleep Steroid](assets/hero.svg)

## Proof it calculates, not decorates

Every tool is a named formula over the fields you see — no hidden constants, no invented scores. With the starting values:

- Bedtime from wake time: Wake hour (e.g. 7.0) = 7, Sleep cycles = 5, Cycle minutes = 90, Minutes to fall asleep = 15 → **23.25 hour (24h)**
- Wake time from bedtime: Bed hour (e.g. 23.0) = 23, Sleep cycles = 5, Cycle minutes = 90, Minutes to fall asleep = 15 → **6.75 hour (24h)**
- Total sleep from cycles: Sleep cycles = 5, Cycle minutes = 90 → **7.50 hours**

The test suite re-runs all 12 formulas, checks each result is finite and moves when its inputs move, and verifies the app has no external requests:

```bash
node tests/test.js
```

## Try it in 30 seconds

Open `index.html`, or use the live page: https://m1000coder.github.io/sleep-steroid/

Pick a tool, type your numbers, read the result. Add entries to the Sleep log board; everything is remembered on this device only, and Export JSON backs it up.

## The 12 tools

- **Bedtime from wake time** (hour (24h))
- **Wake time from bedtime** (hour (24h))
- **Total sleep from cycles** (hours)
- **Sleep efficiency** (%)
- **Sleep debt this week** (hours)
- **Weekend catch-up needed** (hours)
- **Nap end time** (hour (24h))
- **Caffeine cutoff hour** (hour (24h))
- **Sleep midpoint** (hour (24h))
- **Time in bed needed** (hours)
- **Schedule shift per day** (min/day)
- **Annual hours asleep** (hours/year)

## Honest limits

- Schedule estimates only, not a diagnosis. Persistent insomnia, loud snoring, witnessed breathing pauses or heavy daytime sleepiness deserve a clinician or sleep specialist; cycle lengths vary between people.
- Local-first means no shared multi-user sync and no automatic reminders; export JSON to back up or move your board.
- Nothing is uploaded: no tracking, works offline after first load.
