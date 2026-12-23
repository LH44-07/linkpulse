# LinkPulse — Smart URL Shortener & Analytics

LinkPulse is a full-stack URL-shortening application that turns long URLs into compact links and provides click analytics for each short link. The project combines a React interface with an Express API, PostgreSQL persistence, and Redis-backed caching.

<p align="center">
  <img src="assets/hero-dashboard.png" alt="LinkPulse URL shortener dashboard" width="900" />
</p>

<p align="center">
  <img src="assets/analytics-dashboard.png" alt="LinkPulse analytics dashboard" width="900" />
</p>

## Overview

LinkPulse is designed as a practical full-stack project demonstrating API development, relational data storage, caching, analytics collection, automated tests, and containerized local development.

### Highlights

- Create short links using generated Base62 codes.
- Support custom short codes and optional link expiration.
- Redirect short links to their original destinations.
- Cache URL lookups with Redis.
- Apply request rate limiting and security middleware.
- Collect link interaction metadata for analytics.
- View click trends, device breakdowns, countries, referrers, and browser statistics.
- Generate QR-code data for short links.
- Run the backend and its PostgreSQL/Redis dependencies with Docker Compose.

## Demo

The project README originally included these deployment addresses:

- **Frontend:** [https://url-shortener-phi-peach.vercel.app](https://url-shortener-phi-peach.vercel.app)
- **Backend API:** [https://url-shortener-production-9379.up.railway.app](https://url-shortener-production-9379.up.railway.app)
- **Health endpoint:** `https://url-shortener-production-9379.up.railway.app/health`

Availability depends on the hosting services and their current deployment configuration.

## Technology Stack

| Area | Technologies |
|---|---|
| Frontend | React 19, Vite 7, React Router |
| UI and styling | Tailwind CSS, Framer Motion, Lucide React |
| Charts and HTTP | Recharts, Axios |
| Backend | Node.js, Express 5 |
| Database | PostgreSQL, `pg` |
| Caching | Redis |
| Security and middleware | Helmet, CORS, express-rate-limit, express-slow-down |
| Analytics | UA Parser, IP geolocation lookup |
| Testing | Jest, Supertest |
| Infrastructure | Docker, Docker Compose |
| Monitoring | Sentry (optional) |
| CI/CD | GitHub Actions workflow |

## Architecture

```mermaid
flowchart LR
    U[User] --> FE[React + Vite frontend]
    FE -->|REST API| API[Express backend]
    API --> PG[(PostgreSQL)]
    API <--> R[(Redis cache)]
    API --> A[Click analytics]
    A --> PG
```

### Backend request flow

1. The frontend sends a request to the Express API.
2. The API validates the destination URL and optional custom code.
3. Link metadata is stored in PostgreSQL.
4. Redis is used by the URL service to cache lookups and reduce repeated database reads.
5. When a short link is visited, the backend resolves the destination and records analytics metadata.
6. The analytics endpoints return aggregated information for the dashboard.

## Project Structure

```text
linkpulse/
├── .github/
│   └── workflows/
│       └── deploy.yml
├── assets/
│   ├── analytics-dashboard.png
│   └── hero-dashboard.png
├── migrations/
│   ├── 1764347219024_create-urls-table.js
│   └── 1764424203461_increase-short-code-length.js
├── src/
│   ├── config/
│   │   ├── database.js
│   │   └── redis.js
│   ├── controllers/
│   │   ├── analyticsController.js
│   │   └── urlController.js
│   ├── cron/
│   │   └── cleanupExpired.js
│   ├── middleware/
│   │   ├── analytics.js
│   │   ├── cors.js
│   │   ├── httpsRedirect.js
│   │   ├── rateLimit.js
│   │   ├── rateLimiter.js
│   │   ├── redisRateLimit.js
│   │   └── security.js
│   ├── models/
│   │   ├── clickModel.js
│   │   └── urlModel.js
│   ├── routes/
│   │   ├── analyticsRoutes.js
│   │   └── urlRoutes.js
│   ├── services/
│   │   ├── analyticsService.js
│   │   ├── bulkService.js
│   │   └── urlService.js
│   ├── utils/
│   │   ├── base62.js
│   │   ├── geo.js
│   │   ├── qr.js
│   │   ├── ua.js
│   │   └── urlValidation.js
│   └── server.js
├── tests/
│   ├── helpers/
│   ├── integration/
│   └── unit test files
├── url-shortener-frontend/
│   ├── public/
│   ├── src/
│   │   ├── assets/
│   │   ├── App.jsx
│   │   ├── AnalyticsPage.jsx
│   │   ├── NotFoundPage.jsx
│   │   ├── index.css
│   │   └── main.jsx
│   ├── .env.example
│   ├── index.html
│   ├── package.json
│   └── vite.config.js
├── .dockerignore
├── .env.example
├── .gitignore
├── Dockerfile
├── docker-compose.yml
├── init.sql
├── jest.config.js
├── load-script.lua
├── load-test.sh
├── package.json
└── README.md
```

## API Reference

The default local backend URL is `http://localhost:3000`.

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/health` | Check backend health |
| `POST` | `/api/shorten` | Create or retrieve a short link |
| `GET` | `/:shortCode` | Redirect to the destination URL |
| `GET` | `/api/stats/:shortCode` | Retrieve link analytics |
| `GET` | `/api/stats/:shortCode/browsers` | Retrieve browser breakdown |
| `GET` | `/api/qr/:shortCode` | Generate QR-code data |

### Create a short link

**Request**

```http
POST /api/shorten
Content-Type: application/json
```

```json
{
  "url": "https://example.com/articles/a-long-page",
  "customCode": "my-link",
  "ttlHours": 24
}
```

`customCode` and `ttlHours` are optional.

**Successful response**

```json
{
  "success": true,
  "data": {
    "short_code": "my-link",
    "short_url": "http://localhost:3000/my-link",
    "original_url": "https://example.com/articles/a-long-page",
    "expires_at": "2026-12-24T10:00:00.000Z",
    "created_at": "2026-12-23T10:00:00.000Z"
  }
}
```

The timestamps and generated short code in this example are illustrative.

### Redirect

```http
GET /:shortCode
```

A valid code redirects to its original destination. Unknown or expired codes return a not-found response.

### Link analytics

```http
GET /api/stats/:shortCode
GET /api/stats/:shortCode/browsers
```

The analytics data can include total clicks, unique IP count, daily click counts, device information, countries, referrers, and browser breakdowns.

### QR code

```http
GET /api/qr/:shortCode
```

Returns QR-code data for the requested short code.

## Getting Started

### Prerequisites

Install the following tools:

- Node.js 20 or later
- npm
- Docker Desktop (recommended for local PostgreSQL and Redis)
- Git

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/linkpulse.git
cd linkpulse
```

### 2. Configure backend environment variables

Copy the example environment file:

**Windows PowerShell**

```powershell
Copy-Item .env.example .env
```

**macOS / Linux**

```bash
cp .env.example .env
```

Update `.env` with your local configuration. Never commit your real `.env` file.

```env
NODE_ENV=development
PORT=3000
BASE_URL=http://localhost:3000
FRONTEND_URL=http://localhost:5173
SKIP_HTTPS_REDIRECT=true

DATABASE_URL=postgresql://postgres:local_dev_password@localhost:5432/url_shortener
REDIS_URL=redis://localhost:6379

SENTRY_DSN=
```

### 3. Start PostgreSQL and Redis

The Compose file includes local development defaults. For a local-only setup, start the database and cache:

```bash
docker compose up -d postgres redis
```

If you changed the PostgreSQL password or database name, keep the values in `.env` and your Docker Compose environment consistent.

### 4. Install backend dependencies and run migrations

```bash
npm install
npm run migrate:up
```

The migration command reads `DATABASE_URL` from the process environment. Set it in your terminal before running migrations:

**Windows PowerShell**

```powershell
$env:DATABASE_URL = "postgresql://postgres:local_dev_password@localhost:5432/url_shortener"
npm run migrate:up
```

**macOS / Linux**

```bash
export DATABASE_URL="postgresql://postgres:local_dev_password@localhost:5432/url_shortener"
npm run migrate:up
```

For a different local PostgreSQL password, update the connection string accordingly.

### 5. Start the backend

```bash
npm run dev
```

The API should be available at `http://localhost:3000`.

### 6. Configure and start the frontend

Open a second terminal:

```bash
cd url-shortener-frontend
```

Copy the frontend environment template:

**Windows PowerShell**

```powershell
Copy-Item .env.example .env
```

**macOS / Linux**

```bash
cp .env.example .env
```

Install dependencies and start Vite:

```bash
npm install
npm run dev
```

Open the local URL printed by Vite, usually `http://localhost:5173`.

## Run the Complete Backend Stack with Docker

To build and start the backend, PostgreSQL, and Redis containers:

```bash
docker compose up --build -d
```

Check service logs:

```bash
docker compose logs -f
```

Stop the containers:

```bash
docker compose down
```

To remove local database/cache volumes as well (this deletes their stored data):

```bash
docker compose down -v
```

The frontend is run separately from `url-shortener-frontend` unless you add a frontend container/deployment configuration.

## Testing

Run the backend test suite:

```bash
npm test
```

Run tests with coverage:

```bash
npm run test:coverage
```

Run integration tests:

```bash
npm run test:integration
```

Run unit tests:

```bash
npm run test:unit
```

Some integration tests require a reachable PostgreSQL test database and valid test environment variables. Use a dedicated test database, never a production database.

## Load Testing

The repository includes `load-test.sh`, `load-script.lua`, and `post-script.lua`.

The load test script uses [wrk](https://github.com/wg/wrk). Install `wrk`, start the backend locally, and review the script before running it. Load tests can create many requests and database records; only run them against systems you own or have permission to test.

## Deployment

The repository includes a Vercel configuration for frontend single-page-app routing and a GitHub Actions workflow for CI / deployment.

For a deployment:

1. Deploy the backend with PostgreSQL and Redis services available.
2. Configure backend environment variables (`DATABASE_URL`, `REDIS_URL`, `BASE_URL`, and `FRONTEND_URL`) in the hosting provider.
3. Deploy `url-shortener-frontend` as a Vite application.
4. Set `VITE_API_URL` in the frontend hosting environment to the deployed backend URL.
5. Configure the backend CORS allowlist for the deployed frontend origin.
6. Add deployment tokens as repository secrets in GitHub Actions; never put tokens in source files.

## Security and Privacy Notes

- Keep `.env` files, database credentials, Redis credentials, deployment tokens, and private keys out of Git.
- Use strong, unique credentials for hosted databases and caches.
- The application collects click-related metadata for analytics. Review the data collected and applicable privacy requirements before deploying it for public use.
- The default password in `docker-compose.yml` is intended only for local development. Override it for any shared or hosted environment.
- Rotate any credential that may previously have been committed or shared.

## Roadmap

Potential future improvements:

- User accounts and authenticated link management.
- Per-user dashboards and link ownership.
- API keys for programmatic access.
- Exportable analytics reports.
- Improved automated test coverage and CI checks.
- Frontend containerization and end-to-end tests.

## Contributing

1. Fork the repository.
2. Create a feature branch.
3. Make and test your changes.
4. Open a pull request with a clear description.

## License

This repository does not currently grant an open-source license. Add a `LICENSE` file if you want to permit reuse, modification, or redistribution.
