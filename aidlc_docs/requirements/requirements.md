# Requirements – Endless Runner Game (Dino Run + Subway Surfers Inspired)

## 1. Introduction
This document specifies the requirements for the Endless Runner Game application.  
Players control a character that automatically runs forward. The objective is to survive as long as possible by avoiding obstacles, collecting coins, and leveraging power-ups. Difficulty increases over time as speed increases and obstacles appear more frequently.

---

## 2. Functional Requirements

### 2.1 Core Gameplay
- The player character runs automatically on a 3-lane track.
- Player can switch lanes (left/right) and jump/slide to avoid obstacles.
- Obstacles include:
  - Static obstacles (e.g., rocks, barriers).
  - Moving obstacles (e.g., rolling barrels, flying birds).
- Colliding with an obstacle ends the game.

### 2.2 Scoring System
- The score is based on:
  - Distance traveled (1 point per meter).
  - Coins collected (+10 points each).
- Dashboard displays:
  - Current score
  - Best score
  - Total coins collected

### 2.3 Power-ups
- Power-ups spawn randomly during the run:
  - Magnet: attracts coins for 10 seconds.
  - Shield: protects from one obstacle hit.
  - Speed Boost: doubles running speed for 5 seconds.
- Power-ups appear as floating icons; players must collect them by running into them.

### 2.4 User Flow
- On launch: Splash screen with “Start Game” and “Settings.”
- During play:
  - Player character runs automatically.
  - Player input = swipe/arrow key actions (left/right, jump, slide).
  - Background scrolls continuously to simulate running.
- Game Over:
  - Show score and high score.
  - Options: Restart Game, Exit.

### 2.5 Dashboard & Progress
- Dashboard displays:
  - Last 5 game scores.
  - Average score.
  - Total distance covered across all runs.
- Leaderboard (Phase 2: Online leaderboard using login).

### 2.6 Difficulty Levels
- Speed increases every 30 seconds by 10%.
- Obstacles spawn more frequently as speed increases.
- Background themes change (day/night cycle after every 2 minutes).

---

## 3. Non-Functional Requirements

### 3.1 Performance
- The game must run at **minimum 60 FPS** on target platforms.
- Input actions must respond within **100 ms**.

### 3.2 Usability
- Controls should be intuitive: swipe or arrow keys for navigation.
- UI should clearly display score, coins, and power-ups.

### 3.3 Portability
- Phase 1: Web app (HTML5 + JS/Canvas).
- Phase 2: Cross-platform mobile app (Flutter/Unity wrapper).

### 3.4 Reliability
- Game state should reset properly on restart.
- High scores stored locally; not lost after browser refresh.

### 3.5 Maintainability
- Codebase organized into modular components:
  - PlayerController
  - ObstacleManager
  - PowerUpManager
  - UIManager
  - GameLoop
- Documentation and comments must accompany all modules.

### 3.6 Security
- Minimal in Phase 1 (no login).
- Phase 2: secure authentication and leaderboard API.

---

## 4. Assumptions & Dependencies
- Assumes HTML5 Canvas and WebGL supported browsers.
- Assumes localStorage for score persistence.
- Assumes standard input devices: keyboard (desktop), touchscreen (mobile).

---

## 5. Future Enhancements
- Multiplayer mode: compete in real-time.
- Procedural level generation with dynamic terrains.
- Character customization (skins, outfits).
- Cloud sync of scores across devices.
- Social sharing of scores.
