# Email Infrastructure and Policy

**Status: Implemented**

[Notification Emails](Notification-Emails) lists which emails exist and when they fire. This page describes how they are built, queued, and gated.

## Delivery

Email goes through the Resend HTTP API (there is no SMTP). A small client interface has three implementations, chosen at startup in this order:

1. **Dry-run** (`EMAIL__DRY_RUN=true`, the default): the email is rendered and logged, including the context a developer needs (verification codes, links), and nothing is sent.
2. **Resend**: used when dry-run is off and `EMAIL__RESEND_API_KEY` is set.
3. **Disabled**: dry-run off and no key. Sending logs a warning and reports failure, and the email is skipped.

Delivery failure never fails or rolls back the action that triggered the email.

## Templates and brands

Templates are Jinja2 files rendered with strict undefined-variable checking and autoescaping. They are grouped under three sender brands, each with its own from-address and sharing one reply-to:

| Brand | Used for |
|---|---|
| Celestia | Welcoming and account-lifecycle mail: verification codes, welcome, invites, approval, ownership received. |
| Luna | Security mail: password reset and changes, provider linked or disconnected, lockout, ownership transferred or reclaimed. |
| Spike | Club and reading-round mail: role changed, removed, club dissolved, and the planned reminder and round mails. |

Some templates already exist but nothing sends them yet: the new-address confirmation code and the old-address "email changed" notice (both waiting on the email-change endpoint), the book-decided and voting-open mails, and the deadline reminders.

## Categories and policy

Each template has a category and a priority:

- **Categories:** transactional (the user needs it regardless of preferences, such as codes, security notices, invites, and removal or ownership notices), engagement (opt-out-able club activity), and promotional.
- **Priorities:** high, default, low.
- A template is either global (tied to the account) or tied to a club, in which case the club's opt-out preference applies.

Before sending, a policy engine checks:

- the recipient's external-suppression status (from provider bounces and complaints);
- the user's category and per-club opt-outs, which only apply to non-transactional mail;
- that the recipient's email is verified, for non-transactional mail (an unverified address only receives transactional mail).

Every non-transactional email carries `List-Unsubscribe` headers following RFC 8058 one-click unsubscribe.

## Worker

Sends are queued on a SAQ queue and processed by the background worker (`just work`; it also runs in-process in the API). Behavior worth knowing:

- Concurrency of 4 jobs, with dispatch paced to `EMAIL__DISPATCH_MAX_RPS` sends per second.
- When the provider reports quota exhaustion, a global circuit breaker holds non-high-priority sends back for an hour, postponing each by 15 seconds at a time.
- A recipient marked as delivery-failed has their mail postponed 5 minutes at a time.
- Low-priority mail older than 6 hours is dropped instead of sent late.
- A job that fails three times goes to a dead-letter queue.

## Unsubscribe tokens

The unsubscribe and action links in an email are compact signed tokens (itsdangerous with a keyed digest), carrying the recipient and a scope: a single club, or a whole category. They do not expire. The scope's category is encoded by its position in the category enumeration, so new categories must be appended, never inserted, or outstanding tokens would change meaning.
