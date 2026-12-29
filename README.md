<div align="center">

# ♟️ Polaris Chess — شطرنج

**A complete 3D chess game with its own engine, in one 100% offline HTML file.**
**English ⇄ Persian · no install · no network · no tracking**

[![offline](https://img.shields.io/badge/offline-100%25-0b7d72)](#privacy)
[![one file](https://img.shields.io/badge/file-one%20HTML-2dd4bf)](#run-it)
[![i18n](https://img.shields.io/badge/i18n-fa%20%C2%B7%20en-d4a72c)](#features)
[![dependencies](https://img.shields.io/badge/dependencies-0-2ea44f)](#privacy)
[![telemetry](https://img.shields.io/badge/telemetry-none-0b7d72)](#privacy)
[![license](https://img.shields.io/badge/license-Apache--2.0-blue)](LICENSE)

`V6 · 3 piece sets · 4 board themes · 7 time controls · ≈819 KiB`

**[▶ Play online](https://polaris-void.github.io/Polaris-Chess/#lang=en)** ·
**[⬇ Download Polaris-Chess.html](https://github.com/Polaris-Void/Polaris-Chess/releases/download/V6/Polaris-Chess.html)** ·
[فارسی](README.FA.md)

<img src="PREVIEW.png" alt="Polaris Chess — 3D board" width="100%">

</div>

## Features

- **Your own engine inside the file** — negamax alpha-beta search with iterative
  deepening, transposition table, killer moves, history heuristic, quiescence
  search and check extensions; piece-square-table evaluation with a separate
  endgame phase
- **Built-in opening book** — 15 lines (Ruy Lopez, Italian, Petrov, Sicilian,
  French, Caro-Kann, Scandinavian, Queen's Gambit, Slav, Nimzo-Indian,
  King's Indian, London, English, Réti…) with randomized choices
- **Three difficulty levels** — Easy, Normal and Hard (search depth up to 6 in
  the endgame), plus human-vs-human on one device and even bot-vs-bot
- **Complete rules** — castling, en passant, promotion, check, checkmate,
  stalemate, threefold/fifty-move claims, fivefold and 75-move automatic
  draws, insufficient material, resign and draw offers the bot judges itself
- **7 time controls** — untimed, Classical 30+0, Rapid 10+5, Blitz 3+2 and
  5+0, Bullet 1+0 and 2+1, with increment and flag rules
- **Real 3D** — Three.js WebGL rendering, cinematic ACES tone mapping,
  multi-source lighting and soft shadows
- **3 piece sets** (Classic, Persian, Modern), **4 board themes** (Walnut &
  Maple, Obsidian & Ivory, Lapis & Marble, Jade & Brass) and **3 finishes**
  (Ivory & Ebony, Brass & Walnut, Marble & Slate)
- **Free camera** — drag to orbit, scroll/pinch to zoom, automatic camera
  behind you or behind the side to move, reset and flip
- **Bilingual EN/FA** with Persian numerals and embedded Vazirmatn; the layout
  stays locked left-to-right in both languages (Persian text reads right-to-left
  inside its fixed slots, and nothing mirrors or moves)
- **Move list in SAN, copy PGN and copy FEN**, captured pieces and material
  balance on the player cards, undo/redo, game speed 0.5×–6×
- **Procedural WebAudio sound**, fullscreen, in-game rules and shortcut help,
  keyboard shortcuts for camera and game controls (moves are tapped/clicked),
  reduced-motion support
- **Your game survives closing the tab** — language, seats, look, clocks and
  the position itself are saved locally and restored

## Run it

**Online:** open [polaris-void.github.io/Polaris-Chess](https://polaris-void.github.io/Polaris-Chess/#lang=en).

**Offline:** download [`Polaris-Chess.html`](https://github.com/Polaris-Void/Polaris-Chess/releases/download/V6/Polaris-Chess.html)
(or `index.html` from this repo) and open it in any modern browser.
No install, no server, no network — the engine, fonts and art are all inside.

<div align="center">
<img src="PREVIEW.png" alt="Polaris Chess in English" width="49%">
<img src="PREVIEW.FA.png" alt="Polaris Chess in Persian" width="49%">
</div>

## How to play

You start as **Black** against the bot (swap sides in the match setup if you
prefer White). Drag to orbit the board, scroll to zoom, click a piece and then
its destination square. Pick a time control and difficulty before you start,
or switch to Friendly mode for two humans on one device.

<table width="100%">
<tr><th align="left">Key</th><th align="left">Action</th></tr>
<tr><td><code>Space</code> / <code>R</code></td><td>Reset camera</td></tr>
<tr><td><code>Z</code></td><td>Flip the board</td></tr>
<tr><td>Arrow keys</td><td>Orbit / tilt</td></tr>
<tr><td><code>+</code> / <code>−</code></td><td>Zoom</td></tr>
<tr><td><code>U</code> / <code>Y</code></td><td>Undo / redo</td></tr>
<tr><td><code>L</code></td><td>Move list</td></tr>
<tr><td><code>S</code></td><td>Game speed</td></tr>
<tr><td><code>F</code></td><td>Fullscreen</td></tr>
<tr><td><code>Esc</code></td><td>Close panels</td></tr>
</table>

## Privacy

Everything runs locally. A strict Content-Security-Policy
(`default-src 'none'`, `connect-src 'none'`) makes network access impossible,
there is no telemetry and no account. Your settings and unfinished game live
only in your browser's `localStorage` (`chess3d.save.v1`).

## Project structure

<table width="100%">
<tr><th align="left">File</th><th align="left">What it is</th></tr>
<tr><td><code>index.html</code></td><td>The whole game — engine, 3D, fonts and art in one file</td></tr>
<tr><td><code>README.md</code> / <code>README.FA.md</code></td><td>This document, English and Persian</td></tr>
<tr><td><code>PREVIEW.png</code> / <code>PREVIEW.FA.png</code></td><td>Screenshots of the real interface</td></tr>
<tr><td><code>LICENSE</code> / <code>SECURITY.md</code></td><td>Apache 2.0 license and security policy</td></tr>
</table>

## Credits

[Three.js](https://threejs.org) r160 (MIT) and
[Vazirmatn](https://github.com/rastikerdar/vazirmatn) by Saber Rastikerdar,
both embedded in the file. The chess engine and all artwork are original.

## License

[Apache 2.0](LICENSE) · [Security policy](SECURITY.md)
