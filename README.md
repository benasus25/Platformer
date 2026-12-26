# Platformer

Platformer is a 2D platform game made with Python and Pygame. Run, jump, collect coins and reach the exit door without touching the enemies or the lava. A level editor is included, so you can change the levels or make your own.

## Getting started

You need Python 3 and Pygame.

```bash
git clone https://github.com/benasus25/Platformer.git
cd Platformer
pip install pygame
python platformer.py
```

Run the commands from the project folder, because the game loads its images, sounds and levels from there.

**Windows only for now:** the code uses Windows-style paths such as `img\sky.png`, so the game and the editor can't find their files on macOS or Linux.

The game window is 1000 x 1000 pixels, and the editor window is 1000 x 1100. Neither can be resized.

## How to play

Click the start button on the menu.

| Key | Action |
| --- | --- |
| Left and right arrows | Move |
| Space | Jump |

- Each coin adds one to your score.
- Touching an enemy or lava ends the run. Restarting puts you back at the start of the same level with a score of zero.
- Some platforms move sideways and others move up and down.
- Reaching the exit door takes you to the next level. After level 7, you win.

The game starts at level 3. To play from the beginning, change `level = 3` to `level = 1` near the top of `platformer.py`.

## Level editor

```bash
python level_editor.py
```

The editor shows a 20 x 20 grid.

- **Change a tile:** left-click to step forward through the tile types, or right-click to step back.
- **Pick a level:** press the up or down arrow to change the level number.
- **Load:** opens the saved level with that number. Changing the number doesn't load it by itself.
- **Save:** writes the grid to `level<number>_data` and replaces what was there.

The tiles come in this order:

| Number | Tile |
| --- | --- |
| 0 | Empty |
| 1 | Dirt |
| 2 | Grass |
| 3 | Enemy |
| 4 | Platform that moves sideways |
| 5 | Platform that moves up and down |
| 6 | Lava |
| 7 | Coin |
| 8 | Exit door |

To add levels after level 7, save them in the editor and raise `max_levels` in `platformer.py`.

Level files are Python pickles, and loading a pickle can run code. Only open level files that you trust.

## Project structure

```text
platformer.py      The game
level_editor.py    The level editor
level0_data ...    Saved levels; the game uses levels 1 to 7
img/               Images, sounds and music
```
