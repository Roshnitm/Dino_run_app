# Components

## PlayerController
Handles player input, movement (lane switch, jump, slide), and animation states.

## ObstacleManager
Spawns and manages obstacles. Detects collision with player.

## CoinManager
Spawns and manages coin collection.

## PowerUpManager
Spawns random power-ups (shield, magnet, speed boost). Handles activation and expiration.

## ScoreManager
Calculates score (distance + coins). Tracks high score.

## UIManager
Displays score, coins, power-ups, game over, and restart UI.

## InputHandler
Handles keyboard and swipe gestures.

## GameLoop
Core loop (update & render). Calls all managers.

## PhysicsSystem
Manages gravity, collision, speed scaling.

## GameStateManager
Handles start, pause, and game-over states.
