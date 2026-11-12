# Club Role Hierarchy

**Status: Implemented**

## Rule

Every club member holds exactly one role, ranked strictly:

```
OWNER > ADMIN > MEMBER
```

A privileged action taken against another member (changing their role, removing them, banning them) is only permitted when the caller strictly outranks the target:

- An **OWNER** may act on an **ADMIN** or a **MEMBER**.
- An **ADMIN** may act on a **MEMBER** only. An ADMIN can never demote, remove, or ban another ADMIN, and can never act on the OWNER.
- A **MEMBER** has no management rights over any other member.

Role changes follow the same rule with one more constraint: the caller must strictly outrank both the target member and the role being assigned, and the OWNER role can never be changed or assigned this way (it only moves through an ownership transfer). Because an ADMIN cannot outrank another ADMIN or assign ADMIN, in practice only the OWNER can change roles.

## Interaction with ownership transfers

When ownership of a club transfers to another member, the former owner is protected from removal for a cooldown window (30 days) immediately afterward. The full set of transfer rules (reclaim window, cooldown, what the protection covers) is in [Club Membership and Ownership Rules](Club-Membership-and-Ownership-Rules). This protection only ever matters against the *current* OWNER, since a fellow ADMIN could never act on the former owner anyway: the former owner retains ADMIN rank after the transfer, and the hierarchy rule above already blocks one ADMIN from acting on another regardless of any cooldown. The cooldown exists specifically to stop a new owner from immediately reversing the handoff by removing the person who just gave it up.

## Where it's enforced

The hierarchy check is centralized in the club service layer and applies uniformly to member removal (which also bans the removed member from rejoining) and to banning. Role changes use the same rank comparison, applied to both the target and the new role, which is what makes them effectively OWNER-only.
