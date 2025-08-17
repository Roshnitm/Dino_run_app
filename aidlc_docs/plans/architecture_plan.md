# Architecture Plan

## Overview
The Endless Runner Game will use a modular architecture with separation of concerns.

## Layers
- **Presentation Layer (UIManager):** Displays score, HUD, game state.
- **Game Logic Layer:** PlayerController, ObstacleManager, PowerUpManager, CoinManager.
- **Core Engine Layer:** GameLoop, PhysicsSystem, InputHandler.
- **Data Layer:** Score persistence (LocalStorage in Phase 1, API in Phase 2).

## Flow
1. GameLoop updates game state at 60 fps.
2. InputHandler listens for player actions.
3. PlayerController updates movement & animation.
4. ObstacleManager and PowerUpManager spawn items.
5. CollisionDetector checks interactions.
6. ScoreManager updates values.
7. UIManager renders information.
