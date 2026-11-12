# Authorization and Resource Ownership

**Status: Implemented for shipped self-service endpoints**

## Rule

Every authenticated endpoint requires a valid access token (see [Sessions, Tokens and Cookies](Sessions-Tokens-and-Cookies)). Two book-details routes are currently not gated and are tracked in [#207](https://github.com/alexbeldam/canterlot-api/issues/207). Beyond that baseline, self-service endpoints are scoped so a user may only modify their own resources: their own profile, their own authentication providers, their own avatar, their own password, and (once implemented) their own email address.

This is distinct from [Club Role Hierarchy](Club-Role-Hierarchy), which governs authorization *within* a shared resource (a club) rather than access to a caller's own account, and from [Verified Email Gate on Cross-Resource Mutations](Verified-Email-Gate-on-Cross-Resource-Mutations), which governs whether the caller's account is verified enough to act on a resource other than their own, not whose resource is being targeted.

## Scope

- The bearer-token gate applies to every authenticated route.
- Profile, avatar, and password mutations are scoped to the caller's own account by construction: the acted-on identity is always derived from the caller's own access token, never from a path or body parameter naming another user.
- Some reads are open to fellow club members rather than the owner alone: a member's club-scoped profile and their reading history with ratings.
- Club-level authorization (who may act on which member) is a separate, additional layer described in [Club Role Hierarchy](Club-Role-Hierarchy).
