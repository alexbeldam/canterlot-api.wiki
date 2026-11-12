# Notification Emails

**Status: Partially implemented**

## Rule

Engagement and security emails are a separable layer on top of already-complete actions: every trigger below is a post-hoc side effect of an action that fully works without it, never a precondition or a blocker. All entries share one email dispatch service, and all are best effort: delivery failure never fails or rolls back the underlying action.

Once the reading-round and voting domains exist, in-app notifications will fire from the same trigger points, persisting a notification instead of, or ahead of, an email. Both channels will share one opt-out check (a user's notification preferences, spanning category and per-club dimensions), evaluated once per trigger, not duplicated per channel.

### Engagement emails: "something happened in a club you're part of"

| Trigger | Recipients | Status |
|---|---|---|
| Removed or banned from a club | The target user | Done |
| Club dissolved | Every member at the moment of dissolution | Done |
| Approved from the pending queue | The approved user | Done |
| Role changed | The target user | Done |
| Ownership received | The new owner | Done |
| Direct invite sent | The invitee, by email | Done |
| Book decided (any selection mode) | All current club members | Not started; the template exists and rounds now decide books, tracked in [#179](https://github.com/alexbeldam/canterlot-api/issues/179) |
| Voting opens | All current club members | Not started; the template exists, tracked in [#179](https://github.com/alexbeldam/canterlot-api/issues/179) |

### Security emails: "a sensitive account action happened, was this you"

| Trigger | Recipients | Status |
|---|---|---|
| Password changed or set for the first time | The account's current email | Done |
| Auth provider linked | The account's current email | Done |
| Auth provider disconnected | The account's current email | Done |
| Ownership transferred away | The former owner | Done |
| Ownership reclaimed | The reverted, former-new owner | Done |
| OAuth welcome on account creation | The new account | Done |
| Locked out of all authentication methods | The account's current email | Done |
| New account registration, verification code | The new account | Done |
| Password reset code requested | The account on file, or silently nothing if no account matches | Done |
| Email changed | The old address | Not started, blocked on the email-change endpoint |

## Current state

The shared dispatch service is backed by a queued background worker and a policy engine that checks both external-suppression status and the category/club opt-out dimensions before sending. A templates registry enumerates every email template; production sends through Resend, with a dry-run client (the default) for environments without provider credentials. How the worker, categories, brands, and unsubscribe tokens work is described in [Email Infrastructure and Policy](Email-Infrastructure-and-Policy).

Categories matter for the tables above: removal, ownership-received, and direct-invite emails are transactional in code, so they ignore a user's opt-outs and are not held back for an unverified address, even though they are listed under "engagement" here.

Templates that exist but have no trigger yet: the two deadline reminders (Reading Round Deadlines and Reminder Emails), the book-decided and voting-open mails, and the pair for an email change (a confirmation code for the new address and a notice to the old one).

Detecting an "all authentication methods removed" lockout required logic beyond a plain email call: revoking a provider link now reports back whether the removed provider was the account's last remaining authentication method, which is what lets the caller decide whether to fire the lockout email.
