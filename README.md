# 🚀 Stellar Arena: Neo-Overdrive Pro

A fast-paced, neon sci-fi **2D Space Combat & Wave Survival** game built with **Python, Pygame & Pillow**, featuring smart background-cleaned sprites, supersampled rotation, procedural sci-fi audio, tactical AI, boss battles, and full keybind customization.

---

## ✨ Key Features

- **5 Game Modes:**
  - **Quick Play:** Instant 1P vs AI (Pro) launch
  - **1P vs AI (Normal / Pro):** Lead-target aiming, projectile & asteroid dodging, smart ability usage
  - **2P Local Versus:** Best-of-1, Best-of-3, or Best-of-5 rounds
  - **Wave Survival (Solo & 2P Co-op):** Endless enemy drone waves + **Mothership Boss** every 5 waves
- **10 Unique Warplanes:** Distinct HP, Shield, Speed, Primary Weapons (`Twin`, `Rapid`, `Spread`, `Heavy`), and Special Abilities (`Phase Dash`, `EMP Pulse`, `Aegis Overcharge`, `Solar Nova`)
- **Tactical Arsenal:** Homing Missiles, Orbiting Defense Drones, Air-Brake maneuvering, and Ship-vs-Ship Ramming physics
- **2 Arena Types & Dynamic Hazards:**
  - **Warp Arena** (seamless ghost screen-wrapping) or **Cage Arena** (energy walls)
  - Periodic **Black Hole**, **Linked Wormholes**, and **Ion Nebula** zones
- **Built-in Pilot Manual & Keybind Remapper:** Customize all P1 & P2 controls in-game
- **Procedural Audio Engine:** 14 synthesized sci-fi sound effects (no external `.wav` files required)
- **Career Stats & Achievements:** Persistent JSON save system tracking wins, streaks, top ships, best wave, and unlockable achievements

---

## 📁 Project Structure

```text
StellarArenaPro/
├── main.py                  # Game loop, Versus & Wave Survival engine
├── config.py                # Colors, ship stats, achievements, default keybinds
├── paths.py                 # Source & PyInstaller (.exe) safe path resolver
├── storage.py               # JSON save/load for career stats & settings
├── audio.py                 # Procedural sci-fi sound synthesizer
├── assets_loader.py         # PIL flood-fill cleaner & 2x supersampled sprite loader
├── fx.py                    # Parallax stars, particles, shockwaves, achievement toasts
├── entities.py              # Ships, BossShip, Missiles, Drones, Asteroids, Hazards
├── ai.py                    # Wrapped-aware tactical AI controller
├── ui.py                    # Menu, 2x5 Hangar, Manual & Keybinder, Stats, Settings, HUD
├── build_exe.py             # Standalone Windows .exe builder (PyInstaller)
├── requirements.txt         # Python dependencies
└── assets/
    ├── icon.ico             # App & executable icon (256x256 .ico)
    ├── backgrounds/         # background.png, background9.png
    ├── ships/               # 10 ship PNG sprites
    └── gifs/                # astroid.gif
