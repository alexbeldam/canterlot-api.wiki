# Round Conclusion

**Status: Partially implemented**

## Rule

An active reading round transitions out of active status through either of two independent mechanisms, whichever happens first:

1. **Auto-close:** every current club member has marked themselves finished. Evaluated each time a member finishes: if that member was the last one outstanding, the round closes automatically.
2. **Manual close:** an Owner or Admin explicitly marks the round complete, regardless of how many members have individually finished. This is the escape hatch for auto-close's fragility, for example a member who joined mid-round and never engages, or someone who left or was removed after the "everyone" set was established.

Marking the round's book finished automatically appends it to the member's personal reading history in the same action. A member does not separately do both for the same book.

A round can also end via outright cancellation, abandoned without a completion, distinct from the two conclusion paths above. Cancelling does not append anything to any member's reading history.

## Current state

Implemented: marking yourself finished (`PUT /clubs/{club_slug}/round/me`, with an optional rating that is also written to your reading history), progress tracking (`GET /clubs/{club_slug}/round/progress`, readable by any club member, listing current members alphabetically with a `finished` flag; members who have left are omitted), and auto-close. Auto-close is evaluated in a transaction that serializes concurrent last finishers (see [Transactional Writes vs CAS](Transactional-Writes-vs-CAS)).

Not implemented: manual close, cancellation, and re-evaluating auto-close when a member leaves or is removed. Until those exist a round can stall once its last unfinished member leaves, and a round finalized by vote enters a voting state that nothing can end, which also blocks the club from starting another round (a club can have only one active round).

## Related

See [Book Re-Eligibility and Familiarity Weighting](Book-Re-Eligibility-and-Familiarity-Weighting) for how a completed round feeds back into future candidate selection.
