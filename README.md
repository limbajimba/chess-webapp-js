# Chess WebApp (Vanilla JS)

A simple, hackable chess game built with **HTML/CSS/JavaScript**. Click a piece to see available moves, click a target square to move, and play locally against a friend. Great starting point to learn DOM-based game logic, move generation, and incremental chess rules (e.g., castling).

## Demo (local)

Use any static server:

```bash
# Python 3
python3 -m http.server 8000

# Node (serve)
npm i -g serve && serve .

# then visit:
http://localhost:8000
```

## Features

- 8×8 board with rank/file labels and alternating colors
- Click-to-select with move highlighting and capture support
- Turn indicator (“White’s turn” / “Black’s turn”)
- Basic kingside castling logic (path clear & unmoved pieces)
- Zero build step — just open in a browser

## Project structure

```
.
├─ index.html      # Board markup and UI shell
├─ style.css       # Board styling, highlights, animations
└─ script.js       # Game state, move generation, event handlers
```

## How it works (quick tour)

- **Board rendering:** Grid of `.gamecell` elements with IDs like `x_y` for easy position mapping, plus rank/file labels.
- **State & pieces:** A central `main` object stores `variables` (including a `pieces` map with type/pos/moved/captured flags) and `methods` (setup, move generation, capture).
- **Move generation:**
  - Rook/Bishop/Queen extend along rays until blocked.
  - Pawns support first two-step advance and diagonal captures.
  - King has adjacent moves plus basic **kingside castle** path check.
- **UI/UX:** Selected squares and legal targets get highlight classes; a banner shows whose turn it is.

## Getting started

1. Clone or download this repo.
2. Open `index.html` directly, or serve the folder (see **Demo**).
3. Edit `script.js` and `style.css`, refresh the browser.

## Roadmap / good first mods

- ✅ Tighten turn toggling and edge-case click handling
- ♜ Full castling (queenside; disallow castling through check)
- ♟ Pawn rules: en passant, promotion UI
- ♚ Check / checkmate / stalemate detection and legal-move filtering
- 🧠 AI opponent: minimax + alpha-beta + simple evaluation
- 💾 Move history + PGN export; undo/redo
- 🖱 Drag-and-drop pieces (Pointer Events / HTML5 DnD)
- 📱 Responsive board & mobile touch improvements
- 🧪 Unit tests for move generators + CI badge

## Tech stack

- **HTML/CSS/JS** (no framework)
- Optional **jQuery** for simple DOM events (can be removed/refactored later)
