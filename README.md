# Twin Harbor — Spot the Difference

Entry for the make.fun bounty [Make the best spot the difference game](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400).

![bounty](https://make.fun/badge/best-spot-the-difference-game-20261216-0400.svg)
![rank](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/bunana-can/spot-difference/rank.svg)
![reward](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/bunana-can/spot-difference/reward.svg)

Two near-identical pictures side by side, seven differences hiding in each
scene. Click a difference on either picture to mark it; the counter tracks how
many remain.

## Levels

1. **Harbor Dawn** — lighthouse, cottage, sailboat and a very changeable sun.
2. **Night Market** — lanterns, noodle steam and a cat with opinions about its tail.

## Features

- Canvas-drawn original scenes (no image assets, no network requests)
- Found markers with check badges on both pictures, remaining counter
- Timer, mistakes, score with time bonus, 3 hints per level, star rating
- Synthesized WebAudio sound effects with mute toggle
- Full keyboard play: arrows move the ring, Tab switches picture, Enter marks,
  H hint, R restart, 1/2 switch level
- Win overlay with next-level flow

## Run

Open `game/index.html` in a desktop browser, or serve the folder statically.
No build step, works fully offline.

Hand-in program (Node 22):

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

This copies `game/` and `screenshots/` to the output directory and writes
`dossier.json` via the vendored make.fun library in `vendor/makefun-game.ts`.

Screenshots in `screenshots/` are real renders of the game in headless Chrome
(`?shot=play` / `?shot=win` demo states), converted to JPEG under the size cap.
