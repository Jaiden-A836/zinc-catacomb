# Zinc Catacomb

Zinc Catacomb is a maze chase with Step by Step movement, Wanderers as hazards and Sudden Death rules. It gets harder as you play, keeps your best score and has sound synthesized in code. Python, native desktop window (tkinter); covered by tests, no extra dependencies.

**Works on:** Windows, macOS and Linux. **Edition:** Python, native desktop window (tkinter).

## How it plays

| Part | Choice | What it does |
| --- | --- | --- |
| Movement | Step by Step | One cell for each key press |
| Rules | Sudden Death | One life, bonus fruit and no second chances |
| Hazards | Wanderers | Ghosts that roam and sometimes chase |
| Look | ASCII Art | Everything drawn with text characters |
| Theme | Ocean Pulse | Accent colour #24F7F5 |

You get one life. Eat the dots and grab the fruit while it lasts. The field is 23 by 14 cells. The game gets faster with every
level, your best score is saved, and a game ends when you lose or after at most 1088 ticks.
Games are deterministic: the same `--seed` always plays out the same way.
All sounds and the music are synthesized by the program; no audio files are shipped.

## Play

You need [Python](https://www.python.org/downloads/) 3.9 or newer with tkinter, which is included in the
standard installers for Windows and macOS. On Linux install it with `sudo apt install python3-tk`.
Nothing else is needed. In this folder:

```bash
python3 main.py
```

A window opens. Arrow keys or W A S D to steer. Your hero keeps moving until it hits a wall. Press `Space` to pause and `M` to mute.
Options: `--seed N` replays a game, `--no-sound` plays silently, `--smoke` runs a quick self check.

## Development

```bash
python3 -m unittest discover -s tests
python3 main.py --smoke
```

## License

MIT, see [LICENSE](LICENSE).
