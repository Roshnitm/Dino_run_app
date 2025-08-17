# Component-Story Mapping

## Overview
This document maps user stories to the components responsible for implementing them, ensuring coverage and traceability for the Dino Run × Subway Surfers hybrid game.

## User Story to Component Matrix

### User Authentication & Access Stories

#### US-001: Player ID Entry
**Story**: As a player, I want to enter a unique username so that my progress and scores can be tracked.

**Components Involved:**
- **Frontend**: PlayerIdEntry, ValidationService (client), ApiClient  
- **Backend**: PlayerController, PlayerService  
- **Database**: PlayerRepository, players collection  

**Component Responsibilities:**
- PlayerIdEntry: Input field, client validation, form submission  
- PlayerService: Username validation logic  
- PlayerRepository: Database uniqueness check  

---

### Gameplay & Core Mechanics Stories

#### US-002: Start New Run
**Story**: As a player, I want to start a new run so that I can play the game.

**Components Involved:**
- **Frontend**: GameUI, StartButton, GameEngine  
- **Backend**: None (client-side only)  
- **Database**: None  

**Component Responsibilities:**
- StartButton: UI trigger  
- GameEngine: Initializes new run  

---

#### US-003: Character Movement
**Story**: As a player, I want to control my character (jump, slide, move left/right) so that I can avoid obstacles.

**Components Involved:**
- **Frontend**: GameEngine, InputHandler, CharacterController  
- **Backend**: None  
- **Database**: None  

**Component Responsibilities:**
- InputHandler: Maps keyboard/touch inputs  
- CharacterController: Executes movement & collision detection  
- GameEngine: Updates physics & rendering  

---

#### US-004: Obstacle Spawning
**Story**: As a player, I want random obstacles to appear so that the game remains challenging.

**Components Involved:**
- **Frontend**: GameEngine, ObstacleSpawner  
- **Backend**: None  
- **Database**: None  

**Component Responsibilities:**
- ObstacleSpawner: Randomized obstacle generation  
- GameEngine: Collision logic  

---

#### US-005: Power-Ups
**Story**: As a player, I want to collect power-ups (e.g., speed boost, shield) so that I gain temporary advantages.

**Components Involved:**
- **Frontend**: GameEngine, PowerUpSpawner, HUD (UI)  
- **Backend**: None  
- **Database**: None  

**Component Responsibilities:**
- PowerUpSpawner: Randomized power-up placement  
- HUD: Shows active power-ups  
- GameEngine: Applies effects  

---

### Scoring & Progression Stories

#### US-006: Distance Scoring
**Story**: As a player, I want my score to increase based on distance covered so that my performance is tracked.

**Components Involved:**
- **Frontend**: GameEngine, HUD  
- **Backend**: ScoreController, ScoreService  
- **Database**: ScoreRepository, scores collection  

**Component Responsibilities:**
- GameEngine: Distance calculation  
- HUD: Displays score in real time  
- ScoreService: Final score calculation  
- ScoreRepository: Persist results  

---

#### US-007: High Score Tracking
**Story**: As a player, I want to see my highest score so that I can track personal improvement.

**Components Involved:**
- **Frontend**: Dashboard, HighScoreDisplay  
- **Backend**: ScoreController  
- **Database**: ScoreRepository  

**Component Responsibilities:**
- HighScoreDisplay: Shows top score  
- ScoreController: Fetch high score from DB  
- ScoreRepository: Query top score  

---

### Dashboard & Statistics Stories

#### US-008: Dashboard Overview
**Story**: As a player, I want to see my past runs and scores so that I can track my progress.

**Components Involved:**
- **Frontend**: Dashboard, RecentScores  
- **Backend**: PlayerController, ScoreService  
- **Database**: ScoreRepository, PlayerRepository  

**Component Responsibilities:**
- Dashboard: UI for player stats  
- RecentScores: Shows last 5 runs  
- ScoreService: Score retrieval  
- ScoreRepository: DB queries  

---

### Error Handling Stories

#### US-009: Connection Loss Warning
**Story**: As a player, I want to be notified if the game disconnects so that I understand why my progress isn’t saved.

**Components Involved:**
- **Frontend**: ErrorHandler, NotificationService  
- **Backend**: ErrorMiddleware  
- **Database**: None  

**Component Responsibilities:**
- NotificationService: UI popups  
- ErrorHandler: Captures and displays issues  
- ErrorMiddleware: Backend error response  

---

## Component Usage Summary

### Most Critical Components
1. **GameEngine** – Used in 5 stories (US-002 to US-006)  
2. **Dashboard** – Used in 2 stories (US-007, US-008)  
3. **ScoreService** – Used in 2 stories (US-006, US-008)  

### Frontend Component Story Count
- GameEngine: 5 stories  
- Dashboard: 2 stories  
- HUD: 2 stories  

### Backend Component Story Count
- ScoreService: 2 stories  
- PlayerService: 1 story  
- ScoreController: 2 stories  

### Database Component Story Count
- ScoreRepository: 3 stories  
- PlayerRepository: 2 stories  

---

## Story Coverage Validation

### ✅ Complete Coverage
All **9 core user stories** are mapped to components.  

### ✅ Component Traceability
Each component is tied to at least one story.  

### ✅ Responsibility Clarity
Component roles are clearly outlined for each feature.  
