# Reading Round Candidate Selection

**Status: Partially implemented**. Starting a round, the weighting formula, the auto-suggested pool, and finalizing by draw are built. Editing the curated pool is not (there is no endpoint for it), so the pool-size floor below is not enforced yet, and finalizing by vote only opens the voting state.

## Rule

Starting a reading round offers two selection modes, both drawing from a club's *eligible* catalog entries (entries the club hasn't already completed a round for; see [Book Re-Eligibility and Familiarity Weighting](Book-Re-Eligibility-and-Familiarity-Weighting)):

- **Random:** one weighted random draw over the entire eligible catalog. The book locks in immediately: no pool, no admin review step.
- **Curated:** the round is created with an auto-suggested candidate pool (see the weighting formula below), which an Owner or Admin can edit before finalizing it through one of two resolution methods: a **draw** (one weighted random draw restricted to the finalized pool) or a **vote** (opens the pool for member voting; see [Vote Tally System](Vote-Tally-System)).

If a club's eligible catalog contains exactly one book, round-starting skips randomization, curation, and voting entirely and locks that book in directly, regardless of which selection mode was requested. There's no real choice to make in that case.

## Weighting formula

Used for both Random's draw pool and Curated's auto-suggested pool:

1. **Age weight:** `max(1, days_since_suggested)`. Every eligible book gets at least weight 1, growing linearly the longer it waits, so a suggestion is never starved forever.
2. **Suggester-diversity normalization:** group eligible candidates by who suggested them. Each distinct suggester's group receives an equal share of total weight, split within the group by each book's age weight. A prolific suggester's raw volume never dominates the pool by count alone.
3. **Preferred-language boost:** multiply by 2 if any of the book's languages is one of the club's preferred languages (an exact match on the language values, not the region-aware matching used when scoring catalog links); no boost if the club has none set.
4. **Familiarity penalty:** multiply by `max(0.2, 1 - 0.8 * fraction)`, where `fraction` is the share of the club's current members who have read the book (so it never drops below 0.2). See [Book Re-Eligibility and Familiarity Weighting](Book-Re-Eligibility-and-Familiarity-Weighting). This is separate from the hard, permanent exclusion of books the club has already completed a round for, which happens before weighting runs by removing the book from the eligible set entirely.
5. **Rating boost:** multiply by a factor ranging from 0.6 at a 0.5-star average to 1.5 at a perfect 5-star average, but only once a book has at least 3 ratings. Below that threshold the multiplier is a neutral 1, same as an unrated book. The floor exists so one strongly positive or negative rating from almost nobody can't disproportionately swing a draw or auto-suggested pool.

These are starting-point constants, tunable in code, not derived from real usage data.

Both selection modes consume the weights as a probability distribution for one weighted random draw (Curated's draw restricted to the finalized pool's members only). Curated's auto-suggested pool instead consumes the same weights deterministically: the top 5 highest-weighted eligible books, before any admin edit. Weight computation is shared and pure; only how the weights are consumed (random draw versus top-N sort) differs.

## Pool size bounds

Curated-mode pools are capped at 5 books, matching the default suggestion size (admin edits can never grow it past this), and floored at 2 once the eligible catalog itself has 2 or more entries. An Owner or Admin cannot narrow the pool down to a single, effectively pre-chosen book.

Today only the cap exists in code, as the size of the auto-suggested pool. The edit step (and with it the floor and the "can't grow past the cap" rule) is not built: there is no endpoint to change a round's pool.

## Design notes

Weight computation is a pure, deterministic function, unit-testable with fixed inputs. The random number generator for any weighted draw is injectable, so tests can seed it rather than asserting on random output.

Category or genre-based weighting was considered and dropped: external book metadata's category tags are too unpredictable and irregular to weight against reliably.

The rating boost depends only on the "mark a book as read" rating feature, which is already built independently of the reading-round domain.
