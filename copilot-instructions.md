# System Architecture: apex-predict-core

## 1. High-Level Objective
Asynchronous, event-driven predictive analytics and simulation engine for the FIFA World Cup 2026. The platform ingests historical and real-time team statistics, processes them through a Python-based mathematical simulation layer running 10,000 Monte Carlo/Poisson cycles per match, and exposes the non-emotional win/draw/loss probabilities via a clean REST API.

## 2. Infrastructure & $0-Budget Tech Stack
To maintain a strict zero-cost infrastructure deployment, the system uses a distributed, free-tier cloud architecture:
- **Core Backend Orchestrator:** NestJS (TypeScript) deployed on Render (Free Tier).
- **Analytical Simulation Engine:** Python (FastAPI) deployed on Render (Free Tier).
- **Database Layer:** PostgreSQL hosted on Neon.tech (Free Tier), mapped using Prisma ORM.
- **State Management & Caching:** Redis (Local/Free cloud tier) to store simulation metrics and prevent redundant processing cycles.
- **Presentation Layer:** Next.js (React/Tailwind) deployed on Vercel (Free Tier).

## 3. Data Ingestion Contract (API-Football)
Integrating with the free tier of `dashboard.api-football.com`. Core ingestion flows rely on:
- `/fixtures?league=1&season=2026` -> Pulling match schedules, IDs, and statuses.
- `/teams/statistics?league=1&season=2026&team={id}` -> Ingesting current squad form, goals scored/conceded (home/away splits), and tactical metrics.
- `/fixtures/headtohead?h2h={team1_id}-{team2_id}` -> Historical head-to-head match distributions.

## 4. Analytical Parameters & JSON Payload
The Python FastAPI service (`/api/v1/simulate`) expects the following strictly typed payload from the NestJS orchestrator to calculate match weights:

```json
{
  "matchId": "string",
  "teamA": {
    "id": "string",
    "name": "string",
    "recentFormRating": 0.85, 
    "attackStrength": 2.1, 
    "defenseWeakness": 0.8, 
    "historicalH2hWinRatio": 0.55,
    "travelDistanceKm": 2400,
    "restDays": 4
  },
  "teamB": {
    "id": "string",
    "name": "string",
    "recentFormRating": 0.60,
    "attackStrength": 1.2,
    "defenseWeakness": 1.5,
    "historicalH2hWinRatio": 0.25,
    "travelDistanceKm": 450,
    "restDays": 5
  },
  "environmentalFactors": {
    "isHomeContinentTeamA": true,
    "isHomeContinentTeamB": false
  }
}