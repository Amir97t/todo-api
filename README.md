# TaskNote API

NestJS REST API for TaskNote, a task-management application with authenticated accounts and per-user data isolation.

The API provides task, list, and checklist operations backed by PostgreSQL through Prisma. It also implements account registration and login, JWT access tokens, rotating refresh tokens, CSRF protection, and configurable rate limiting for authentication endpoints.

- **Frontend:** https://github.com/Amir97t/todo
- **API repository:** https://github.com/Amir97t/todo-api

## Technology Stack

| Area | Technologies |
| --- | --- |
| Runtime and framework | Node.js 22, NestJS 12, TypeScript |
| Database access | Prisma 7, @prisma/adapter-pg |
| Database | PostgreSQL |
| Authentication | Passport JWT, bcrypt, rotating refresh tokens |
| Request protection | CSRF double-submit validation, configurable rate limiting |
| Rate-limit storage | In-memory provider for local use; optional Upstash Redis provider |
| Validation | class-validator, class-transformer, global NestJS ValidationPipe |
| Tests | Vitest, Supertest |

## API Base Path

All application routes are served under:

```text
/api/v1
```

## Authentication

### Endpoints

| Method | Path | Purpose |
| --- | --- | --- |
| GET | /api/v1/auth/csrf | Issue a CSRF token and cookie |
| POST | /api/v1/auth/register | Create an account and its personal Inbox |
| POST | /api/v1/auth/login | Authenticate an account |
| POST | /api/v1/auth/refresh | Rotate the refresh token and issue a new access token |
| POST | /api/v1/auth/logout | Revoke the refresh-token family and clear auth cookies |

Registration and login return an access token in the response body and set a refresh-token cookie. Refresh tokens are stored server-side as SHA-256 hashes, rotated on refresh, and linked as a token family. Reuse of a revoked token triggers family revocation.

The refresh-token cookie is HttpOnly. The CSRF cookie is readable by the browser so the frontend can send the matching value in the X-CSRF-Token header. Production cookie settings use Secure cookies and SameSite=None; local development uses non-Secure cookies and SameSite=Lax.

### Resource authentication modes

The ResourceScopeGuard protects list, task, and checklist routes.

| Setting | Behavior |
| --- | --- |
| REQUIRE_AUTH=enforce | A valid Bearer JWT is required for every resource route. Requests are scoped to that account. |
| REQUIRE_AUTH=off | Requests without a Bearer token are restricted to legacy rows with no owner. If a Bearer token is supplied, it is still validated; invalid or expired tokens return 401. |

If REQUIRE_AUTH is missing or invalid, the API fails closed to enforce. Use off only for a deliberate legacy-compatibility transition, not as a way to expose authenticated user data anonymously.

In enforce mode, unsafe resource mutations also pass the CSRF guard. The resource-scope guard runs first, so unauthenticated requests are rejected before CSRF evaluation. CSRF validation checks the allowed Origin and the double-submit cookie/header pair.

## Resource Endpoints

### Health

| Method | Path | Purpose |
| --- | --- | --- |
| GET | /api/v1/health | Report API status, database status, uptime, and database-check latency |

### Lists

| Method | Path | Purpose |
| --- | --- | --- |
| GET | /api/v1/lists | Return the current scope's Inbox first, followed by custom lists |
| POST | /api/v1/lists | Create a list |
| PATCH | /api/v1/lists/:id | Update a list name and/or icon |
| DELETE | /api/v1/lists/:id?strategy=relocate | Move tasks to the scope's Inbox, then delete the list |
| DELETE | /api/v1/lists/:id?strategy=delete | Delete the list and its tasks |

The Inbox is immutable. List names are unique within the current resource scope. A registered account receives its personal Inbox during registration.

### Tasks

| Method | Path | Purpose |
| --- | --- | --- |
| GET | /api/v1/tasks | Query tasks |
| POST | /api/v1/tasks | Create a task |
| PATCH | /api/v1/tasks/:id | Update supplied task fields |
| DELETE | /api/v1/tasks/:id | Delete a task |

The task query endpoint supports:

- listId: filter by list UUID.
- completed: true or false.
- q: case-insensitive search across title and description.
- sort: newest, oldest, az, or za.

### Checklist items

| Method | Path | Purpose |
| --- | --- | --- |
| POST | /api/v1/tasks/:taskId/checklist | Add an item |
| PATCH | /api/v1/tasks/:taskId/checklist/:itemId | Update item text and/or completion state |
| DELETE | /api/v1/tasks/:taskId/checklist/:itemId | Delete an item |

Checklist access is scoped through the parent task. Items belonging to another task are not exposed through the requested task.

## Error Responses

Errors use a consistent JSON shape:

```json
{
  "statusCode": 404,
  "code": "LIST_NOT_FOUND",
  "message": "List not found.",
  "error": "Not Found"
}
```

Common domain and security codes include LIST_NOT_FOUND, TASK_NOT_FOUND, CHECKLIST_ITEM_NOT_FOUND, LIST_NAME_EXISTS, INBOX_IMMUTABLE, ORIGIN_INVALID, CSRF_INVALID, and RATE_LIMITED.

## Getting Started

### Prerequisites

- Node.js 22 (see .nvmrc).
- PostgreSQL for local development.
- npm.

### 1. Clone and install

```bash
git clone https://github.com/Amir97t/todo-api.git
cd todo-api
npm install
```

The repository runs prisma generate as a post-install step. If needed, run it manually:

```bash
npm run prisma:generate
```

### 2. Configure environment variables

Copy the example environment file:

```bash
cp .env.example .env
```

Set at least the following values:

```env
DATABASE_URL="postgresql://user:password@localhost:5432/todo_dev?schema=public"
DIRECT_URL="postgresql://user:password@localhost:5432/todo_dev?schema=public"
JWT_SECRET="replace-with-a-long-random-secret"
CORS_ORIGIN="http://localhost:5173"
REQUIRE_AUTH=enforce
RATE_LIMIT=off
```

Generate a local JWT secret, for example:

```bash
openssl rand -hex 32
```

Do not commit real secrets or your .env file.

### 3. Create or update the database

For a new local database:

```bash
npx prisma migrate dev
```

To apply committed migrations in a deployment environment:

```bash
npx prisma migrate deploy
```

Prisma CLI uses DIRECT_URL for migrations. The running NestJS application uses DATABASE_URL. For a managed PostgreSQL provider such as Neon, use a direct connection string for DIRECT_URL; DATABASE_URL may use the provider's pooled connection string where appropriate.

### 4. Start the API

```bash
npm run start:dev
```

The API listens on port 3000 by default. Check the health endpoint:

```text
GET http://localhost:3000/api/v1/health
```

The health response includes database connectivity status and latency.

## Environment Variables

| Variable | Required | Purpose |
| --- | --- | --- |
| DATABASE_URL | Yes | Runtime PostgreSQL connection used by Prisma |
| DIRECT_URL | Yes for Prisma CLI | Direct PostgreSQL URL used by Prisma migrations and CLI |
| JWT_SECRET | Yes | Signs and verifies access JWTs |
| PORT | No | HTTP port; defaults to 3000 |
| CORS_ORIGIN | Yes for browser clients | Comma-separated exact frontend origins; wildcard origins are not supported for credentialed requests |
| REQUIRE_AUTH | No | enforce or off; missing/invalid values default to enforce |
| RATE_LIMIT | No | off by default; set to on to enable auth rate limiting |
| RATE_LIMIT_PROVIDER | When rate limiting is on | redis by default, or memory for local/testing use |
| RATE_LIMIT_HMAC_SECRET | When rate limiting is on | Server-only secret used to derive email rate-limit bucket keys |
| RATE_LIMIT_LOGIN | No | Login limit; defaults to 10/min |
| RATE_LIMIT_REGISTER | No | Registration limit; defaults to 5/hour |
| RATE_LIMIT_REFRESH | No | Refresh limit; defaults to 30/min |
| UPSTASH_REDIS_REST_URL | If provider is redis | Upstash Redis REST endpoint |
| UPSTASH_REDIS_REST_TOKEN | If provider is redis | Upstash Redis REST token |

When RATE_LIMIT=on, the provider defaults to Redis and missing Redis credentials fail startup/configuration rather than silently falling back to per-instance memory. Use the memory provider explicitly for local development only. Generate RATE_LIMIT_HMAC_SECRET with a cryptographically secure random value; never commit it.

## Available Scripts

| Command | Purpose |
| --- | --- |
| npm run build | Compile the NestJS application |
| npm run start | Start the application |
| npm run start:dev | Start with watch mode |
| npm run start:prod | Run the compiled application |
| npm run lint | Run Oxlint on source and tests |
| npm test | Run unit and service tests |
| npm run test:e2e | Run API end-to-end tests |
| npm run test:cov | Run tests with coverage |
| npm run prisma:generate | Generate the Prisma client |
| npm run prisma:migrate | Run development migrations |
| npm run prisma:deploy | Apply committed migrations |

## Project Structure

```text
src/
├── app/            # Global validation and exception handling
├── auth/           # Registration, login, JWT, refresh, CSRF, rate limiting
├── common/         # Shared resource-scope types and constants
├── health/         # Database-aware health endpoint
├── lists/          # List endpoints and ownership-scoped service
├── prisma/         # Prisma client and PostgreSQL adapter
└── tasks/          # Task and checklist endpoints and services

prisma/
├── migrations/     # Versioned database migrations
└── schema.prisma   # User, refresh-token, list, task, checklist models

test/               # API end-to-end and security tests
```

## Security and Operational Notes

- REQUIRE_AUTH defaults to enforce; do not set it to off for a public multi-user deployment.
- Keep JWT_SECRET, the rate-limit HMAC secret, Upstash credentials, and deployment secrets out of source control.
- Set CORS_ORIGIN to exact trusted origins. Do not use * with credentialed cookies.
- Enable a shared Redis rate-limit provider for horizontally scaled deployments if rate limiting is required; the in-memory provider is process-local.
- The code includes automated ownership, CSRF, refresh-token, validation, and rate-limit tests, but a portfolio project is not a substitute for an independent security review or operational monitoring.

## Author

**Amir Taghizadeh**

- Frontend repository: https://github.com/Amir97t/todo
- Portfolio: https://amirdev97.vercel.app/en
- GitHub: https://github.com/Amir97t
