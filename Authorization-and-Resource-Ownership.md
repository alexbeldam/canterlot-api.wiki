# Authorization and Resource Ownership

**Status: Implemented for shipped self-service endpoints**

## Rule

Every authenticated endpoint requires a valid access token. Beyond that baseline, self-service endpoints are scoped so a user may only modify their own resources: their own profile, their own authentication providers, their own avatar, their own password, and (once implemented) their own email address.

This is distinct from [Club Role Hierarchy](Club-Role-Hierarchy), which governs authorization *within* a shared resource (a club) rather than access to a caller's own account, and from [Verified Email Gate on Cross-Resource Mutations](Verified-Email-Gate-on-Cross-Resource-Mutations), which governs whether the caller's account is verified enough to act on a resource other than their own, not whose resource is being targeted.

## Scope

- The bearer-token gate applies to every authenticated route.
- Profile, avatar, and password mutations are scoped to the caller's own account by construction: the acted-on identity is always derived from the caller's own access token, never from a path or body parameter naming another user.
- Club-level authorization (who may act on which member) is a separate, additional layer described in [Club Role Hierarchy](Club-Role-Hierarchy).
