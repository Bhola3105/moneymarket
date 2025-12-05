# MoneyMarket-like Clone (Starter)

This repository contains a minimal frontend (Vite + React + Tailwind) and a backend (Node + Express).
It's a starter template intended to help you build a News + Market + Portfolio site.

## How to run locally

### Frontend
1. cd frontend
2. npm install
3. npx tailwindcss init -p
4. Configure Tailwind if needed (tailwind.config.js is included)
5. npm run dev

### Backend
1. cd backend
2. npm install
3. Create a .env file with MONGO_URI if you want MongoDB
4. npm run start

## Notes
- The backend exposes demo endpoints:
  - GET /api/market/ticker
  - POST /api/watchlist
  - GET /api/watchlist/:userId
  - GET /api/articles

- Replace demo data with real market APIs (Alpha Vantage, Twelve Data) and add caching.# moneymarket
# moneymarket
# moneymarket
# moneymarket
