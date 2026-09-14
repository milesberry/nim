# Nim - Modern Mathematical Strategy Game

A 100% self-contained, single-file modern web application to play the game of **Nim**. Features an unbeatable AI based on **Charles L. Bouton's 1901 Theorem**, support for both **Misère** and **Normal** play conventions, custom pile configurations, synthesized **Web Audio API** sound effects, and a real-time **Math Coach** binary visualizer.

> **Single-File Ready**: Everything (HTML, CSS, Web Audio, AI engine, and interactive UI) is bundled directly into [`index.html`](index.html). It requires **zero build steps** and **no external dependencies**.

---

## Hosting on GitHub Pages in 1 Minute

1. Create a new GitHub repository (e.g., `nim-game`).
2. Upload or push [`index.html`](index.html) to the root of your repository:
   ```bash
   git init
   git add index.html README.md
   git commit -m "Add self-contained Nim game"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<your-repo-name>.git
   git push -u origin main
   ```
3. In your GitHub repository:
   - Go to **Settings** > **Pages** (in the left sidebar).
   - Under **Build and deployment** > **Branch**, select `main` and folder `/(root)`.
   - Click **Save**.
4. Your game will be live at `https://<your-username>.github.io/<your-repo-name>/`!

---

## Playing Locally

Because [`index.html`](index.html) has zero external dependencies or file imports:
- Simply double-click `index.html` in your file explorer, or run:
  ```bash
  open index.html
  ```
- Or run any static web server:
  ```bash
  python3 -m http.server 8080
  ```

---

## Key Features

- **Game Variants**:
  - **Misère Play (Default / Classic)**: The player forced to take the final remaining token **loses**!
  - **Normal Play**: The player who takes the final remaining token **wins**!
- **AI Tiers & Local 2-Player Mode**:
  - *Novice*: Plays casually with random decisions.
  - *Tactician*: Blends optimal moves with occasional human errors.
  - *Grandmaster*: Plays mathematically optimal moves using Bouton's Theorem (XOR Nim-sums).
  - *2 Players (Pass & Play)*: Side-by-side local play on the same device.
- **Math Coach & Binary Analyzer**:
  - Real-time binary bit breakdown ($2^3=8, 2^2=4, 2^1=2, 2^0=1$) for each heap.
  - Live XOR Nim-sum calculation indicating balanced (losing) vs unbalanced (winning) positions.
  - Interactive "💡 Apply Optimal Move" button.
- **Tactile UI & Audio**:
  - Responsive glassmorphism with Dark & Light theme detection and toggle.
  - Luminous interactive tokens with click/hover staging and exit animations.
  - Synthesized procedural sound effects via Web Audio API (zero audio files needed).
  - Victory particle celebration.
- **Customization & Persistence**:
  - Presets: *Classic (3-4-5)*, *Pyramid (1-3-5-7)*, *Quick (2-3-4)*, *Duel (1-2-3)*, *Tower (3-5-7)*, *Fibonacci (1-2-3-5)*.
  - Custom heap configuration builder (1 to 7 piles, 1 to 15 tokens each).
  - Career statistics (games, win rate, current and best streaks) saved in `localStorage`.

---

## Testing

Run the automated engine and AI validation test suite:

```bash
npm test
```
