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

Role changes themselves are restricted further: only the OWNER can change a member's role at all.

## Interaction with ownership transfers

When ownership of a club transfers to another member, the former owner is protected from removal for a cooldown window immediately afterward. This protection only ever matters against the *current* OWNER, since a fellow ADMIN could never act on the former owner anyway: the former owner retains ADMIN rank after the transfer, and the hierarchy rule above already blocks one ADMIN from acting on another regardless of any cooldown. The cooldown exists specifically to stop a new owner from immediately reversing the handoff by removing the person who just gave it up.

## Where it's enforced

The hierarchy check is centralized in the club service layer and applies uniformly to member removal (which also bans the removed member from rejoining) and to banning. Role changes are gated separately as an OWNER-only action, which trivially satisfies the hierarchy rule without needing the same rank comparison.
