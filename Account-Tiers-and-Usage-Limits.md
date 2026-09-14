# Account Tiers and Usage Limits

**Status: Not started**

## Rule

A single free account tier is planned, with real usage caps enforced against it, structured so that adding a second, paid tier is additive (one new tier plus one new limits row) rather than a redesign.

Club-level limits (maximum members, maximum catalog suggestions per club) check the *owning* user's tier, not the acting member's or the suggester's. Capacity is a property of the club, funded by whoever owns it.

A capacity cap violation returns `402 Payment Required`, distinct from the existing `403`/`409`/`429` vocabulary: it specifically means the request is otherwise valid, but the caller's plan doesn't cover it. The one exception is the per-day suggestion throttle, which is structurally a rate limit (the same fixed-window mechanism described in [Rate Limiting on Authentication Endpoints](Rate-Limiting-on-Authentication-Endpoints)) and stays on the `429` family instead.

Effective limits (tier base plus any [badge](Badges-Bonus-and-Achievement) bonuses) are always computed and reported server-side on the caller's own profile response. The frontend never re-derives the math itself.

## Applies to

Club creation, joining a club via invite, approving a pending join request, and suggesting a book to a club's catalog.
