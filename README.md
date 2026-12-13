[![make.fun](https://make.fun/badge/best-fishing-game-20261213-1200.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)
[![rank](https://make.fun/badge/best-fishing-game-20261213-1200/ningchangrun-arch/makefun-fishing-20261213/rank.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)
[![reward](https://make.fun/badge/best-fishing-game-20261213-1200/ningchangrun-arch/makefun-fishing-20261213/reward.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)

# Dawnmere: First Cast

A dawn mountain-lake fishing day in a single canvas. You stand on a lantern-lit
dock as the sky walks from first light to dusk: snow-capped ridges, pine shore,
mist bands, lily pads, and nine original species drifting visibly under the
surface — Ember Perch and Mist Minnows in the shallows, Lantern Koi and Aurora
Pike mid-water, and, if you cast far as the light fails, the Old King Salmon.

Every cast is a small decision. Aim with the mouse, charge the power, and put
the bobber where the fish you want actually live: distance and depth shape the
odds. Watch the bobber, strike the instant it plunges, then feather the reel —
hold to gain line, ease off when the tension needle climbs into the red, and
never let it fall slack while the fish surges. Land it and the catch is counted,
weighed, priced, and written into the species log with its best weight.

Between casts, Old Marta's dock shop buys the basket and sells honest gear:
four rods, four baits, four lures, each tier changing how the next hour fishes.
When dusk closes the day you get the full reckoning — catches, species found,
coins earned — and a fresh dawn to beat it.

## Controls

- **Mouse** — aim the cast
- **Hold SPACE or mouse button** — charge cast power, release to cast
- **SPACE / click** — strike when the bobber plunges
- **Hold / release SPACE or mouse** — reel against the tension meter
- **L** — catch log (all nine species, counts, best weights)
- **B** — dock shop (sell the basket, upgrade rod / bait / lure; **S** sells)
- **M** — mute · **Esc** — close panel · **Enter** — next day after dusk

## Run it

No build step, no network, no assets: everything is drawn and synthesised
(WebAudio) in `game/index.html`.

```sh
node serve.ts        # then open http://localhost:8080
# or simply open game/index.html in desktop Chrome
```

`main.ts` packages `game/` and `screenshots/` into the make.fun dossier:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## What's inside

- A full day cycle (dawn → dusk in about three and a half minutes) that drives
  the sky, the sun's glitter path on the water, and which fish are rising
- Nine hand-drawn species with their own colours, fins, whiskers and spots,
  swimming, bubbling and schooling under a translucent lake
- A tension-minigame reel with surging fish, line-snap and slack-line losses
- Persistent-within-session log, basket, coins and three upgrade tracks
- Synthesised sound: cast whoosh, splash, bite alarm, reel clicks, coin chime,
  distant birdsong — zero audio files
- Staged gallery scenes via `?shot=cast|reel|log|shop`, rendered by the real
  game code from seeded state

MIT licensed. Original names, art and sounds throughout.

Tip for the log hunters: the Moon Pearl Eel only haunts the far, deep water,
and the Old King Salmon rises as the day fades — save your longest cast, with
your best lure, for last light.
