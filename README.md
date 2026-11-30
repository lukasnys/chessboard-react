# Chessboard

Two-player chess in the browser, built from scratch in React: no chess libraries, every rule implemented by hand.

**[Play it live](https://lnys-chessboard-react.netlify.app/)**

![Italian Game opening with the f3 knight selected and its legal moves highlighted](docs/screenshot.png)

**Status:** playable but unfinished. A side project from September 2022 (54 commits over about a week). Updated in 2026 with board orientation and sizing fixes and a deployment setup.

## What works

- **Legal moves for every piece**, shown as hints when you select a piece. Moves that would leave your own king in check are filtered out, so pinned pieces can't move off the pin.
- **Castling**, both sides. It's only allowed if neither the king nor that rook has moved, the squares between them are empty, and the king isn't in check, doesn't pass through check and doesn't land in check.
- **En passant**. Each pawn records the move number of its double step, so the capture is only offered on the very next move.
- **Promotion** with a picker for queen, knight, rook or bishop. Clicking anywhere else cancels the move.
- **Checkmate detection.**
- **A parser for standard algebraic notation (SAN)**: piece moves, captures, file disambiguation (`Nbd2`), castling (`O-O`, `O-O-O`), promotion (`gxh8=N`) and check or mate markers. It drives an auto-play mode that replays a game move by move. It's switched off in `App.js`, with sample games in comments.

## How it's built

- **One class per piece** (`Pawn`, `Knight`, `Bishop`, `Rook`, `Queen`, `King`), all extending `Piece`. Sliding pieces share one helper that walks outward in a list of directions until it hits the edge or a piece. Bishops use the diagonals, rooks the straight lines, queens both, and kings both with a distance of one.
- **`Chessboard` holds the rules that need the whole board**: making a move (including castling and en passant), check and checkmate detection, promotion and the SAN parser. React state holds the array of pieces, and most moves return a new array of cloned pieces.
- **Pseudo-legal moves first, then filtered.** Each piece generates its moves without worrying about check. The board then plays each move on a copy and throws away any that leave the king attacked. It's the classic, simple approach.
- **Rendering is plain React and SCSS.** Pieces are background images on squares. Move hints and the promotion picker are absolutely positioned with SCSS-generated classes per square (`.e4`, `.f7`…).

## Not done yet

- **End of game.** Checkmate is detected, but the board just resets, with no message. There's also no indicator of whose turn it is.
- **Draws.** Stalemate, threefold repetition, the 50-move rule and insufficient material aren't implemented.
- **Move list.** There's a start on generating notation from moves (`getMoveNotation`), but not for castling, check or disambiguation.
- **Promotion in auto-play.** When a replayed game promotes, the pawn isn't removed (see the TODO in `App.js`).
- **Rank disambiguation in the SAN parser.** `R1e2` doesn't parse yet: the rank is compared as a string against the numeric `ROWS`.
- **Tests.** The rules engine has no unit tests. It's the part that would benefit most, for example with perft-style move counts or replaying known games with the SAN parser.

## Tech stack

React 18 · Sass · Create React App

## Run it

```bash
npm install
npm start      # http://localhost:3000
```

Node 20 (see `.nvmrc`). The repo includes a `netlify.toml` for deploying the static build.
