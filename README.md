<div align="center">

<img src="./docs/img/icon.png" alt="Next Move icon" height="150">

# Next Move

[![HTML5](https://img.shields.io/badge/HTML5-E34F26.svg?logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6.svg?logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E.svg?logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![Stockfish](https://img.shields.io/badge/Engine-Stockfish-blue.svg)](https://stockfishchess.org/)
[![chess.js](https://img.shields.io/badge/Rules-chess.js-green.svg)](https://github.com/jhlywa/chess.js)
[![License: GPLv3](https://img.shields.io/badge/Stockfish-License%20GPLv3-yellow.svg)](https://www.gnu.org/licenses/gpl-3.0)
[![License: BSD-2-Clause](https://img.shields.io/badge/chess.js-License%20BSD--2--Clause-lightgrey.svg)](https://opensource.org/license/bsd-2-clause)

A browser-based chess analysis page that finds top moves, displays evaluations, and lets you explore positions with Stockfish.

</div>

> [!NOTE]
> Try it now!: [https://marfullsen.github.io/next-move/](https://marfullsen.github.io/next-move/)

## About

Find the strongest moves for any chess position with Best Moves. Play through a game, compare engine lines, and see evaluations and arrows right on the board. You can also let Stockfish play for White, Black, or both.

<div align="center">
  <img src="./docs/img/all-devices.png" alt="Best Moves chess analysis page" width="550">
</div>


## Features

- **Play chess** — Select a piece and destination square; choose a promotion piece when needed
- **Analyze positions** — Show 1–10 top moves with evaluations and colored board arrows
- **Tune the engine** — Adjust search depth (1–30) and skill level (0–20)
- **Explore variations** — Click a move line to play its first move; hide arrows when desired
- **Auto-play** — Set separate move delays for White and Black
- **Track the game** — See the last move highlighted and the current turn, check, checkmate, or draw status
- **Board controls** — Flip the board, undo a move, or start a new game
- **Hidden game** — 'Next Move' hides more than a chess engine. Look beyond the board to uncover a secret [Easter Egg](https://marfullsen.github.io/next-move/divine-move.html).

## Files

```
index.html
chess.js                         chess rules library (chess.js 1.4.0)
stockfish-19-lite-single.js      Stockfish engine loader (Stockfish.js 19.0.1)
stockfish-19-lite-single.wasm    Stockfish engine
STOCKFISH-LICENSE.txt            GPLv3
CHESSJS-LICENSE.txt              BSD-2-Clause
```

All files must be in the same folder.

## Run it locally

The page must be served over HTTP. Opening `index.html` directly from disk will not work.

```
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

## Deploy

Upload the whole folder to any static web host. No special server headers are needed, because the single-threaded engine build is used.

## How to use

| Control | What it does |
| --- | --- |
| Moves | How many best moves to show (1 to 10) |
| Depth | How deep the engine searches (1 to 30). Higher is stronger but slower |
| Arrows | Show or hide the arrows on the board |
| Auto-play White / Black | The engine plays the best move for that side after the given number of seconds |
| Click a line | Plays the first move of that line |
| Undo | Takes back a move and turns auto-play off |
| New game | Resets the board |

Scores are shown from White's point of view: positive means White is better. `White mates in 3` means a forced mate.

If the delay ends before the engine reaches the chosen depth, auto-play uses the best move found so far.

> [!IMPORTANT]
> Looking for the hidden gem? For anyone who missed the not-at-all-hidden hint at the end of the Features section, the very subtle link is [right here.](https://marfullsen.github.io/next-move/divine-move.html).

## How it works

- `chess.js` handles the rules: legal moves, check, checkmate and draws.
- Stockfish runs in a Web Worker, so the page stays responsive. The page talks to it using UCI text commands, such as `setoption name MultiPV value 3`, `position fen ...` and `go depth 16`.
- The "Moves" setting uses Stockfish's MultiPV option to return several ranked lines.
- Before each new search, the page sends `stop` and waits for `bestmove`, so replies from an old position never mix with the new one.

## Notes and limits

- The lite engine is small (about 1.6 MB) and fast to load, but weaker than the full build. The full build is about 94 MB.
- Each search starts from the board position (FEN), so the engine does not know the earlier move history. Repetition draws are detected by chess.js, not the engine.
- If the status line keeps saying "Loading", the page is not being served over HTTP or the Stockfish files are missing next to `index.html`.

## Credits

- Website screenshots and mockups were created with [Website Mockup Generator](https://websitemockupgenerator.com/).

## Licenses

- Stockfish is licensed under GPLv3. If you distribute this project, you must follow the GPLv3 terms, which include making the source available.
- chess.js is licensed under BSD-2-Clause.
- Stockfish.js source: <https://github.com/nmrugg/stockfish.js>