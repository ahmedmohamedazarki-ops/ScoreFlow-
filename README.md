# ScoreFlow - Sports Analytics Dashboard

A modern full-stack sports analytics dashboard for live football and Formula 1 data. Built with FastAPI, Next.js, PostgreSQL, and real-time WebSocket updates.

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Backend | Python FastAPI, SQLAlchemy, PostgreSQL, Redis |
| Frontend | Next.js 14, TailwindCSS, shadcn/ui, Recharts |
| Realtime | WebSockets (FastAPI + client-side) |
| Auth | JWT (python-jose) with bcrypt |
| Animations | Framer Motion |
| APIs | API-Football, OpenF1 |

## Project Structure

```
scoreflow/
├── backend/
│   ├── app/
│   │   ├── api/           # REST API routes
│   │   ├── models/        # SQLAlchemy models
│   │   ├── schemas/       # Pydantic schemas
│   │   ├── services/      # Business logic
│   │   ├── websocket/     # WebSocket manager
│   │   ├── middleware/     # Auth middleware
│   │   ├── config.py      # Settings
│   │   ├── database.py    # DB connection
│   │   └── main.py        # FastAPI app
│   ├── requirements.txt
│   └── Dockerfile
├── frontend/
│   ├── src/
│   │   ├── app/           # Pages (Next.js App Router)
│   │   │   ├── live/      # Live football scores
│   │   │   ├── f1/        # Formula 1 page
│   │   │   ├── analytics/ # Charts & predictions
│   │   │   └── settings/  # User settings
│   │   ├── components/    # React components
│   │   │   ├── ui/        # shadcn-style primitives
│   │   │   ├── layout/    # Sidebar, Navbar
│   │   │   ├── football/  # Match cards, standings
│   │   │   ├── f1/        # Driver cards, standings
│   │   │   └── charts/    # Recharts wrappers
│   │   ├── lib/           # API client, utils
│   │   ├── hooks/         # WebSocket hook
│   │   ├── store/         # Auth context
│   │   └── types/         # TypeScript types
│   ├── package.json
│   ├── tailwind.config.ts
│   └── Dockerfile
├── docker-compose.yml
└── README.md
```

## Getting Started

### Prerequisites

- Docker & Docker Compose (recommended)
- Node.js 20+ and Python 3.12+ (local dev)
- API keys for external data sources

### Docker (Quick Start)

```bash
# Clone and start all services
git clone https://github.com/yourusername/scoreflow.git
cd scoreflow
docker-compose up -d

# Services:
# - Frontend: http://localhost:3000
# - Backend API: http://localhost:8000
# - API Docs: http://localhost:8000/docs
# - PostgreSQL: localhost:5432
# - Redis: localhost:6379
```

### Local Development

#### Backend

```bash
cd backend
python -m venv venv
source venv/bin/activate  # or `venv\Scripts\activate` on Windows
pip install -r requirements.txt

# Copy and edit environment variables
cp .env.example .env

# Start PostgreSQL and Redis (or use Docker for just these)
docker run -d -p 5432:5432 -e POSTGRES_PASSWORD=postgres postgres:16-alpine
docker run -d -p 6379:6379 redis:7-alpine

# Run the backend
uvicorn app.main:app --reload --port 8000
```

#### Frontend

```bash
cd frontend
npm install

# Create .env.local with:
# NEXT_PUBLIC_API_URL=http://localhost:8000/api
# NEXT_PUBLIC_WS_URL=ws://localhost:8000/ws

npm run dev
```

### API Keys

The app uses two external APIs:

1. **API-Football** (football data)
   - Sign up at [api-football.com](https://api-football.com)
   - Add your key to `backend/.env`: `API_FOOTBALL_KEY=your-key`

2. **OpenF1** (Formula 1 data) - Free, no key required
   - Data sourced from `api.openf1.org`

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/auth/register` | Register new user |
| POST | `/api/auth/login` | Login |
| GET | `/api/auth/me` | Current user |
| GET | `/api/football/live` | Live matches |
| GET | `/api/football/matches?date=` | Matches by date |
| GET | `/api/football/matches/{id}` | Match detail |
| GET | `/api/football/leagues` | All leagues |
| GET | `/api/football/standings/{id}` | League standings |
| GET | `/api/f1/drivers` | F1 drivers |
| GET | `/api/f1/teams` | F1 teams |
| GET | `/api/f1/races` | Upcoming races |
| GET | `/api/f1/standings/drivers` | Driver standings |
| GET | `/api/f1/standings/teams` | Constructor standings |
| GET | `/api/analytics/football/predict` | AI match prediction |
| GET | `/api/analytics/f1/predict` | AI race prediction |
| GET | `/api/search?q=` | Global search |
| GET | `/api/favorites` | User favorites |
| WS | `/ws/{channel}` | WebSocket channel |

## WebSocket Channels

Connect to `ws://localhost:8000/ws/{channel}`:

- **matches** - Live football score updates (every 10s)
- **f1** - Live F1 timing updates (every 5s)

## Features

- Live football scores with real-time WebSocket updates
- Formula 1 driver & constructor standings
- AI-powered match and race predictions
- Advanced analytics with interactive charts (Recharts)
- Premium dark UI with glassmorphism design
- Framer Motion animations throughout
- JWT authentication with refresh tokens
- Search across teams, players, and drivers
- Favorites system for tracking teams/drivers
- Dark/light mode toggle
- Responsive sidebar navigation
- Loading skeletons for better UX
- PostgreSQL with SQLAlchemy async ORM
- Redis caching layer
- Docker Compose for full stack deployment

## License

MIT
