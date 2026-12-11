# Quilt Planner

A one-page planner for laying out two-sided quilt squares on a phone.

Live page: https://rathji.github.io/quilt-planner/

## What it does

- Squares tab: each design has a short code, two sides (a colour and a pattern each), a count, and a "keep off the outside edge" switch.
- Quilt tab: the grid is 1 to 30 squares wide and long, and starts at 8 by 12. The Front and Back views show the two sides. The Back view mirrors the columns left to right.
- Placing by hand: tap a design, then a space. Move swaps two squares, Turn over flips one square, Remove clears one. Undo steps back.
- Arrange for me: fills the grid from the counts, keeps restricted designs off the edge, then swaps squares to reduce matching neighbours on both sides.
- Save tab: the layout saves in the browser on every change. Copy and Load move a layout between devices as text.

## How it is built

- One file, `index.html`. No build step and no dependencies.
- Patterns are CSS gradients and one inline SVG.
- Saved data lives in the browser's `localStorage` under the key `quiltPlanner.v1`. Clearing Safari website data erases it, which is why the Save tab offers a text copy.
- `window.QP` exposes the state and the main actions for scripted checks.

## Running and testing

There are no automated tests. To try a change locally:

```
python -m http.server 8765 --bind 127.0.0.1
```

Then open http://127.0.0.1:8765/ in a browser at about 390px wide.

The iPhone Files app preview does not run scripts, so a copy of `index.html` sent as a file shows dead buttons. The page has to be opened from a web address.

## Publishing

GitHub Pages serves the `gh-pages` branch, which is also the default branch. Changes go in through a pull request into `gh-pages` and are live about one minute after the merge.

## Status

- Checked in Chrome at phone width: the design editor, hand placement, the edge rule, resize, undo, save and load.
- The buttons are confirmed working in Safari on an iPhone from the live address.
- "Add to Home Screen" and saved-layout persistence on an iPhone have not been checked.

## Next steps

Nothing is outstanding. Ideas that have not been requested or started:

- A photo of the real fabric for each side.
- A picture or printout of the finished layout.
- Locking chosen squares in place before "Arrange for me" runs.
- Fixed arrangements such as rows, diagonals or a checkerboard.
