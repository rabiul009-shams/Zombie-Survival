# DEADZONE PROTOCOL — AI Zombie Survival 3.0 — Nightfall Edition

**Lab Project 06: AI Game** — a polished, GitHub Pages-ready top-down browser survival game built with **HTML, CSS, and JavaScript**.

## What's improved in version 3.0

- Cinematic quarantine-city arena with road markings, scattered debris, emergency lighting, procedural fog, and hazard signs
- Detailed top-down ranger and mutant zombie artwork drawn with Canvas
- New illustrated operative profile, redesigned mission briefing, typography, and interface
- More immersive start screen and nightfall atmosphere
- Existing boss waves, difficulty modes, upgrades, scoring, sound and mobile controls retained

## Previous version 2.0 additions

- **Cinematic quarantine-zone redesign**: abandoned-city arena, street markings, debris, radioactive warnings and dramatic lighting
- **Illustrated Ranger and Zombie characters** with glowing details and boss visuals
- **Mission briefing start screen**, nightfall theme, redesigned HUD and more immersive panels
- **Difficulty selection**: Rookie, Survivor, Nightmare
- **Boss waves every 5th round** with an **Abomination** enemy
- **Smarter enemy behavior** with pursuit, orbiting, prediction, and separation steering
- **Combo system** and improved feedback effects
- **Procedural sound effects + ambient background synth music**
- **Touch joystick + dash button** for mobile play
- **Upgrade system** with power boosts, shields, regen, magnet pickup support, and more
- **High score and best wave saved in localStorage**

## How to play

Open `index.html` in a modern browser, or publish the folder directly on **GitHub Pages**.

### Controls

- **WASD / Arrow Keys** — Move
- **Space** — Dash
- **P / Esc** — Pause / Resume
- **Auto fire** — The weapon automatically targets the nearest zombie
- **Mobile** — Drag the joystick and tap the DASH button

## AI behavior (CO3)

The game includes multiple AI-driven enemy types:

- **Walker** — basic direct chase
- **Runner** — faster enemy with strafing/orbit behavior
- **Brute** — slow heavy enemy with high HP
- **Hunter** — predicts the player's movement before closing in
- **Abomination Boss** — powerful boss enemy appearing every 5 waves

AI behaviors include:

- rule-based movement
- target pursuit
- light movement prediction
- enemy separation / anti-overlap steering
- obstacle-aware navigation
- adaptive difficulty scaling by wave and game mode

> This is a **local rule-based AI game**, not an API-based AI integration.

## CO2 Features

- HTML, CSS, JavaScript game architecture
- Canvas rendering and animation
- Scoring, levels, waves, and kill count
- Sound synthesis with Web Audio
- Upgrade and power-up system
- Mobile controls
- Responsive layout
- GitHub Pages-ready static deployment

## GitHub Pages publish steps

1. Upload all files to your public GitHub repository.
2. Go to **Settings → Pages**.
3. Choose **Deploy from a branch**.
4. Select **main** and **/(root)**.
5. Save.
6. Open your live link after deployment finishes.

## Files

- `index.html` — main page and interface
- `assets/style.css` — visual design and responsive layout
- `assets/game.js` — game logic, AI, combat, audio, and state management
- `.nojekyll` — GitHub Pages compatibility

## Notes

- No external backend is required.
- Graphics are rendered directly using Canvas.
- Google Fonts are optional; the game still works with fallback fonts.
- Sound starts after user interaction because of browser autoplay rules.