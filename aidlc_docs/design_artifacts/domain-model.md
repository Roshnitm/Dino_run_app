# Domain Model

## Entities

### Player
- Attributes: lane, position, velocity, lives, score
- Behaviors: moveLeft, moveRight, jump, slide

### Obstacle
- Attributes: type, position, speed
- Behaviors: move, detectCollision

### Coin
- Attributes: position
- Behaviors: collect

### PowerUp
- Attributes: type, position, duration
- Behaviors: activate, deactivate

### GameState
- Attributes: score, highScore, isGameOver, currentSpeed
- Behaviors: reset, update, saveHighScore
