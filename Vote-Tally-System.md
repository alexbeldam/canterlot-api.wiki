# Vote Tally System: Combined Signed Approval Voting

**Status: Not started**

## Rule

Each member casts a sparse, signed score per candidate, not a full ranking: +1 (like), -1 (dislike), or no entry at all (no opinion). A member may score only the candidates they care about, in either direction.

Casting a vote is idempotent: resubmitting replaces the member's previous scores entirely, it does not add to them.

**Tally:** sum each candidate's scores across all cast votes. The highest total wins. Ties break by earliest suggestion to the catalog, deterministic and reproducible, with no randomness in a vote-counting operation.

Voting close is manual only: an Owner or Admin explicitly triggers the tally whenever they decide voting is done. There is no deadline field and no scheduler for closing votes specifically, consistent with the rest of the API being request-triggered rather than time-triggered.

Zero votes cast at tally time is rejected cleanly, rather than silently picking a winner. The Owner or Admin waits for votes, or cancels the round instead.

## Rationale

Instant-runoff voting was ruled out for its center-squeeze problem: a broadly liked compromise candidate can be eliminated early for lacking first-choice votes. Plain approval voting was ruled out for the chicken dilemma: an all-or-nothing per-candidate choice tempts factions to withhold support from a compromise, hoping their own favorite wins outright.

Combined signed approval voting mitigates the chicken dilemma, since voters can express calibrated opposition or support without an all-or-nothing tradeoff against their favorite, and avoids the center-squeeze problem entirely, since there is no elimination round: every candidate's total is computed directly from all ballots.
