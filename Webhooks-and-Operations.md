# Webhooks and Operations

**Status: Implemented**

Routes that are not part of the client-facing API but that the deployment, third-party providers, and operators depend on. They are hidden from the OpenAPI schema and omitted from the [API Endpoint Reference](API-Endpoint-Reference).

## Provider webhooks

### `POST /v1/webhooks/resend/events`

Receives delivery events from the email provider (Resend). Requests are verified with the Svix signature headers `svix-id`, `svix-timestamp` and `svix-signature` against the configured webhook secret; a missing or invalid signature returns `400 INVALID_WEBHOOK_SIGNATURE`. A valid request returns `200`.

| Event | Effect |
|---|---|
| Bounced or suppressed | Records an account-level suppression for the recipient, so no further mail is sent to it. |
| Complained (spam report) | Suppresses non-transactional mail for the recipient. |
| Failed | Marks the recipient's delivery as failed, which makes the worker postpone their queued mail. |
| Delivered | Clears a previous failed-delivery mark. |

Events are deduplicated for one hour by their Svix id. Recipients who are not users (an external email invite) are blacklisted in Redis for a year after a bounce or complaint. See [Email Infrastructure and Policy](Email-Infrastructure-and-Policy).

### `POST /v1/webhooks/google/risc`

Receives Google's Cross-Account Protection (RISC) security events as a signed JWT in the body, and returns `202`. The token is verified against Google's published signing keys (RS256, keys found through the discovery document). On a tokens-revoked event for a linked Google account, the provider is unlinked from that account, and if it was the account's last authentication method the user receives the lockout email (see [Notification Emails](Notification-Emails)). The token's `exp` is deliberately not enforced, because security events are delivered with delay.

## Unsubscribe

Both `/unsubscribe` routes are documented in the [API Endpoint Reference](API-Endpoint-Reference); the token format is in [Email Infrastructure and Policy](Email-Infrastructure-and-Policy).

## Health

`GET /health` returns `200` when MongoDB and Redis both answer a ping, and `503` otherwise. On failure the API logs which dependency failed and with what error. The Render deployment uses it as its health check path.

## Job monitor

`/monitor` serves the background job (SAQ) dashboard for the email worker's queues, protected by HTTP Basic authentication with `ADMIN_USERNAME` and `ADMIN_PASSWORD`. Those default to `admin` / `admin` when unset, so production must set real values (the Render blueprint declares them as secrets to fill in by hand).

## Documentation routes

`/docs` (Swagger UI), `/redoc` and `/openapi.json` are served by the API, and `/` and `/v1` redirect to `/docs`. The OpenAPI document is also generated at release time and attached to each GitHub Release.
