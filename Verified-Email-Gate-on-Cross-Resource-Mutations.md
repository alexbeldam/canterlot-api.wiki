# Verified Email Gate on Cross-Resource Mutations

**Status: Not started**

## Rule

An endpoint that only mutates the caller's own user document never requires a verified email. An endpoint that mutates a resource other than the caller's own account, a club, an invite, a catalog entry, or (once built) a vote, does require one.

The reasoning: an unverified account could have been registered with an email nobody actually controls. Such an account should not be able to write into shared state that other members see or are affected by, even though it's free to manage its own profile.

### Exemptions despite touching another resource

Two actions are exempt even though they touch a resource other than the caller's own user document, because the action itself is still purely self-directed:

- **Leaving a club** removes the caller from the club's member list. It's voluntary self-exit affecting only the caller.
- **Marking a book as read (or rated)** writes to the caller's own reading history. The resulting nudge to the book's aggregate rating is incidental to the action, not its point.

**Accepting an invite** is *not* exempt, despite superficially resembling leaving a club. It is the join side of the same membership mutation, and joining a club, becoming visible to and able to interact with other members, is exactly what this gate exists to protect against for unverified accounts.

## Endpoints that must require a verified email

- **Club:** create a club, update club settings, dissolve a club, approve or reject a pending join request, create an invite, remove a member, change a member's role, start or reclaim an ownership transfer.
- **Catalog:** suggest a book to a club, remove a book from a club's catalog.
- **Invites:** accept an invite.
- **Reading Rounds & Voting:** starting a round, finalizing it, and (once built) casting a vote, setting candidates, and modifying a round all mutate a shared resource other members are affected by, and must be gated the same way. Marking yourself finished on a round is self-directed and follows the same exemption as marking a book read.

## Current state

Not enforced on any route yet. The gate's dependencies (`get_verified_user_id` and `get_verified_user`) and the `EMAIL_NOT_VERIFIED` (`403`) error already exist, but no router uses them.

## Endpoints explicitly exempt

Every self-mutation under a user's own profile (name/username, password, avatar, legal document acceptance, auth-provider link/disconnect), leaving a club, marking a book read, and everything under authentication, password reset, email verification, and unsubscribe flows. None of these can reasonably require a verified email without becoming unusable by the exact accounts that need them.

## Related

See [Authorization and Resource Ownership](Authorization-and-Resource-Ownership) for the separate rule governing whose resource an action targets, distinct from whether the acting account is verified enough to touch someone else's.
