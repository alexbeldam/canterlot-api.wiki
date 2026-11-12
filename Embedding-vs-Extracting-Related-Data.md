# Embedding vs Extracting Related Data

**Status: Adopted design guideline, applied prospectively**

## Rule

When a new relationship is introduced between two resources, the default choice of "embed it as a list on the parent document" is not free. Beanie/MongoDB make embedding easy to write on day one, but a list that started small can grow in ways that are expensive to walk back later: every read of the parent pulls the whole list along with it, every write to one entry contends with every other write on the same document, and any query that needs to look *inside* the list rather than read it wholesale ends up reaching for `$elemMatch`, `array_filters`, or a full `$unwind` aggregation pipeline just to do what a plain indexed query would do on a real collection.

This page is the checklist for that decision. It applies going forward, at design time for a new relationship; it is not a mandate to immediately re-model anything that already exists. An existing embedded relationship is only worth revisiting once one of the signals below actually shows up against it in practice, not on a schedule.

## Signals that favor a dedicated collection

- **Growth tracks usage over time, not a fixed set of possibilities.** If the list can keep growing for as long as the parent resource stays active (one entry per action, forever), there is no natural ceiling. Compare that to a list whose maximum size is fixed by something that only changes at release time, such as a small enum of possible values, not by how much the resource gets used.
- **The relationship needs to be queried on its own terms.** Filtering, sorting, searching, paginating, or aggregating across the entries, rather than reading them wholesale alongside the parent, is the clearest sign. If serving a real read pattern already requires (or would require) `$elemMatch`, `array_filters`, or an `$unwind`-based pipeline, that complexity is the cost of embedding showing up, not a reason to write a cleverer query.
- **Many independent writers touch the same list.** If unrelated requests, from different actors, concurrently push, pull, or update entries in the same array, they are all serializing on the same parent document. A dedicated collection turns that into independent rows with no shared document to contend over.
- **The relationship needs to be looked up from the "other side."** If a caller needs "every X across all Y" (the reverse direction from how the field is embedded), that query has no efficient path against an embedded shape no matter how it is indexed, because the data lives inside someone else's document.

## Signals that favor staying embedded

- **The list is capped by something structural, not by activity volume**, and that cap is small. A handful of possible states or a small, code-defined catalog of entries is a fundamentally different growth shape from a log of everything that has ever happened.
- **The relationship is always read as a whole, together with its parent**, with no independent filtering or cross-entity query need, now or on the visible roadmap.
- **Writes are simple, infrequent, and idempotent**, an append gated by an existing-value check, not a high-frequency contention point.
- Extracting it would add a round trip to a read path that already fetches the parent anyway, for a query pattern nothing actually needs yet.

## How to apply this

1. **State what the field's growth actually scales with.** Time and activity volume (unbounded) or a fixed, code-defined set of possibilities (bounded)? Be concrete about the ceiling, not just "it's probably fine."
2. **Read the actual acceptance criteria of the use case introducing the relationship**, not just today's happy path. A spec that already describes pagination, search, a per-caller lookup, or a "list mine across every parent" view is describing a query shape an embedded list cannot serve cleanly, even if the list is small today.
3. **Check who writes to it.** One actor writing to their own document is a different shape from many independent actors writing into a shared parent.
4. **If any signal above points to extraction, default to a dedicated top-level collection**, keyed by the ids it relates (mirroring the resources on either side of the relationship), with a repository built around targeted `find`/`aggregate` queries rather than a repository method that loads the parent and filters it in Python. See `ReadBookModel` and its `BeanieReadBookRepository` for the shape this takes in this codebase: one document per relationship instance, indexed on the two ids that define it, with repository methods built for the actual queries callers need (a lookup, a page, an aggregate stat) instead of a full-array scan.
5. **If none of the signals apply, embed it**, and note in the code or the issue what would flip the decision later, so a future reviewer does not have to re-derive the reasoning from scratch.
6. **Re-evaluate an existing embedded relationship only when a new use case's acceptance criteria actually introduce one of the extraction signals against it**, not preemptively, and not on a fixed schedule.

## Worked examples in this codebase

Four relationships have been extracted into their own top-level collections, each following the shape in step 4 above:

- `read_books` (`ReadBookModel`): one document per user and book, indexed uniquely on the pair, with the rating stored on it.
- `club_memberships` (`ClubMembershipModel`): membership, pending join requests, and bans, extracted from the club document.
- `catalog_entries` (`CatalogEntryModel`): a club's book suggestions, extracted from the club document.
- `round_completions` (`RoundCompletionModel`): one document per member who finished a round's book.

Bounded lists that stay embedded on purpose: a round's `candidate_pool` (capped at five), and a user's `linked_providers`, `badges`, and `refresh_tokens`.

## Reference convention: `Link` fields

Every cross-collection reference is declared as a Beanie `Link[...]`, stored as a DBRef, with unique and compound indexes written against `"<field>.$id"` (for example the catalog entry's club and book pair, or a round completion's round and user pair). Read the id back with `canterlot.hoodie.link_id(...)`, which accepts a `Link` or a fetched document (see [Hoodie ODM Extension](Hoodie-ODM-Extension)).

- The reverse side of a relationship is a `BackLink` field: read-only, excluded from serialization, and tied to its forward field with `original_field`. It is never written.
- A reference stays a raw `PydanticObjectId` only when it is not a standalone relationship to be fetched or queried through: `ClubModel.protected_former_owner_id`, `RoundModel.last_completed_by` (a write-lock marker, see [Transactional Writes vs CAS](Transactional-Writes-vs-CAS)), and the keys of a user's per-club email opt-out map. Default to a `Link` for anything else.

## Applies to

Any new one-to-many or many-to-many relationship between two Beanie documents, evaluated at the point a use case introduces or extends it.
