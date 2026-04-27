# Atari Breakout

A classic Breakout arcade game built with a single HTML5 file using the Canvas API. No dependencies, no build step — just open `index.html` in a browser and play.

## How to Play

1. Open `index.html` in any modern browser.
2. Press **Space** or **Enter** on the intro screen to start.
3. Press **Space** (or **↑**) to launch the ball from the racket.
4. Use the **← →** arrow keys to move the racket left and right.
5. Keep the ball in play by bouncing it off the racket to destroy all the bricks.
6. The game ends when all bricks are cleared (**You Win!**) or all three lives are lost (**Game Over**).

## Controls

| Key | Action |
|-----|--------|
| `←` / `→` | Move racket |
| `Space` / `↑` | Launch ball |
| `Space` / `Enter` | Start / restart game |

## Scoring

Each brick row has a different color and point value:

| Row | Color | Points |
|-----|-------|--------|
| 1 (top) | Red | 7 |
| 2 | Orange | 5 |
| 3 | Yellow | 4 |
| 4 | Green | 3 |
| 5 | Blue | 2 |
| 6 (bottom) | Cyan | 1 |

Top rows are worth more and harder to reach — aim high for a better score!

## Features

- Full-screen canvas that adapts to any window size
- 3 lives — the ball resets on the racket after each miss
- Angle control: where the ball hits the racket determines its rebound angle
- Ball speed increases slightly with each racket hit (capped at max speed)
- **💣 Bomb bricks** — ~12 % of bricks carry a bomb; hitting one triggers a 10-second turbo speed boost with a live countdown timer and the ball turning orange-red
- Neon glow visuals with brick hit flash animations
- Live score and heart indicators in the HUD
- Point legend visible at the bottom of the screen

## Running Locally

No server required. Simply double-click `index.html` or serve it with any static file server:

```bash
# Python
python3 -m http.server 8080

# Node.js (npx)
npx serve .
```

Then open `http://localhost:8080` in your browser.

## Credits

Created by **Evridiki Kolyva** and **Fotios Pegios**.
