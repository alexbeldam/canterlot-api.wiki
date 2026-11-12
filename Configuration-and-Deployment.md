# Configuration and Deployment

**Status: Implemented**

All configuration comes from environment variables (or a local `.env`, which is skipped when `ENVIRONMENT=test`). Nested settings use a double underscore: `AUTH__JWT_SECRET_KEY`, `EMAIL__DRY_RUN`. `.env.example` is the starting point for local development, and `src/canterlot/config.py` is the authoritative list with defaults.

## Top-level

| Variable | Default | Notes |
|---|---|---|
| `ENVIRONMENT` | `local` | `local`, `dev`, `test` or `prod`. The seed script refuses to run in `prod`. |
| `FRONTEND_URL` | `http://localhost:5173` | Used to build links in emails and redirects. |
| `BACKEND_URL` | `http://localhost:8080` | Used to build unsubscribe links. |
| `CORS_ORIGINS` | local frontend dev and preview ports | JSON list of allowed browser origins. Credentials are allowed. |
| `ADMIN_USERNAME`, `ADMIN_PASSWORD` | `admin` / `admin` | Basic-auth login for `/monitor`. Always set real values in production. |

## `AUTH__*`

| Variable | Default | Notes |
|---|---|---|
| `JWT_SECRET_KEY`, `HMAC_SECRET_KEY` | none (required) | Each must be exactly 32 bytes, as 64 hex characters or base64. |
| `CURRENT_TERMS_VERSION`, `CURRENT_PRIVACY_VERSION` | `1` | Must match the published legal documents. |
| `JWT_ALGORITHM` | `HS256` | |
| `ACCESS_TOKEN_EXPIRY_MINUTES` | 15 | |
| `REFRESH_TOKEN_EXPIRY_DAYS` | 60 | |
| `RESET_TOKEN_EXPIRY_MINUTES` | 10 | Lifetime of the password-reset cookie. |
| `VERIFICATION_PASSWORD_RESET_TTL_MINUTES` | 10 | Lifetime of a password-reset code. |
| `VERIFICATION_EMAIL_TTL_MINUTES` | 15 | Lifetime of an email verification code. |
| `MAX_VERIFICATION_ATTEMPTS` | 5 | Wrong attempts before a code is invalidated. |

## `EMAIL__*`

| Variable | Default | Notes |
|---|---|---|
| `DRY_RUN` | `true` | Log emails instead of sending. See [Email Infrastructure and Policy](Email-Infrastructure-and-Policy). |
| `DISPATCH_MAX_RPS` | 5 | Worker send rate. |
| `RESEND_API_KEY` | unset | Needed for real delivery. |
| `RESEND_WEBHOOK_SECRET` | unset | Needed to accept Resend webhooks. |

## `DB__*`

`MONGODB_URL`, `MONGODB_DB_NAME` and `REDIS_URL` are required. MongoDB must be a replica set with Atlas Search available (the local `mongodb-atlas-local:8.0` image provides both). Redis holds rate-limit counters, caches, webhook deduplication, and the email job queue.

## `GATEWAYS__*`

All optional; an unset integration returns `503 GATEWAY_CONFIGURATION_ERROR` when used.

| Variable | Enables |
|---|---|
| `GOOGLE_BOOKS_API_KEY` | External book search and details. |
| `GOOGLE_OAUTH_CLIENT_ID` | Google sign-in and linking. |
| `GRAVATAR_OAUTH_CLIENT_ID`, `GRAVATAR_OAUTH_CLIENT_SECRET` | Gravatar account linking (link only, not sign-in). Both must be set. |

## `RATELIMIT__*`

Every field of `RateLimitSettings` is overridable. The defaults are listed in [Rate Limiting on Authentication Endpoints](Rate-Limiting-on-Authentication-Endpoints). Two club business rules also live here for historical reasons: `CLUB_OWNERSHIP_RECLAIM_WINDOW_HOURS` (24) and `CLUB_OWNERSHIP_TRANSFER_COOLDOWN_DAYS` (30); see [Club Membership and Ownership Rules](Club-Membership-and-Ownership-Rules).

## `HOODIE__*`

Polling intervals for search-index sync and index builds (`HoodiePollingConfig`). The defaults suit production Atlas Search; see [Hoodie ODM Extension](Hoodie-ODM-Extension).

## Deployment

The API runs on Render, defined in `render.yaml`: a `canterlot-api` web service and a `canterlot-redis` instance, with `DB__REDIS_URL` wired from the Redis service. Settings shared by the environment live in the `canterlot-shared-env` group; secrets (admin credentials, Resend keys, the MongoDB URL, provider credentials) are declared there with `sync: false` and filled in by hand. Auto-deploy is off: a GitHub Actions workflow triggers the deploy on pushes to `main` that touch source or dependency files. The health check path is `/health`. MongoDB is hosted outside the blueprint. See the README for the release flow.
