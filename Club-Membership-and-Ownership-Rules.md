# Club Membership and Ownership Rules

**Status: Implemented, except an owner leaving ([#180](https://github.com/alexbeldam/canterlot-api/issues/180))**

Rules that sit on top of the [Club Role Hierarchy](Club-Role-Hierarchy): how ownership moves, who is protected, and how invites admit people.

## Ownership transfer

`POST /clubs/{club_slug}/ownership-transfers` makes another member the Owner and demotes the former Owner to Admin, as one atomic change (see [Transactional Writes vs CAS](Transactional-Writes-vs-CAS)). Three rules follow it:

- **Reclaim window (24 hours).** The former Owner can undo the transfer with `DELETE /clubs/{club_slug}/ownership-transfers/current` until the window closes. After that, `OWNERSHIP_RECLAIM_WINDOW_EXPIRED`.
- **Transfer cooldown (30 days).** The new Owner cannot transfer ownership again for 30 days (`OWNERSHIP_TRANSFER_COOLDOWN`), except back to the former Owner.
- **Protected former owner.** For the same 30-day cooldown, the former Owner cannot be removed or banned by the new Owner, cannot be demoted further, cannot leave the club, and the club cannot be dissolved out from under them (`FORMER_OWNER_PROTECTED`).

The window and cooldown are configuration values, not rate limits (`club_ownership_reclaim_window_hours` and `club_ownership_transfer_cooldown_days`).

An ownership transfer to yourself is rejected (`CANNOT_TRANSFER_OWNERSHIP_TO_SELF`).

## Role changes

`PUT /clubs/{club_slug}/members/{username}/role` requires the caller to strictly outrank both the target member and the role being assigned, and the Owner's role can never be changed or assigned this way (`CANNOT_CHANGE_OWNER_ROLE`; ownership only moves through a transfer). In practice only an Owner can succeed, because an Admin cannot outrank another Admin or grant Admin. Concurrent role changes to the same member are guarded, and the loser gets `MEMBER_ROLE_CHANGE_CONFLICT`.

## Leaving

Members and Admins can leave with `DELETE /clubs/{club_slug}/members/me`. The Owner cannot (`CLUB_OWNER_CANNOT_LEAVE`) and must transfer ownership first. An owner-leave flow that auto-transfers or dissolves is planned in [#180](https://github.com/alexbeldam/canterlot-api/issues/180).

## Invites and admission

- **Public link.** One rotatable link per club. Rotating it deactivates the old link (`INVITE_LINK_DEACTIVATED` for anyone still using it). Joining through it follows the club's join policy: immediate, or into the pending-approval queue (`202`).
- **Direct invite.** Addressed to a username or an email, valid for one week, and single-use. Creating a new direct invite for the same target deactivates the earlier ones. An email invite to an address that already has an account is rejected (`INVITE_EMAIL_ALREADY_REGISTERED`), and one to an address that has opted out or bounced is rejected (`INVITE_RECIPIENT_SUPPRESSED`). A direct invite names its recipient, so someone else using it gets `INVITE_IDENTITY_MISMATCH`.
- **Join policy.** A direct invite bypasses the club's approval requirement. A banned user is blocked from joining through a public link but is allowed in by a direct invite, since an Owner or Admin chose to issue it.

Invite creation and ownership actions are rate limited; see [Rate Limiting on Authentication Endpoints](Rate-Limiting-on-Authentication-Endpoints).

## Member visibility

Any club member can read another member's club-scoped profile and their reading history with ratings (`GET /clubs/{club_slug}/members/{username}` and `.../read-books`).
