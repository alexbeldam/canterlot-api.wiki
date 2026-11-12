# Email Verification via Trusted OAuth Providers

**Status: Partially implemented**

## Rule

A federated-identity provider's own attestation that an email is verified and owned by the credential holder can satisfy Canterlot's own email verification requirement, without a separate confirmation code. This is a property of the provider integration, not of any one specific provider: every provider implementation is expected to refuse to hand back an identity for a credential whose email it cannot itself vouch for, and both providers integrated today already do this:

- **Google:** rejects a credential whose ID token `email_verified` claim is falsy or absent, before the claimed email is ever trusted for any purpose. This guards against Google issuing ID tokens with `email_verified: false` (which can happen for certain Workspace domain configurations).
- **Gravatar:** rejects a credential whose linked WordPress.com profile isn't itself marked verified, before the claimed email is ever trusted. Gravatar accounts are backed by WordPress.com, which requires its own email verification before an account can authorize third-party access.

Because both integrations already enforce this at the point of verifying the credential, any identity that reaches the rest of the system carries the same guarantee regardless of which provider supplied it. The consequences below apply uniformly and are not, and should not be, branched by provider name:

1. **Account creation via provider sign-in.** An account created purely through a trusted-provider sign-in should have its email marked verified immediately. Sending a separate verification code for an address the provider already vouched for is redundant friction, not extra security.
2. **Linking a provider to an existing, unverified account.** This should mark the account's email verified if, and only if, the linked identity's email matches the account's registered email (compared case-insensitively, after normalization). Linking a provider identity with a *different* email must not touch verification status at all, since it says nothing about ownership of the account's actual registered address.
3. **Signing in via an already-linked provider.** This is a no-op for verification every time. Verification, once granted, does not need re-checking on every login.

A provider added in the future that cannot offer this same guarantee (no equivalent verified-email signal) would need to be excluded from this rule at the point of its own `verify()` implementation, rather than by special-casing the consuming logic.

## Current state

Both providers already enforce the credential-level guarantee this rule depends on. The consuming side, actually flipping the account's verification status on creation or on a matching link, is not implemented for either provider yet: the only places that mark an email verified today are confirming a verification code and completing a password reset. Implementing it once, provider-agnostically, covers both existing providers and any future one that maintains the same invariant.
