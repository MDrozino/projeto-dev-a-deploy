# projeto-dev-a-deploy

[![CI](https://github.com/MDrozino/projeto-dev-a-deploy/actions/workflows/ci.yml/badge.svg)](https://github.com/MDrozino/projeto-dev-a-deploy/actions/workflows/ci.yml)
[![CD](https://github.com/MDrozino/projeto-dev-a-deploy/actions/workflows/cd.yml/badge.svg)](https://github.com/MDrozino/projeto-dev-a-deploy/actions/workflows/cd.yml)

A task management REST API built to practice the full path from development to deploy: TypeScript, PostgreSQL, Docker and a CI/CD pipeline with separate staging and production environments.

The domain is intentionally simple. The focus is the engineering around the code: strict typing, database migrations, input validation, automated tests, containerization and automated delivery.

| Environment | URL                                              |
| ----------- | ------------------------------------------------ |
| Staging     | https://projeto-cicd-staging.onrender.com/health |
| Production  | https://projeto-cicd-prod.onrender.com/health    |

> Both environments run on free tiers. After 15 minutes without traffic the API sleeps, so the first request can take up to a minute.

## Tech stack

- **Runtime:** Node.js 22, TypeScript (strict mode)
- **API:** Express 5
- **Database:** PostgreSQL 16, Drizzle ORM with versioned SQL migrations
- **Validation:** Zod (request bodies, params, query strings and environment variables)
- **Tests:** Vitest and Supertest, running against a real PostgreSQL
- **Quality:** ESLint and Prettier
- **Containers:** Docker (multi-stage build) and Docker Compose
- **CI/CD:** GitHub Actions, GitHub Container Registry
- **Hosting:** Render (API) and Neon (PostgreSQL, one database branch per environment)

## CI/CD pipeline

```mermaid
flowchart LR
    PR[Pull request] --> CI[CI: lint, format, build, tests]
    CI --> Merge[Merge to main]
    Merge --> Img[Publish image :latest and :sha]
    Img --> Staging[Deploy to staging]

    Tag[Tag v*] --> Ver[Publish image :version]
    Ver --> Approval{Manual approval}
    Approval --> Prod[Deploy to production]
```

- **`main` is protected:** changes only land through pull requests, and the `quality` check must pass.
- **CI** runs lint, format check, build, database migrations and the test suite against a PostgreSQL service container.
- **Every merge to `main`** builds the Docker image, publishes it to GHCR and deploys it to staging through a Render deploy hook.
- **Every version tag** (`v1.0.0`) publishes an image with that version. The production deploy waits for manual approval in a GitHub environment, then deploys that exact image, so production never runs `latest`.
- **Secrets** (deploy hooks, database URLs) live in GitHub secrets and in Render, never in the repository. The production deploy hook is scoped to the `production` environment.

## API

| Method | Route                  | Description                                         |
| ------ | ---------------------- | --------------------------------------------------- |
| GET    | `/health`              | Health check                                        |
| GET    | `/users`               | List users                                          |
| GET    | `/users/:id`           | Get a user                                          |
| POST   | `/users`               | Create a user                                       |
| PATCH  | `/users/:id`           | Update a user                                       |
| DELETE | `/users/:id`           | Delete a user and their tasks                       |
| GET    | `/users/:userId/tasks` | List a user's tasks (`?done=true` or `?done=false`) |
| POST   | `/users/:userId/tasks` | Create a task for a user                            |
| GET    | `/tasks/:id`           | Get a task                                          |
| PATCH  | `/tasks/:id`           | Update a task                                       |
| DELETE | `/tasks/:id`           | Delete a task                                       |

Example:

```bash
curl -X POST https://projeto-cicd-staging.onrender.com/users \
  -H "Content-Type: application/json" \
  -d '{"name":"Ada","email":"ada@example.com"}'
```

Errors return a consistent JSON body: `400` for validation errors, `404` for missing resources, `409` for duplicate emails and `500` for unexpected errors, without leaking internal details.

## Running locally

Requirements: Node.js 22 and Docker.

```bash
git clone https://github.com/MDrozino/projeto-dev-a-deploy.git
cd projeto-dev-a-deploy
cp .env.example .env
```

Edit `.env` and set a password. If port 5432 is already in use on your machine, change `DB_PORT` and the port inside `DATABASE_URL`.

**Option 1: everything in Docker**

```bash
docker compose up -d --build
```

The API container waits for the database, applies the migrations and starts on `http://localhost:3000`.

**Option 2: development with hot reload**

```bash
npm install
docker compose up -d db
npm run db:migrate
npm run dev
```

## Scripts

| Script                | Description                                |
| --------------------- | ------------------------------------------ |
| `npm run dev`         | Start the API with hot reload              |
| `npm run build`       | Compile TypeScript to `dist/`              |
| `npm start`           | Run the compiled API                       |
| `npm test`            | Run the test suite (requires the database) |
| `npm run lint`        | Run ESLint                                 |
| `npm run format`      | Format the code with Prettier              |
| `npm run db:generate` | Generate a migration from the schema       |
| `npm run db:migrate`  | Apply pending migrations                   |

## Project structure

```
src/
  config/        environment variable validation
  db/            schema, connection and migration runner
  routes/        route definitions
  controllers/   HTTP layer: validate input, pick status codes
  services/      business rules and database access
  schemas/       Zod validation schemas
  middlewares/   global error handler
  errors/        custom error types
tests/           integration tests
drizzle/         generated SQL migrations
.github/
  workflows/     CI and CD pipelines
```

## Releasing a new version

```bash
git switch main
git pull
git tag -a v1.1.0 -m "Short description"
git push origin v1.1.0
```

Then approve the `production` deployment in the GitHub Actions run.

## Roadmap

- [ ] Simple frontend consuming the API
- [ ] Make deploys wait for CI on `main`
- [ ] Security checks in the pipeline (dependency, code and image scanning)
- [ ] Authentication
