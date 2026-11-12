# Authentication Provider Extensibility

**Status: Implemented**

## Rule

Adding a new authentication provider (Apple, GitHub, and so on) must never require a database redesign or a change to the provider-scoped routes. The provider-facing endpoints take the provider as a single typed path parameter, backed by an enum, rather than a new endpoint per provider:

```
POST   /users/me/auth-providers/{provider}
DELETE /users/me/auth-providers/{provider}
```

`{provider}` is a member of an authentication-provider enum, never a literal string dispatched to a provider-specific route (there is no separate `/users/me/auth-providers/google` versus `/users/me/auth-providers/apple`).

## Design

Each provider implements a common verification interface, with one implementation class per provider, collected by a single provider factory. Adding a third provider means adding one new enum member and one new implementation class, registering it in the provider factory, and adding its credentials to the gateway settings. No routes, models, or schema change.

The verification interface supports both ID-token flows (which ignore a redirect URI) and OAuth2 authorization-code flows (which require one) without a divergent method signature per flow type, so both flow styles fit the same abstraction.

Password authentication is not modeled through this abstraction. It has no "verify a bearer credential against a third party" step to abstract, since the password itself is checked locally.
