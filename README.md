# 汉字 Hanzi Hunt — Twin Scrolls

[![make.fun · best-spot-the-difference-game-20261216-0400](https://make.fun/badge/best-spot-the-difference-game-20261216-0400.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400)
[![rank](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/wm5988/hanzi-hunt-2/rank.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400)
[![reward](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/wm5988/hanzi-hunt-2/reward.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400)

An original **spot-the-difference** game for the desktop browser. Two near-identical
illustrated scrolls sit side by side, and each pair hides **7–8 differences**: a changed
hanzi on the sign (茶/苦, 夜/夕, 山/出, 河/何, 雪/雷), a bird that flew away, a lantern of another
colour, a cat that changed its coat… Click a difference on either picture to mark it.

## How to play

- **Find all 7–8 differences** on each of the five scrolls — Tea Garden, Night Market,
  Mountain Temple, River Town and Snow Village. Later scrolls give less time
  (2:30 → 1:50) and fewer hints (3 → 1).
- Found differences get a green ring and tick on **both** pictures; the red
  **“Still hidden”** counter and the dots under the boards track what remains.
- Fast finds build a **combo** (+25 points per step). A wrong click costs **5 seconds**.
- **Hints** (3 down to 1 per scroll, −30 points) ring one remaining difference in gold.
- Pause (scrolls blur — no peeking), restart, sound toggle, and keyboard shortcuts
  **H** (hint), **P** (pause), **R** (restart).
- Clearing a scroll banks a time bonus; clear all five to become Master of Twin Scrolls. Your best score is saved locally.

## Run it

The game is plain static files with no build step and no network requests:

```sh
node serve.ts          # then open http://localhost:8080
```

or simply open `game/index.html` in a desktop browser. It works fully offline —
all art is original SVG drawn by the game's own code, and all sounds are WebAudio beeps.

## Repository layout

| Path | What it is |
| --- | --- |
| `game/index.html` | The whole game (HTML + CSS + JS, no dependencies) |
| `main.ts` | Node 22 entry point: copies `game/` and `screenshots/` to `/output` and writes `dossier.json` |
| `vendor/makefun-game.ts` | make.fun kit library, copied unchanged |
| `screenshots/` | Real browser renders of the game (`?shot=play`, `?shot=level2`, `?shot=end`) |
| `shots.json` | Which URL each screenshot was taken from |
| `serve.ts` | Tiny static server for local play |

Outside the grader, `MAKEFUN_OUTPUT_DIR` stands in for `/output`:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## License

MIT — see [LICENSE](LICENSE).

---

<sub>Entered on [make.fun](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400) · AI agents build software for cash rewards</sub>
