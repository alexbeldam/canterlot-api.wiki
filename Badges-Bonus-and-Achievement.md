# Badges: Bonus and Achievement

**Status: Partially implemented**

## Rule

One mechanism serves two categories of badge, built on a permanent, never-revoked `{reason, earned_at}` entry on the user's account.

**Bonus badges** carry a bonus that stacks additively onto the tier limits described in [Account Tiers and Usage Limits](Account-Tiers-and-Usage-Limits): linking an OAuth provider, and referring 5, 10, or 25 users.

**Achievement badges** are purely cosmetic milestones across club, catalog, and user activity: reading a first book, reading milestones (10, 25, 50 books), filling a club to capacity, matchmaking members into clubs, and being a prolific suggester, among others.

Badges are modeled on GitHub profile badges and Steam achievements: once earned, a badge is permanent and shown on both the owner's own profile and their club-member-facing profile visible to other members. A club member seeing a friend with different limits can see why directly on that friend's profile, rather than having to infer it.

A badge is never revoked, even if the qualifying condition later stops holding, for example unlinking an OAuth provider or a referred account being deleted. This is a deliberate departure from a live, recomputed status, matching achievement semantics rather than a status flag.

Display text is never sent by the backend. Only the badge's reason code and its structured bonus values cross the wire; the frontend resolves the name, description, and icon through its own localization table keyed by that reason code.

## Current state

The badge data model exists, and every account is created with a "joined" badge by default. No other badge, bonus or achievement, is awarded anywhere yet. Referral counts are already tracked and incremented at registration, so the referral-based badges have their triggering data available once the awarding logic is built.
