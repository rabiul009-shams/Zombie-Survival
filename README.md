# DEADZONE PROTOCOL — AI Zombie Survival

**Lab Project 06: AI Game** — a fully playable top-down HTML5 Canvas survival game. No server, package manager, paid assets, account, or API key required.

## How to play

Open `index.html` in any modern browser, or publish this folder on GitHub Pages.

- **WASD / arrow keys:** move
- **Space:** quick dash (with cooldown)
- **P or Escape:** pause / resume
- **Automatic weapon:** aims at the nearest enemy inside range
- **On phones:** drag the virtual joystick, tap DASH
- Survive each wave and **choose one of three upgrades**. Collect dropped health, shield, and fire-rate power-ups.

## Intelligent enemy behavior (CO3)

- **Walkers:** pursue your current position.
- **Runners:** pursue quickly and strafe around your path.
- **Brutes:** strong armored enemies requiring sustained fire.
- **Hunters:** predict your motion and flank, appearing from wave 5.
- All enemies use **separation steering** so groups spread naturally rather than overlapping, collision avoidance around obstacles, and **adaptive speed scaling** based on wave and player kills.

This is a **rule-based game AI**, not a neural network or OpenAI API integration. All behavior is simulated locally in JavaScript.

## CO2 features

HTML/CSS/JavaScript, canvas animation, collision physics, input handling, auto-aim projectiles, health, enemies, score, kills, wave progression, upgrade system, sound synthesis via Web Audio, high-score persistence through localStorage, and responsive touch controls.

## GitHub Pages publication

1. Create a **public** GitHub repository (suggested name `AI-Zombie-Survival`).
2. Upload the **contents** of this folder (not its enclosing folder), preserving `index.html` and `assets/`.
3. Open **Settings → Pages → Build and deployment**.
4. Choose **Deploy from a branch**, `main`, `/(root)` and save.
5. Once deployment succeeds, use `https://YOUR_USERNAME.github.io/AI-Zombie-Survival/`.

## Notes

- Sound is procedurally generated and starts after a user interaction.
- All sprites and scenery are drawn with Canvas: no external game image assets.
- Google Fonts are optional; fallback fonts work offline.
- Personal records are stored only in your browser via localStorage.
- Tested with Node JavaScript syntax checks; browser rendering/controls should be verified on your devices before lab submission.

## Files

- `index.html` — page structure, game UI, HUD, overlays, touch controls
- `assets/style.css` — responsive visual design
- `assets/game.js` — game loop, AI behavior, combat, upgrades, audio, state management
- `.nojekyll` — GitHub Pages static compatibility