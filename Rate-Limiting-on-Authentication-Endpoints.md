# Rate Limiting on Authentication Endpoints

**Status: Implemented**

## Mechanism

Rate limiting is implemented as Redis-backed fixed-window counters, exposed as a reusable dependency rather than global middleware, so each endpoint declares its own scope and limit without affecting unrelated routes. Exceeding a limit returns `429 Too Many Requests` with a `Retry-After` header computed from the window's remaining time-to-live.

## Default limits

| Endpoint | Limit |
|---|---|
| Register | 5 per hour, keyed by IP |
| Verify email: code submission | 10 per minute, keyed by IP |
| Verify email: resend code | 3 per hour, keyed by account |
| OAuth sign-in (any provider; Google today) | 20 per hour, keyed by IP |
| Log in (password) | Two independent limits, both enforced: 20 per 15 minutes keyed by IP, and 10 per 15 minutes keyed by the submitted username |
| Refresh access token | 30 per minute, keyed by IP |
| Reset password: request | 3 per hour, keyed by IP |
| Reset password: validate code | 10 per minute, keyed by IP |
| Change or set password | 5 per hour, keyed by user |
| Link or disconnect an auth provider | 5 per hour, keyed by user |
| Create a direct invite | 10 per hour, keyed by user (rotating the public link is not limited) |
| Club moderation (approve, remove, change role, start or finalize a round) | 30 per 10 minutes, keyed by club, acting user, and action |
| Club ownership actions | 10 per hour, keyed by club and acting user |

The dual IP-and-account limit on password login exists so a distributed attack against one account stays throttled even when spread across many IPs, and so one noisy IP can't exhaust every account behind a shared NAT or corporate network.

These limits are tunable via application settings without a code change to the endpoints themselves: every value above is a `RATELIMIT__*` environment variable (see [Configuration and Deployment](Configuration-and-Deployment)). Although the page's title says "authentication", the same mechanism now guards club and invite endpoints too. The `429` response shape is described in [Error Handling and Error Codes](Error-Handling-and-Error-Codes).
