# Non-Functional Requirements

Cross-cutting requirements the API is held to, independent of any single feature.

## Security

- Passwords are hashed using a modern password-hashing algorithm.
- OAuth ID tokens are cryptographically verified.
- Authentication providers are identified using provider IDs rather than email addresses.
- Refresh tokens are stored securely.
- Access tokens are short-lived.
- Authentication endpoints implement rate limiting (see [Rate Limiting on Authentication Endpoints](Rate-Limiting-on-Authentication-Endpoints)).
- Sensitive endpoints require authentication.
- Verification codes are invalidated after successful use, expire on their own (a TTL index purges them), and are invalidated after a limited number of wrong attempts (five by default).
- Verification codes are stored securely, hashed rather than in plaintext.
- Refresh tokens are revocable server-side, individually (log out) or all at once (log out of all devices, or on password change). See [Sessions, Tokens and Cookies](Sessions-Tokens-and-Cookies).

## Privacy

- Internal database identifiers are never exposed publicly.
- OAuth access/refresh tokens are never exposed to clients unnecessarily.
- Only the minimum required personal information is stored.
- Imported profile information (from an OAuth provider) remains editable by the user.

## Reliability

- Authentication failures return consistent error responses.
- Duplicate usernames are handled gracefully.
- Duplicate emails are prevented.
- Failed provider linking never partially modifies account state.
- Email delivery failures never crash the application or fail the action that triggered the email.
- Every business error returns one consistent envelope (see [Error Handling and Error Codes](Error-Handling-and-Error-Codes)).

## Email Integration

- Email is delivered through the Resend HTTP API (see [Email Infrastructure and Policy](Email-Infrastructure-and-Policy)).
- Email delivery is encapsulated behind a client interface, allowing the underlying provider to be replaced without affecting business logic.
- A configurable dry-run mode is supported and is the default: emails are composed normally and logged, delivery is skipped, and the context a developer needs (such as verification codes) stays visible in the logs.
- With dry-run off, real delivery requires a Resend API key. Without one, sends are skipped with a warning.

## Performance

- Avatar generation requires no backend image generation or storage; generated avatars are produced client-side from a stored seed.
- Authentication requires the minimum number of database queries practical.
- Email sending is performed asynchronously where practical, to avoid delaying API responses.

## Maintainability

- Authentication providers are implemented independently of one another, following the pattern in [Authentication Provider Extensibility](Authentication-Provider-Extensibility).
- Email delivery is abstracted similarly: a shared dispatch interface with interchangeable clients (a Resend client, a dry-run client, and a disabled client).
- Provider-specific logic is never duplicated throughout the application.

## Extensibility

- The authentication system supports additional providers (for example Apple, GitHub, Microsoft) without a database redesign.
- The avatar system supports additional avatar sources (generated, provider-imported, uploaded, Gravatar) without a schema redesign.

## Data Integrity

- A user's avatar setting is either absent (no active provider photo; the generated avatar is what's showing) or contains a source and a value together; there is no partial or placeholder state.
- The generated-avatar seed is always present regardless of whether a provider avatar is set, and is the single source of truth for the account's generated look in every context, both the primary "no photo" state and the frontend's broken-image fallback alike.
- For provider-backed avatars (Google, Gravatar), the stored value is the imported image URL.
- Only one avatar source is active at a time.
- **Search consistency:** a write to a search-indexed entity does not return until the change is searchable, so a caller never observes a write as done while a search would still miss it (see [Hoodie ODM Extension](Hoodie-ODM-Extension)).
- **Multi-document atomicity:** an operation that must keep several documents consistent runs in a real Mongo transaction, which requires a replica set (see [Transactional Writes vs CAS](Transactional-Writes-vs-CAS)).
- **Uniqueness:** usernames, club slugs, book ISBNs (partial unique indexes), a user's linked provider identities, and a club's catalog entries (one per book) are enforced by unique indexes, not only by application checks.
- **Expiry:** invites and verification codes carry TTL indexes, so Mongo itself purges them once expired.

## Monetization Extensibility

- Account tiers support additional paid tiers without a database redesign (see [Account Tiers and Usage Limits](Account-Tiers-and-Usage-Limits)).
- Bonus and achievement badges support new entries without redesigning badges already earned by existing users (see [Badges: Bonus and Achievement](Badges-Bonus-and-Achievement)).

## Security Event Logging & Retention

- Security-relevant events (login attempts, password changes, provider link/disconnect, logout) are retained for up to 6 months to support incident investigation, matching the retention window stated in the product's privacy policy.
- These events are already emitted as structured log output; there is no dedicated database model for them, and none is needed. Enforcing the 6-month retention window is an infrastructure/operations concern rather than application code: it lives wherever the log output is actually captured and retained (the hosting platform's own log retention setting, or a log stream configured with a matching policy), not a new database collection or expiring index.
- This is a deliberately different mechanism from account-anonymization or notice-purge sweeps, which act on real persisted records needing a multi-field transform, something a log platform's retention setting can't do. Security event retention is a plain "stop retaining after N days," which application code doesn't need to get involved in at all.
