# Error Handling and Error Codes

**Status: Implemented**

## Envelope

Every business-rule failure returns a JSON body with one shape, regardless of endpoint:

```json
{
  "error": {
    "error_code": "CLUB_NOT_FOUND",
    "message": "Human-readable explanation.",
    "context": {}
  }
}
```

Clients should branch on `error_code`, never on `message` text. `context` carries structured details when a code has any.

Other failures:

- **`422`** is the framework's own request-validation error and does not use this envelope. One route also raises it by hand: the club catalog rejects `sort_by` combined with `q`.
- **`429`** (`RATE_LIMIT_EXCEEDED`) always carries a `Retry-After` header, in seconds. See [Rate Limiting on Authentication Endpoints](Rate-Limiting-on-Authentication-Endpoints).
- Any exception that is not a business error returns `500` with `INTERNAL_SERVER_ERROR`.

Each error code maps to exactly one HTTP status. The live Swagger UI at `/docs` shows which codes each endpoint can return.

## Error codes

### Authentication and accounts

| Status | Codes |
|---|---|
| 400 | `TOKEN_MALFORMED`, `INVALID_CODE`, `INVALID_UNSUBSCRIBE_PAYLOAD` |
| 401 | `INVALID_CREDENTIALS`, `INVALID_OAUTH_CREDENTIAL`, `INCORRECT_PASSWORD`, `TOKEN_EXPIRED` |
| 403 | `EMAIL_NOT_VERIFIED` (defined, not yet raised by any route; see [Verified Email Gate](Verified-Email-Gate-on-Cross-Resource-Mutations)), `UNAUTHENTICATED_CODE_VERIFICATION` |
| 404 | `AUTH_PROVIDER_NOT_LINKED`, `USER_NOT_FOUND` |
| 409 | `USERNAME_ALREADY_EXISTS`, `EMAIL_ALREADY_EXISTS`, `EMAIL_ALREADY_VERIFIED`, `AUTH_PROVIDER_ALREADY_LINKED`, `OAUTH_ACCOUNT_CREATION_CONFLICT`, `OAUTH_LINK_REQUIRED`, `LAST_AUTHENTICATION_METHOD`, `SAME_PASSWORD`, `PASSWORD_NOT_SET`, `PASSWORD_ALREADY_SET`, `STALE_LEGAL_VERSION` |
| 410 | `CODE_EXPIRED` |

`OAUTH_LINK_REQUIRED` is a `409` rather than a field in an otherwise successful sign-in response: the status code plus the error code already say everything a null-token body would.

### Clubs and memberships

| Status | Codes |
|---|---|
| 400 | `CANNOT_TRANSFER_OWNERSHIP_TO_SELF`, `CANNOT_CHANGE_OWNER_ROLE` |
| 403 | `CLUB_SUGGESTIONS_CLOSED`, `UNAUTHORIZED_CLUB_MEMBER`, `MEMBER_BANNED` |
| 404 | `CLUB_NOT_FOUND`, `PENDING_REQUEST_NOT_FOUND`, `CLUB_MEMBER_NOT_FOUND` |
| 409 | `BOOK_LOCKED_IN_ACTIVE_ROUND`, `OWNERSHIP_TRANSFER_COOLDOWN`, `OWNERSHIP_RECLAIM_WINDOW_EXPIRED`, `OWNERSHIP_TRANSFER_CONFLICT`, `FORMER_OWNER_PROTECTED`, `MEMBER_ROLE_CHANGE_CONFLICT`, `CLUB_OWNER_CANNOT_LEAVE` |

See [Club Membership and Ownership Rules](Club-Membership-and-Ownership-Rules) for what triggers the ownership codes.

### Invites

| Status | Codes |
|---|---|
| 400 | `INVALID_INVITE_TOKEN` |
| 403 | `INVITE_IDENTITY_MISMATCH` |
| 409 | `INVITE_EMAIL_ALREADY_REGISTERED` |
| 410 | `INVITE_LINK_DEACTIVATED` |
| 422 | `INVITE_RECIPIENT_SUPPRESSED` |

### Books and catalog

| Status | Codes |
|---|---|
| 400 | `BOOK_SEARCH_CRITERIA_MISSING` |
| 404 | `BOOK_NOT_FOUND`, `READ_BOOK_NOT_FOUND`, `EXTERNAL_BOOK_DETAILS_NOT_FOUND` |
| 502 | `BOOK_PROVIDER_UNAVAILABLE` |

### Reading rounds

| Status | Codes |
|---|---|
| 404 | `ROUND_NOT_FOUND` |
| 409 | `ACTIVE_ROUND_ALREADY_EXISTS`, `NO_ELIGIBLE_CATALOG`, `ROUND_ALREADY_FINALIZED` |

### Integrations, rate limiting, and server errors

| Status | Codes |
|---|---|
| 400 | `INVALID_WEBHOOK_SIGNATURE` |
| 429 | `RATE_LIMIT_EXCEEDED` |
| 500 | `INTERNAL_SERVER_ERROR` |
| 503 | `GATEWAY_CONFIGURATION_ERROR` (an optional integration, such as the Google Books or OAuth provider, is not configured) |

`CANNOT_CHANGE_OWN_ROLE` also exists in the code enumeration but no error class uses it.
