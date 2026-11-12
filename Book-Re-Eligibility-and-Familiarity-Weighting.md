# Book Re-Eligibility and Familiarity Weighting

**Status: Partially implemented**

Two distinct facts feed reading-round candidate selection: whether the club as a whole has already read a book together, and whether an individual member has personally read it. They get different treatment: one is a presence-gated exclusion that can decay away, the other is a soft weighting nudge that never fully excludes anything.

## Club-level completion (hard exclusion, decays with member presence)

Every reading round tracks which members actually finished the book. Once a round completes with a book locked in (a cancelled round never counts, since nobody actually finished it), that book is marked completed for that club while a majority of that round's finishers are still current club members.

The exclusion decays rather than being permanent: once more than half of that round's finishers have left the club, the book re-enters eligibility for that club. A single long-tenured member no longer blocks it forever.

The exclusion is only ever automatic for Random mode, since there is no human review step in a random draw and a completed book must never be silently drawn. For Curated mode, "completed" is only the default the system proposes when building or displaying the candidate pool, never a hard block: an Owner or Admin curating that pool can deliberately add a completed book back in (a manual reread, a deliberate repeat). The system itself must never do this on its own initiative on either path; re-inclusion is only ever an explicit human action.

Once this exists, the club catalog view should expose this completed/excluded state as a field on each catalog entry, and as a filter option, separate from the personal read-books flag below.

## Individual familiarity (soft weighting penalty, never an exclusion)

Separately, when computing candidate weights (see [Reading Round Candidate Selection](Reading-Round-Candidate-Selection)), a candidate's weight is reduced in proportion to how many of the club's current members have already personally read it, per their own reading history, regardless of which club, if any, they read it through. This handles the case a hard club-level exclusion cannot: a book several current members have already read on their own, even though this club has never run a round on it, stays eligible, just deprioritized.

The penalty floors at a minimum multiplier, guaranteeing the weight is never fully zeroed out, even for a book every current member has already read individually.

## Current state

One gap against the rule above: the exclusion aggregates every round completion recorded for the club and does not look at the round's status. A book is therefore excluded as soon as a majority of its finishers are current members, even while the round is still in progress, and once rounds can be cancelled, completions of a cancelled round would still count unless the aggregation gains a status filter.

Both halves described above are implemented and feed round-starting today: the hard club-level exclusion is a majority-of-current-finishers aggregation over each club's round completions (decaying automatically as members leave, per the rule above), and the familiarity penalty is applied in the candidate weighting formula (see [Reading Round Candidate Selection](Reading-Round-Candidate-Selection)). What remains is the display work: exposing the completed/excluded state as a field and filter on the club catalog view, which hasn't been built yet.
