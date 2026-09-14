# Email Verification via Trusted OAuth Providers

**Status: Partially implemented**

## Rule

Google's ID token carries its own `email_verified` claim: Google's own attestation that the email is real and owned by the token holder. Canterlot never trusts an email address from a Google credential unless that claim is true, and treats a trusted claim as satisfying its own email verification requirement in three situations:

1. **Account creation via Google sign-in.** An account created purely through Google sign-in should have its email marked verified immediately. Sending a separate verification code for an address Google already vouched for is redundant friction, not extra security.
2. **Linking Google to an existing, unverified account.** This should mark the account's email verified if, and only if, the linked Google identity's email matches the account's registered email (compared case-insensitively, after normalization). Linking a Google account with a *different* email must not touch verification status at all, since it says nothing about ownership of the account's actual registered address.
3. **Signing in via an already-linked Google account.** This is a no-op for verification every time. Verification, once granted, does not need re-checking on every login.

## Current state

Google credential verification already rejects any credential where Google's own `email_verified` claim is falsy or absent, before the claimed email is trusted for any purpose. This guards against Google issuing ID tokens with `email_verified: false` (which can happen for certain Workspace domain configurations) being used to match against an account's registered address.

The verification-status flip described above (marking `verified_at` on account creation and on a matching link) is not yet implemented.
