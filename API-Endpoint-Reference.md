# API Endpoint Reference

A map of every implemented, documented route on the Canterlot API, grouped by resource. All paths are relative to the API root (`https://api.canterlot.com.br/v1` in production). For full request/response schemas, use the live Swagger UI at `/docs`; this page is a static index of what exists and what each route does.

Internal-only routes (health checks, provider webhooks, the background job monitor, and legacy aliases kept for backward compatibility) are omitted from the tables below, since they aren't part of the documented client-facing surface. They are described in [Webhooks and Operations](Webhooks-and-Operations).

Related pages: [Error Handling and Error Codes](Error-Handling-and-Error-Codes) for the error envelope and every error code, and [Sessions, Tokens and Cookies](Sessions-Tokens-and-Cookies) for how authentication state travels.

## Conventions

- **Pagination:** list endpoints take `page` (from 1) and `limit` (default 20, maximum 100) query parameters, plus a sort direction that defaults to descending, and return a page envelope with the items, `total_pages`, `has_next`, and `has_previous`. A few endpoints override the defaults (external book search defaults to 5 per page, maximum 40).
- **Status codes carry the outcome.** Where one route can succeed in distinguishable ways it returns distinct codes, for example `200` versus `201` when an OAuth sign-in logs in versus creates an account, or when a book suggestion already existed; and `200` versus `202` when accepting an invite joins immediately versus lands in the pending-approval queue.
- **`Location` header:** every `201 Created` response sets `Location` to the new resource's canonical path (for example `/v1/clubs/{slug}`).

## Authentication

| Method | Path | Purpose |
|---|---|---|
| POST | `/auth/sessions` | Log in with a password or an OAuth provider credential, creating a session. |
| PUT | `/auth/sessions/me` | Exchange a refresh token for a new access token. |
| DELETE | `/auth/sessions/me` | Log out, ending the current session. Always returns `204`, even with no valid session. |
| DELETE | `/auth/sessions` | Log out of all devices, revoking every refresh token. Requires a valid refresh cookie. |
| POST | `/auth/resets` | Request a password reset code by email. |
| POST | `/auth/resets/sessions` | Validate a submitted password reset code. |
| GET | `/auth/resets/sessions/me` | Check the status of an in-progress password reset. |
| POST | `/auth/resets/sessions/me` | Complete a password reset with a validated code. |
| POST | `/auth/verifications` | Request (or resend) an email verification code. |
| PUT | `/auth/verifications` | Confirm an email address with a verification code. |

## Users & Profile

| Method | Path | Purpose |
|---|---|---|
| POST | `/users` | Register a new account with a username and password. |
| GET | `/users/me` | View the caller's own profile. |
| PATCH | `/users/me` | Update display name and/or username. |
| PUT | `/users/me/password` | Change the current password (requires the existing one). |
| POST | `/users/me/password` | Set a password for an OAuth-only account that has none yet. |
| PUT | `/users/me/avatar` | Set the active avatar source. |
| DELETE | `/users/me/avatar` | Clear the active avatar, reverting to the generated one. |
| POST | `/users/me/avatar/seed` | Regenerate the seed behind the generated avatar. |
| POST | `/users/me/legal-acceptance` | Record acceptance of legal documents and complete profile setup. |
| GET | `/users/me/auth-providers` | List authentication providers connected to the account. |
| POST | `/users/me/auth-providers/{provider}` | Link a new authentication provider to the account. |
| DELETE | `/users/me/auth-providers/{provider}` | Disconnect a linked authentication provider. |
| GET | `/users/me/read-books` | List the caller's personal reading history. |
| PUT | `/users/me/read-books/{identifier}` | Mark a book as read, optionally with a rating. |
| DELETE | `/users/me/read-books/{identifier}` | Remove a book from the caller's reading history. |

## Clubs

| Method | Path | Purpose |
|---|---|---|
| POST | `/clubs` | Create a club. |
| GET | `/clubs/{club_slug}` | View a club's details. |
| PATCH | `/clubs/{club_slug}/settings` | Update a club's settings. |
| DELETE | `/clubs/{club_slug}` | Dissolve and delete a club. |
| GET | `/clubs/{club_slug}/invites/public` | Fetch the club's current public invite link. |
| POST | `/clubs/{club_slug}/invites` | Create an invite (public link rotation or a direct invite by username/email). |
| PATCH | `/clubs/{club_slug}/pending-approvals/{username}` | Approve a pending join request. |
| DELETE | `/clubs/{club_slug}/pending-approvals/{username}` | Reject a pending join request. |
| DELETE | `/clubs/{club_slug}/members/me` | Leave a club. |
| GET | `/clubs/{club_slug}/members/{username}` | View a fellow member's club-scoped profile. |
| GET | `/clubs/{club_slug}/members/{username}/read-books` | View a fellow member's reading history. |
| DELETE | `/clubs/{club_slug}/members/{username}` | Remove and ban a member. |
| PUT | `/clubs/{club_slug}/members/{username}/role` | Change a member's role. |
| POST | `/clubs/{club_slug}/ownership-transfers` | Start an ownership transfer to another member. |
| DELETE | `/clubs/{club_slug}/ownership-transfers/current` | Reclaim ownership within the post-transfer window. |

## Club Catalog

| Method | Path | Purpose |
|---|---|---|
| POST | `/clubs/{club_slug}/catalog` | Suggest a book to the club's catalog. |
| GET | `/clubs/{club_slug}/catalog` | View the club's catalog. Optional `q` does a fuzzy Atlas Search over titles and authors and orders by relevance (it cannot be combined with `sort_by`, which returns `422`). |
| DELETE | `/clubs/{club_slug}/catalog/{identifier}` | Remove a book from the catalog. Blocked while the book is in the active round. |

## Reading Rounds

| Method | Path | Purpose |
|---|---|---|
| POST | `/clubs/{club_slug}/rounds` | Start a reading round (random draw or curated). Returns `201` with `Location` set to `/v1/clubs/{club_slug}/round`. |
| PATCH | `/clubs/{club_slug}/round` | Finalize a curated round by draw or by vote. |
| GET | `/clubs/{club_slug}/round/progress` | List current members and whether each has finished the round's book. Any club member may read it. |
| PUT | `/clubs/{club_slug}/round/me` | Mark the caller as finished with the round's book, optionally with a rating. Returns `204`. |

There is no endpoint yet for reading the current round as a whole, so the `Location` returned by round creation does not resolve to a `GET` today.

## Books

| Method | Path | Purpose |
|---|---|---|
| GET | `/books/external` | Search an external book database. |
| GET | `/books/external/{identifier}` | View details for a book from the external database. |
| GET | `/books/{identifier}` | View details for a book already known to Canterlot. |

Currently `GET /books/external/{identifier}` and `GET /books/{identifier}` do not require an access token, while `GET /books/external` does. Requiring one on both is tracked in [#207](https://github.com/alexbeldam/canterlot-api/issues/207).

## Invitations

| Method | Path | Purpose |
|---|---|---|
| GET | `/invites/{invite_id}/preview` | Preview an invite before accepting it. |
| PATCH | `/invites/{invite_id}` | Accept an invite and join the club. |

## Unsubscribe

| Method | Path | Purpose |
|---|---|---|
| POST | `/unsubscribe?token=...` | Programmatic one-click unsubscribe (email client `List-Unsubscribe-Post`). The body must be the form field `List-Unsubscribe=One-Click`, otherwise `400`. |
| GET | `/unsubscribe?token=...` | Browser-driven unsubscribe from a link in an email. Redirects (`303`) to the frontend's `/unsubscribed` page with the scope and status in the query string. |

See [Email Infrastructure and Policy](Email-Infrastructure-and-Policy) for how unsubscribe tokens and scopes work.
