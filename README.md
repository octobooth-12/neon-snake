# Neon Snake

A neon-styled take on the classic Snake game, with ghost mode, power-ups, and a surprise boss. It's a single self-contained `index.html` file with no dependencies and no build step.

## Run the game

Open `index.html` in any modern browser (double-click it, or drag it into a browser window). You can also serve the folder with any static server, for example:

```
python -m http.server 8000
```

Then visit <http://localhost:8000>.

## How to play

Eat the pink bites to grow longer and score points. Every bite makes the snake move faster, so keep your reflexes sharp. The game ends when you run into your own body or a wall (unless ghost mode is active), or when the boss catches you. Fill the whole board and you win.

### Controls

| Action | Keys |
|---|---|
| Move up / down / left / right | Arrow keys or `W` `A` `S` `D` |
| Pause / resume | `Space` |
| Start / restart | Start button |
| Touch / mouse steering | On-screen direction buttons |

### Scoring

- Each bite is worth **1 point**.
- Your **best score** is saved in your browser (`localStorage`) and shown next to your current score.

### Ghost mode

While ghost mode is active, you pass through walls and wrap around to the opposite side. It lasts 15 seconds and activates:

- when you beat your best score (or reach 10 points if your best is 0), and
- automatically every 45 seconds of play.

### Power-ups

Power-ups sometimes appear after you eat a bite and disappear if you don't grab them in time. Each one gives a 5-second effect and bonus points.

| Power-up | Effect | Bonus |
|---|---|---|
| Goku (Super Saiyan) | Slows the snake to about half speed | +15 |
| Spidey | Slows the snake down a little (Spidey Sense) | +5 |

### The boss: Cell

Collect three Goku power-ups and Cell appears for 10 seconds, chasing your snake. Touching Cell ends the game.

- While Cell is on the board, each Goku you collect releases a baby that Cell tries to eat. Every baby Cell eats makes it faster and extends its time on the board by 5 seconds.
- If you run into a baby, you lose 5 points.
- When Cell's time runs out, it and any remaining babies vanish.

### Tips

- Use ghost mode to take risky shortcuts through walls, but turn back before it expires.
- Spidey and Goku slow the game, so grab them for safer bite-hunting.
- Keep your distance from Cell and let it chase the babies.

## Project structure

```
index.html   # Markup, styles, and game logic
README.md    # This file
```

## Contributing

Everything lives in `index.html`. Edit it and refresh the browser to see your changes.
