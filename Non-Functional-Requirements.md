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
- Verification codes are invalidated after successful use.
- Verification codes are stored securely, hashed rather than in plaintext.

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
- SMTP failures never crash the application.

## SMTP Integration

- The application integrates with an SMTP client abstraction.
- Email delivery is encapsulated behind a service interface, allowing the underlying provider to be replaced without affecting business logic.
- A configurable dry-run mode is supported: emails are composed normally, delivery is skipped, and verification codes remain available for development and testing.
- Production mode requires valid SMTP credentials.

## Performance

- Avatar generation requires no backend image generation or storage; generated avatars are produced client-side from a stored seed.
- Authentication requires the minimum number of database queries practical.
- Email sending is performed asynchronously where practical, to avoid delaying API responses.

## Maintainability

- Authentication providers are implemented independently of one another, following the pattern in [Authentication Provider Extensibility](Authentication-Provider-Extensibility).
- Email delivery is abstracted similarly: a shared dispatch interface with interchangeable senders (a real SMTP/provider sender and a dry-run sender for non-production environments).
- Provider-specific logic is never duplicated throughout the application.

## Extensibility

- The authentication system supports additional providers (for example Apple, GitHub, Microsoft) without a database redesign.
- The avatar system supports additional avatar sources (generated, provider-imported, uploaded, Gravatar) without a schema redesign.

## Data Integrity

- A user's avatar setting is either absent (no active provider photo; the generated avatar is what's showing) or contains a source and a value together; there is no partial or placeholder state.
- The generated-avatar seed is always present regardless of whether a provider avatar is set, and is the single source of truth for the account's generated look in every context, both the primary "no photo" state and the frontend's broken-image fallback alike.
- For provider-backed avatars (Google, Gravatar), the stored value is the imported image URL.
- Only one avatar source is active at a time.

## Monetization Extensibility

- Account tiers support additional paid tiers without a database redesign (see [Account Tiers and Usage Limits](Account-Tiers-and-Usage-Limits)).
- Bonus and achievement badges support new entries without redesigning badges already earned by existing users (see [Badges: Bonus and Achievement](Badges-Bonus-and-Achievement)).

## Security Event Logging & Retention

- Security-relevant events (login attempts, password changes, provider link/disconnect, logout) are retained for up to 6 months to support incident investigation, matching the retention window stated in the product's privacy policy.
- These events are already emitted as structured log output; there is no dedicated database model for them, and none is needed. Enforcing the 6-month retention window is an infrastructure/operations concern rather than application code: it lives wherever the log output is actually captured and retained (the hosting platform's own log retention setting, or a log stream configured with a matching policy), not a new database collection or expiring index.
- This is a deliberately different mechanism from account-anonymization or notice-purge sweeps, which act on real persisted records needing a multi-field transform, something a log platform's retention setting can't do. Security event retention is a plain "stop retaining after N days," which application code doesn't need to get involved in at all.
