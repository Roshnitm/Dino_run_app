# API Specification – Endless Runner Game

## Phase 1 (Offline, Local Play)
- No external APIs required.
- High scores stored in browser LocalStorage.

## Phase 2 (Online Leaderboards & Accounts)
### Authentication API
- **POST /auth/register** → Create account.
- **POST /auth/login** → Authenticate player.

### Leaderboard API
- **GET /leaderboard** → Fetch top 100 scores.
- **POST /leaderboard/submit** → Submit score.

### Analytics API
- **POST /analytics/session** → Send session data (duration, coins collected).
