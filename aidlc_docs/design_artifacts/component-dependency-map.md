# Component Dependency Map

- Game Loop → PlayerController, ObstacleManager, PowerUpManager, UIManager
- PlayerController → InputHandler, PhysicsSystem, CollisionDetector
- ObstacleManager → Game Loop, CollisionDetector
- PowerUpManager → Game Loop, PlayerController
- UIManager → Game Loop, ScoreManager
- ScoreManager → PlayerController, ObstacleManager, PowerUpManager
