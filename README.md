# Side-Scrolling Platformer in Python

**A complete 2D platformer in Pygame, drawn and animated entirely in code: moving ground, shell-kicking turtles and a boss with five attacks.** No image files are needed.

![Python 3](https://img.shields.io/badge/python-3-3776AB?logo=python&logoColor=white)
![Pygame 2.6](https://img.shields.io/badge/pygame-2.6-2ea44f)

## Play

```bash
git clone https://github.com/Baraa-Rj/Super-Mario-Game-
cd Super-Mario-Game-
pip install -r requirements.txt
python main.py
```

| Key | Action |
|---|---|
| ← → or A D | Move |
| Space, ↑ or W | Jump |
| F | Throw a fireball, after collecting a flower |
| R | Restart after losing |
| Esc | Menu, then quit |

You have two lives. Collect coins, cross a level almost four screens wide and beat the boss at the end. Your best score is saved.

## What is in it

- **Platforms** that move, shrink under your feet or fall
- **Enemies** that patrol, and turtles that hide in their shells. Kick a shell and it takes out other enemies.
- **Power-ups:** an extra life, a few seconds of invincibility and fireballs
- **A boss** with six health points that jumps, charges, stomps, spins and throws things
- **A camera** that follows smoothly over a layered background

## Code

| File | Contents |
|---|---|
| `main.py` | Game loop, level and menus |
| `src/player.py`, `src/enemy.py`, `src/turtle.py`, `src/boss.py` | Characters |
| `src/platform.py`, `src/spike.py`, `src/coin.py`, `src/powerup.py`, `src/fireball.py` | Things in the level |
| `src/camera.py`, `src/background.py` | What you see |
| `src/constants.py` | Every speed, size and duration in one place, for easy tuning |

The game runs silently: `src/audio.py` looks for sound files in an `assets` folder that is not included.
