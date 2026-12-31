# FluxPay

A digital wallet for transfers in Moroccan dirhams, with risk checks before any money moves.

## Structure

- `backend/`: Spring Boot API (Java 21, Maven)
- `frontend/`: Angular application

## Run everything with Docker

1. Copy `.env.example` to `.env` and set `POSTGRES_PASSWORD`.
2. Run `docker compose up -d --build`.

| Service    | Address                 |
|------------|-------------------------|
| Web app    | http://localhost:8082   |
| API        | http://localhost:8080   |
| PostgreSQL | `localhost:5433`        |

Ollama starts only on request: `docker compose --profile ai up -d`.

## Run the tests

- Backend: `mvn verify` in `backend/`
- Frontend: `npm ci`, then `npm test -- --watch=false` in `frontend/`
