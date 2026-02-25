# Nim

A browser-based Nim game with a perfect-play AI opponent.

**[Play it here](https://yourusername.github.io/nim/)** ← update this link

## Rules

- There are three rows of stones: **7, 5, and 3**
- On your turn, take **any number of stones** from a **single row**
- The player who takes the **last stone wins**
- You go first

## How to play

Tap (or click) any stone in a row — that stone and all stones to its right become selected (shown in red). Tap the same stone again to deselect. Press **Take** to confirm your move.

## About the AI

The computer plays a mathematically perfect game using the [Sprague-Grundy / nim-sum strategy](https://en.wikipedia.org/wiki/Nim#Strategy): it calculates the XOR of all pile sizes and always moves to leave a nim-sum of zero, which guarantees a win from any winning position.

The opening position (7, 5, 3) has a nim-sum of **1**, which means the first player (you) has a forced win with correct play. Good luck finding it!

## Run locally

No build step needed — just open `index.html` in any browser.
