# Sessions, Tokens and Cookies

**Status: Implemented**

How authentication state travels between a client and the API.

## Tokens

| Token | Carried as | Lifetime | Notes |
|---|---|---|---|
| Access token | `Authorization: Bearer <jwt>` header | 15 minutes | HS256 JWT. Only tokens of type `access` are accepted for authenticated routes; a refresh token presented as a bearer is rejected. |
| Refresh token | `refresh_token` cookie | 60 days | Stored server-side per session so it can be revoked. |
| Password-reset token | `password_reset` cookie | 10 minutes | Issued after a reset code validates; see below. |

Lifetimes are configurable (see [Configuration and Deployment](Configuration-and-Deployment)).

## Cookie attributes

Both cookies are `HttpOnly`, `Secure`, `SameSite=Strict`, with `Path=/v1/auth`, so the browser only sends them to the authentication routes. The cookie's `Max-Age` matches the token's lifetime.

CORS allows credentials from the configured frontend origins only.

## Session lifecycle

| Action | Route | Behavior |
|---|---|---|
| Log in | `POST /auth/sessions` | Returns an access token and sets the refresh cookie. `200` for password login and for an OAuth sign-in to an existing account; `201` with a `Location` header when an OAuth sign-in creates a new account. |
| Refresh | `PUT /auth/sessions/me` | Exchanges the refresh cookie for a new access token. |
| Log out | `DELETE /auth/sessions/me` | Revokes the current refresh token and clears the cookie. Always `204`, even if no valid cookie was sent, so logging out is idempotent. |
| Log out of all devices | `DELETE /auth/sessions` | Revokes every stored refresh token for the account and clears the cookie. Requires a refresh token that is still stored, so a token that was already revoked cannot be used to do it. |

The refresh cookie is also set by registration, password change, password creation, and password reset, each of which returns a fresh access token. The last three replace the account's stored refresh tokens with the new one, which signs every other device out.

An OAuth sign-in that matches an existing account by email but has no linked provider returns `409 OAUTH_LINK_REQUIRED`: the user must sign in another way and link the provider first. See [Error Handling and Error Codes](Error-Handling-and-Error-Codes).

## Password reset as a cookie session

A reset is a short session rather than a token passed in request bodies:

1. `POST /auth/resets` emails a code (the response never reveals whether the account exists).
2. `POST /auth/resets/sessions` validates the code and sets the `password_reset` cookie.
3. `GET /auth/resets/sessions/me` reports whether that session is still valid.
4. `POST /auth/resets/sessions/me` sets the new password using the cookie, then logs the user in.

Completing a reset also marks the account's email as verified, since the user proved control of it. The reset token is not yet single-use ([#195](https://github.com/alexbeldam/canterlot-api/issues/195)).

## Email verification: token or code

`PUT /auth/verifications` accepts either a signed **token** (the link in the email, no login required) or a six-digit **code** (entered by a logged-in user). A code that is wrong too many times (five attempts by default) is invalidated, and codes expire on their own (15 minutes for email verification, 10 for password reset).

## Presence tracking

A best-effort middleware updates the user's `last_seen_at` for any request that carries a valid access token. It never fails the request. See [User Engagement Tracking](User-Engagement-Tracking).
