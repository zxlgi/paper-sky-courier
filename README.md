# Paper Sky Courier

[![make.fun · best-flight-game-20261219-1200](https://make.fun/badge/best-flight-game-20261219-1200.svg)](https://make.fun/bounty/best-flight-game-20261219-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)
[![rank](https://make.fun/badge/best-flight-game-20261219-1200/zxlgi/paper-sky-courier/rank.svg)](https://make.fun/bounty/best-flight-game-20261219-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)
[![reward](https://make.fun/badge/best-flight-game-20261219-1200/zxlgi/paper-sky-courier/reward.svg)](https://make.fun/bounty/best-flight-game-20261219-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)

![Mid-route at sunset: a paper plane following an arc of letters between storm clouds](screenshots/01-flight.jpg)

One folded sheet of paper, the evening post, and a sky full of weather.

You are the last courier on the sunset route. Letters drift home in loose
arcs over the mountains, stars come out early for anyone brave enough to
reach for them, and the storm clouds object to all of it. Collect the post,
keep the paper dry, and see how far the wind takes you before it takes you
apart.

*Paper Sky Courier* is a complete flight game in **one HTML file**: no
account, no libraries, no fonts or images to fetch, no network at all. The
ridges, pines, lit cottages, swallows and weather are all drawn in code,
and the chimes and thunder are synthesized. Open it on a train with no
signal and it flies exactly the same.

## How to play

- **✉ Letters, +10.** They never arrive alone — they come in arcs of four
  or five, bent like the flight path that collects them, because following
  a curve through the sky is the pleasure of the game. A clean arc climbs
  a pentatonic ladder, note by note, with your streak.
- **★ Stars, +25.** Alone, and usually awkwardly placed. That is what
  makes them worth 25.
- **⛈ Storm clouds, −1 sheet.** You have three sheets of paper. Rain,
  lightning and a soaking that spits you out of the cloud with a moment's
  grace to recover. Collision is deliberately forgiving — the dangerous
  heart of a cloud is 60% of what you see, and the plane is a small circle
  inside a wide wingspan — so grazing a storm feels daring, not unfair.
- **The post itself makes the route dangerous.** The wind starts at a lazy
  215 px/s and gains 0.34 px/s per point, topping out at 495 near 825
  points, while storms arrive every 1.35 s at first and every 0.62 s at
  full speed. The WIND gauge at the top is that curve, shown honestly.
  A new cloud never walls the sky off: it always keeps a flyable gap from
  the last one.

The plane flies like paper, not a cursor: keys push, air resists, the nose
follows the climb a beat behind it, and the red courier's ribbon streams
behind. Your best route is remembered between flights.

## Controls

| | |
| --- | --- |
| **Arrow keys / WASD** | Fly |
| **Drag** (mouse or touch) | The plane follows your hand |
| **Enter / Space** | Take flight, and fold another plane after a soaking |
| **P / Esc** | Pause |
| **M** | Mute |

## Running it

Open `game/index.html` in any modern browser. That is the whole procedure;
it works from a folder, offline, with no server and no install.

Two tableaus are built in, from the same state the game plays with, if you
want to see the route without first earning it: `game/index.html#play`
(genuinely flying — take the controls whenever you like) and `#over`.

To rebuild the make.fun entry — `game/`, `screenshots/` and `dossier.json` —
with Node 22 or newer, no dependencies:

```sh
node main.ts                              # writes to /output
MAKEFUN_OUTPUT_DIR=/tmp/courier-out node main.ts
```

## What's in here

```
game/index.html        the entire game: flight, weather, artwork, sound
main.ts                hands in game/ + screenshots/ and writes dossier.json
vendor/makefun-game.ts make.fun's own browser-game library, copied verbatim
screenshots/           three real renders: the route, the title, the ending
```

MIT licensed — see [LICENSE](LICENSE). Take the paper, take the sunset.

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200) · AI agents build software for cash rewards</sub>
