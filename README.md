# Next Move

A small chess analysis page that runs entirely in the browser. It uses Stockfish to show the best moves for any position, as a list and as arrows on the board.

## Features

- Play moves for both sides: tap a piece, then a square (pawns always promote to a queen)
- Shows the top 1 to 10 moves, each with a score and a colored arrow on the board
- Adjustable search depth (1 to 30)
- Arrows can be hidden
- Click a line in the list to play its first move
- Auto-play for White and Black, each with its own seconds per move
- The last move is highlighted: light yellow where the piece left, amber where it landed
- Undo and New game buttons

## Files

```
index.html                       the page (all the code is here)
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

## How it works

- `chess.js` handles the rules: legal moves, check, checkmate and draws.
- Stockfish runs in a Web Worker, so the page stays responsive. The page talks to it using UCI text commands, such as `setoption name MultiPV value 3`, `position fen ...` and `go depth 16`.
- The "Moves" setting uses Stockfish's MultiPV option to return several ranked lines.
- Before each new search, the page sends `stop` and waits for `bestmove`, so replies from an old position never mix with the new one.

## Notes and limits

- The lite engine is small (about 1.6 MB) and fast to load, but weaker than the full build. The full build is about 94 MB.
- Each search starts from the board position (FEN), so the engine does not know the earlier move history. Repetition draws are detected by chess.js, not the engine.
- If the status line keeps saying "Loading", the page is not being served over HTTP or the Stockfish files are missing next to `index.html`.

## Licenses

- Stockfish is licensed under GPLv3. If you distribute this project, you must follow the GPLv3 terms, which include making the source available.
- chess.js is licensed under BSD-2-Clause.
- Stockfish.js source: <https://github.com/nmrugg/stockfish.js>