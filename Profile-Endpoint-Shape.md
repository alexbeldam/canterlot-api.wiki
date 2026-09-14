# Profile Endpoint Shape

**Status: Partially implemented**

## Rule

Display name and username are simple field updates with no side effects, so they share one endpoint: a partial update accepting either or both fields.

Email and password each carry real side effects that a generic partial-update body would handle awkwardly, so each gets its own dedicated endpoint instead:

- Changing email re-triggers the email verification flow for the new address.
- Changing password requires the current password as an extra input and revokes every other active session.

This mirrors the shape used for the authentication-provider sub-resource: a dedicated, purpose-built endpoint wherever an update has consequences beyond the field itself.

## Current state

Name/username updates and password changes are implemented. A dedicated email-change endpoint does not exist yet.
