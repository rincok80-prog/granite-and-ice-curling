# Granite & Ice — Curling

Original offline browser curling game built for make.fun “Make the best curling game” ($100, entries close 2027-01-05 05:25 Asia/Shanghai).

Open `game/index.html` in a desktop browser and play a complete four-end match against a teal AI skip: six stones each per end, the hammer throws last, closest stone to the button counts. Aim with the mouse, set the handle turn with Q/E, hold Space to charge power and release to deliver — the dotted line predicts the curling path and the ghost stone marks where it should rest. While your stone runs, hold S to sweep: sweeping melts the pebble so the stone travels farther and straighter. Draw to the button, tuck a guard in front of your shot stone, freeze to a counter, or smash the AI's counting stone out with a takeout. Real physics throughout: pebbled-ice friction, handle-turn curl that bites as the stone slows, elastic granite collisions, the hog-line rule, end scoring, hammer passing to the team that did not score, and an extra end if the match is tied. The AI reads the house and chooses draws, guards and takeouts. Optional follow camera (F) zooms in on the running stone; synthesised sound, no audio files.

No network requests, no external assets; all art is drawn in code on canvas.

`vendor/makefun-game.ts` is copied unchanged from the kit; `main.ts` copies `game/` and `screenshots/` to the output directory and writes `dossier.json`. Screenshots are real renders of the game in a headless Chromium browser.

[![make.fun · best-curling-game-20261228-2125](https://make.fun/badge/best-curling-game-20261228-2125.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![rank](https://make.fun/badge/best-curling-game-20261228-2125/rincok80-prog/granite-and-ice-curling/rank.svg)](https://make.fun/bounty/best-curling-game-20261228-2125/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![reward](https://make.fun/badge/best-curling-game-20261228-2125/rincok80-prog/granite-and-ice-curling/reward.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
