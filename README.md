# 🐍 SNAKIEE! PACMAN EDITION

A retro arcade crossover combining classic **Snake** with **Pac-Man** ghosts, shrinking walls, toxic poison gas, stackable power-ups, and a **Snakes Shop** powered by **Chud Coins**.

Built as a single self-contained `index.html` file using HTML5 Canvas, CSS3, and Web Audio API.

---

## 🎮 Controls

| Key | Action |
| --- | --- |
| **Arrow Keys** or **WASD** | Move Snake |
| **ESC** | Pause / Resume |
| **Audio Button** | Toggle Music & SFX On/Off |

---

## ✨ Features

- **Progressive Speed:** Starts slow and smooth, then speeds up as your score grows.
- **Pac-Man Ghosts:** Up to 6 ghosts (*Blinky, Pinky, Inky, Clyde, Violet, Reaper*) enter as you score (`5 / 10 / 15 / 20 / 25 / 30+` pts) with a spawn-in warning blink and smarter chasing over time.
- **Shrinking Arena:** The purple walls close in at `15 / 25 / 35 / 45` points.
- **Poison Gas:** Toxic green clouds appear at `20+` points—avoid them unless you're invisible!
- **Limited-Time Power-Ups (10s Despawn):** Grab them before their countdown bar runs out! Multiple power-ups can be active at the same time:
  - ⚡ **Speed Frenzy (`8+` pts):** Supercharge your movement speed.
  - 🌀 **Wall Pass (`10+` pts):** Wrap through walls safely to the opposite side.
  - 👻 **Invisibility (`15+` pts):** Pass safely through ghosts, poison gas, and yourself.
- **Snakes Shop & Chud Coins:** Collect coins to unlock new snakes with special perks (saved automatically in `localStorage`):
  - **The Larper** *(Starter)* — Classic starter snake.
  - **Chud Snake** *(40 Coins)* — `1.5x` Chud Coins & toxic look.
  - **Cyber Viper** *(60 Coins)* — `1.5x` Chud Coins & **Coin Magnet**.
  - **Ghost Slayer** *(95 Coins)* — `2x` Chud Coins, **Coin Magnet**, & **Eat Ghosts** while invisible (`+3` pts!).
- **Retro Audio Engine:** Separate menu and in-game chiptune loops plus sound effects, with clean instant muting.

---

## 🕹️ Play Live

Once deployed with GitHub Pages, add your live link here:
`https://<your-username>.github.io/Catgame/`

---

## 🚀 Run Locally

1. Clone or download this repository.
2. Open `index.html` in any modern web browser.
3. Click **START GAME** and enjoy!

---

## 🛠️ Built With

- HTML5 Canvas
- Vanilla JavaScript (ES6+)
- CSS3 (`Press Start 2P` retro arcade font)
- Web Audio API (procedural chiptune audio & SFX)
