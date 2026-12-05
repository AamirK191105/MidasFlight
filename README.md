# Midas Flight ✈️

A Flappy Bird-style browser game built with **vanilla JavaScript** and **HTML5 Canvas**, with user accounts and a persistent leaderboard. No frameworks, no build step — just open it in a browser.

**Tech stack:** JavaScript · HTML5 Canvas · CSS · Browser `localStorage`

---

## What the game is

Midas Flight is a side-scrolling arcade game where you guide a character through gaps in obstacles. It goes beyond a basic clone by adding:

- **Guest play** — jump straight in without an account.
- **User accounts** — sign up and log in.
- **A persistent leaderboard** — scores are saved and ranked.
- **Progressive difficulty, scoring, combos, collectibles, and visual effects.**

## Controls

| Action | Key |
|---|---|
| Jump / flap | `Space` or `Arrow Up` |
| Restart after game over | `Space` |

## Features

- Keyboard controls with smooth canvas animation.
- Collision detection and progressive levels.
- Score, combo, and collectible systems.
- Visual effects and transition screens.
- User registration and login with client-side validation.
- Persistent leaderboard stored in the browser.
- Responsive layout and accessible navigation.

## Project structure

```
MidasFlight/
├── Assets/                 # Images, sprites, audio
├── css/                    # Stylesheets
├── html_files/
│   ├── index.html          # Main game screen
│   ├── login.html          # Login page
│   ├── signup.html         # Registration page
│   └── leaderboards.html   # Leaderboard page
├── js_files/
│   ├── midasflight.js      # Core game loop and mechanics
│   ├── auth.js             # Login / signup logic
│   ├── leaderboards.js     # Leaderboard rendering
│   ├── transitions.js      # Screen transitions
│   └── module.js           # Shared helpers
└── README.md
```

## Getting started

No installation or build step is required.

1. Clone the repository:
   ```bash
   git clone https://github.com/AamirK191105/MidasFlight.git
   ```
2. Open `html_files/login.html` in a modern browser (Chrome, Edge, Firefox).
   - To skip login, open `html_files/index.html` directly for guest play.
3. Sign up, play, and check the leaderboard.

> If the browser blocks local scripts, run a simple local server from the project folder:
> ```bash
> npx serve .
> ```

## Password requirements

New accounts must meet the password rules shown on the signup page. Validation is performed client-side before the account is created.

## How data is stored

Accounts and leaderboard scores are stored in the browser using `localStorage`, so the game works entirely without a backend. This is ideal for a static demo but means data is per-browser.

## Possible next steps

- Move accounts and scores to a backend (Node.js/Express + MongoDB) for a shared leaderboard.
- Add sound effects and background music.
- Add mobile touch controls.
- Add automated tests for collision and scoring logic.
