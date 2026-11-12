# Reading Round Deadlines and Reminder Emails

**Status: Partially implemented**

## Rule

Starting a round accepts an optional deadline, specified either as a duration (a value from 1 to 52 in days, weeks, or months; month arithmetic is calendar-aware) or a custom target date. A custom date is stored as midnight UTC of that date, and the API returns the deadline as a date only.

The deadline clock starts when the book is actually decided, not at round creation. For Random mode, and the single-eligible-book shortcut, that's immediate. For Curated mode, the round can sit in its pool-editing setup phase for an unpredictable amount of time before an Owner or Admin finalizes it, so a duration preset counted from creation would silently eat into reading time before anyone knows what book they're reading. A duration preset is therefore resolved to a concrete deadline at finalize time (for an immediate draw) or at tally time (for a vote), not at the initial round-creation call. A custom target date, being an absolute date rather than a duration, is stored as given regardless of mode.

The deadline never auto-closes the round. It's a social nudge, not an enforcement mechanism. Reading rounds close only through the mechanisms in [Round Conclusion](Round-Conclusion). A round can sit past its deadline indefinitely with no system-triggered consequence beyond the reminder emails below.

## Reminder emails

Reminder emails fire twice per round with a deadline: once the day before it expires, once the day it expires. They're sent only to members who haven't yet marked themselves finished, since they're the only ones the reminder is for.

Delivery mechanism: a cron-triggered internal endpoint, not an in-process scheduler. An external daily cron calls a protected internal endpoint, which scans active rounds with a deadline falling exactly tomorrow or exactly today and sends the corresponding reminder. This avoids an in-process scheduler dependency and works with any deploy target, including one that scales to zero or runs multiple replicas.

The internal endpoint is protected by a shared-secret header check, not a normal user bearer token, since this isn't a user action. Each round tracks whether each reminder has already been sent, so a cron re-run never double-sends.

## Current state

Starting a round accepts and stores the optional deadline (preset or custom target date) exactly as described above. The reminder emails themselves (the cron-triggered internal endpoint, the day-before/day-of sends, and the per-round sent-flags) are not built yet. The two reminder email templates already exist in the Spike brand (see [Email Infrastructure and Policy](Email-Infrastructure-and-Policy)) but nothing sends them.

## Dependency

This depends on the email-sending capability already shipped for account verification and password reset (the shared email dispatch service, its background worker, and the production/dry-run email client pair). Sending a direct club invite by email also needs this capability, plus a configured frontend base URL to build an actual clickable link.
