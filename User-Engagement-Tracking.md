# User Engagement Tracking

**Status: Implemented**

## Rule

Every user account tracks a "last seen" timestamp, stamped on authenticated activity. This is groundwork for future promotional or marketing email work that needs to distinguish an active account from a dormant one, for example not sending a re-engagement email to someone who was active yesterday. It is passive telemetry, not a use case with its own trigger or actor: no endpoint reads or writes it directly today.

It is written by request middleware, not by any individual route or service. On any request that resolves to an authenticated user, the middleware stamps the timestamp; unauthenticated requests are a no-op.

Writes are throttled to at most once per account per day, since re-stamping on every request would mean a database write on nearly every authenticated call in the system. The check-and-write is a single atomic conditional update, never a separate read-then-conditionally-write round trip.

It never blocks or slows down the request it rides on. If the write fails, or the middleware has any issue, the request proceeds normally. This is best-effort telemetry, not a correctness-critical path.

## Current state

Fully implemented and applies to every authenticated endpoint. No consumer of the tracked timestamp exists yet; it is populated ahead of whatever future promotional-email feature eventually reads it.
