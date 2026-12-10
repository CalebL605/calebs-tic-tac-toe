# Caleb's Tic Tac Toe

A small two-player, local Tic Tac Toe game made with HTML, CSS, and JavaScript.
This repository preserves Caleb Liang's introductory Drexel coursework fork,
including its original source credit and green winning-message customization.

## Play locally

Open `index.html` in a browser. No package installation, build process, server,
or API key is required. Alternatively, serve the folder with
`python -m http.server 8000` and open `http://localhost:8000`.

Players alternate X and O on the same device, with X starting. Empty cells show
a hover preview. The game checks eight winning combinations, detects a full-board
draw, and displays a Restart button after the game ends.

| File | Purpose |
| --- | --- |
| `index.html` | Board, end-game overlay, and restart control |
| `script.js` | Turns, mark placement, win/draw detection, and reset |
| `style.css` | Board and marks, hover previews, and winning-message colors |
| `readme.txt` | Original source attribution |

## Origin and migration

- Original personal fork: https://gitlab.cci.drexel.edu/cjl356/calebs-tic-tac-toe
- Drexel starter project: https://gitlab.cci.drexel.edu/fds24/ci101-gitlab-sandbox/tic-tac-toe
- Archived `main` revision: `22ddb3c4d1e6b5031861eb2622eadbe6cc9ce89b`
  (“Changed winning text color”, October 5, 2023).
- Original game source credited by `readme.txt`:
  https://www.sourcecodeexamples.net/2020/09/javascript-tic-tac-toe-game.html

The GitLab page recorded this fork as one commit ahead of its starter project.
It is presented as a learning exercise and customization of existing code,
rather than an original game engine. The public GitHub copy was created from a
source archive on December 10, 2026; GitLab commit history and project metadata
were not imported, and the GitLab original was left intact.

## Scope

There is no computer opponent, online multiplayer, persistence, or automated
test suite in the original project. A manual check should cover X wins, O wins,
draws, occupied cells, and restarting. The clickable cells are `div` elements;
keyboard-accessible controls would be a useful future improvement.
