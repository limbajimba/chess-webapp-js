# Chess webapp (JS)

A simple two-player chess board that runs in the browser. Built with plain HTML, CSS, and JavaScript, with jQuery for the DOM handling.

## Overview

The board is a static 8x8 grid of `div` cells. Pieces are drawn as Unicode chess glyphs and their state lives in a single JavaScript object. You click a piece to see where it can go, then click a square to move it. Two people play on the same screen, taking turns. There is no computer opponent.

The game generates moves for each piece type and highlights the legal targets, but it does not enforce the full rules of chess. See [Scope and limitations](#scope-and-limitations) before you expect a complete engine.

## Features

- 8x8 board with file labels (a to h) and rank labels (1 to 8), drawn directly in the HTML with alternating light and grey squares.
- Click to select a piece, then click a highlighted square to move or to capture an opponent piece on it. Clicking another of your own pieces switches the selection.
- Move generation per piece type:
  - Rook, bishop, and queen slide along their lines until a piece blocks them, and can capture the first opponent piece in the way.
  - Knight jumps to the eight L-shaped squares.
  - King moves one square in any direction.
  - Pawn moves forward one square (two on its first move) and captures diagonally onto an occupied opponent square. White advances up the board, black advances down.
- Kingside castling (king plus the king-side rook), allowed only when the two squares between them are empty and neither piece has moved.
- A turn banner that reads "It's Whites Turn!" or "It's Blacks Turn" and flashes green when the turn changes.
- Visual touches in CSS: a neon glow and lift on hover, and a green highlight with a small shake animation on legal target squares.
- No build step and no installed dependencies. The page loads jQuery from a CDN.

## How to run

The app is a static page. The files live in the `source code/` directory, so serve or open from there.

Open it directly:

```bash
open "source code/index.html"
```

Or serve the folder over HTTP, which avoids browser file-path quirks:

```bash
# Python 3
cd "source code" && python3 -m http.server 8000
# then open http://localhost:8000
```

An internet connection is needed the first time, because `index.html` pulls jQuery from `cdnjs.cloudflare.com`.

## Usage

1. White moves first. Click any white piece.
2. The squares it can reach are highlighted in green.
3. Click a highlighted empty square to move, or a highlighted square holding a black piece to capture it.
4. To pick a different piece instead, click another white piece.
5. Play passes to black, and the turn banner updates. Repeat.

To castle kingside, click the king and then click the square two files toward the king-side rook (g1 for white, g8 for black), with the path clear and neither piece moved.

Right-click is disabled on the page.

## Tech stack

- HTML and CSS.
- Vanilla JavaScript for the game state and logic.
- jQuery 3.2.1 (loaded from a CDN) for DOM selection and click handling.
- The shake animation is from CSShake by @elrumordelaluz (MIT), included inline in the stylesheet.

## Repository structure

```
.
├── README.md
├── .gitignore
└── source code/
    ├── index.html   # board markup, turn banner, script includes
    ├── style.css    # board, highlight, hover, and shake styles
    └── script.js    # piece state, move generation, click handling
```

## How it works

State and behaviour sit on one object, `main`. `main.variables` holds the side to move, the current selection, the highlighted squares, and a `pieces` map. Each piece entry records its position (as an `x_y` cell id), its glyph, its type, and `moved` and `captured` flags. `main.methods` holds the setup, move-generation, move, capture, and turn functions.

On load, `gamesetup()` paints each piece onto its cell and tags the cell with a `chess` attribute naming the piece (or `null` when empty). Clicks read these attributes to decide what is selected and what is on the target square. `moveoptions()` builds the candidate squares for the selected piece, the `options`, `w_options`, and `b_options` helpers filter them for board edges, blocking, and captures, and `togglehighlight()` toggles the highlight classes.

## Scope and limitations

This is an early, single-drop project. It is playable as a two-person board, but it is not a rules-complete chess game.

- No check, checkmate, or stalemate detection, and no win condition. You can leave your own king in check or move into check.
- No legal-move filtering for king safety beyond the raw movement of each piece.
- Castling is kingside only. Queenside castling is not implemented, and castling through or into check is not checked.
- No en passant and no pawn promotion.
- No move history, undo, or saved games.

## Status

Functional prototype. The commit history is a single initial drop of the app plus the README.

## License

No license file is included, so the code is under default copyright. The bundled CSShake animation is MIT-licensed by its author.
