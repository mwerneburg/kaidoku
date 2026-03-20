# コードブレーカー — kaidoku

A browser-based codebreaking game in the tradition of Mastermind, originally written in 1993 and rebuilt for the modern web in 2026.

**[Play it here](https://mwerneburg.github.io/kaidoku/)**

---

## How to play

A sequence of coloured marbles is hidden from you. Place marbles from the palette on the left to make a guess, then read the clues:

- **Filled pip** — right colour, right position
- **Outline pip** — right colour, wrong position

Deduce the hidden sequence before your attempts run out.

## Features

- Six marble colours with a Japanese-inspired palette: Green, Sakura, Blue, Violet, Cedar, Vanilla
- Adjustable number of marbles (3–6) and attempts (3–15)
- Easy mode (clues shown per position) and standard mode
- Symbol overlay for colour-blind players
- Streak and win/loss statistics
- Keyboard shortcuts: number keys to place marbles, Backspace/Delete to undo, Q to quit, S for setup
- Right-click to undo
- **Japanese UI** — the interface switches to Japanese automatically when your browser is set to Japanese, including kanji row numbers (一、二、三…)

## Running locally

No build step — it's a single HTML file.

```
git clone https://github.com/mwerneburg/kaidoku.git
cd kaidoku
open index.html
```

Or serve it with any static file server.

## History

The original game was written by Michael Werneburg in 1993–95 as a DOS program in C. This version is a from-scratch rebuild in HTML/CSS/JavaScript, retaining the spirit of the original while adding the Japanese aesthetic developed during many years living in Japan.

## License

MIT
