# FINSHARK

FINSHARK is a simple finance research helper: search tickers, save a quick watchlist, and jump into company fundamentals, peers, and recent 10-K filings without headline noise.

## Features
- Ticker search against NASDAQ via Financial Modeling Prep.
- Lightweight portfolio list to bookmark symbols.
- Company dashboards with key ratios, income statement, balance sheet, and cash flow views.
- Peer finder and recent 10-K links for quick comps and filings.
- Built-in Swagger stubbed API (ASP.NET Core) ready for future backend endpoints.

## Tech Stack
- Frontend: React 19, TypeScript, React Router 7, Tailwind utility classes, Axios.
- Backend: ASP.NET Core 9 minimal API with Swagger scaffolding.
- Tooling: CRA scripts, Jest/RTL setup, Tailwind/PostCSS.

## Getting Started

### Prerequisites
- Node.js 18+ and npm
- .NET 9 SDK
- Financial Modeling Prep API key

### Frontend
```bash
cd frontend
npm install
# create .env with: REACT_APP_API_KEY=<your_fmp_key>
npm start
```
App runs on `http://localhost:3000`.

### API
```bash
cd api
dotnet restore
dotnet run
```
Swagger UI is available in development.

## Project Structure
- `frontend/src` — UI components, pages, routing, and API client (`api.tsx`).
- `frontend/.env` — set `REACT_APP_API_KEY` for Financial Modeling Prep.
- `api/Program.cs` — minimal ASP.NET Core host with Swagger ready for endpoints.

## Scripts
- Frontend: `npm start`, `npm run build`, `npm test`
- API: `dotnet run`
