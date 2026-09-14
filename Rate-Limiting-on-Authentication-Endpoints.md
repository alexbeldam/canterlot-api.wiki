# Rate Limiting on Authentication Endpoints

**Status: Implemented**

## Mechanism

Rate limiting is implemented as Redis-backed fixed-window counters, exposed as a reusable dependency rather than global middleware, so each endpoint declares its own scope and limit without affecting unrelated routes. Exceeding a limit returns `429 Too Many Requests` with a `Retry-After` header computed from the window's remaining time-to-live.

## Default limits

| Endpoint | Limit |
|---|---|
| Register | 5 per hour, keyed by IP |
| Verify email: code submission | 10 per hour, keyed by account |
| Verify email: resend code | 3 per hour, keyed by account |
| Sign in with Google | 20 per hour, keyed by IP |
| Log in (password) | Two independent limits, both enforced: 20 per 15 minutes keyed by IP, and 10 per 15 minutes keyed by the submitted username or email |
| Refresh access token | 30 per minute, keyed by IP |
| Reset password: request | Keyed consistently with the email-verification code limits |
| Reset password: validate code | Keyed consistently with the email-verification code limits |
| Club ownership actions | Same underlying mechanism, keyed by club and acting user rather than IP or account |

The dual IP-and-account limit on password login exists so a distributed attack against one account stays throttled even when spread across many IPs, and so one noisy IP can't exhaust every account behind a shared NAT or corporate network.

These limits are tunable via application settings without a code change to the endpoints themselves.
